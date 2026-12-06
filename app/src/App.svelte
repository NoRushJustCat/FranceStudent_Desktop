<script>
  // France Student Desktop : fenêtre principale.
  // Chaque chat ouvert = une « session » en mémoire. Changer de chat ne fait que changer
  // la session affichée : les générations en cours continuent en arrière-plan.
  import { onDestroy, onMount, tick, untrack } from 'svelte';
  import { fade, fly } from 'svelte/transition';
  import * as api from './lib/api.js';
  import Sidebar from './lib/Sidebar.svelte';
  import BrandLogo from './lib/BrandLogo.svelte';
  import TitleBar from './lib/TitleBar.svelte';
  import Composer from './lib/Composer.svelte';
  import Message from './lib/Message.svelte';
  import Tool from './lib/Tool.svelte';
  import BridgeConfirm from './lib/BridgeConfirm.svelte';
  import DiffPanel from './lib/DiffPanel.svelte';
  import { term as termState } from './lib/termstore.svelte.js';
  import Settings from './lib/Settings.svelte';
  import { THEMES, normalizeTheme } from './lib/themes.js';

  const CODE_AGENT = -2003;
  const MEMO_KEY = 'fscode.chatmeta';
  const THEME_KEY = 'fs-theme';
  const NOTIF_KEY = 'fscode.notif';
  const SAVED_KEY = 'fscode.saved_messages';
  const REASONING_KEY = 'fscode.show_reasoning';
  let showReasoning = $state(false);
  try { showReasoning = localStorage.getItem(REASONING_KEY) === 'true'; } catch { /* stockage indisponible */ }
  function toggleReasoning() {
    showReasoning = !showReasoning;
    try { localStorage.setItem(REASONING_KEY, String(showReasoning)); } catch { /* stockage indisponible */ }
  }

  const CHAT_CARDS = [
    { t: 'Expliquer un cours', d: 'Une notion difficile, expliquée simplement', p: 'Explique-moi simplement : ' },
    { t: 'Résumer un texte', d: 'Les idées clés en quelques points', p: 'Résume ce texte en 5 points clés :\n\n' },
    { t: 'Préparer un exposé', d: 'Un plan clair et des arguments', p: 'Aide-moi à structurer un exposé sur : ' },
  ];
  const CODE_CARDS = [
    { t: 'Comprendre le projet', d: 'Structure et rôle des fichiers', p: 'Explore ce projet et explique-moi sa structure.' },
    { t: 'Corriger un bug', d: 'Trouver la cause et la réparer', p: 'Trouve et corrige ce bug : ' },
    { t: 'Ajouter une fonction', d: 'Écrire et brancher le code', p: 'Ajoute cette fonctionnalité : ' },
  ];

  const calm = typeof matchMedia === 'function' && matchMedia('(prefers-reduced-motion: reduce)').matches;
  const ms = (n) => (calm ? 0 : n);

  function parseNote(t) {
    const s = String(t ?? '');
    let m;
    if (/^France Student a émis un événement\s+«\s*response\.mcp_call/i.test(s)) return { kind: 'hide' };
    if ((m = /^MCP\s+«\s*(.+?)\s*»\s*:\s*(\d+)\s+outils?/i.exec(s))) {
      return { kind: 'list', server: m[1], count: m[2] };
    }
    if ((m = /^MCP appel\s+(\S+)\s*:\s*(\S+?)(?:\s+[—–-]+\s+(sortie|erreur)\s*:\s*([\s\S]*))?$/i.exec(s))) {
      const [srv, ...rest] = m[1].split('__');
      return {
        kind: 'call',
        server: rest.length ? srv : '',
        tool: rest.length ? rest.join('__') : m[1],
        status: m[2].toLowerCase(),
        label: m[3] ?? '',
        body: (m[4] ?? '').trim(),
      };
    }
    return { kind: 'plain' };
  }
  const CALL_LABEL = { completed: 'terminé', failed: 'échec', in_progress: 'en cours' };

  function loadInitialTheme() {
    try {
      const saved = normalizeTheme(localStorage.getItem(THEME_KEY));
      if (saved && THEMES.some((t) => t.id === saved)) return saved;
    } catch {
      /* ignore */
    }
    return 'sombre';
  }

  function loadInitialNotif() {
    try {
      const raw = JSON.parse(localStorage.getItem(NOTIF_KEY) || 'null');
      if (raw && typeof raw === 'object') {
 return {
   enabled: !!raw.enabled,
   desktopComplete: raw.desktopComplete !== false,
   toolConfirm: raw.toolConfirm !== false,
          appUpdates: raw.appUpdates !== false,
          offersAndSubscriptions: !!raw.offersAndSubscriptions,
        };
      }
    } catch {
      /* ignore */
    }
    return {
      enabled: false,
      desktopComplete: true,
      toolConfirm: true,
      appUpdates: true,
      offersAndSubscriptions: false,
    };
  }

  function readLocalSaved() {
    try {
      const raw = JSON.parse(localStorage.getItem(SAVED_KEY) || '[]');
      return Array.isArray(raw) ? raw : [];
    } catch {
      return [];
    }
  }

  function writeLocalSaved(list) {
    try {
      localStorage.setItem(SAVED_KEY, JSON.stringify(list));
    } catch {
      /* ignore */
    }
  }

  // ---- état global ----
  let theme = $state(loadInitialTheme());
  let sidebarTab = $state('all');
  let sidebarCollapsed = $state(false);
  let savedMessages = $state(readLocalSaved());
  let archivedChats = $state([]);
  let notifSettings = $state(loadInitialNotif());
  let toastData = $state(null);
  let toastTimer = null;
  let settings = $state(null);
  let agents = $state([]);
  let agentId = $state(null);
  let pickedAgent = false;
  let chatAgent = null;
  let chats = $state([]);
  let projects = $state([]); // [{ id, name }]
  let projectId = $state(null); // null = « Chats » (chats de base)
  let chatsLoaded = $state(false);
  let searchQuery = $state('');
  let searching = $state(false);
  let searchResults = $state(null);
  let searchTimer = null;
  let searchSeq = 0;

  let input = $state('');
  let enableWebSearch = $state(false);
  let attachments = $state([]); // [{ localId, kind, name, size, previewUrl, status, error, uploadedId }]
  let draftMode = $state('chat');
  let workdir = $state(null);
  let gerr = $state('');
  let openRuns = $state([]); // runs non terminaux (reprise possible), hors runs en cours
  let loginEmail = $state('');
  let loginPass = $state('');
  let loginBusy = $state(false);
  let loginErr = $state('');
  let eco = $state(false);
  let autoAccept = $state(false);
  let usage = $state(null);
  let skills = $state([]);
  let last = $state(null);
  let tally = $state({ calls: 0, prompt: 0, output: 0, messages: 0 });

  let showSettings = $state(false);
  let showDiff = $state(false);
  let panelTab = $state('files');
  function toggleDp(t) {
    if (showDiff && panelTab === t) showDiff = false;
    else {
      panelTab = t;
      showDiff = true;
    }
  }
  let settingsTab = $state('compte');
  let showJump = $state(false);
  let scrolled = $state(false);

  let forkModal = $state(null); // { chatId, messageId, content }
  let forkBusy = $state(false);
  let forkTa = $state(null);

  // ---- sessions ----
  let sessions = $state([]);
  let viewUid = $state(null);

  let box;
  let composer = $state(null);
  let uidSeq = 0;
  let runSeq = 0;
  let skillSeq = 0;
  let attSeq = 0;
  let raf = 0;
  const drafts = new Map();

  $effect(() => {
    const clean = normalizeTheme(theme);
    if (clean !== theme) {
      theme = clean;
      return;
    }
    document.documentElement.dataset.theme = clean;
    try {
      localStorage.setItem(THEME_KEY, clean);
    } catch {
      /* ignore */
    }
  });

  // ---- utilitaires ----
  const asArray = (r, keys) => (Array.isArray(r) ? r : (keys.map((k) => r?.[k]).find(Array.isArray) ?? []));
  const num = (v) => (typeof v === 'number' && Number.isFinite(v) ? v : null);
  const fmt = (n) => (n == null ? '–' : n >= 1000 ? (n / 1000).toFixed(n >= 10000 ? 0 : 1) + '\u202fk' : String(n));

  function readBudget(u) {
    const b = u?.chatBudget ?? u?.budget ?? u;
    if (!b || typeof b !== 'object') return null;
    let pct = null;
    for (const k of ['usedPercent', 'percentUsed', 'usagePercent', 'percent']) {
      if (num(b[k]) != null) {
        pct = b[k];
        break;
      }
    }
    if (pct == null) {
      const used = num(b.usedUsd ?? b.used);
      const lim = num(b.limitUsd ?? b.limit);
      const rem = num(b.remainingUsd ?? b.remaining);
      if (used != null && lim) pct = (used / lim) * 100;
      else if (rem != null && lim) pct = (1 - rem / lim) * 100;
    }
    if (pct == null) return null;
    return {
      pct: Math.max(0, Math.min(100, pct)),
      uncertain: !!(b.accountingUncertain ?? u?.accountingUncertain),
    };
  }

  function readCtx(c) {
    if (!c || typeof c !== 'object') return null;
    const pick = (ks) => ks.map((k) => num(c[k])).find((v) => v != null) ?? null;
    const used = pick(['promptTokens', 'tokens', 'usedTokens', 'contextTokens', 'totalTokens', 'used']);
    if (used == null) return null;
    return { used, max: pick(['maxTokens', 'contextWindow', 'contextSize', 'limit', 'max']), raw: c };
  }

  const parseArgs = (a) => {
    if (typeof a !== 'string') return a ?? {};
    try {
      return JSON.parse(a);
    } catch {
      return { raw: a };
    }
  };

  function toItems(chat) {
    const arr = chat?.chatMessages ?? chat?.messages ?? [];
    const out = [];
    for (const m of Array.isArray(arr) ? arr : []) {
      try {
 const role = String(m?.role ?? m?.author ?? m?.sender ?? '').toLowerCase();
        if (role === 'tool' || role === 'system') continue;
 const isUser = role.startsWith('user') || role === 'human';
        let text = m?.content ?? m?.text ?? '';
        if (Array.isArray(text)) text = text.map((p) => (typeof p === 'string' ? p : (p?.text ?? ''))).join('');
 text = String(text ?? '');
        const msgId = m?.id ? String(m.id) : null;
        if (isUser) {
   text = text.replace(/^<<<FSCODE:MCP:v1>>>\r?\n[\s\S]*?\r?\n<<<FSCODE:MCP:END:v1>>>\r?\n/, '');
    if (text.trim()) out.push({ kind: 'user', id: msgId, text });
          continue;
        }
 if (text.trim()) out.push({ kind: 'assistant', id: msgId, text, reasoning: '' });
 const results = new Map();
 for (const r of m?.toolResults ?? m?.tool_results ?? []) {
   results.set(String(r?.callId ?? r?.call_id ?? r?.id), r);
        }
        for (const tc of m?.toolCalls ?? m?.tool_calls ?? []) {
          const name = tc?.name ?? tc?.function?.name;
          if (!name) continue;
   const id = String(tc?.callId ?? tc?.call_id ?? tc?.id ?? out.length);
   const r = results.get(id);
   const isMcp = tc?.origin === 'mcp' || String(name).startsWith('mcp__') || /^(fs_|git_)/.test(String(name));
   const isSkill = tc?.origin === 'skill';
          out.push({
     kind: 'tool',
     callId: id,
     name,
     origin: isSkill ? 'skill' : isMcp ? 'mcp' : 'local',
     args: parseArgs(tc?.arguments ?? tc?.args ?? tc?.function?.arguments),
     status: r?.isError || r?.is_error ? 'error' : 'ok',
     output: String(r?.output ?? ''),
   });
 }
      } catch {
 /* ignore malformed message */
      }
    }
    return out;
  }

  function isTurnEnd(list, idx) {
    for (let k = idx + 1; k < list.length; k++) {
      if (list[k].kind === 'user') return true;
      if (list[k].kind === 'assistant' || list[k].kind === 'tool') return false;
    }
    return true;
  }

  function lastAssistantInTurn(list, idx) {
    for (let k = idx; k >= 0; k--) {
      if (list[k].kind === 'user') return null;
      if (list[k].kind === 'assistant') return list[k];
    }
    return null;
  }

  function canShowTurnActions(list, idx, isBusy) {
    if (!isTurnEnd(list, idx)) return false;
    if (!isBusy) return true;
    for (let k = idx + 1; k < list.length; k++) {
      if (list[k].kind === 'user') return true;
    }
    return false;
  }

  function readMemo() {
    try {
      return JSON.parse(localStorage.getItem(MEMO_KEY) || '{}') || {};
    } catch {
      return {};
    }
  }
  function saveMemo(s) {
    if (!s?.chatId) return;
    try {
      const m = readMemo();
      m[s.chatId] = { mode: s.mode, workdir: s.workdir };
      localStorage.setItem(MEMO_KEY, JSON.stringify(m));
    } catch {
      /* facultatif */
    }
  }
  function dropMemo(id) {
    try {
      const m = readMemo();
      delete m[id];
      localStorage.setItem(MEMO_KEY, JSON.stringify(m));
    } catch {
      /* facultatif */
    }
  }

  // ---- dérivés ----
  const cur = $derived(sessions.find((s) => s.uid === viewUid) ?? null);
  const mode = $derived(cur ? cur.mode : draftMode);
  const curWorkdir = $derived(cur ? cur.workdir : workdir);
  const curAgent = $derived(cur ? cur.agentId : agentId);
  const busy = $derived(!!cur?.busy);
  const items = $derived(cur?.items ?? []);
  const diffCount = $derived(items.filter((i) => i.name === 'edit_file' || i.name === 'write_file').length);
  const error = $derived(cur?.error || gerr);
  const ctxInfo = $derived(cur?.ctx ?? null);
  const budget = $derived(readBudget(usage));
  const ctxText = $derived(ctxInfo ? fmt(ctxInfo.used) + (ctxInfo.max ? ' / ' + fmt(ctxInfo.max) : '') : '0 / 200 k');
  const topTitle = $derived(
    cur?.chatId ? (chats.find((c) => c.id === cur.chatId)?.title ?? 'Chat') : 'Nouveau chat',
  );
  const cards = $derived(mode === 'code' ? CODE_CARDS : CHAT_CARDS);

  const displayedChats = $derived.by(() => {
    const f = searchQuery.trim().toLowerCase();
    if (!f) return chats;
    if (searchResults !== null && !projectId) return searchResults;
    return chats.filter((c) => c.title.toLowerCase().includes(f));
  });

  const typing = $derived.by(() => {
    if (!busy) return false;
    const l = items[items.length - 1];
    if (!l || l.kind === 'user') return true;
    if (l.kind === 'tool') return l.status !== 'pending' && l.status !== 'running';
    return false;
  });
  const typingAvatar = $derived(items.length === 0 || items[items.length - 1].kind === 'user');

  let commandNotice = $state('');
  const COMMANDS = [
    { name: 'nouveau', alias: ['new'], desc: 'Nouveau chat', run: () => newChat() },
    { name: 'parametres', alias: ['reglages', 'settings', 'options'], desc: 'Ouvrir les paramètres', run: () => openSettings('compte') },
    { name: 'stop', alias: ['arreter'], desc: 'Arrêter la génération', run: () => stop() },
    { name: 'chat', desc: 'Passer en mode Chat', run: () => setMode('chat') },
    { name: 'code', desc: 'Passer en mode Code', run: () => setMode('code') },
    { name: 'dossier', alias: ['folder', 'cd'], only: 'code', desc: 'Choisir le dossier de travail', run: () => chooseFolder() },
    { name: 'auto', only: 'code', desc: 'Accepter auto les modifs : activer / désactiver', run: () => setAuto(!autoAccept) },
    { name: 'eco', desc: 'Mode économie : activer / désactiver', run: () => setEco(!eco) },
    { name: 'reflexion', alias: ['raisonnement', 'thinking'], desc: 'Afficher / masquer automatiquement la réflexion', run: () => toggleReasoning() },
    { name: 'compacter', alias: ['compact'], desc: 'Compacter le contexte du chat', run: () => compact() },
    { name: 'contexte', alias: ['context'], desc: 'Contexte du chat et mode économie', run: () => openSettings('usage') },
    { name: 'compteurs', alias: ['stats', 'reset'], desc: 'Remettre les compteurs à zéro', run: () => resetTally() },
    { name: 'skills', desc: 'Lister les skills ($)', run: () => (input = '$') },
    { name: 'plugin', alias: ['plugins'], args: true, desc: 'Plugins : list, marketplace add <source>, install|uninstall|enable|disable <nom@marketplace>, update', run: () => {} },
  ];

  // /plugin [marketplace] list|add|remove|update  ·  /plugin install|uninstall|enable|disable nom@marketplace
  async function runPlugin(arg) {
    const words = arg.trim().split(/\s+/).filter(Boolean);
    const market = ['marketplace', 'market'].includes(words[0]?.toLowerCase());
    if (market) words.shift();
    const sub = (words.shift() || 'list').toLowerCase();
    const rest = words.join(' ');
    const sum = (p) => p.name + '@' + p.market + (p.enabled ? '' : ' (désactivé)') + ' : ' + p.skills + ' skill(s), ' + p.mcp + ' MCP' + (p.hooks ? ', hooks ignorés' : '');
    const reload = () => loadSkills(mode, curWorkdir);
    commandNotice = '/plugin : en cours…';
    try {
      if ((sub === 'list' || sub === 'ls') && market) {
 const l = (await api.pluginList()).filter((p) => p.source === 'app');
        const m = new Map();
        for (const p of l) m.set(p.store, (m.get(p.store) || 0) + 1);
        commandNotice = m.size
          ? 'Marketplaces :\n' + [...m].map(([s, n]) => '- ' + s + ' : ' + n + ' plugin(s)').join('\n')
   : 'Aucune marketplace. Ajoute-en une : /plugin marketplace add owner/repo';
      } else if (sub === 'list' || sub === 'ls') {
        const l = await api.pluginList();
        commandNotice = l.length
          ? 'Plugins :\n' + l.map((p) => '- ' + sum(p) + ' [' + p.source + ']').join('\n')
   : 'Aucun plugin. Ajoute une marketplace : /plugin marketplace add owner/repo';
      } else if (sub === 'add' && market) {
        const l = await api.pluginAdd(rest, false);
        reload();
        commandNotice = 'Marketplace ajoutée. Plugins disponibles (installe avec /plugin install nom@marketplace) :\n' + l.map((p) => '- ' + sum(p)).join('\n');
      } else if (['add', 'install', 'i'].includes(sub)) {
        if (/^[\w.-]+(@[\w.-]+)?$/.test(rest)) {
   const p = await api.pluginEnable(rest, true);
   reload();
   commandNotice = '/plugin : « ' + p.name + '@' + p.market + ' » activé (' + p.skills + ' skill(s), ' + p.mcp + ' serveur(s) MCP)' + (p.hooks ? '. Ses hooks ne sont pas gérés.' : '.');
        } else {
          const l = await api.pluginAdd(rest, true);
   reload();
   commandNotice = '/plugin : ajouté et activé :\n' + l.map((p) => '- ' + sum(p)).join('\n');
        }
      } else if (['uninstall', 'disable'].includes(sub)) {
 const p = await api.pluginEnable(rest, false);
 reload();
        commandNotice = '/plugin : « ' + p.name + '@' + p.market + ' » désactivé.';
      } else if (sub === 'enable') {
        const p = await api.pluginEnable(rest, true);
 reload();
        commandNotice = '/plugin : « ' + p.name + '@' + p.market + ' » activé.';
      } else if (['remove', 'rm', 'delete'].includes(sub)) {
        await api.pluginRemove(rest);
 reload();
        commandNotice = '/plugin : « ' + rest + ' » supprimé (marketplace et ses plugins).';
      } else if (sub === 'update') {
        const out = await api.pluginUpdate(rest || null);
 reload();
        commandNotice = '/plugin update :\n' + out;
      } else {
        commandNotice = '/plugin : sous-commande inconnue. Utilise list, marketplace add|list|remove|update, install|uninstall|enable|disable nom@marketplace, update.';
      }
    } catch (err) {
      commandNotice = '/plugin : échec — ' + String(err);
    }
  }

  async function runCommand(command) {
    commandNotice = `/${command.name} : exécution…`;
    try {
      if (command.name === 'compacter' && (!cur?.chatId || cur.busy)) {
        commandNotice = '/compacter : indisponible sans conversation active ou pendant une génération.';
        return;
      }
      if (['chat', 'code'].includes(command.name) && busy) {
        commandNotice = `/${command.name} : impossible de changer de mode pendant une génération.`;
        return;
      }
      const previousError = gerr;
      await command.run();
      if (gerr && gerr !== previousError) {
        commandNotice = `/${command.name} : échec — ${gerr}`;
        return;
      }
      const details = {
        reflexion: `Affichage automatique de la réflexion ${showReasoning ? 'activé' : 'désactivé'}.`,
        eco: `Mode économie ${eco ? 'activé' : 'désactivé'}.`,
        auto: `Acceptation automatique ${autoAccept ? 'activée' : 'désactivée'}.`,
        chat: 'Mode Chat actif.', code: 'Mode Code actif.',
        nouveau: 'Nouvelle conversation ouverte.', parametres: 'Paramètres ouverts.',
        stop: 'Demande d’arrêt envoyée.', dossier: 'Sélection du dossier terminée ou annulée.',
        compacter: 'Demande de compactage terminée.', contexte: 'Paramètres du contexte ouverts.',
        compteurs: 'Compteurs remis à zéro.', skills: 'Sélecteur de skills ouvert.',
      };
      commandNotice = `/${command.name} : ${details[command.name] || 'commande terminée.'}`;
    } catch (err) {
      commandNotice = `/${command.name} : échec — ${String(err)}`;
    }
  }

  // ---- sessions ----
  function mkSession(init) {
    sessions.push({
      uid: ++uidSeq,
      chatId: null,
      items: [],
      busy: false,
      loading: false,
      error: '',
      banner: null,
      runId: null,
      unread: false,
      mode: 'chat',
      workdir: null,
      agentId: null,
      ctx: null,
      scroll: 0,
      atBottom: true,
      ...init,
    });
    return sessions[sessions.length - 1];
  }
  const byChat = (id) => sessions.find((s) => s.chatId === id);
  function dropSession(s) {
    const i = sessions.findIndex((x) => x.uid === s.uid);
    if (i >= 0) sessions.splice(i, 1);
    drafts.delete(s.uid);
    if (viewUid === s.uid) {
      viewUid = null;
      arrive(null);
    }
  }
  function chatState(c) {
    const s = byChat(c.id);
    if (!s) return '';
    if (s.items.some((i) => i.kind === 'tool' && i.status === 'pending')) return 'wait';
    if (s.busy) return 'busy';
    return s.unread ? 'unread' : '';
  }

  // ---- défilement ----
  const nearBottom = () => !box || box.scrollHeight - box.scrollTop - box.clientHeight < 140;
  function toBottom(smooth = false) {
    if (raf) return;
    raf = requestAnimationFrame(async () => {
      raf = 0;
      await tick();
      if (box) box.scrollTo({ top: box.scrollHeight, behavior: smooth ? 'smooth' : 'auto' });
    });
  }
  const onScroll = () => {
    showJump = !nearBottom();
    pinned = !showJump;
    scrolled = (box?.scrollTop ?? 0) > 6;
  };

  // Le panneau latéral (fichiers / terminal) change la largeur du chat : on garde le bas collé
  // pendant la transition au lieu de laisser le texte « sursauter ».
  let pinned = true;
  // Les fondus de la barre du haut ne jouent qu'au démarrage : les media queries (panneau ouvert)
  // les masquent/réaffichent, ce qui relançait l'animation à chaque ouverture.
  let booted = $state(false);
  setTimeout(() => (booted = true), 900);
  function pinBottom(node) {
    let w = node.clientWidth;
    const ro = new ResizeObserver(() => {
      if (node.clientWidth === w) return;
      w = node.clientWidth;
      if (pinned) node.scrollTop = node.scrollHeight;
    });
    ro.observe(node);
    return { destroy: () => ro.disconnect() };
  }

  function leave() {
    const s = cur;
    drafts.set(s ? s.uid : 'new', input);
    if (s && box) {
      s.scroll = box.scrollTop;
      s.atBottom = nearBottom();
    }
  }
  async function arrive(s) {
    input = drafts.get(s ? s.uid : 'new') ?? '';
    await tick();
    if (!box) return;
    box.scrollTop = !s || s.atBottom !== false ? box.scrollHeight : (s.scroll ?? 0);
    showJump = !nearBottom();
    scrolled = (box?.scrollTop ?? 0) > 6;
  }
  let navigationHistory = $state([null]);
  let navigationIndex = $state(0);

  $effect(() => {
    const uid = viewUid;
    untrack(() => {
      if (navigationHistory[navigationIndex] === uid) return;
      navigationHistory = [...navigationHistory.slice(0, navigationIndex + 1), uid];
      navigationIndex = navigationHistory.length - 1;
    });
  });

  function historyTarget(direction) {
    for (let i = navigationIndex + direction; i >= 0 && i < navigationHistory.length; i += direction) {
      const uid = navigationHistory[i];
      if (uid !== viewUid && (uid === null || sessions.some((s) => s.uid === uid))) return i;
    }
    return -1;
  }
  const backIndex = $derived(historyTarget(-1));
  const forwardIndex = $derived(historyTarget(1));

  function navigateHistory(index) {
    if (index < 0) return;
    navigationIndex = index;
    go(navigationHistory[index]);
  }

  function go(uid) {
    if (uid === viewUid) return;
    leave();
    viewUid = uid;
    gerr = '';
    const s = uid == null ? null : (sessions.find((x) => x.uid === uid) ?? null);
    if (s) s.unread = false;
    arrive(s);
  }
  function newChat() {
    go(null);
    tick().then(() => composer?.focus());
  }

  async function openChat(id) {
    const ex = byChat(id);
    if (ex) {
      go(ex.uid);
      return;
    }
    leave();
    const memo = readMemo()[id];
    const s = mkSession({
      chatId: id,
      loading: true,
      agentId,
      mode: memo?.mode ?? 'chat',
      workdir: memo?.workdir ?? workdir,
    });
    viewUid = s.uid;
    gerr = '';
    input = '';
    try {
      const chat = await api.getChat(id);
      s.items = toItems(chat);
      const aid = chat?.agent?.id;
      if (aid != null && agents.some((a) => a.id === aid)) {
 s.agentId = aid;
        if (!memo?.mode && aid === CODE_AGENT) s.mode = 'code';
      }
      s.loading = false;
      if (s.uid === viewUid) {
        await tick();
        if (box) box.scrollTop = box.scrollHeight;
        showJump = false;
      }
      loadCtx(s);
    } catch (e) {
      const i = sessions.findIndex((x) => x.uid === s.uid);
      if (i >= 0) sessions.splice(i, 1);
      if (viewUid === s.uid) viewUid = null;
      gerr = String(e);
    }
  }

  // ---- chargement ----
  const mapChatSummary = (c) => ({
    id: String(c.id ?? c.chatId),
    title: c.title ?? c.name ?? 'Sans titre',
    pinned: !!(c.pinned ?? c.isPinned),
  });

  async function loadChats() {
    try {
      const pid = projectId;
      const r = pid ? await api.listProjectChats(pid, 40) : await api.listChats(40, null);
      if (pid !== projectId) return;
      const fresh = asArray(r, ['chats', 'items', 'data']).map(mapChatSummary);
      const keep = projectId ? [] : chats.filter(
 (c) => !fresh.some((f) => f.id === c.id) && sessions.some((s) => s.chatId === c.id && s.busy),
      );
      chats = [...keep, ...fresh];
    } catch (e) {
      gerr = String(e);
    }
    chatsLoaded = true;
  }
  async function loadProjects() {
    try {
      projects = asArray(await api.listProjects(), ['projects', 'items', 'data']).map((p) => ({
        id: String(p.id),
        name: p.name || 'Sans nom',
      }));
    } catch {
      /* facultatif */
    }
  }
  async function selectProject(id) {
    if ((id ?? null) === projectId) return;
    projectId = id ?? null;
    sidebarTab = 'all';
    chats = [];
    chatsLoaded = false;
    await loadChats();
  }
  async function loadUsage() {
    try {
      usage = await api.getUsage();
    } catch {
      /* facultative */
    }
  }
  async function loadCtx(s) {
    if (!s?.chatId) return;
    const id = s.chatId;
    try {
      const c = readCtx(await api.getContext(id));
      if (s.chatId === id) s.ctx = c;
    } catch {
      /* facultatif */
    }
  }
  async function loadSkills(m, w, hasKey = settings?.hasKey) {
    const n = ++skillSeq;
    try {
      const [local, account] = await Promise.all([
        api.listSkills(m === 'code' ? w : null).catch(() => []),
        hasKey ? api.accountSkills().catch(() => []) : []
      ]);
      const accountItems = Array.isArray(account)
        ? account
        : ['skills', 'items', 'data', 'results'].map((key) => account?.[key]).find(Array.isArray) ?? [];
      const merged = new Map(local.map((s) => [s.name, s]));
      for (const s of accountItems) {
        const name = String(s?.name ?? s?.title ?? s?.slug ?? '').trim();
        if (name && !merged.has(name)) {
          merged.set(name, { name, description: s.description, source: 'compte' });
        }
      }
      if (n === skillSeq) skills = [...merged.values()];
    } catch {
      if (n === skillSeq) skills = [];
    }
  }
  $effect(() => {
    const m = mode;
    const w = curWorkdir;
    const hasKey = settings?.hasKey;
    untrack(() => loadSkills(m, w, hasKey));
  });
  function normalizeSavedItem(m) {
    const chatId = m?.chatId ?? m?.chat_id ?? m?.chat?.id ?? null;
    const messageId = m?.messageId ?? m?.message_id ?? m?.message?.id ?? m?.id ?? null;
    let content = m?.content ?? m?.text ?? m?.message?.content ?? m?.message?.text ?? '';
    if (Array.isArray(content)) {
      content = content.map((p) => (typeof p === 'string' ? p : (p?.text ?? ''))).join('');
    }
    const chatTitle =
      m?.chatTitle ??
      m?.chat_title ??
      m?.chat?.title ??
      chats.find((c) => c.id === chatId)?.title ??
      'Discussion';
    return {
      id: m?.id ?? `${chatId}:${messageId}`,
      chatId,
      messageId,
      content: String(content || ''),
      chatTitle,
      createdAt: m?.createdAt ?? m?.created_at ?? null,
    };
  }

  async function loadSavedMessages() {
    try {
      const r = await api.listSavedMessages(50, null);
      const arr = asArray(r, ['savedMessages', 'messages', 'items', 'data']).map(normalizeSavedItem);
      savedMessages = arr;
      writeLocalSaved(arr);
    } catch {
      savedMessages = readLocalSaved();
    }
  }

  async function loadArchivedChats() {
    try {
      const r = await api.listArchivedChats(40);
      archivedChats = asArray(r, ['chats', 'archivedChats', 'items', 'data']);
    } catch {
      archivedChats = [];
    }
  }

  async function loadNotifPrefs() {
    try {
      const r = await api.getNotificationPrefs();
      if (r && typeof r === 'object') {
        const next = {
   ...notifSettings,
   ...(typeof r.enabled === 'boolean' ? { enabled: r.enabled } : {}),
          ...(typeof r.desktopComplete === 'boolean' ? { desktopComplete: r.desktopComplete } : {}),
   ...(typeof r.toolConfirm === 'boolean' ? { toolConfirm: r.toolConfirm } : {}),
   ...(typeof r.appUpdates === 'boolean' ? { appUpdates: r.appUpdates } : {}),
   ...(typeof r.offersAndSubscriptions === 'boolean'
     ? { offersAndSubscriptions: r.offersAndSubscriptions }
     : {}),
        };
 notifSettings = next;
        try {
   localStorage.setItem(NOTIF_KEY, JSON.stringify(next));
 } catch {
   /* ignore */
        }
      }
    } catch {
      /* ignore si absent */
    }
  }

  function showToast(title, body = '') {
    toastData = { title, body };
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => (toastData = null), 4800);
  }

  async function notifyUser(title, body = '', { force = false } = {}) {
    if (!force && !notifSettings.enabled) return;
    showToast(title, body);
    try {
      if (typeof Notification !== 'undefined') {
        if (Notification.permission === 'default') {
   await Notification.requestPermission().catch(() => {});
        }
 if (Notification.permission === 'granted') {
   new Notification(title, { body });
        }
      }
    } catch {
      /* toast déjà affiché */
    }
  }

  async function handleNotifChange(next) {
    notifSettings = next;
    try {
      localStorage.setItem(NOTIF_KEY, JSON.stringify(next));
    } catch {
      /* ignore */
    }
    if (next.enabled && typeof Notification !== 'undefined' && Notification.permission === 'default') {
      await Notification.requestPermission().catch(() => {});
    }
    api.updateNotificationPrefs(next).catch(() => {});
  }

  async function testNotification() {
    await notifyUser('Notifications activées', 'Tu recevras les alertes sur cet appareil.', {
      force: true,
    });
  }

  function isMessagePinned(chatId, messageId) {
    if (!chatId || !messageId) return false;
    return savedMessages.some(
      (m) => String(m.chatId) === String(chatId) && String(m.messageId) === String(messageId),
    );
  }

  async function togglePinMessage(item, chatId) {
    if (!chatId || !item?.id) return;
    const pinned = isMessagePinned(chatId, item.id);
    if (pinned) {
      const prev = savedMessages;
      savedMessages = savedMessages.filter(
        (m) => !(String(m.chatId) === String(chatId) && String(m.messageId) === String(item.id)),
      );
      writeLocalSaved(savedMessages);
      try {
        await api.unsaveMessage(chatId, item.id);
        showToast('Message retiré des signets');
      } catch (e) {
 gerr = String(e);
        savedMessages = prev;
        writeLocalSaved(prev);
      }
    } else {
      const optimistic = normalizeSavedItem({
        id: `${chatId}:${item.id}`,
 chatId,
        messageId: item.id,
        content: item.text,
        chatTitle: chats.find((c) => c.id === chatId)?.title || 'Discussion',
      });
      savedMessages = [optimistic, ...savedMessages];
      writeLocalSaved(savedMessages);
      try {
 await api.saveMessage(chatId, item.id);
 showToast('Message ajouté aux signets');
 await loadSavedMessages();
      } catch {
        showToast('Message ajouté aux signets (local)');
      }
    }
  }

  async function handleOpenSavedMessage(msg) {
    if (!msg?.chatId) return;
    await openChat(msg.chatId);
  }

  async function handleUnsaveMessage(msg) {
    if (!msg?.chatId || !msg?.messageId) return;
    savedMessages = savedMessages.filter(
      (m) => !(String(m.chatId) === String(msg.chatId) && String(m.messageId) === String(msg.messageId)),
    );
    writeLocalSaved(savedMessages);
    try {
      await api.unsaveMessage(msg.chatId, msg.messageId);
      showToast('Message retiré des signets');
    } catch {
      /* garde la suppression locale */
    }
  }

  async function handleCopySavedMessage(msg) {
    try {
      await navigator.clipboard.writeText(msg?.content || msg?.text || '');
      showToast('Message copié dans le presse-papiers');
    } catch (e) {
      gerr = String(e);
    }
  }

  async function handleRestoreChat(chat) {
    if (!chat?.id) return;
    try {
      await api.restoreChat(chat.id);
      archivedChats = archivedChats.filter((x) => x.id !== chat.id);
      await loadChats();
      showToast('Discussion restaurée', chat.title || 'Sans titre');
    } catch (e) {
      gerr = String(e);
    }
  }

  async function loadAll() {
    try {
      agents = (await api.listAgents()).filter((a) => a.isActive !== false);
      const saved = settings?.lastAgentId;
      pickedAgent = saved != null && agents.some((a) => a.id === saved);
      agentId = pickedAgent
 ? saved
        : (agents.find((a) => a.id === -2001)?.id ??
   agents.find((a) => a.isDefault)?.id ??
          agents[0]?.id ??
          saved ??
   -2001);
    } catch (e) {
      gerr = String(e);
      if (agentId == null) agentId = settings?.lastAgentId ?? -2001;
    }
    await Promise.all([loadChats(), loadProjects(), loadUsage(), loadSavedMessages(), loadArchivedChats(), loadNotifPrefs(), loadOpenRuns()]);
  }
  async function submitLogin(e) {
    e?.preventDefault();
    if (loginBusy) return;
    loginErr = '';
    loginBusy = true;
    try {
      await api.loginPassword(loginEmail.trim(), loginPass);
      loginPass = '';
      await loadSettings();
      if (settings?.hasKey) {
 showSettings = false;
        gerr = '';
        await loadAll();
 tick().then(() => composer?.focus());
      }
    } catch (err) {
      loginErr = typeof err === 'string' ? err : err?.message || 'Connexion impossible.';
    } finally {
      loginBusy = false;
    }
  }

  async function loadSettings() {
    settings = await api.getSettings();
    eco = settings.eco;
    autoAccept = settings.autoAccept;
    workdir = settings.lastWorkdir ?? null;
  }

  onMount(async () => {
    try {
      await loadSettings();
    } catch (e) {
      gerr = String(e);
      return;
    }
    if (!settings.hasKey) return;
    await loadAll();
    tick().then(() => composer?.focus());
  });

  // ---- actions sidebar ----
  function handleSearch(q) {
    searchQuery = q;
    clearTimeout(searchTimer);
    const trimmed = q.trim();
    if (!trimmed) {
      searching = false;
      searchResults = null;
      return;
    }
    if (trimmed.length < 2) {
      searching = false;
      searchResults = null;
      return;
    }
    const seq = ++searchSeq;
    searching = true;
    searchTimer = setTimeout(async () => {
      try {
 const res = await api.searchChats(trimmed, 30);
        if (seq !== searchSeq) return;
 searchResults = asArray(res, ['chats', 'items', 'data']).map(mapChatSummary);
      } catch {
        if (seq === searchSeq) searchResults = null;
      } finally {
        if (seq === searchSeq) searching = false;
      }
    }, 280);
  }

  async function handleRename(id, title) {
    try {
      await api.renameChat(id, title);
      chats = chats.map((x) => (x.id === id ? { ...x, title } : x));
      if (searchResults) {
        searchResults = searchResults.map((x) => (x.id === id ? { ...x, title } : x));
      }
    } catch (err) {
      gerr = String(err);
    }
  }

  async function handlePin(chat) {
    const nextPinned = !chat.pinned;
    try {
      await api.pinChat(chat.id, nextPinned);
      chats = chats.map((x) => (x.id === chat.id ? { ...x, pinned: nextPinned } : x));
      if (searchResults) {
        searchResults = searchResults.map((x) => (x.id === chat.id ? { ...x, pinned: nextPinned } : x));
      }
    } catch (err) {
      gerr = String(err);
    }
  }

  async function handleArchive(chat) {
    const s = byChat(chat.id);
    try {
      if (s?.busy) await api.cancelChat(s.chatId, s.runId).catch(() => {});
      await api.archiveChat(chat.id);
      chats = chats.filter((x) => x.id !== chat.id);
      if (searchResults) searchResults = searchResults.filter((x) => x.id !== chat.id);
      if (!archivedChats.some((x) => x.id === chat.id)) {
 archivedChats = [chat, ...archivedChats];
      }
      dropMemo(chat.id);
      if (s) dropSession(s);
      loadArchivedChats();
      showToast('Discussion archivée', chat.title || 'Sans titre');
    } catch (err) {
      gerr = String(err);
    }
  }

  async function handleDelete(id) {
    const s = byChat(id);
    try {
      if (s?.busy) await api.cancelChat(s.chatId, s.runId).catch(() => {});
      await api.deleteChat(id);
      chats = chats.filter((x) => x.id !== id);
      archivedChats = archivedChats.filter((x) => x.id !== id);
      savedMessages = savedMessages.filter((m) => String(m.chatId) !== String(id));
      writeLocalSaved(savedMessages);
      if (searchResults) searchResults = searchResults.filter((x) => x.id !== id);
      dropMemo(id);
      if (s) dropSession(s);
    } catch (err) {
      gerr = String(err);
    }
  }

  // ---- pièces jointes ----
  async function handleAttachFiles(fileList) {
    for (const file of fileList) {
      const isImage = (file.type || '').startsWith('image/') || /\.(png|jpe?g|gif|webp|bmp)$/i.test(file.name);
      const localId = `att-${++attSeq}`;
      const previewUrl = isImage ? URL.createObjectURL(file) : null;
      attachments.push({
        localId,
 kind: isImage ? 'image' : 'file',
 name: file.name || (isImage ? 'image.png' : 'fichier'),
        size: file.size ?? 0,
        previewUrl,
        status: 'uploading',
 error: '',
 uploadedId: null,
      });
      const entry = attachments[attachments.length - 1];
      try {
        const res = await api.uploadAttachment(file, entry.kind);
 const uploadedId = res?.id ?? res?.uuid;
        if (!uploadedId) throw new Error('Identifiant de fichier manquant.');
        entry.uploadedId = String(uploadedId);
        entry.payloadKey = res?.id ? 'files' : entry.kind === 'image' ? 'images' : 'files';
        entry.status = 'ready';
      } catch (e) {
        entry.status = 'error';
 entry.error = String(e);
      }
    }
  }

  function removeAttachment(localId) {
    const idx = attachments.findIndex((a) => a.localId === localId);
    if (idx < 0) return;
    const item = attachments[idx];
    if (item.previewUrl) URL.revokeObjectURL(item.previewUrl);
    attachments.splice(idx, 1);
  }

  // ---- fork / édition d'un message ----
  function openForkModal(item) {
    if (!cur?.chatId || !item?.id || busy) return;
    forkModal = { chatId: cur.chatId, messageId: item.id, content: item.text || '' };
    tick().then(() => {
      if (!forkTa) return;
      forkTa.focus();
      const len = forkTa.value.length;
      forkTa.setSelectionRange(len, len);
    });
  }

  async function submitFork() {
    if (!forkModal || forkBusy) return;
    const nextContent = forkModal.content.trim();
    if (!nextContent) return;
    forkBusy = true;
    try {
      const forked = await api.forkEditMessage(forkModal.chatId, forkModal.messageId, nextContent);
      forkModal = null;
      const newId = forked?.id ?? forked?.chatId;
      await loadChats();
      if (newId) await openChat(String(newId));
    } catch (e) {
      gerr = String(e);
    } finally {
      forkBusy = false;
    }
  }

  // ---- réglages de la vue ----
  const putAgent = (id) => {
    if (cur) cur.agentId = id;
    else agentId = id;
  };
  function setMode(m) {
    if (busy || m === mode) return;
    if (m === 'code') {
      chatAgent = curAgent;
      if (!pickedAgent && agents.some((a) => a.id === CODE_AGENT)) putAgent(CODE_AGENT);
    } else if (chatAgent != null) {
      putAgent(chatAgent);
    }
    if (cur) {
      cur.mode = m;
      saveMemo(cur);
    } else {
      draftMode = m;
    }
  }
  function onAgentChange(rawId) {
    const a = agents.find((x) => String(x.id) === String(rawId));
    if (!a) return;
    pickedAgent = true;
    putAgent(a.id);
    api.saveSettings({ lastAgentId: a.id }).catch(() => {});
  }
  async function chooseFolder() {
    try {
      const p = await api.pickFolder();
      if (!p) return;
      workdir = p;
      if (cur) {
 cur.workdir = p;
        saveMemo(cur);
      }
      await api.saveSettings({ lastWorkdir: p });
    } catch (e) {
      gerr = String(e);
    }
  }
  async function setAuto(v) {
    autoAccept = v;
    try {
      await api.saveSettings({ autoAccept: v });
    } catch (e) {
      gerr = String(e);
    }
  }
  async function setEco(v) {
    eco = v;
    try {
      await api.saveSettings({ eco: v });
    } catch (e) {
      gerr = String(e);
    }
  }
  async function compact() {
    const s = cur;
    if (!s?.chatId || s.busy) return false;
    try {
      await api.compactChat(s.chatId);
      await loadCtx(s);
      return true;
    } catch (e) {
      gerr = String(e);
      return false;
    }
  }
  function resetTally() {
    tally = { calls: 0, prompt: 0, output: 0, messages: 0 };
    last = null;
  }
  function openSettings(tab) {
    settingsTab = tab;
    showSettings = true;
  }
  function insertSkill(name) {
    const sep = input && !/\s$/.test(input) ? ' ' : '';
    input = input + sep + '$' + name + ' ';
    showSettings = false;
    tick().then(() => composer?.focus());
  }
  async function onsaved() {
    try {
      await loadSettings();
    } catch (e) {
      gerr = String(e);
      return;
    }
    if (settings?.hasKey) {
      showSettings = false;
      await loadAll();
    }
  }
  function clearError() {
    if (cur) cur.error = '';
    gerr = '';
  }
  function useCard(p) {
    input = p;
    tick().then(() => composer?.focus());
  }

  // ---- envoi ----
  async function resolve(t, allow, always) {
    try {
      if (allow && always && t.origin === 'mcp') await api.trustTool(t.name, true);
      t.status = allow ? 'running' : 'denied';
      await api.resolveTool(t.callId, allow);
    } catch (e) {
      gerr = String(e);
    }
  }

  // ---- reprise des runs interrompus ----
  async function loadOpenRuns() {
    try {
      const live = new Set(sessions.filter((x) => x.busy && x.runId).map((x) => x.runId));
      const list = await api.listRuns();
      openRuns = (Array.isArray(list) ? list : []).filter((r) => !live.has(r.runId));
    } catch {
      openRuns = [];
    }
  }

  async function resumeInterrupted(runId, chatId) {
    openRuns = openRuns.filter((r) => r.runId !== runId);
    if (chatId) await openChat(chatId);
    const s = chatId ? byChat(chatId) : cur;
    if (!s || s.busy) return;
    s.banner = null;
    s.error = '';
    s.busy = true;
    s.runId = runId;
    const h = makeRunHandler(s);
    try {
      await api.resumeRun(runId, h.onEvent);
    } catch (e) {
      s.error = String(e);
    } finally {
      finishRun(s, h.visible);
    }
  }

  async function abandonInterrupted(runId) {
    try {
      await api.abandonRun(runId);
    } catch (e) {
      gerr = String(e);
    }
    openRuns = openRuns.filter((r) => r.runId !== runId);
    for (const x of sessions) if (x.banner?.runId === runId) x.banner = null;
  }

  // Gestionnaire d’événements d’un run (envoi ou reprise).
  function makeRunHandler(s) {
    let curA = null;
    let lastA = null;
    const assistant = () => {
      if (!curA) {
 s.items.push({ kind: 'assistant', id: null, text: '', reasoning: '' });
        curA = s.items[s.items.length - 1];
 lastA = curA;
      }
      return curA;
    };
    const visible = () => s.uid === viewUid;
    const onEvent = (ev) => {
          const follow = visible() && nearBottom();
   if (['delta', 'reasoning', 'tool_call', 'tool_result'].includes(ev.type) && ['queued', 'provider_queue', 'resumed', 'tools'].includes(s.banner?.kind)) {
     s.banner = null;
   }
   switch (ev.type) {
     case 'opened':
s.chatId = ev.chat_id;
       if (!chats.some((c) => c.id === ev.chat_id)) {
         chats = [{ id: ev.chat_id, title: 'Nouveau chat', pinned: false }, ...chats];
         if (projectId) api.attachChatToProject(projectId, ev.chat_id).catch(() => {});
       }
       saveMemo(s);
       break;
     case 'title':
       chats = chats.map((c) => (c.id === ev.chat_id ? { ...c, title: ev.title } : c));
break;
            case 'delta':
assistant().text += ev.text;
       break;
     case 'reasoning':
       assistant().reasoning += ev.text;
       break;
     case 'tool_call':
       curA = null;
       s.items.push({
  kind: 'tool',
         callId: ev.call_id,
         name: ev.name,
  origin: ev.origin,
         args: ev.args,
  status: ev.needs_confirm ? 'pending' : 'running',
         output: '',
       });
       if (ev.needs_confirm && notifSettings.enabled && notifSettings.toolConfirm && (!visible() || document.hidden)) {
         notifyUser('Confirmation requise', `Outil : ${ev.name}`);
       }
       break;
     case 'tool_result': {
       const t = s.items.find((i) => i.kind === 'tool' && i.callId === ev.call_id);
       if (t) {
         t.output = ev.output;
  t.status = ev.denied ? 'denied' : ev.is_error ? 'error' : 'ok';
       }
       break;
     }
            case 'notice':
       curA = null;
       s.items.push({ kind: 'notice', text: ev.text });
       break;
     case 'done': {
       s.chatId = ev.chat_id;
       const targetA = curA ?? lastA;
       if (targetA && ev.message_id) targetA.id = ev.message_id;
       const p = ev.total_prompt_tokens ?? 0;
       const o = ev.total_output_tokens ?? 0;
       const n = ev.api_calls ?? 1;
       last = { prompt: p, output: o, calls: n, eco: ev.eco };
       tally = {
         calls: tally.calls + n,
         prompt: tally.prompt + p,
         output: tally.output + o,
         messages: tally.messages + 1,
       };
       if (ev.prompt_tokens != null) s.ctx = { used: ev.prompt_tokens, max: s.ctx?.max ?? null, raw: s.ctx?.raw ?? null };
       saveMemo(s);
       break;
     }
     case 'failed':
       s.error = `${ev.code} : ${ev.message}${ev.retryable ? ' (réessayable)' : ''}`;
       break;
     case 'cancelled':
       curA = null;
       s.items.push({ kind: 'notice', text: 'Annulé.' });
       break;
      case 'queued':
       curA = null;
       s.banner = { kind: 'queued', text: 'En file d’attente : une autre génération est en cours, celle-ci démarre dès qu’un créneau se libère.' };
       break;
      case 'response_queued': {
        const details = [];
        if (Number.isInteger(ev.queued_seconds) && ev.queued_seconds >= 0) {
          details.push(`En attente depuis ${ev.queued_seconds} s.`);
        }
        if (Number.isInteger(ev.retry_after_seconds) && ev.retry_after_seconds >= 0) {
          details.push(`Prochaine tentative estimée dans ${ev.retry_after_seconds} s.`);
        }
        const message = ev.reason === 'rate_limited'
          ? 'Forte demande sur ce modèle : ta réponse est en file d’attente.'
          : ev.message?.trim() || 'Ta réponse est en file d’attente.';
        s.banner = { kind: 'provider_queue', text: [message, ...details].join(' ') };
        break;
      }
      case 'usage':
       if (ev.used_tokens != null) {
         s.ctx = {
           used: ev.used_tokens,
           max: s.ctx?.max ?? null,
           raw: s.ctx?.raw ?? null,
         };
       }
       break;
      case 'budget_warning':
       curA = null;
       s.banner = {
         kind: 'budget',
         text: `Budget : ${ev.requests} requêtes envoyées pour ce message. Arrête la génération si ce n’est pas attendu.`,
       };
       break;
      case 'resumed':
       curA = null;
       s.banner = { kind: 'resumed', text: 'Reprise de la génération interrompue…' };
       break;
      case 'awaiting_tools':
       s.banner = { kind: 'tools', text: `${ev.calls} outil(s) à exécuter.` };
       break;
      case 'run_interrupted':
       curA = null;
       s.banner = { kind: 'interrupted', text: ev.reason || 'Génération interrompue.', runId: ev.run_id ?? s.runId };
       loadOpenRuns();
       break;
          }
          if (follow) toBottom();
    };
    return { onEvent, visible };
  }

  // Fin d’un run : état, notification, rafraîchissements.
  function finishRun(s, visible) {
      s.busy = false;
      s.runId = null;
      if (!visible()) s.unread = true;
      if (s.banner?.kind !== 'interrupted') s.banner = null;
      if (!s.error && s.banner?.kind !== 'interrupted' && notifSettings.enabled && notifSettings.desktopComplete && (!visible() || document.hidden)) {
        notifyUser('Réponse terminée', chats.find((c) => c.id === s.chatId)?.title || 'France Student Desktop');
      }
      loadChats();
      loadUsage();
      loadCtx(s);
  }

  async function send() {
    const readyAtts = attachments.filter((a) => a.status === 'ready');
    const uploading = attachments.some((a) => a.status === 'uploading');
    if (uploading) return;

    const rawText = input.trim();
    const pm = rawText.match(/^\/plugins?(?:\s+([\s\S]*))?$/i);
    if (pm) {
      input = '';
      await runPlugin(pm[1] || '');
      return;
    }
    if ((!rawText && readyAtts.length === 0) || busy || cur?.loading) return;
    const content = rawText || 'Analyse ces pièces jointes.';

    if (mode === 'code' && !curWorkdir) {
      gerr = 'Choisis d’abord un dossier de travail (bouton Dossier sous la zone de texte).';
      return;
    }
    if (curAgent == null) {
      gerr = 'Aucun agent disponible.';
      return;
    }

    const imageIds = readyAtts
      .filter((a) => (a.payloadKey ?? (a.kind === 'image' ? 'images' : 'files')) === 'images')
      .map((a) => a.uploadedId);
    const fileIds = readyAtts
      .filter((a) => (a.payloadKey ?? (a.kind === 'image' ? 'images' : 'files')) === 'files')
      .map((a) => a.uploadedId);
    const userImages = readyAtts.filter((a) => a.kind === 'image' && a.previewUrl).map((a) => a.previewUrl);
    const attNames = readyAtts.filter((a) => a.kind === 'file').map((a) => a.name);
    attachments = [];

    let s = cur;
    if (!s) {
      s = mkSession({ mode: draftMode, workdir, agentId });
      drafts.delete('new');
      viewUid = s.uid;
    }
    drafts.delete(s.uid);
    input = '';
    gerr = '';
    s.error = '';
    s.busy = true;
    s.unread = false;
    s.atBottom = true;
    const runId = `r${Date.now().toString(36)}${++runSeq}`;
    s.runId = runId;
    const displayLabel = attNames.length ? `${content}\nPièce(s) jointe(s) : ${attNames.join(', ')}` : content;
    s.items.push({ kind: 'user', id: null, text: displayLabel, images: userImages });
    showJump = false;
    toBottom();

    const h = makeRunHandler(s);
    try {
      await api.sendMessage(
        {
   chatId: s.chatId,
   agentId: s.agentId,
          content,
          workdir: s.mode === 'code' ? s.workdir : null,
   autoAccept,
   eco,
          runId,
   images: imageIds,
   files: fileIds,
   enableWebSearch,
        },
        h.onEvent,
      );
    } catch (e) {
      s.error = String(e);
    } finally {
      finishRun(s, h.visible);
    }
  }

  function stop() {
    const s = cur;
    if (s?.busy) api.cancelChat(s.chatId, s.runId).catch((e) => (s.error = String(e)));
  }

  function handleOpenUrl(href) {
    api.openExternal(href).catch((e) => (gerr = String(e)));
  }

  onDestroy(() => {
    clearTimeout(searchTimer);
    clearTimeout(toastTimer);
  });

  function onWindowKey(e) {
    if (e.key === 'Escape') {
      if (forkModal && !forkBusy) forkModal = null;
      else if (showSettings) showSettings = false;
      return;
    }
    if ((e.ctrlKey || e.metaKey) && !e.altKey && !e.shiftKey && !showSettings && !forkModal) {
      const k = e.key.toLowerCase();
      if (k === 'n') {
        e.preventDefault();
        newChat();
      } else if (k === ',') {
        e.preventDefault();
        openSettings('compte');
      }
    }
  }
</script>

<svelte:window onkeydown={onWindowKey} />

<TitleBar canGoBack={backIndex >= 0} canGoForward={forwardIndex >= 0} onback={() => navigateHistory(backIndex)} onforward={() => navigateHistory(forwardIndex)} />

{#if settings && !settings.hasKey}
  <main class="login-screen">
    <div class="login-card">
      <img src="/logo-wordmark.png" alt="France Student" class="login-logo" />
      <h1>Connexion à France Student</h1>
      <p>Connecte-toi avec ton e-mail et ton mot de passe France Student. Le mot de passe n'est jamais enregistré : seule la session est conservée sur ton appareil.</p>
      <form class="login-form" onsubmit={submitLogin}>
        <label class="login-field">
          <span>E-mail</span>
   <input type="email" name="email" autocomplete="username" required bind:value={loginEmail} disabled={loginBusy} />
        </label>
 <label class="login-field">
   <span>Mot de passe</span>
   <input type="password" name="password" autocomplete="current-password" required bind:value={loginPass} disabled={loginBusy} />
        </label>
 {#if loginErr}<p class="msg-err" role="alert">{loginErr}</p>{/if}
        <button type="submit" class="btn-primary" disabled={loginBusy || !loginEmail.trim() || !loginPass}>
          {loginBusy ? 'Connexion…' : 'Se connecter'}
        </button>
      </form>
      <button type="button" class="login-link" onclick={() => openSettings('compte')}>Utiliser un jeton de connexion</button>
      {#if gerr}<p class="msg-err" role="alert">{gerr}</p>{/if}
    </div>
  </main>
{:else}
<div class="app" class:booted class:code={mode === 'code'} class:withdiff={showDiff} class:sidebar-collapsed={sidebarCollapsed}>
  <Sidebar
    bind:collapsed={sidebarCollapsed}
    chats={displayedChats}
    {chatsLoaded}
    activeChatId={cur?.chatId ?? null}
    getState={chatState}
    {theme}
    {eco}
    {searchQuery}
    {searching}
    {savedMessages}
    {archivedChats}
    bind:filterTab={sidebarTab}
    ontheme={(t) => (theme = normalizeTheme(t))}
    onsearch={handleSearch}
    onnew={newChat}
    onopen={openChat}
    onrename={handleRename}
    onpin={handlePin}
    onarchive={handleArchive}
    ondelete={handleDelete}
    onsettings={openSettings}
    onopensaved={handleOpenSavedMessage}
    onunsavemsg={handleUnsaveMessage}
    oncopysaved={handleCopySavedMessage}
    onrestore={handleRestoreChat}
    {projects}
    {projectId}
    onproject={selectProject}
  />

  <section class="main">
    <header class="top" class:scrolled>
      {#key topTitle}
 <h1 class="ttl anim-fade" title={topTitle}>{topTitle}</h1>
      {/key}
      {#key mode}
        <span class="pill modep anim-fade">{#if mode === 'code'}&lt;/&gt; Code{:else}Chat{/if}</span>
      {/key}
      <span class="spacer"></span>
      {#if busy}
        <span class="pill live" out:fade={{ duration: ms(120) }}>Génération en cours</span>
      {/if}

      {#if eco}
        <button class="pill eco anim-fade" onclick={() => openSettings('usage')} title="Mode économie actif">
          <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
   <span>ÉCO</span>
        </button>
      {/if}
      {#if budget}
        <button class="pill anim-fade" onclick={() => openSettings('usage')} title="Budget utilisé">
          Budget {budget.uncertain ? '~' : ''}{Math.round(budget.pct)}&#8239;%
   <span class="mg" class:warn={budget.pct >= 80}><i style="width:{budget.pct}%"></i></span>
        </button>
      {/if}
      <button type="button" class="pill anim-fade dfbtn" class:on={showDiff && panelTab === 'files'} onclick={() => toggleDp('files')} title="Fichiers modifiés ({diffCount})" aria-label="Fichiers modifiés">
        <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M14 3H7a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V8z"/><polyline points="14 3 14 8 19 8"/><line x1="9" y1="13" x2="15" y2="13"/><line x1="12" y1="10" x2="12" y2="16"/></svg>
        {#if diffCount}<span class="dfn">{diffCount}</span>{/if}
      </button>
      <button type="button" class="pill anim-fade dfbtn" class:on={showDiff && panelTab === 'term'} onclick={() => toggleDp('term')} title="Terminal" aria-label="Terminal">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><polyline points="4 17 10 11 4 5" /><line x1="12" y1="19" x2="20" y2="19" /></svg>
        {#if termState.unread}<span class="dfn">{termState.unread}</span>{/if}
      </button>
      {#if busy}
        <div class="prog" transition:fade={{ duration: ms(160) }}></div>
      {/if}
    </header>

    <div class="stage">
      <div class="scroll" bind:this={box} onscroll={onScroll} use:pinBottom>
        <div class="col">
   {#key viewUid}
     <div class="view">
       {#if cur?.loading}
         <div class="loading"><span class="spin"></span> Chargement du chat…</div>
       {:else if items.length === 0}
         <div class="hero stagger">
    <div class="herologo" aria-hidden="true">
      <BrandLogo size={48} radius={12} />
           </div>
    <h2>{mode === 'code' ? 'Que veux-tu construire ?' : 'France Student Desktop'}</h2>
    <p class="dim">
      {mode === 'code'
        ? 'L’IA lit et modifie les fichiers du dossier choisi.'
        : 'Pose ta question ou joins un fichier.'}
    </p>
           <div class="cards">
      {#each cards as k, i (k.t)}
        <button class="card" style="animation-delay: {170 + i * 50}ms" onclick={() => useCard(k.p)}>
          <b>{k.t}</b>
   <span>{k.d}</span>
 </button>
      {/each}
    </div>
         </div>
{/if}

       {#each items as it, i (i)}
         {#if it.kind === 'user'}
           <div class="u">
      <div class="ubub">
        {it.text}
        {#if it.images?.length}
   <div class="u-imgs">
     {#each it.images as src, idx (idx)}
       <img {src} alt="Image jointe {idx + 1}" />
     {/each}
          </div>
 {/if}
      </div>
      {#if it.id && cur?.chatId && !busy}
        <div class="u-acts">
   <button type="button" class="u-act" onclick={() => openForkModal(it)}>
            Créer une branche
   </button>
        </div>
      {/if}
    </div>
         {:else if it.kind === 'assistant'}
    <div class="ai">
      {#if i === 0 || !['assistant', 'tool'].includes(items[i - 1].kind)}
 <div class="av" aria-hidden="true"><BrandLogo size={32} radius={10} /></div>
      {:else}
 <div></div>
      {/if}
      <div class="aib">
        <Message
          text={it.text}
   reasoning={it.reasoning}
          {showReasoning}
          streaming={busy && i === items.length - 1}
   showActions={canShowTurnActions(items, i, busy)}
          pinned={isMessagePinned(cur?.chatId, it.id)}
          onopenurl={handleOpenUrl}
   onpin={it.id && cur?.chatId && !busy ? () => togglePinMessage(it, cur.chatId) : undefined}
        />
      </div>
    </div>
  {:else if it.kind === 'tool'}
    {@const turnAi = canShowTurnActions(items, i, busy) ? lastAssistantInTurn(items, i) : null}
           <div class="toolrow"><Tool t={it} onresolve={resolve} /></div>
           {#if turnAi}
      <div class="ai turn-tail">
 <div></div>
 <div class="aib">
          <Message
     text=""
     copyText={turnAi.text}
     showActions={true}
     pinned={isMessagePinned(cur?.chatId, turnAi.id)}
     onpin={turnAi.id && cur?.chatId ? () => togglePinMessage(turnAi, cur.chatId) : undefined}
   />
        </div>
      </div>
    {/if}
         {:else}
    {@const n = parseNote(it.text)}
           {#if n.kind === 'list'}
      <div class="mcpnote"><i class="dot"></i>MCP <b>{n.server}</b> · {n.count} outils</div>
    {:else if n.kind === 'call'}
      <details class="mcpcall {n.status}" class:nobody={!n.body} class:bad={n.label === 'erreur'}>
 <summary>
   <i class="dot"></i>
          <span class="mname">{n.tool}</span>
          {#if n.server}<span class="msrv">{n.server}</span>{/if}
          <span class="mst">{CALL_LABEL[n.status] ?? n.status}</span>
        </summary>
        {#if n.body}<pre>{n.body}</pre>{/if}
      </details>
    {:else if n.kind !== 'hide'}
      <div class="note">{it.text}</div>
    {/if}
         {/if}
       {/each}

{#if commandNotice}
  <div class="note" role="status">{commandNotice}</div>
{/if}
{#if typing}
  <div class="ai">
           {#if typingAvatar}<div class="av" aria-hidden="true"><BrandLogo size={32} radius={10} /></div>{:else}<div></div>{/if}
           <div class="aib"><Message text="" streaming /></div>
         </div>
       {/if}
     </div>
          {/key}
 </div>
      </div>

      {#if showJump}
        <button
          class="jump"
   transition:fly={{ y: 10, duration: ms(160) }}
   onclick={() => toBottom(true)}
   title="Aller en bas"
   aria-label="Aller en bas">
   <svg width="18" height="18" viewBox="0 0 18 18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="9" y1="4" x2="9" y2="14"/><polyline points="4.5 9.5 9 14 13.5 9.5"/></svg>
 </button>
      {/if}
    </div>

    <div class="dock">
      <div class="dockin">
        {#if cur?.banner}
          <div class="banner {cur.banner.kind}" role="status">
     <span class="msg">{cur.banner.text}</span>
     {#if cur.banner.kind === 'interrupted' && cur.banner.runId && !cur.busy}
       <button class="primary" onclick={() => resumeInterrupted(cur.banner.runId, cur.chatId)}>Reprendre</button>
       <button onclick={() => abandonInterrupted(cur.banner.runId)}>Abandonner</button>
     {/if}
   </div>
        {/if}
        {#each openRuns.filter((r) => !cur?.banner?.runId || r.runId !== cur.banner.runId).slice(0, 2) as r (r.runId)}
   <div class="banner interrupted" role="status">
     <span class="msg">
       Génération interrompue{r.userContent ? ` : « ${r.userContent.slice(0, 80)}${r.userContent.length > 80 ? '…' : ''} »` : '.'}
       {#if r.pendingCalls?.some((c) => c.startedAt && !c.output)}
  Un outil a peut-être déjà agi : il ne sera pas relancé.
       {/if}
     </span>
     <button class="primary" disabled={busy} onclick={() => resumeInterrupted(r.runId, r.chatId)}>Reprendre</button>
     <button onclick={() => abandonInterrupted(r.runId)}>Abandonner</button>
   </div>
        {/each}
        {#if error}
          <div class="error errbar" out:fade={{ duration: ms(120) }}>
     <span>{error}</span>
     <button class="x" onclick={clearError} title="Fermer" aria-label="Fermer">
       <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
     </button>
   </div>
        {/if}

 <Composer
   bind:this={composer}
          bind:input
          bind:enableWebSearch
   {busy}
          loading={!!cur?.loading}
   {mode}
          workdir={curWorkdir}
          {agents}
          {curAgent}
          {skills}
          commands={COMMANDS.map((command) => ({ ...command, run: () => runCommand(command) }))}
   ctx={ctxInfo}
          {eco}
   {attachments}
          onerror={(m) => (gerr = m)}
   onattachfiles={handleAttachFiles}
          onremoveattachment={removeAttachment}
          onagentchange={onAgentChange}
   onmodechange={setMode}
   onchoosefolder={chooseFolder}
   onsend={send}
          onstop={stop}
   oncompact={compact}
        />

        <div class="help">
   <span><kbd>Entrée</kbd> envoyer</span>
          <span>·</span>
   <span><kbd>Maj+Entrée</kbd> saut de ligne</span>
          <span>·</span>
          <span><kbd>/</kbd> commandes</span>
   <span>·</span>
   <span><kbd>$</kbd> skills</span>
   <span>·</span>
   <span><kbd>Ctrl+V</kbd> coller une image</span>
   <span>·</span>
   <span><kbd>Ctrl+N</kbd> nouveau chat</span>
        </div>
      </div>
    </div>
  </section>
  {#if showDiff}
      <DiffPanel {items} cwd={curWorkdir} bind:tab={panelTab} onclose={() => (showDiff = false)} />
  {/if}
</div>

{/if}

{#if showSettings && settings}
  <Settings
    {settings}
    {usage}
    {budget}
    workdir={curWorkdir}
    {autoAccept}
    {eco}
    {last}
    session={tally}
    ctx={ctxInfo}
    chatId={cur?.chatId ?? null}
    {busy}
    {theme}
    {notifSettings}
    tab={settingsTab}
    onclose={() => (showSettings = false)}
    {onsaved}
    onlogout={async () => {
      await loadSettings();
      showSettings = false;
      chats = [];
      chatsLoaded = false;
    }}
    oneco={setEco}
    onauto={setAuto}
    onpick={chooseFolder}
    oncompact={compact}
    onreset={resetTally}
    oninsert={insertSkill}
    onextchange={() => loadSkills(mode, curWorkdir)}
    ontheme={(t) => (theme = normalizeTheme(t))}
    onrefreshusage={loadUsage}
    onnotifchange={handleNotifChange}
    ontestnotif={testNotification}
  />
{/if}

{#if toastData}
  <div class="toast-pill" transition:fly={{ y: 12, duration: ms(160) }} role="status" aria-live="polite">
    <svg class="toast-ico" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M18 8A6 6 0 0 0 6 8c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
    <div class="toast-txt">
      <div class="toast-title">{toastData.title}</div>
      {#if toastData.body}<div class="toast-body">{toastData.body}</div>{/if}
    </div>
    <button class="toast-x" onclick={() => (toastData = null)} aria-label="Fermer la notification">
      <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
    </button>
  </div>
{/if}

<BridgeConfirm />

{#if forkModal}
  <!-- svelte-ignore a11y_click_events_have_key_events -->
  <!-- svelte-ignore a11y_no_static_element_interactions -->
  <div class="overlay" onclick={() => !forkBusy && (forkModal = null)}>
    <div class="dialog fork-dlg" role="dialog" aria-modal="true" aria-labelledby="fork-title" tabindex="-1" onclick={(e) => e.stopPropagation()}>
      <div class="dlg-head">
 <h3 id="fork-title">Modifier et créer une branche</h3>
        <button
   type="button"
   class="head-x"
   disabled={forkBusy}
   onclick={() => (forkModal = null)}
   aria-label="Fermer"
          title="Fermer"
        >
   <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><line x1="18" y1="6" x2="6" y2="18"/><line x1="6" y1="6" x2="18" y2="18"/></svg>
        </button>
      </div>
      <p class="dim dlg-sub">
 Crée une nouvelle conversation à partir de ce message modifié. L’originale est conservée.
      </p>
      <textarea
        class="fork-ta"
 bind:this={forkTa}
 bind:value={forkModal.content}
        rows="4"
        onkeydown={(e) => {
   if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) {
     e.preventDefault();
     submitFork();
          }
        }}
      ></textarea>
      <div class="fork-acts">
        <button type="button" disabled={forkBusy} onclick={() => (forkModal = null)}>Annuler</button>
        <button type="button" class="primary" disabled={forkBusy || !forkModal.content.trim()} onclick={submitFork}>
   {forkBusy ? 'Création…' : 'Créer une branche'}
        </button>
      </div>
    </div>
  </div>
{/if}

<style>
  .app {
    display: grid;
    grid-template-columns: 276px minmax(0, 1fr);
    height: calc(100vh - var(--titlebar-h, 34px));
    background: var(--bg);
    color: var(--text);
    position: relative;
    overflow: hidden;
    font-family: var(--font-sans);
  }

  .main {
    display: flex;
    flex-direction: column;
    min-height: 0;
    min-width: 0;
    position: relative;
    background: var(--bg);
  }

  .top {
    position: relative;
    height: var(--topbar-h, 52px);
    flex-shrink: 0;
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 0 18px;
    border-bottom: 1px solid var(--line);
    background: color-mix(in srgb, var(--bg) 88%, transparent);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    transition: border-color 0.16s ease;
    z-index: 20;
  }

  .top.scrolled {
    border-bottom-color: var(--line2);
  }

  .ttl {
    margin: 0;
    font-size: 13.5px;
    font-weight: 600;
    color: var(--text);
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    min-width: 0;
  }

  .spacer {
    flex: 1;
    min-width: 8px;
  }

  .pill {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    height: 26px;
    padding: 0 10px;
    border-radius: 999px;
    border: 1px solid var(--line);
    background: var(--panel2);
    color: var(--dim);
    font-size: 11.5px;
    font-weight: 500;
    white-space: nowrap;
    transition: border-color 0.16s ease, color 0.16s ease, background 0.16s ease;
  }

  .pill.live {
    color: var(--text);
    border-color: var(--line2);
    background: var(--panel2);
  }

  .pill.live::before {
    content: "";
    width: 6px;
    height: 6px;
    border-radius: 50%;
    background: var(--state-running, var(--warn));
    box-shadow: 0 0 0 0 var(--accent-glow);
    animation: fs-pulse 1.6s ease-in-out infinite;
  }

  .pill.modep {
    color: var(--accent-text);
    border-color: var(--accent-line);
    background: var(--accent-soft);
  }

  .pill.eco {
    color: var(--ok);
    border-color: color-mix(in srgb, var(--ok) 35%, transparent);
    background: color-mix(in srgb, var(--ok) 12%, transparent);
  }

  /* diff-compact */
  .app.booted .top .anim-fade {
    animation: none;
  }

  .app.withdiff {
  /* diff-resize */
  grid-template-columns: 276px minmax(0, 1fr) max(320px, min(var(--dpw, clamp(320px, 32vw, 460px)), calc(100vw - 616px)));
  }

  .top {
    overflow: hidden;
  }

  .top .pill {
    flex-shrink: 0;
  }

  .top .ttl {
    flex: 0 1 auto;
    min-width: 48px;
  }

  @media (max-width: 1100px) {
    .app.withdiff {
      grid-template-columns: 276px minmax(0, 1fr);
    }
  }

  @media (min-width: 1101px) and (max-width: 1500px) {
    .app.withdiff .top {
      padding: 0 12px;
      gap: 6px;
    }
    .app.withdiff .top .pill {
      padding: 0 8px;
    }
    .app.withdiff .pill.ctx-pill {
      min-width: 0;
    }
    .app.withdiff .pill.live,
    .app.withdiff .pill .mg {
      display: none;
    }
  }

  @media (min-width: 1101px) and (max-width: 1250px) {
    .app.withdiff .pill.modep,
    .app.withdiff .pill.eco span {
      display: none;
    }
  }

  @media (max-width: 760px) {
    .app.withdiff {
      grid-template-columns: 224px minmax(0, 1fr);
    }
  }

  .dfbtn {
    cursor: pointer;
    padding: 0 8px;
  }

  .dfbtn.on {
    color: var(--accent-text);
    border-color: var(--accent-line);
    background: var(--accent-soft);
  }

  .dfn {
    font-variant-numeric: tabular-nums;
  }
  .mg {
    display: inline-flex;
    align-items: center;
    width: 38px;
    height: 4px;
    border-radius: 999px;
    background: var(--line2);
    overflow: hidden;
  }

  .mg > i {
    display: block;
    height: 100%;
    border-radius: 999px;
    background: var(--accent);
    transition: width 0.25s ease;
  }

  .mg.warn > i {
    background: var(--warn);
  }

  .prog {
    position: absolute;
    left: 0;
    right: 0;
    bottom: 0;
    height: 2px;
    overflow: hidden;
    background: transparent;
    pointer-events: none;
  }

  .prog::after {
    content: "";
    position: absolute;
    top: 0;
    bottom: 0;
    width: 38%;
    background: var(--accent);
    animation: fs-sweep 1.25s ease-in-out infinite;
  }

  .stage {
    position: relative;
    flex: 1 1 auto;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }

  .scroll {
    flex: 1 1 auto;
    min-height: 0;
    overflow-y: auto;
    overflow-x: hidden;
    scroll-behavior: smooth;
  }

  .col {
    max-width: 820px;
    margin: 0 auto;
    padding: 24px 20px 36px;
  }

  .view {
    display: flex;
    flex-direction: column;
    gap: 18px;
  }

  .loading {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 10px;
    padding: 48px 16px;
    color: var(--dim);
    font-size: 13px;
  }

  .spin {
    width: 16px;
    height: 16px;
    border-radius: 50%;
    border: 2px solid var(--line2);
    border-top-color: var(--accent);
    animation: fs-spin 0.75s linear infinite;
  }

  .hero {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding: 56px 0 24px;
    gap: 10px;
  }

  .herologo {
    width: 48px;
    height: 48px;
    border-radius: 12px;
    display: grid;
    place-items: center;
    overflow: hidden;
    margin-bottom: 6px;
    box-shadow: none;
    outline: none;
  }

  .hero h2 {
    margin: 0;
    font-size: 26px;
    font-weight: 600;
    letter-spacing: -0.03em;
    line-height: 1.2;
    color: var(--text);
  }

  .hero .dim {
    margin: 0;
    max-width: 52ch;
    text-wrap: balance;
    font-size: 14px;
    line-height: 1.55;
    color: var(--dim);
  }

  .cards {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 8px;
    width: 100%;
    margin-top: 22px;
  }

  .card {
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    text-align: left;
    padding: 14px 16px;
    border-radius: var(--radius);
    border: 1px solid var(--line);
    background: transparent;
    color: var(--text);
    cursor: pointer;
    box-shadow: none;
    transition: border-color 0.14s ease, background 0.14s ease;
  }

  .card b {
    display: block;
    font-size: 13.5px;
    font-weight: 500;
    margin-bottom: 4px;
    color: var(--text);
  }

  .card span {
    display: block;
    font-size: 12.5px;
    color: var(--dim);
    line-height: 1.45;
  }

  .card:hover {
    background: var(--panel2);
    border-color: var(--line2);
    box-shadow: none;
  }

  @media (max-width: 720px) {
    .cards {
      grid-template-columns: 1fr;
    }
  }

  .u {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    gap: 6px;
  }

  .ubub {
    max-width: min(82%, 620px);
    padding: 11px 15px;
    border-radius: 14px;
    background: var(--panel2);
    border: 1px solid var(--line);
    color: var(--text);
    font-size: 14px;
    line-height: 1.55;
    white-space: pre-wrap;
    word-break: break-word;
  }

  .u-imgs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 8px;
  }

  .u-imgs img {
    max-width: 180px;
    max-height: 140px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--line);
    object-fit: cover;
  }

  .u-acts {
    display: flex;
    align-items: center;
    gap: 6px;
    opacity: 0;
    transition: opacity 0.15s ease;
  }

  .u:hover .u-acts,
  .u:focus-within .u-acts {
    opacity: 1;
  }

  .u-act {
    border: 1px solid var(--line);
    background: var(--panel2);
    color: var(--dim);
    border-radius: 6px;
    padding: 2px 8px;
    font-size: 11px;
    cursor: pointer;
  }

  .u-act:hover {
    color: var(--text);
    border-color: var(--accent-line);
  }

  .ai {
    display: grid;
    grid-template-columns: 34px minmax(0, 1fr);
    gap: 12px;
    align-items: start;
  }

  .av {
    width: 32px;
    height: 32px;
    margin-top: 1px;
    border-radius: 8px;
    display: grid;
    place-items: center;
    overflow: hidden;
    box-shadow: none;
    user-select: none;
  }

  .toolrow {
    padding-left: 46px;
  }

  .aib {
    min-width: 0;
    color: var(--text);
    font-size: 14px;
    line-height: 1.62;
  }

  .note {
    padding: 10px 13px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--line);
    background: var(--panel2);
    color: var(--dim);
    font-size: 12.5px;
    white-space: pre-line;
  }

  .mcpnote {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--line);
    background: var(--panel);
    color: var(--dim);
    font-size: 12px;
  }

  .mcpcall {
    border-radius: var(--radius-sm);
    border: 1px solid var(--line);
    background: var(--panel);
    overflow: hidden;
    font-size: 12.5px;
  }

  .mcpcall.bad {
    border-color: var(--danger);
  }

  .mcpcall summary {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 8px 12px;
    cursor: pointer;
    list-style: none;
  }

  .mcpcall .dot,
  .mcpnote .dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: var(--accent);
    flex-shrink: 0;
  }

  .mcpcall .mname {
    font-weight: 600;
    color: var(--text);
    font-family: var(--font-mono);
  }

  .mcpcall .msrv {
    color: var(--faint);
    font-size: 11.5px;
  }

  .mcpcall .mst {
    margin-left: auto;
    font-size: 11.5px;
    color: var(--dim);
  }

  .mcpcall pre {
    margin: 0;
    padding: 10px 12px;
    border-top: 1px solid var(--line);
    background: var(--panel2);
    color: var(--dim);
    font-family: var(--font-mono);
    font-size: 11.5px;
    overflow-x: auto;
  }

  .jump {
    position: absolute;
    right: 22px;
    bottom: 16px;
    z-index: 8;
    width: 36px;
    height: 36px;
    border-radius: 999px;
    border: 1px solid var(--line2);
    background: var(--raised);
    color: var(--text);
    display: grid;
    place-items: center;
    cursor: pointer;
    box-shadow: var(--shadow);
    transition: transform 0.15s ease, border-color 0.15s ease, background 0.15s ease;
  }

  .jump:hover {
    transform: translateY(-2px);
    border-color: var(--accent-line);
    background: var(--hover);
  }

  .dock {
    flex-shrink: 0;
    border-top: 1px solid var(--line);
    background: color-mix(in srgb, var(--bg) 88%, transparent);
    backdrop-filter: blur(10px);
    -webkit-backdrop-filter: blur(10px);
  }

  .dockin {
    max-width: 820px;
    margin: 0 auto;
    padding: 8px 20px 8px;
  }

  .errbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
    margin-bottom: 8px;
    padding: 8px 12px;
    border-radius: var(--radius-sm);
    border: 1px solid color-mix(in srgb, var(--danger) 40%, transparent);
    background: var(--danger-soft);
    color: var(--danger);
    font-size: 12.5px;
  }

  .errbar .x {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    background: transparent;
    border: none;
    color: inherit;
    cursor: pointer;
    padding: 4px;
    box-shadow: none;
  }

  .banner {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 8px;
    padding: 8px 12px;
    border-radius: var(--radius-sm);
    border: 1px solid color-mix(in srgb, var(--accent) 35%, transparent);
    background: color-mix(in srgb, var(--accent) 10%, transparent);
    color: var(--text);
    font-size: 12.5px;
  }
  .banner.budget,
  .banner.interrupted {
    border-color: color-mix(in srgb, var(--warn) 45%, transparent);
    background: color-mix(in srgb, var(--warn) 12%, transparent);
  }
  .banner .msg {
    flex: 1;
    min-width: 0;
    overflow-wrap: anywhere;
  }
  .banner button {
    padding: 3px 10px;
    font-size: 12px;
  }

  .pill.ctx-pill {
    min-width: 152px;
    justify-content: center;
    font-variant-numeric: tabular-nums;
  }

  .pill.dimmed {
    opacity: 0.72;
  }

  .toast-pill {
    position: fixed;
    right: 20px;
    bottom: 20px;
    z-index: 60;
    display: inline-flex;
    align-items: flex-start;
    gap: 10px;
    max-width: 380px;
    padding: 11px 14px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--accent-line);
    background: var(--panel);
    color: var(--text);
    font-size: 12.5px;
    box-shadow: var(--shadow);
  }

  .toast-ico {
    margin-top: 2px;
    flex-shrink: 0;
    color: var(--accent-text);
  }

  .toast-txt {
    min-width: 0;
    line-height: 1.4;
  }

  .toast-title {
    font-weight: 600;
    color: var(--text);
  }

  .toast-body {
    margin-top: 2px;
    font-size: 12px;
    color: var(--dim);
  }

  .toast-x {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 24px;
    height: 24px;
    border-radius: 6px;
    background: transparent;
    border: none;
    color: var(--dim);
    cursor: pointer;
    padding: 0;
    margin: -2px -4px 0 4px;
    flex-shrink: 0;
  }

  .toast-x:hover {
    color: var(--text);
    background: var(--hover);
    border-color: transparent;
  }

  .help {
    margin-top: 5px;
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 3px 5px;
    text-align: center;
    font-size: 10px;
    color: var(--dim);
  }

  .help kbd {
    font-family: var(--mono);
    font-size: 9px;
    line-height: 1.2;
    padding: 1px 3px;
    border-radius: 4px;
    background: var(--panel);
    border: 1px solid var(--line);
    color: var(--text);
  }

  .dialog.fork-dlg {
    padding: 24px;
  }

  .dlg-head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .head-x {
    width: 32px;
    height: 32px;
    padding: 0;
    margin-right: -8px;
    border-radius: 8px;
    border: 1px solid transparent;
    background: transparent;
    color: var(--text);
    opacity: 0.72;
    display: inline-grid;
    place-items: center;
    cursor: pointer;
    flex-shrink: 0;
  }

  .head-x:hover:not(:disabled) {
    opacity: 1;
    background: var(--hover);
    border-color: var(--line);
  }

  .dlg-sub {
    margin: 6px 0 12px;
    font-size: 12.5px;
    line-height: 1.45;
  }

  .dialog h3 {
    margin: 0;
    font-size: 16px;
  }

  .dialog .fork-ta {
    width: 100%;
    min-height: 100px;
    padding: 10px 12px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--line2);
    background: var(--panel2);
    color: var(--text);
    font-family: var(--font-sans);
    font-size: 13.5px;
    line-height: 1.5;
    resize: none;
    outline: none;
  }

  .dialog .fork-ta:focus {
    border-color: var(--accent-line);
  }

  .fork-acts {
    display: flex;
    justify-content: flex-end;
    gap: 8px;
    margin-top: 12px;
  }

  @keyframes fs-pulse {
    0%, 100% {
      opacity: 1;
      box-shadow: 0 0 0 0 var(--accent-glow);
    }
    50% {
      opacity: 0.65;
      box-shadow: 0 0 0 5px transparent;
    }
  }

  @keyframes fs-sweep {
    0% {
      left: -38%;
    }
    100% {
      left: 100%;
    }
  }

  @media (max-width: 760px) {
    .app {
      grid-template-columns: 224px minmax(0, 1fr);
    }

    .cards {
      grid-template-columns: 1fr;
    }
  }
  /* diff-smooth */
  .app,
  .app.withdiff {
    --dpcol: max(300px, min(var(--dpw, clamp(320px, 32vw, 460px)), calc(100vw - 616px)));
    transition: grid-template-columns 0.3s cubic-bezier(0.22, 1, 0.36, 1);
  }

  .app {
    grid-template-columns: 276px minmax(0, 1fr) 0px;
    overflow: hidden;
    overflow: clip; /* non scrollable, même par focus() : évite que la sidebar « glisse » à l'ouverture du panneau */
  }

  .app.withdiff {
    grid-template-columns: 276px minmax(0, 1fr) var(--dpcol);
  }

  .app.sidebar-collapsed { grid-template-columns: 56px minmax(0, 1fr) 0px; }
  .app.sidebar-collapsed.withdiff { grid-template-columns: 56px minmax(0, 1fr) var(--dpcol); }

  :global(html.dp-drag) .app,
  :global(html.dp-drag) .app.withdiff {
    transition: none;
  }

  @media (prefers-reduced-motion: reduce) {
    .app,
    .app.withdiff {
      transition: none;
    }
  }

  @media (max-width: 1500px) {
    .app.withdiff .top {
      padding: 0 12px;
      gap: 6px;
    }
    .app.withdiff .top .pill {
      padding: 0 8px;
    }
    .app.withdiff .pill.live,
    .app.withdiff .pill .mg,
    .app.withdiff .pill.eco span {
      display: none;
    }
  }
  /* fs-btn-radius */
  .pill.dfbtn {
    position: relative;
    justify-content: center;
    min-width: 28px;
    height: 28px;
    padding: 0 7px;
    border-radius: 8px;
  }

  .pill.dfbtn .dfn {
    border-radius: 6px;
  }

  /* boutons de la barre du haut sans contour */
  .pill.dfbtn {
    border-color: transparent;
    background: transparent;
  }
  .pill.dfbtn:hover {
    background: var(--hover);
    color: var(--text);
  }
  .pill.dfbtn.on {
    border-color: transparent;
    background: var(--accent-soft);
    color: var(--accent-text);
  }
  .pill.dfbtn.wait {
    color: var(--warn);
  }
</style>
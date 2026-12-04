# FranceStudent API — Documentation complète

> Documentation générée à partir de la spécification OpenAPI fournie. Elle décrit les routes, paramètres, corps de requête, réponses et schémas déclarés dans cette spécification.

## Informations générales

- **Base URL :** `https://api.francestudent.org`
- **Version OpenAPI :** `3.1.0`
- **Version de l'API :** `v0`
- **Format courant :** JSON
- **Authentification globale :** clé/session dans l'en-tête `authorization` (schéma `sessionToken`).
- **Exceptions publiques identifiées :** les routes commençant par `/public/` et `/public/version` sont déclarées sans authentification dans leur description. Vérifier les règles réelles du serveur avant toute intégration.

### En-têtes

```http
authorization: <SESSION_TOKEN>
Content-Type: application/json
Accept: application/json
```

Pour les routes utilisant `multipart/form-data`, laisser le client HTTP définir automatiquement le `Content-Type` et sa boundary.

### Conventions

- Les paramètres `{...}` sont des paramètres de chemin.
- `?a=x&b=y` représente les paramètres de query string.
- Les identifiants indiqués au format UUID doivent être fournis sous forme d'UUID valide.
- `200 OK` est la réponse de succès documentée. Les codes d'erreur détaillés ne sont pas systématiquement définis dans la spécification.
- Les routes de streaming utilisent généralement **Server-Sent Events (SSE)**.
- Ne jamais exposer une clé API, un jeton de session ou un jeton d'accès aux chats verrouillés dans un dépôt public.

## Sommaire

- [Endpoints](#endpoints)
- [Détails des endpoints](#détails-des-endpoints)
- [Schémas de données](#schémas-de-données)
- [Exemples d'utilisation](#exemples-dutilisation)
- [Limites de la documentation](#limites-de-la-documentation)

## Endpoints

| Méthode | Route | Opération | Groupe |
|---|---|---|---|
| `GET` | `/user/web-search-domains` | Consulter mon filtre de recherche web | user-web-search-controller |
| `PUT` | `/user/web-search-domains` | Remplacer mes listes de domaines et choisir la liste active | user-web-search-controller |
| `PUT` | `/user/@me/saved-messages/{chatId}/{messageId}` | Sauvegarder un message | Saved Messages |
| `DELETE` | `/user/@me/saved-messages/{chatId}/{messageId}` | Retirer un message sauvegarde | Saved Messages |
| `PUT` | `/safety-hub/request-review/{classificationId}` | Appeal a safety classification | Safety Hub |
| `PUT` | `/projects/{projectId}/chats/{chatId}` | Rattacher un chat a un projet | Projects |
| `DELETE` | `/projects/{projectId}/chats/{chatId}` | Retirer un chat d'un projet | Projects |
| `PUT` | `/locked-chats/pin` | Changer le code PIN | Locked Chats |
| `POST` | `/locked-chats/pin` | Creer le code PIN | Locked Chats |
| `DELETE` | `/locked-chats/pin` | Reinitialiser le code PIN | Locked Chats |
| `PUT` | `/locked-chats/chats/{chatId}` | Verrouiller un chat | Locked Chats |
| `DELETE` | `/locked-chats/chats/{chatId}` | Deverrouiller definitivement un chat | Locked Chats |
| `PUT` | `/chats/{chatId}/restore` | Restaurer un chat archive | Chats |
| `PUT` | `/chats/{chatId}/pins` | Epingler un chat | Chats |
| `DELETE` | `/chats/{chatId}/pins` | Desepingler un chat | Chats |
| `PUT` | `/chats/{chatId}/archive` | Archiver un chat | Chats |
| `POST` | `/v1/responses` | Creer une reponse (format OpenAI Responses) | OpenAI compatible API |
| `POST` | `/user/unregister-beta` | Se desinscrire de la beta | Users |
| `POST` | `/user/unregister-active-developer` | Se desinscrire en tant que developpeur actif | Users |
| `POST` | `/user/register-beta` | S'inscrire a la beta | Users |
| `POST` | `/user/register-active-developer` | S'inscrire en tant que developpeur actif | Users |
| `POST` | `/user/rate-limit-credits/activate` | Activer un power-up de rate limit | Users |
| `POST` | `/user/push/subscriptions` | Enregistrer une subscription push | Users |
| `DELETE` | `/user/push/subscriptions` | Supprimer une subscription push | Users |
| `POST` | `/user/passkeys/verification/options` | Commencer une verification passkey | Passkeys |
| `POST` | `/user/passkeys/verification/finish` | Verifier la passkey et accorder une preuve de 5 minutes a la session | Passkeys |
| `POST` | `/user/passkeys/registration/options` | Commencer l'enregistrement d'une passkey | Passkeys |
| `POST` | `/user/passkeys/registration/finish` | Terminer l'enregistrement d'une passkey | Passkeys |
| `POST` | `/user/passkeys/admin-verification/activity` | Signaler une activite staff et prolonger la preuve passkey admin | Passkeys |
| `POST` | `/user/invite` | Inviter une personne | Users |
| `POST` | `/user/@me/survey/{surveyId}/seen` | Marquer mon survey comme vu | Surveys |
| `POST` | `/user/@me/feedback-experiences/{experienceId}/responses` | Sauvegarder une feedback experience | Feedback Experiences |
| `GET` | `/user/@me/api-key` | Consulter ma cle API | API Key |
| `POST` | `/user/@me/api-key` | Generer ma cle API | API Key |
| `DELETE` | `/user/@me/api-key` | Revoquer ma cle API | API Key |
| `GET` | `/skills` | Lister les skills locaux | Skills |
| `POST` | `/skills` | Creer un skill local | Skills |
| `GET` | `/skills/{skillId}` | Recuperer un skill local (possede ou partage avec l'utilisateur) | Skills |
| `POST` | `/skills/{skillId}` | Modifier la version par defaut, les flags ou l'activation d'un skill local | Skills |
| `DELETE` | `/skills/{skillId}` | Supprimer un skill local | Skills |
| `GET` | `/skills/{skillId}/versions` | Lister les versions d'un skill local | Skills |
| `POST` | `/skills/{skillId}/versions` | Creer une version immutable d'un skill local | Skills |
| `GET` | `/skills/{skillId}/shares` | Lister les utilisateurs avec qui un skill est partage | Skills |
| `POST` | `/skills/{skillId}/shares` | Partager un skill avec un utilisateur (10 maximum) | Skills |
| `POST` | `/skills/shared/{skillId}` | Activer ou desactiver dans le chat un skill partage avec l'utilisateur | Skills |
| `DELETE` | `/skills/shared/{skillId}` | Retirer un skill partage de la liste de l'utilisateur | Skills |
| `GET` | `/projects` | Lister mes projets | Projects |
| `POST` | `/projects` | Creer un projet | Projects |
| `GET` | `/projects/{projectId}/shares` | getShares | project-share-controller |
| `POST` | `/projects/{projectId}/shares` | createShare | project-share-controller |
| `GET` | `/mcp/servers` | Lister les serveurs MCP de l'utilisateur authentifie | MCP Servers |
| `POST` | `/mcp/servers` | Ajouter un serveur MCP a l'utilisateur authentifie | MCP Servers |
| `POST` | `/mcp/servers/{serverId}` | Modifier un serveur MCP de l'utilisateur authentifie | MCP Servers |
| `DELETE` | `/mcp/servers/{serverId}` | Supprimer un serveur MCP de l'utilisateur authentifie | MCP Servers |
| `POST` | `/mcp/servers/{serverId}/oauth/start` | Demarrer l'autorisation OAuth d'un serveur MCP | MCP Servers |
| `POST` | `/mcp/servers/oauth/complete` | Terminer l'autorisation OAuth d'un serveur MCP | MCP Servers |
| `POST` | `/locked-chats/access` | Ouvrir les chats verrouilles | Locked Chats |
| `DELETE` | `/locked-chats/access` | Verrouiller maintenant | Locked Chats |
| `GET` | `/filesv2` | List files | Files v2 |
| `POST` | `/filesv2` | Upload file | Files v2 |
| `GET` | `/filesv2/legacy-migration` | Legacy files migration status | Files v2 |
| `POST` | `/filesv2/legacy-migration` | Migrate legacy files | Files v2 |
| `GET` | `/deskdock` | Recuperer le PC virtuel de l'utilisateur authentifie | DeskDock |
| `POST` | `/deskdock` | Creer le PC virtuel et son serveur MCP | DeskDock |
| `DELETE` | `/deskdock` | Supprimer le PC virtuel, ses fichiers et son serveur MCP | DeskDock |
| `POST` | `/deskdock/stop` | Arreter le PC virtuel (les fichiers sont conserves) | DeskDock |
| `POST` | `/deskdock/start` | Demarrer le PC virtuel | DeskDock |
| `POST` | `/conversation-imports/openai` | Importer une conversation OpenAI partage | Conversation imports |
| `GET` | `/chats/{chatId}` | Recuperer un chat | Chats |
| `POST` | `/chats/{chatId}` | Envoyer un message en streaming | Chats |
| `DELETE` | `/chats/{chatId}` | Supprimer un chat | Chats |
| `PATCH` | `/chats/{chatId}` | Mettre a jour un chat | Chats |
| `POST` | `/chats/{chatId}/stream/cancel` | Arreter la generation d'un chat | Chats |
| `GET` | `/chats/{chatId}/shares` | Lister les partages d'un chat | Chat Shares |
| `POST` | `/chats/{chatId}/shares` | Ajouter un partage de chat | Chat Shares |
| `DELETE` | `/chats/{chatId}/shares` | Supprimer un partage par cible dans le body | Chat Shares |
| `PATCH` | `/chats/{chatId}/shares` | Modifier un partage par cible dans le body | Chat Shares |
| `GET` | `/chats/{chatId}/context` | Recuperer l'occupation du contexte d'un chat | Chats |
| `POST` | `/chats/{chatId}/context` | Compacter le contexte d'un chat | Chats |
| `POST` | `/chats/stream` | Creer un chat et streamer la reponse | Chats |
| `POST` | `/ads/challenges/{challengeId}/complete` | complete | ads-controller |
| `DELETE` | `/user/passkeys/{id}` | Supprimer une de mes passkeys | Passkeys |
| `PATCH` | `/user/passkeys/{id}` | Renommer une de mes passkeys | Passkeys |
| `GET` | `/user/notification-preferences` | Recuperer mes preferences notifications | Users |
| `PATCH` | `/user/notification-preferences` | Mettre a jour mes preferences notifications | Users |
| `GET` | `/user/instructions` | Recuperer mes instructions personnalisees | Users |
| `PATCH` | `/user/instructions` | Mettre a jour mes instructions personnalisees | Users |
| `PATCH` | `/user/@me` | Mettre a jour mon profil | Users |
| `GET` | `/projects/{projectId}` | Recuperer un projet | Projects |
| `DELETE` | `/projects/{projectId}` | Supprimer un projet | Projects |
| `PATCH` | `/projects/{projectId}` | Modifier un projet | Projects |
| `PATCH` | `/messages/{messageId}` | Mettre a jour le vote d'un message | Messages |
| `PATCH` | `/chats/{chatId}/messages/{messageId}` | Editer un message en forkan le chat | Chats |
| `GET` | `/v1/models` | Lister les modeles (format OpenAI) | OpenAI compatible API |
| `GET` | `/user/web-search-domains/audit-log` | Consulter mon historique de recherche web | user-web-search-controller |
| `GET` | `/user/usage` | Consulter mon usage rate limit | Users |
| `GET` | `/user/tokenusage` | Consulter mon usage de tokens | Users |
| `GET` | `/user/sessions` | Lister mes sessions | Users |
| `DELETE` | `/user/sessions` | Terminer toutes mes sessions | Users |
| `GET` | `/user/rate-limit-credits` | Consulter mes credits de rate limit | Users |
| `GET` | `/user/push/vapid-public-key` | Recuperer la cle publique VAPID | Users |
| `GET` | `/user/pets` | Lister les pets disponibles | Users |
| `GET` | `/user/passkeys` | Lister mes passkeys | Passkeys |
| `GET` | `/user/passkeys/verification` | Lire la date d'expiration de ma verification passkey | Passkeys |
| `GET` | `/user/passkeys/admin-verification` | Lire l'etat de la preuve passkey admin de ma session | Passkeys |
| `GET` | `/user/flags` | Lister les user flags | Users |
| `GET` | `/user/@me/survey` | Recuperer mon survey actif | Surveys |
| `GET` | `/user/@me/saved-messages` | Lister mes messages sauvegardes | Saved Messages |
| `GET` | `/user/@me/memories` | Lister mes memoires | Users |
| `DELETE` | `/user/@me/memories` | Supprimer toutes mes memoires | Users |
| `GET` | `/user/@me/memories/{memoryId}` | Lire une memoire | Users |
| `DELETE` | `/user/@me/memories/{memoryId}` | Supprimer une memoire | Users |
| `GET` | `/user/@me/feedback-experiences/{experienceId}` | Recuperer l'etat d'une feedback experience | Feedback Experiences |
| `GET` | `/skills/{skillId}/versions/{version}/content` | Telecharger le ZIP d'une version de skill local | Skills |
| `GET` | `/skills/{skillId}/content` | Telecharger le ZIP d'un skill local | Skills |
| `GET` | `/skills/shared` | Lister les skills partages avec l'utilisateur | Skills |
| `GET` | `/safety-hub/@me` | Get the current user's Safety Hub | Safety Hub |
| `GET` | `/public/version` | Version du backend | Version |
| `GET` | `/public/health` | Verifier l'etat de sante de l'application | Public |
| `GET` | `/public/data-export/download` | Download a data export (ZIP) with a one-time link token | Data export |
| `GET` | `/public/alerts` | Recuperer les alertes publiques | Public |
| `GET` | `/projects/{projectId}/chats` | Lister les chats d'un projet | Projects |
| `GET` | `/projects/shared` | getSharedProjects | Projects |
| `GET` | `/patch-notes` | Lister les patch notes | Patch Notes |
| `GET` | `/patch-notes/{year}/{month}/{name}` | Recuperer une patch note | Patch Notes |
| `GET` | `/models` | Lister les modeles disponibles | Models |
| `GET` | `/metrics` | Exporter les metriques Prometheus | Metrics |
| `GET` | `/metrics/chat-streams` | Consulter l'impact de la limite de streams | Metrics |
| `GET` | `/locked-chats` | Lister les chats verrouilles | Locked Chats |
| `GET` | `/locked-chats/status` | Etat des chats verrouilles | Locked Chats |
| `GET` | `/gateway` | Recuperer l'URL de la gateway | Gateway |
| `GET` | `/filesv2/{file_id}` | Retrieve file | Files v2 |
| `DELETE` | `/filesv2/{file_id}` | Delete file | Files v2 |
| `GET` | `/filesv2/{file_id}/content` | Retrieve file content | Files v2 |
| `GET` | `/filesv2/usage` | Retrieve file storage usage | Files v2 |
| `GET` | `/filesv2/supported-mime-types` | List supported file MIME types | Files v2 |
| `GET` | `/files/{fileId}` | Recuperer un fichier | Files |
| `GET` | `/chats` | Lister les chats de l'utilisateur | Chats |
| `DELETE` | `/chats` | Supprimer tous les chats | Chats |
| `GET` | `/chats/{chatId}/messages/{messageId}/images/{imageId}` | Recuperer une image generee dans un message | Chat Message Images |
| `GET` | `/chats/{chatId}/usage` | Recuperer l'usage d'un chat | Chats |
| `GET` | `/chats/{chatId}/stream` | Se rattacher au stream d'un chat | Chats |
| `GET` | `/chats/{chatId}/archive/download` | Telecharger les messages d'un chat archive | Chats |
| `GET` | `/chats/search` | Rechercher dans les chats de l'utilisateur | Chats |
| `GET` | `/chats/archived` | Lister les chats archives | Chats |
| `GET` | `/chats/agents` | Lister les agents disponibles | Chats |
| `GET` | `/auth/staff` | checkStaffAccess | staff-access-controller |
| `GET` | `/` | welcome | api-landing-controller |
| `DELETE` | `/user/sessions/{sessionId}` | Terminer une session | Users |
| `DELETE` | `/skills/{skillId}/versions/{version}` | Supprimer une version de skill local | Skills |
| `DELETE` | `/skills/{skillId}/shares/{targetUserId}` | Retirer le partage d'un skill avec un utilisateur | Skills |
| `DELETE` | `/projects/{projectId}/shares/{targetUserId}` | deleteShare | project-share-controller |
| `GET` | `/error` | error | api-landing-controller |
| `PUT` | `/error` | error_2 | api-landing-controller |
| `POST` | `/error` | error_1 | api-landing-controller |
| `DELETE` | `/error` | error_3 | api-landing-controller |
| `OPTIONS` | `/error` | error_6 | api-landing-controller |
| `HEAD` | `/error` | error_5 | api-landing-controller |
| `PATCH` | `/error` | error_4 | api-landing-controller |

## Détails des endpoints

### user-web-search-controller

#### `GET /user/web-search-domains`

**Résumé :** Consulter mon filtre de recherche web

- **operationId :** `get`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserWebSearchDomainsDto`

#### `PUT /user/web-search-domains`

**Résumé :** Remplacer mes listes de domaines et choisir la liste active

- **operationId :** `put`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `UserWebSearchDomainsDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserWebSearchDomainsDto`

#### `GET /user/web-search-domains/audit-log`

**Résumé :** Consulter mon historique de recherche web

Une entree par message, avec les domaines et appels web OpenAI. Trie du plus recent au plus ancien; pagination par curseur. Filtre optionnel par domaine exact.

- **operationId :** `auditLog`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `limit` | query | Non | `integer (int32)` |  |
| `cursor` | query | Non | `string` |  |
| `domain` | query | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `WebSearchAuditPageDto`

### Saved Messages

#### `PUT /user/@me/saved-messages/{chatId}/{messageId}`

**Résumé :** Sauvegarder un message

Ajoute le message cible a la liste des messages sauvegardes de l'utilisateur authentifie.

- **operationId :** `saveMessage`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `messageId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `SavedMessageDto`

#### `DELETE /user/@me/saved-messages/{chatId}/{messageId}`

**Résumé :** Retirer un message sauvegarde

Supprime le message cible de la liste des messages sauvegardes de l'utilisateur authentifie.

- **operationId :** `deleteSavedMessage`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `messageId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `GET /user/@me/saved-messages`

**Résumé :** Lister mes messages sauvegardes

Retourne les messages sauvegardes de l'utilisateur authentifie avec pagination par curseur.

- **operationId :** `getSavedMessages`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `limit` | query | Non | `integer (int32)` |  |
| `cursor` | query | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `SavedMessagesPageDto`

### Safety Hub

#### `PUT /safety-hub/request-review/{classificationId}`

**Résumé :** Appeal a safety classification

- **operationId :** `requestReview`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `classificationId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `SafetyAppealRequestDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `SafetyAppealResponseDto`

#### `GET /safety-hub/@me`

**Résumé :** Get the current user's Safety Hub

- **operationId :** `getSafetyHub`

**Réponses documentées**

- `200` — OK
  - `*/*` : `SafetyHubDto`

### Projects

#### `PUT /projects/{projectId}/chats/{chatId}`

**Résumé :** Rattacher un chat a un projet

Rattache ou deplace un chat appartenant a l'utilisateur authentifie vers ce projet.

- **operationId :** `linkChatToProject`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatSummaryDto`

#### `DELETE /projects/{projectId}/chats/{chatId}`

**Résumé :** Retirer un chat d'un projet

Retire le chat du projet sans supprimer la conversation.

- **operationId :** `unlinkChatFromProject`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `GET /projects`

**Résumé :** Lister mes projets

Retourne tous les projets appartenant a l'utilisateur authentifie.

- **operationId :** `getProjects`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<ProjectDto>`

#### `POST /projects`

**Résumé :** Creer un projet

Cree un nouveau projet appartenant a l'utilisateur authentifie.

- **operationId :** `createProject`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ProjectCreateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ProjectDto`

#### `GET /projects/{projectId}`

**Résumé :** Recuperer un projet

Retourne un projet appartenant a l'utilisateur authentifie a partir de son identifiant.

- **operationId :** `getProject`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ProjectDto`

#### `DELETE /projects/{projectId}`

**Résumé :** Supprimer un projet

Supprime un projet appartenant a l'utilisateur authentifie.

- **operationId :** `deleteProject`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `PATCH /projects/{projectId}`

**Résumé :** Modifier un projet

Met a jour le nom et/ou les flags du projet. flags est optionnel et remplace PUBLIC (1) et PINNED (2) : 0 retire les deux, 3 active les deux. Les bits reserves sont refuses. Les projets LIMITED_ACCESS ou POLICY_VIOLATION ne peuvent pas etre modifies.

- **operationId :** `updateProject`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ProjectUpdateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ProjectDto`

#### `GET /projects/{projectId}/chats`

**Résumé :** Lister les chats d'un projet

Retourne les chats actifs appartenant au projet et a l'utilisateur authentifie.

- **operationId :** `getProjectChats`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |
| `limit` | query | Non | `integer (int32)` |  |
| `cursor_chat_id` | query | Non | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatHistoryDto`

#### `GET /projects/shared`

- **operationId :** `getSharedProjects`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<ProjectDto>`

### Locked Chats

#### `PUT /locked-chats/pin`

**Résumé :** Changer le code PIN

Remplace le code PIN; les chats verrouilles sont conserves.

- **operationId :** `changePin`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `LockedChatPinChangeDto`

**Réponses documentées**

- `200` — OK

#### `POST /locked-chats/pin`

**Résumé :** Creer le code PIN

Cree le code PIN a 4 chiffres et ouvre l'acces aux chats verrouilles.

- **operationId :** `createPin`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `LockedChatPinDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `LockedChatAccessDto`

#### `DELETE /locked-chats/pin`

**Résumé :** Reinitialiser le code PIN

Supprime definitivement tous les chats verrouilles puis le code PIN.

- **operationId :** `resetPin`

**Réponses documentées**

- `200` — OK

#### `PUT /locked-chats/chats/{chatId}`

**Résumé :** Verrouiller un chat

Deplace le chat dans les chats verrouilles; il quitte son projet et n'est plus epingle.

- **operationId :** `lockChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `X-Locked-Chats-Access` | header | Non | `string` |  |

**Réponses documentées**

- `200` — OK

#### `DELETE /locked-chats/chats/{chatId}`

**Résumé :** Deverrouiller definitivement un chat

Remet le chat dans l'historique normal.

- **operationId :** `unlockChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `X-Locked-Chats-Access` | header | Non | `string` |  |

**Réponses documentées**

- `200` — OK

#### `POST /locked-chats/access`

**Résumé :** Ouvrir les chats verrouilles

Verifie le code PIN et renvoie un jeton d'acces temporaire a envoyer dans l'en-tete X-Locked-Chats-Access.

- **operationId :** `openAccess`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `LockedChatPinDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `LockedChatAccessDto`

#### `DELETE /locked-chats/access`

**Résumé :** Verrouiller maintenant

Revoque le jeton d'acces aux chats verrouilles.

- **operationId :** `revokeAccess`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `X-Locked-Chats-Access` | header | Non | `string` |  |

**Réponses documentées**

- `200` — OK

#### `GET /locked-chats`

**Résumé :** Lister les chats verrouilles

- **operationId :** `getLockedChats`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `X-Locked-Chats-Access` | header | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatHistoryDto`

#### `GET /locked-chats/status`

**Résumé :** Etat des chats verrouilles

Indique si l'utilisateur a deja cree son code PIN.

- **operationId :** `getStatus`

**Réponses documentées**

- `200` — OK
  - `*/*` : `LockedChatStatusDto`

### Chats

#### `PUT /chats/{chatId}/restore`

**Résumé :** Restaurer un chat archive

Restaure les messages dans Elasticsearch et rend la conversation de nouveau active.

- **operationId :** `restoreChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `PUT /chats/{chatId}/pins`

**Résumé :** Epingler un chat

Marque une conversation comme epinglee pour l'utilisateur courant.

- **operationId :** `pinChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `DELETE /chats/{chatId}/pins`

**Résumé :** Desepingler un chat

Retire l'etat epingle d'une conversation.

- **operationId :** `unpinChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `PUT /chats/{chatId}/archive`

**Résumé :** Archiver un chat

Compresse les messages vers la Storagebox, puis les retire d'Elasticsearch en conservant le chat archive.

- **operationId :** `archiveChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `GET /chats/{chatId}`

**Résumé :** Recuperer un chat

Retourne le detail d'une conversation a partir de son identifiant.

- **operationId :** `getChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatDetailDto`

#### `POST /chats/{chatId}`

**Résumé :** Envoyer un message en streaming

Envoie un message dans une conversation existante et renvoie la reponse en flux SSE. Un agentId optionnel permet de changer d'agent pour cette reponse et les suivantes.

- **operationId :** `sendMessageStream`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatMessageRequestDto`

**Réponses documentées**

- `200` — Flux Server-Sent Events. Le schema `ChatStreamEvent` decrit le JSON de chaque `data:` : union discriminee sur `type`.  Format d'un evenement : ``` id: <entier incremental, propre au stream> event: <type> data: <JSON ChatStreamEvent, dont "type" == nom de l'evenement> ``` - `id` sert a la reprise : `GET /chats/{chatId}/stream` avec l'en-tete `Last-Event-ID`   (ou `?last_event_id=`) rejoue les evenements d'id superieur puis continue en direct. - Une ligne de commentaire `: keepalive` est envoyee apres 15 s sans evenement ; elle ne porte pas de donnees. - Le statut HTTP reste 200 une fois le flux ouvert : les erreurs arrivent sous forme d'evenement `error`.  Evenements emis par le backend : - `stream.open` : premier evenement, generation acceptee (`chat_id`, `first_response_timeout_ms`). - `response.created` : message utilisateur enregistre (`chat_id`, `user_message_id`, `chat`). - `chat.title` : titre genere (peut arriver a tout moment avant la fin). - `tool-transcribeAudio.status` : progression de l'outil de transcription. - `completed` (terminal) : generation terminee et persistee (`chat_id`, `message`). - `error` (terminal) : `code` stable, `message`, `retryable`, `origin` (`backend` / `upstream`)... - `cancelled` (terminal) : generation annulee par l'utilisateur.  Evenements relayes du fournisseur (filtres sur une liste blanche, champs inconnus retires) : `response.output_text.delta|done`, `response.content_part.added|done`, `response.output_item.added|done` (item `ChatStreamOutputItem`, discrimine sur `item.type`), `response.function_call_arguments.delta|done`, `response.reasoning_summary_text.delta`, `response.web_search_call.in_progress|searching|completed`, `response.mcp_call.in_progress|completed|failed`, `response.mcp_call_arguments.done`, `response.completed` et `response.failed` (non terminaux : attendre `completed` ou `error`).  Le flux se termine apres un evenement terminal (`completed`, `error` ou `cancelled`). Les types inconnus doivent etre ignores par le client (ajouts compatibles).
  - `text/event-stream` : `ChatStreamEvent`

#### `DELETE /chats/{chatId}`

**Résumé :** Supprimer un chat

Supprime une conversation specifique appartenant a l'utilisateur.

- **operationId :** `deleteChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `PATCH /chats/{chatId}`

**Résumé :** Mettre a jour un chat

Modifie les metadonnees d'une conversation comme son titre ou sa visibilite.

- **operationId :** `updateChat`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatUpdateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatDto`

#### `POST /chats/{chatId}/stream/cancel`

**Résumé :** Arreter la generation d'un chat

Annule la generation active, ferme ses flux SSE et interrompt l'appel au fournisseur. L'operation est idempotente.

- **operationId :** `cancelChatStream`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `GET /chats/{chatId}/context`

**Résumé :** Recuperer l'occupation du contexte d'un chat

Repartit les tokens du contexte de la prochaine requete du chat par categorie : prompt systeme, outils, regles (instructions utilisateur et projet), skills, MCP et conversation. Le total vient de l'usage mesure par le fournisseur au dernier tour (measured=true) ; les parties fixes sont comptees par le fournisseur et la conversation est le reste.

- **operationId :** `getChatContext`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatContextUsageDto`

#### `POST /chats/{chatId}/context`

**Résumé :** Compacter le contexte d'un chat

Fait resumer tout l'historique du chat par le fournisseur (compaction a la demande) ; les tours suivants repartent du resume. Reserve au proprietaire. Renvoie l'occupation du contexte apres compaction (measured=false jusqu'au prochain tour). 409 si une reponse est en cours de generation ou si le chat n'a pas de message, 422 si le modele ne le permet pas.

- **operationId :** `compactChatContext`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatContextUsageDto`

#### `POST /chats/stream`

**Résumé :** Creer un chat et streamer la reponse

Cree une conversation puis renvoie la reponse de l'agent en flux SSE.

- **operationId :** `createChatOrStream`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatCreateDto`

**Réponses documentées**

- `200` — Flux Server-Sent Events. Le schema `ChatStreamEvent` decrit le JSON de chaque `data:` : union discriminee sur `type`.  Format d'un evenement : ``` id: <entier incremental, propre au stream> event: <type> data: <JSON ChatStreamEvent, dont "type" == nom de l'evenement> ``` - `id` sert a la reprise : `GET /chats/{chatId}/stream` avec l'en-tete `Last-Event-ID`   (ou `?last_event_id=`) rejoue les evenements d'id superieur puis continue en direct. - Une ligne de commentaire `: keepalive` est envoyee apres 15 s sans evenement ; elle ne porte pas de donnees. - Le statut HTTP reste 200 une fois le flux ouvert : les erreurs arrivent sous forme d'evenement `error`.  Evenements emis par le backend : - `stream.open` : premier evenement, generation acceptee (`chat_id`, `first_response_timeout_ms`). - `response.created` : message utilisateur enregistre (`chat_id`, `user_message_id`, `chat`). - `chat.title` : titre genere (peut arriver a tout moment avant la fin). - `tool-transcribeAudio.status` : progression de l'outil de transcription. - `completed` (terminal) : generation terminee et persistee (`chat_id`, `message`). - `error` (terminal) : `code` stable, `message`, `retryable`, `origin` (`backend` / `upstream`)... - `cancelled` (terminal) : generation annulee par l'utilisateur.  Evenements relayes du fournisseur (filtres sur une liste blanche, champs inconnus retires) : `response.output_text.delta|done`, `response.content_part.added|done`, `response.output_item.added|done` (item `ChatStreamOutputItem`, discrimine sur `item.type`), `response.function_call_arguments.delta|done`, `response.reasoning_summary_text.delta`, `response.web_search_call.in_progress|searching|completed`, `response.mcp_call.in_progress|completed|failed`, `response.mcp_call_arguments.done`, `response.completed` et `response.failed` (non terminaux : attendre `completed` ou `error`).  Le flux se termine apres un evenement terminal (`completed`, `error` ou `cancelled`). Les types inconnus doivent etre ignores par le client (ajouts compatibles).
  - `text/event-stream` : `ChatStreamEvent`

#### `PATCH /chats/{chatId}/messages/{messageId}`

**Résumé :** Editer un message en forkan le chat

Cree une nouvelle conversation avec l'historique avant le message cible, demarre le stream du message de remplacement sur le fork, puis retourne le nouveau chat. Le flux se recupere via GET /chats/{newChatId}/stream.

- **operationId :** `forkChatFromEditedMessage`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `messageId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatMessageEditDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatDetailDto`

#### `GET /chats`

**Résumé :** Lister les chats de l'utilisateur

Retourne les conversations de l'utilisateur authentifie avec pagination par curseur. Le parametre optionnel provider (repetable ou separe par des virgules, insensible a la casse, ex. openai,anthropic) ne garde que les chats dont le dernier modele utilise vient de ces providers.

- **operationId :** `getChats`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `limit` | query | Oui | `integer (int32)` |  |
| `cursor_chat_id` | query | Non | `string (uuid)` |  |
| `sortedBy` | query | Non | `string` |  |
| `provider` | query | Non | `array<string>` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatHistoryDto`

#### `DELETE /chats`

**Résumé :** Supprimer tous les chats

Marque toutes les conversations de l'utilisateur authentifie avec le flag DELETED. Les documents et messages sont conserves.

- **operationId :** `deleteChats`

**Réponses documentées**

- `200` — OK

#### `GET /chats/{chatId}/usage`

**Résumé :** Recuperer l'usage d'un chat

Retourne l'usage en tokens d'une conversation et son usage de contexte.

- **operationId :** `getChatUsage`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatUsageDto`

#### `GET /chats/{chatId}/stream`

**Résumé :** Se rattacher au stream d'un chat

Rouvre le flux SSE d'une generation en cours sans relancer le modele.

- **operationId :** `attachToChatStream`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `Last-Event-ID` | header | Non | `string` |  |
| `last_event_id` | query | Non | `integer (int64)` |  |

**Réponses documentées**

- `200` — Flux Server-Sent Events. Le schema `ChatStreamEvent` decrit le JSON de chaque `data:` : union discriminee sur `type`.  Format d'un evenement : ``` id: <entier incremental, propre au stream> event: <type> data: <JSON ChatStreamEvent, dont "type" == nom de l'evenement> ``` - `id` sert a la reprise : `GET /chats/{chatId}/stream` avec l'en-tete `Last-Event-ID`   (ou `?last_event_id=`) rejoue les evenements d'id superieur puis continue en direct. - Une ligne de commentaire `: keepalive` est envoyee apres 15 s sans evenement ; elle ne porte pas de donnees. - Le statut HTTP reste 200 une fois le flux ouvert : les erreurs arrivent sous forme d'evenement `error`.  Evenements emis par le backend : - `stream.open` : premier evenement, generation acceptee (`chat_id`, `first_response_timeout_ms`). - `response.created` : message utilisateur enregistre (`chat_id`, `user_message_id`, `chat`). - `chat.title` : titre genere (peut arriver a tout moment avant la fin). - `tool-transcribeAudio.status` : progression de l'outil de transcription. - `completed` (terminal) : generation terminee et persistee (`chat_id`, `message`). - `error` (terminal) : `code` stable, `message`, `retryable`, `origin` (`backend` / `upstream`)... - `cancelled` (terminal) : generation annulee par l'utilisateur.  Evenements relayes du fournisseur (filtres sur une liste blanche, champs inconnus retires) : `response.output_text.delta|done`, `response.content_part.added|done`, `response.output_item.added|done` (item `ChatStreamOutputItem`, discrimine sur `item.type`), `response.function_call_arguments.delta|done`, `response.reasoning_summary_text.delta`, `response.web_search_call.in_progress|searching|completed`, `response.mcp_call.in_progress|completed|failed`, `response.mcp_call_arguments.done`, `response.completed` et `response.failed` (non terminaux : attendre `completed` ou `error`).  Le flux se termine apres un evenement terminal (`completed`, `error` ou `cancelled`). Les types inconnus doivent etre ignores par le client (ajouts compatibles).
  - `text/event-stream` : `ChatStreamEvent`

#### `GET /chats/{chatId}/archive/download`

**Résumé :** Telecharger les messages d'un chat archive

Telecharge un fichier JSON contenant uniquement les messages de la conversation archivee.

- **operationId :** `downloadArchivedChatMessages`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `application/json` : `string`

#### `GET /chats/search`

**Résumé :** Rechercher dans les chats de l'utilisateur

Recherche les conversations de l'utilisateur authentifie a partir du titre et du contenu des messages.

- **operationId :** `searchChats`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `query` | query | Oui | `string` |  |
| `limit` | query | Non | `integer (int32)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatHistoryDto`

#### `GET /chats/archived`

**Résumé :** Lister les chats archives

Retourne uniquement les metadonnees des conversations archivees de l'utilisateur authentifie.

- **operationId :** `getArchivedChats`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `limit` | query | Non | `integer (int32)` |  |
| `cursor_chat_id` | query | Non | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatHistoryDto`

#### `GET /chats/agents`

**Résumé :** Lister les agents disponibles

Retourne les agents IA disponibles pour l'utilisateur authentifie.

- **operationId :** `getAgents`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `include-disabled` | query | Non | `boolean` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<ModelDto>`

### OpenAI compatible API

#### `POST /v1/responses`

**Résumé :** Creer une reponse (format OpenAI Responses)

Envoie le dernier message user de input dans un chat, comme /chats/stream. Sans previous_response_id un nouveau chat est cree; avec, la conversation correspondante continue. stream=true renvoie les evenements SSE OpenAI. Un outil web_search active la recherche web; les autres parametres sont ignores.

- **operationId :** `createResponse`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `OpenAIResponseCreateRequest`

**Réponses documentées**

- `200` — stream=false: application/json, the final OpenAIResponse (status completed or failed). Whitespace may precede the JSON: a newline is written after 15 s without output as a keepalive while the generation runs.  stream=true: text/event-stream of OpenAIResponseStreamEvent. Each event is `event: <type>` then `data: <json>` (no `id:` line, the stream cannot be resumed). Every payload starts with `type` (= event name) and `sequence_number` (0, 1, 2...). Order: response.created, response.in_progress, then when text is generated response.output_item.added, response.content_part.added, response.output_text.delta (repeated), response.output_text.done, response.content_part.done, response.output_item.done; and exactly one terminal event, response.completed or response.failed (error.code/message), after which the stream closes. `:keepalive` comment lines are sent after 15 s without output and must be ignored. Reasoning, tool calls and web search progress are not exposed.
  - `application/json` : `OpenAIResponse`
  - `text/event-stream` : `OpenAIResponseStreamEvent`

#### `GET /v1/models`

**Résumé :** Lister les modeles (format OpenAI)

- **operationId :** `listModels`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ModelListPageResponse`

### Users

#### `POST /user/unregister-beta`

**Résumé :** Se desinscrire de la beta

Retire le flag BETA_TESTER du compte authentifie.

- **operationId :** `unregisterBeta`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserDto`

#### `POST /user/unregister-active-developer`

**Résumé :** Se desinscrire en tant que developpeur actif

Retire le flag ACTIVE_DEVELOPER du compte authentifie.

- **operationId :** `unregisterActiveDeveloper`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserDto`

#### `POST /user/register-beta`

**Résumé :** S'inscrire a la beta

Ajoute le flag BETA_TESTER au compte authentifie.

- **operationId :** `registerBeta`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserDto`

#### `POST /user/register-active-developer`

**Résumé :** S'inscrire en tant que developpeur actif

Ajoute le flag ACTIVE_DEVELOPER au compte authentifie.

- **operationId :** `registerActiveDeveloper`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserDto`

#### `POST /user/rate-limit-credits/activate`

**Résumé :** Activer un power-up de rate limit

Consomme un credit et double toutes les limites pendant 7 jours.

- **operationId :** `activateRateLimitPowerUp`

**Réponses documentées**

- `200` — OK
  - `*/*` : `RateLimitPowerUpDto`

#### `POST /user/push/subscriptions`

**Résumé :** Enregistrer une subscription push

Cree ou met a jour la subscription Web Push de l'appareil courant.

- **operationId :** `upsertSubscription`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `PushSubscriptionUpsertRequestDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PushSubscriptionUpsertResponseDto`

#### `DELETE /user/push/subscriptions`

**Résumé :** Supprimer une subscription push

Supprime la subscription Web Push de l'appareil courant.

- **operationId :** `deleteSubscription`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `PushSubscriptionDeleteRequestDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PushSubscriptionDeleteResponseDto`

#### `POST /user/invite`

**Résumé :** Inviter une personne

Envoie un email d'invitation via Resend. Limite a 5 invitations sur 30 jours par utilisateur, avec un delai de 7 jours avant de pouvoir inviter de nouveau le meme email.

- **operationId :** `inviteUser`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `UserInviteRequestDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserReferralInviteDto`

#### `GET /user/notification-preferences`

**Résumé :** Recuperer mes preferences notifications

Retourne les preferences de notifications de l'utilisateur authentifie.

- **operationId :** `getPreferences`

**Réponses documentées**

- `200` — OK
  - `*/*` : `NotificationPreferencesDto`

#### `PATCH /user/notification-preferences`

**Résumé :** Mettre a jour mes preferences notifications

Met a jour partiellement les preferences de notifications de l'utilisateur authentifie.

- **operationId :** `updatePreferences`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `NotificationPreferencesDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `NotificationPreferencesDto`

#### `GET /user/instructions`

**Résumé :** Recuperer mes instructions personnalisees

Retourne les custom instructions, le niveau de gpt reasoning et le modele par defaut de l'utilisateur courant, ainsi que documentToolsEnabled (actif par defaut).

- **operationId :** `getUserPersonalization`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserPersonalizationDto`

#### `PATCH /user/instructions`

**Résumé :** Mettre a jour mes instructions personnalisees

Met a jour partiellement les custom instructions, le niveau de gpt reasoning et/ou le modele par defaut. documentToolsEnabled active/desactive ensemble les outils createDocument, editDocument, updateDocument et requestSuggestions.

- **operationId :** `updateUserPersonalization`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `UserPersonalizationUpdateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserPersonalizationDto`

#### `PATCH /user/@me`

**Résumé :** Mettre a jour mon profil

Met a jour partiellement le compte de l'utilisateur authentifie : nom, pets, theme, langues d'interface et de speech-to-text, date du dernier changelog vu et flags modifiables. Les champs absents ou null restent inchanges.

- **operationId :** `updateUser`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `UserUpdateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserDto`

#### `GET /user/usage`

**Résumé :** Consulter mon usage rate limit

Retourne les rate limits, le power-up et le budget chat de l'utilisateur courant.

- **operationId :** `getCurrentUserUsage`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserUsageDto`

#### `GET /user/tokenusage`

**Résumé :** Consulter mon usage de tokens

Retourne le cumul de tokens et last7DaysTokenUsage. tokenUsageDays choisit la fenetre de l'historique entre 1 et 366 jours, avec 343 jours par defaut.

- **operationId :** `getCurrentUserTokenUsage`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `tokenUsageDays` | query | Non | `integer (int32)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserTokenUsageDto`

#### `GET /user/sessions`

**Résumé :** Lister mes sessions

Retourne les sessions actives de l'utilisateur courant.

- **operationId :** `getCurrentUserSessions`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<UserSessionDto>`

#### `DELETE /user/sessions`

**Résumé :** Terminer toutes mes sessions

Revoque toutes les sessions actives de l'utilisateur courant.

- **operationId :** `terminateAllSessions`

**Réponses documentées**

- `200` — OK

#### `GET /user/rate-limit-credits`

**Résumé :** Consulter mes credits de rate limit

Retourne le nombre de power-ups disponibles et le detail de chaque reset dans le banking de l'utilisateur.

- **operationId :** `getRateLimitCredits_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `RateLimitCreditsDto`

#### `GET /user/push/vapid-public-key`

**Résumé :** Recuperer la cle publique VAPID

Retoure la cle publique Web Push exposable au frontend.

- **operationId :** `getVapidPublicKey`

**Réponses documentées**

- `200` — OK
  - `*/*` : `VapidPublicKeyResponseDto`

#### `GET /user/pets`

**Résumé :** Lister les pets disponibles

Retourne toutes les valeurs acceptees pour le champ pets du profil, y compris none.

- **operationId :** `getUserPets`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<string>`

#### `GET /user/flags`

**Résumé :** Lister les user flags

Retourne la liste des flags utilisateur disponibles dans l'application.

- **operationId :** `getUserFlags`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<UserFlagDto>`

#### `GET /user/@me/memories`

**Résumé :** Lister mes memoires

Retourne les fichiers memoire de l'utilisateur authentifie, tries par chemin, sans leur contenu.

- **operationId :** `getMemories`

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserMemoriesDto`

#### `DELETE /user/@me/memories`

**Résumé :** Supprimer toutes mes memoires

Supprime definitivement l'ensemble des fichiers memoire de l'utilisateur authentifie.

- **operationId :** `deleteAllMemories`

**Réponses documentées**

- `200` — OK

#### `GET /user/@me/memories/{memoryId}`

**Résumé :** Lire une memoire

Retourne le contenu integral d'un fichier memoire appartenant a l'utilisateur authentifie.

- **operationId :** `getMemory`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `memoryId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserMemoryContentDto`

#### `DELETE /user/@me/memories/{memoryId}`

**Résumé :** Supprimer une memoire

Supprime definitivement un fichier memoire de l'utilisateur authentifie.

- **operationId :** `deleteMemory`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `memoryId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK

#### `DELETE /user/sessions/{sessionId}`

**Résumé :** Terminer une session

Revoque une session active a partir de son identifiant public.

- **operationId :** `terminateSession`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `sessionId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK

### Passkeys

#### `POST /user/passkeys/verification/options`

**Résumé :** Commencer une verification passkey

- **operationId :** `verificationOptions`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `Origin` | header | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyChallengeDto`

#### `POST /user/passkeys/verification/finish`

**Résumé :** Verifier la passkey et accorder une preuve de 5 minutes a la session

Complete aussi le second facteur staff de la connexion en cours.

- **operationId :** `finishVerification`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `Origin` | header | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `PasskeyFinishDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyVerificationDto`

#### `POST /user/passkeys/registration/options`

**Résumé :** Commencer l'enregistrement d'une passkey

- **operationId :** `registrationOptions`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `Origin` | header | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyChallengeDto`

#### `POST /user/passkeys/registration/finish`

**Résumé :** Terminer l'enregistrement d'une passkey

- **operationId :** `finishRegistration`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `Origin` | header | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `PasskeyFinishDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyDto`

#### `POST /user/passkeys/admin-verification/activity`

**Résumé :** Signaler une activite staff et prolonger la preuve passkey admin

Repousse idleUntil sans depasser verifiedUntil. Une preuve expiree n'est jamais prolongee.

- **operationId :** `recordAdminActivity`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyAdminVerificationDto`

#### `DELETE /user/passkeys/{id}`

**Résumé :** Supprimer une de mes passkeys

- **operationId :** `delete_2`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `id` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK

#### `PATCH /user/passkeys/{id}`

**Résumé :** Renommer une de mes passkeys

- **operationId :** `rename`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `id` | path | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `PasskeyRenameDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyDto`

#### `GET /user/passkeys`

**Résumé :** Lister mes passkeys

- **operationId :** `list_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<PasskeyDto>`

#### `GET /user/passkeys/verification`

**Résumé :** Lire la date d'expiration de ma verification passkey

- **operationId :** `verificationStatus`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyVerificationDto`

#### `GET /user/passkeys/admin-verification`

**Résumé :** Lire l'etat de la preuve passkey admin de ma session

verifiedUntil est la limite absolue, idleUntil la limite d'inactivite. Les deux sont null si la preuve a expire.

- **operationId :** `adminVerificationStatus`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PasskeyAdminVerificationDto`

### Surveys

#### `POST /user/@me/survey/{surveyId}/seen`

**Résumé :** Marquer mon survey comme vu

Marque un survey utilisateur comme vu et retourne une reponse vide.

- **operationId :** `acknowledgeCurrentUserSurvey`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `surveyId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK

#### `GET /user/@me/survey`

**Résumé :** Recuperer mon survey actif

Retourne le survey actif de l'utilisateur courant, s'il existe.

- **operationId :** `getCurrentUserSurvey`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `disable_auto_seen` | query | Non | `boolean` |  |
| `survey_override` | query | Non | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `UserSurveyResponseDto`

### Feedback Experiences

#### `POST /user/@me/feedback-experiences/{experienceId}/responses`

**Résumé :** Sauvegarder une feedback experience

Sauvegarde le rating et/ou doNotShowAgain pour l'utilisateur courant.

- **operationId :** `saveCurrentUserFeedbackExperience`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `experienceId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Content-Type : `application/json`
- Schéma : `FeedbackExperienceSaveDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `FeedbackExperienceResponseDto`

#### `GET /user/@me/feedback-experiences/{experienceId}`

**Résumé :** Recuperer l'etat d'une feedback experience

Retourne l'experience et l'etat de l'utilisateur courant pour un UUID hardcode cote client.

- **operationId :** `getCurrentUserFeedbackExperience`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `experienceId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `FeedbackExperienceResponseDto`

### API Key

#### `GET /user/@me/api-key`

**Résumé :** Consulter ma cle API

Retourne la cle masquee et l'usage du budget API sur 30 jours (remis a 0 $ a l'expiration).

- **operationId :** `getApiKey`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ApiKeyDto`

#### `POST /user/@me/api-key`

**Résumé :** Generer ma cle API

Cree la cle API de l'utilisateur (une seule par personne) en remplacant l'eventuelle cle existante. La cle en clair n'est renvoyee qu'une fois. Le budget en cours est conserve.

- **operationId :** `regenerateApiKey`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ApiKeyDto`

#### `DELETE /user/@me/api-key`

**Résumé :** Revoquer ma cle API

Supprime la cle API de l'utilisateur. Operation idempotente.

- **operationId :** `revokeApiKey`

**Réponses documentées**

- `200` — OK

### Skills

#### `GET /skills`

**Résumé :** Lister les skills locaux

- **operationId :** `listSkills`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `after` | query | Non | `string` |  |
| `limit` | query | Non | `integer (int64)` |  |
| `order` | query | Non | `string` |  |
| `query` | query | Non | `string` |  |
| `flag` | query | Non | `string` |  |
| `flags` | query | Non | `array<string>` |  |
| `flags_bitfield` | query | Non | `integer (int32)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `SkillList`

#### `POST /skills`

**Résumé :** Creer un skill local

- **operationId :** `createSkill`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `flags` | query | Non | `array<string>` |  |

**Corps de requête**

- Content-Type : `multipart/form-data`
- Schéma : `object`
  - `files` (obligatoire) : `array<string>`

**Réponses documentées**

- `200` — OK

#### `GET /skills/{skillId}`

**Résumé :** Recuperer un skill local (possede ou partage avec l'utilisateur)

- **operationId :** `getSkill`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK

#### `POST /skills/{skillId}`

**Résumé :** Modifier la version par defaut, les flags ou l'activation d'un skill local

- **operationId :** `updateSkillDefaultVersion`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `SkillUpdateDto`

**Réponses documentées**

- `200` — OK

#### `DELETE /skills/{skillId}`

**Résumé :** Supprimer un skill local

- **operationId :** `deleteSkill`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `DeletedSkill`

#### `GET /skills/{skillId}/versions`

**Résumé :** Lister les versions d'un skill local

- **operationId :** `listSkillVersions`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |
| `after` | query | Non | `string` |  |
| `limit` | query | Non | `integer (int64)` |  |
| `order` | query | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `SkillVersionList`

#### `POST /skills/{skillId}/versions`

**Résumé :** Creer une version immutable d'un skill local

- **operationId :** `createSkillVersion`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |
| `default` | query | Non | `boolean` |  |

**Corps de requête**

- Content-Type : `multipart/form-data`
- Schéma : `object`
  - `files` (obligatoire) : `array<string>`

**Réponses documentées**

- `200` — OK

#### `GET /skills/{skillId}/shares`

**Résumé :** Lister les utilisateurs avec qui un skill est partage

- **operationId :** `listSkillShares`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<SkillShareAccessDto>`

#### `POST /skills/{skillId}/shares`

**Résumé :** Partager un skill avec un utilisateur (10 maximum)

- **operationId :** `createSkillShare`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `SkillShareCreateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `SkillShareAccessDto`

#### `POST /skills/shared/{skillId}`

**Résumé :** Activer ou desactiver dans le chat un skill partage avec l'utilisateur

- **operationId :** `updateSharedSkill`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `SkillSharedUpdateDto`

**Réponses documentées**

- `200` — OK

#### `DELETE /skills/shared/{skillId}`

**Résumé :** Retirer un skill partage de la liste de l'utilisateur

- **operationId :** `leaveSharedSkill`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK

#### `GET /skills/{skillId}/versions/{version}/content`

**Résumé :** Telecharger le ZIP d'une version de skill local

- **operationId :** `downloadSkillVersionContent`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |
| `version` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `string`

#### `GET /skills/{skillId}/content`

**Résumé :** Telecharger le ZIP d'un skill local

- **operationId :** `downloadSkillContent`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `string`

#### `GET /skills/shared`

**Résumé :** Lister les skills partages avec l'utilisateur

- **operationId :** `listSharedSkills`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `query` | query | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `SkillList`

#### `DELETE /skills/{skillId}/versions/{version}`

**Résumé :** Supprimer une version de skill local

- **operationId :** `deleteSkillVersion`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |
| `version` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `DeletedSkillVersion`

#### `DELETE /skills/{skillId}/shares/{targetUserId}`

**Résumé :** Retirer le partage d'un skill avec un utilisateur

- **operationId :** `deleteSkillShare`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `skillId` | path | Oui | `string` |  |
| `targetUserId` | path | Oui | `integer (int32)` |  |

**Réponses documentées**

- `200` — OK

### project-share-controller

#### `GET /projects/{projectId}/shares`

- **operationId :** `getShares`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<ProjectShareAccessDto>`

#### `POST /projects/{projectId}/shares`

- **operationId :** `createShare`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ProjectShareCreateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ProjectShareAccessDto`

#### `DELETE /projects/{projectId}/shares/{targetUserId}`

- **operationId :** `deleteShare`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `projectId` | path | Oui | `string (uuid)` |  |
| `targetUserId` | path | Oui | `integer (int32)` |  |

**Réponses documentées**

- `200` — OK

### MCP Servers

#### `GET /mcp/servers`

**Résumé :** Lister les serveurs MCP de l'utilisateur authentifie

- **operationId :** `list`

**Réponses documentées**

- `200` — OK
  - `*/*` : `McpServerListDto`

#### `POST /mcp/servers`

**Résumé :** Ajouter un serveur MCP a l'utilisateur authentifie

- **operationId :** `create`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `McpServerCreateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `McpServerDto`

#### `POST /mcp/servers/{serverId}`

**Résumé :** Modifier un serveur MCP de l'utilisateur authentifie

- **operationId :** `update`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `serverId` | path | Oui | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `McpServerUpdateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `McpServerDto`

#### `DELETE /mcp/servers/{serverId}`

**Résumé :** Supprimer un serveur MCP de l'utilisateur authentifie

- **operationId :** `delete`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `serverId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `McpServerDeletedDto`

#### `POST /mcp/servers/{serverId}/oauth/start`

**Résumé :** Demarrer l'autorisation OAuth d'un serveur MCP

- **operationId :** `startOAuth`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `serverId` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `McpOAuthStartDto`

#### `POST /mcp/servers/oauth/complete`

**Résumé :** Terminer l'autorisation OAuth d'un serveur MCP

- **operationId :** `completeOAuth`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `McpOAuthCompleteDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `McpServerDto`

### Files v2

#### `GET /filesv2`

**Résumé :** List files

type=image : images (content type image/*) ; type=file : tous les autres fichiers ; absent : les deux. q : partie du nom du fichier, sans tenir compte de la casse. Les deux filtres se combinent avec la pagination (after, limit, order).

- **operationId :** `listFiles`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `after` | query | Non | `string` |  |
| `limit` | query | Non | `integer (int64)` |  |
| `order` | query | Non | `string` |  |
| `purpose` | query | Non | `string` |  |
| `type` | query | Non | `string` |  |
| `q` | query | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `FilesV2ListResponseDto`

#### `POST /filesv2`

**Résumé :** Upload file

- **operationId :** `uploadFile`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `expires_after[anchor]` | query | Non | `string` |  |
| `expires_after[seconds]` | query | Non | `integer (int64)` |  |

**Corps de requête**

- Content-Type : `multipart/form-data`
- Schéma : `object`
  - `file` (obligatoire) : `string`

**Réponses documentées**

- `200` — OK
  - `*/*` : `FileObject`

#### `GET /filesv2/legacy-migration`

**Résumé :** Legacy files migration status

Whether the user's legacy /files images were migrated to Files V2, and how many remain.

- **operationId :** `getLegacyMigration`

**Réponses documentées**

- `200` — OK
  - `*/*` : `FilesV2MigrationDto`

#### `POST /filesv2/legacy-migration`

**Résumé :** Migrate legacy files

Moves the user's legacy /files images to Files V2 and closes the legacy API for them. Idempotent and resumable; 409 when the Files V2 quota is exceeded.

- **operationId :** `migrateLegacyFiles`

**Réponses documentées**

- `200` — OK
  - `*/*` : `FilesV2MigrationDto`

#### `GET /filesv2/{file_id}`

**Résumé :** Retrieve file

- **operationId :** `retrieveFile`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `file_id` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `FileObject`

#### `DELETE /filesv2/{file_id}`

**Résumé :** Delete file

- **operationId :** `deleteFile`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `file_id` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `FileDeleted`

#### `GET /filesv2/{file_id}/content`

**Résumé :** Retrieve file content

- **operationId :** `retrieveFileContent`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `file_id` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `string`

#### `GET /filesv2/usage`

**Résumé :** Retrieve file storage usage

- **operationId :** `getUsage`

**Réponses documentées**

- `200` — OK
  - `*/*` : `FilesV2UsageDto`

#### `GET /filesv2/supported-mime-types`

**Résumé :** List supported file MIME types

- **operationId :** `supportedMimeTypes`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<string>`

### DeskDock

#### `GET /deskdock`

**Résumé :** Recuperer le PC virtuel de l'utilisateur authentifie

- **operationId :** `get_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `DeskDockDto`

#### `POST /deskdock`

**Résumé :** Creer le PC virtuel et son serveur MCP

- **operationId :** `create_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `DeskDockDto`

#### `DELETE /deskdock`

**Résumé :** Supprimer le PC virtuel, ses fichiers et son serveur MCP

- **operationId :** `delete_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `POST /deskdock/stop`

**Résumé :** Arreter le PC virtuel (les fichiers sont conserves)

- **operationId :** `stop`

**Réponses documentées**

- `200` — OK
  - `*/*` : `DeskDockDto`

#### `POST /deskdock/start`

**Résumé :** Demarrer le PC virtuel

- **operationId :** `start`

**Réponses documentées**

- `200` — OK
  - `*/*` : `DeskDockDto`

### Conversation imports

#### `POST /conversation-imports/openai`

**Résumé :** Importer une conversation OpenAI partage

Importe une conversation publique ChatGPT depuis un lien /share/{uuid} dans le modele local demande.

- **operationId :** `importOpenAiConversation`

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ConversationImportRequestDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ConversationImportResponseDto`

### Chat Shares

#### `GET /chats/{chatId}/shares`

**Résumé :** Lister les partages d'un chat

Retourne le proprietaire et les utilisateurs qui ont un acces de partage sur la conversation.

- **operationId :** `getChatShares`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<ChatShareAccessDto>`

#### `POST /chats/{chatId}/shares`

**Résumé :** Ajouter un partage de chat

Cree un acces de partage pour un utilisateur cible sur une conversation.

- **operationId :** `createChatShare`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatShareCreateDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatShareAccessDto`

#### `DELETE /chats/{chatId}/shares`

**Résumé :** Supprimer un partage par cible dans le body

Retire un acces de partage en utilisant l'utilisateur cible fourni dans la requete.

- **operationId :** `deleteChatShareByTarget`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatShareTargetDto`

**Réponses documentées**

- `200` — OK

#### `PATCH /chats/{chatId}/shares`

**Résumé :** Modifier un partage par cible dans le body

Met a jour les droits de partage d'une conversation en utilisant la cible envoyee dans la requete.

- **operationId :** `updateChatShareByTarget`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `ChatShareUpdateByTargetDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatShareAccessDto`

### ads-controller

#### `POST /ads/challenges/{challengeId}/complete`

- **operationId :** `complete`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `challengeId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `AdChallengeCompleteResponse`

### Messages

#### `PATCH /messages/{messageId}`

**Résumé :** Mettre a jour le vote d'un message

Enregistre le vote utilisateur (upvote/downvote) pour une reponse de message.

- **operationId :** `updateMessageVote`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `messageId` | path | Oui | `string (uuid)` |  |
| `X-Locked-Chats-Access` | header | Non | `string` |  |

**Corps de requête**

- Obligatoire : **oui**
- Content-Type : `application/json`
- Schéma : `VoteDto`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatMessageDto`

### Version

#### `GET /public/version`

**Résumé :** Version du backend

Retourne le commit Git de l'image deployee et l'heure de demarrage de l'instance. Public, sans authentification.

- **operationId :** `version`

**Réponses documentées**

- `200` — OK
  - `*/*` : `VersionDto`

### Public

#### `GET /public/health`

**Résumé :** Verifier l'etat de sante de l'application

Verifie l'etat de l'application, de la base de donnees et de Redis sans authentification.

- **operationId :** `getHealth`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PublicHealthDto`

#### `GET /public/alerts`

**Résumé :** Recuperer les alertes publiques

Retourne les alertes actives a afficher cote client sans authentification.

- **operationId :** `getAlerts`

**Réponses documentées**

- `200` — OK
  - `*/*` : `PublicAlertsDto`

### Data export

#### `GET /public/data-export/download`

**Résumé :** Download a data export (ZIP) with a one-time link token

- **operationId :** `download`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `token` | query | Non | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `StreamingResponseBody`

### Patch Notes

#### `GET /patch-notes`

**Résumé :** Lister les patch notes

Retourne les identifiants (<annee>/<mois>/<nom>) de toutes les patch notes, du plus recent au plus ancien.

- **operationId :** `listPatchNoteIds`

**Réponses documentées**

- `200` — OK
  - `*/*` : `array<string>`

#### `GET /patch-notes/{year}/{month}/{name}`

**Résumé :** Recuperer une patch note

Retourne le titre et le contenu en francais et en anglais, par exemple GET /patch-notes/2026/10/api-keys.

- **operationId :** `getPatchNote`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `year` | path | Oui | `string` |  |
| `month` | path | Oui | `string` |  |
| `name` | path | Oui | `string` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `PatchNoteDto`

### Models

#### `GET /models`

**Résumé :** Lister les modeles disponibles

Retourne les modeles actifs et visibles configures en base ou dans resources/models et le service IA vers lequel ils sont routes.

- **operationId :** `listModels_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ModelListPageResponse`

### Metrics

#### `GET /metrics`

**Résumé :** Exporter les metriques Prometheus

Expose les metriques applicatives au format texte Prometheus.

- **operationId :** `getMetrics`

**Réponses documentées**

- `200` — OK
  - `*/*` : `string`

#### `GET /metrics/chat-streams`

**Résumé :** Consulter l'impact de la limite de streams

Etat global des streams, admissions/refus cumules depuis trackedSince et utilisateurs distincts ayant tente une generation ou subi un refus de concurrence sur 5 minutes, 1 heure et 24 heures. Reserve au staff.

- **operationId :** `getChatStreamMetrics`

**Réponses documentées**

- `200` — OK
  - `*/*` : `ChatStreamLimitMetricsDto`

### Gateway

#### `GET /gateway`

**Résumé :** Recuperer l'URL de la gateway

Retourne l'URL WebSocket de la gateway a laquelle le client doit se connecter.

- **operationId :** `getGateway`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, string>`

### Files

#### `GET /files/{fileId}`

**Résumé :** Recuperer un fichier

Retourne le contenu structure d'un fichier de l'utilisateur par UUID.

- **operationId :** `getFileByUuid`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `fileId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `FileContentResponseDto`

### Chat Message Images

#### `GET /chats/{chatId}/messages/{messageId}/images/{imageId}`

**Résumé :** Recuperer une image generee dans un message

Retourne le fichier image genere par l'IA apres verification de l'acces a la conversation.

- **operationId :** `getGeneratedImage`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `chatId` | path | Oui | `string (uuid)` |  |
| `messageId` | path | Oui | `string (uuid)` |  |
| `imageId` | path | Oui | `string (uuid)` |  |

**Réponses documentées**

- `200` — OK
  - `*/*` : `string`

### staff-access-controller

#### `GET /auth/staff`

- **operationId :** `checkStaffAccess`

**Paramètres**

| Nom | Emplacement | Obligatoire | Type | Description |
|---|---|---:|---|---|
| `next-auth.session-token` | cookie | Non | `string` |  |

**Réponses documentées**

- `200` — OK

### api-landing-controller

#### `GET /`

- **operationId :** `welcome`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, string>`

#### `GET /error`

- **operationId :** `error`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `PUT /error`

- **operationId :** `error_2`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `POST /error`

- **operationId :** `error_1`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `DELETE /error`

- **operationId :** `error_3`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `OPTIONS /error`

- **operationId :** `error_6`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `HEAD /error`

- **operationId :** `error_5`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

#### `PATCH /error`

- **operationId :** `error_4`

**Réponses documentées**

- `200` — OK
  - `*/*` : `object<string, —>`

## Schémas de données

Les schémas ci-dessous reprennent les définitions de `components.schemas`. Les propriétés non marquées comme obligatoires sont optionnelles selon la spécification.

### `UserWebSearchDomainsDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `filterType` | `string — allowlist, blocklist` | Oui |  |
| `allowedDomains` | `array<string>` | Oui |  |
| `blockedDomains` | `array<string>` | Oui |  |

### `ChatMessageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `chatId` | `string (uuid)` | Non |  |
| `userId` | `integer (int32)` | Non |  |
| `agentId` | `integer (int32)` | Non |  |
| `model` | `string` | Non |  |
| `modelProvider` | `string` | Non |  |
| `role` | `string` | Non |  |
| `content` | `string` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `isUpvoted` | `boolean` | Non |  |
| `webSearchDomains` | `array<string>` | Non |  |
| `tokenUsage` | `TokenUsage` | Non |  |
| `usedFileIds` | `array<string>` | Non |  |
| `usedFilesV2Ids` | `array<string>` | Non |  |
| `parts` | `JsonNode` | Non |  |
| `toolCalls` | `array<ChatToolCallDto>` | Non |  |
| `toolResults` | `array<ChatToolResultDto>` | Non |  |

### `ChatToolCallDto`

Client tool call waiting for its result.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `callId` | `string` | Non |  |
| `name` | `string` | Non | One of list_directory, read_file, search_files, edit_file, write_file, run_command. |
| `arguments` | `JsonNode` | Non | Arguments of the call (JSON object following the tool schema). |

### `ChatToolResultDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `callId` | `string` | Non |  |
| `name` | `string` | Non |  |
| `output` | `string` | Non |  |
| `isError` | `boolean` | Non |  |

### `JsonNode`

- **Type :** `—`

### `SavedMessageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `chatId` | `string (uuid)` | Non |  |
| `messageId` | `string (uuid)` | Non |  |
| `savedAt` | `string (date-time)` | Non |  |
| `message` | `ChatMessageDto` | Non |  |

### `TokenUsage`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `promptTokenCount` | `integer (int32)` | Non |  |
| `candidatesTokenCount` | `integer (int32)` | Non |  |
| `totalTokenCount` | `integer (int32)` | Non |  |
| `reasoningTokenCount` | `integer (int32)` | Non |  |

### `SafetyAppealRequestDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `signal` | `integer (int32) — 0, 1, 2, 3` | Oui |  |
| `user_input` | `string` | Non |  |

### `SafetyAppealResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `appeal_id` | `string (uuid)` | Non |  |

### `ChatSummaryDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `projectId` | `string (uuid)` | Non |  |
| `title` | `string` | Non |  |
| `flags` | `integer (int32)` | Non |  |
| `isPrivate` | `boolean` | Non |  |
| `isPinned` | `boolean` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `agent` | `ModelDefinition` | Non |  |
| `lastMessageAt` | `string (date-time)` | Non |  |
| `tokenUsage` | `TokenUsage` | Non |  |
| `sharePermissionFlags` | `integer (int32)` | Non |  |

### `ModelDefinition`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `integer (int32)` | Non |  |
| `name` | `string` | Non |  |
| `namespace` | `string` | Non |  |
| `description` | `string` | Non |  |
| `model` | `string` | Non |  |
| `modelProvider` | `string` | Non |  |
| `isActive` | `boolean` | Non |  |
| `isDefault` | `boolean` | Non |  |
| `contextWindow` | `integer (int32)` | Non |  |
| `compactThreshold` | `integer (int32)` | Non |  |

### `LockedChatPinChangeDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `currentPin` | `string` | Non |  |
| `newPin` | `string` | Non |  |

### `SafetyActionDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `descriptions` | `array<string>` | Non |  |
| `action_type` | `integer (int32) — 0, 1, 4, 9, 13, 15, 20` | Non |  |

### `SafetyAppealDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `status` | `integer (int32) — 1, 2, 3` | Non |  |
| `signal` | `integer (int32) — 0, 1, 2, 3` | Non |  |
| `user_input` | `string` | Non |  |
| `created_at` | `string (date-time)` | Non |  |
| `reviewed_at` | `string (date-time)` | Non |  |

### `SafetyFlaggedContentDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string` | Non |  |
| `id` | `string (uuid)` | Non |  |
| `content` | `string` | Non |  |
| `attachments` | `array<string>` | Non |  |

### `OpenAIResponseCreateRequest`

OpenAI Responses API request. Only the fields below are used; any other parameter (instructions, temperature, max_output_tokens, custom tools, ...) is accepted and ignored.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `model` | `string` | Oui | Model id, as listed by GET /v1/models (the model name is also accepted). |
| `input` | `oneOf(string | array<OpenAIResponseInputMessage>)` | Oui | Either a string (the user message) or a list of input messages. Only the last message with role user is sent: the conversation history is kept server-side. |
| `previous_response_id` | `['string', 'null']` | Non | Id of a previous response (resp_...) to continue its conversation; without it a new chat is created. Unknown, foreign or PIN-locked conversations return 404. |
| `stream` | `boolean` | Non | true for a text/event-stream of OpenAIResponseStreamEvent, false (default) for a single OpenAIResponse JSON. |
| `tools` | `array<OpenAIResponseTool>` | Non | Tools. A tool whose type starts with web_search enables web search; other tools are ignored. |

### `OpenAIResponseInputMessage`

Input message.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string` | Non | Item type; defaults to message. |
| `role` | `string` | Oui | Message role; only user messages are used. |
| `content` | `oneOf(string | array<OpenAIResponseInputText>)` | Oui | Either a string or a list of content parts. The text of input_text/text parts is joined with blank lines; other parts (images, files) are ignored. |

### `OpenAIResponseInputText`

Text content part of an input message.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — input_text, text` | Oui | Part type. |
| `text` | `string` | Oui | Text. |

### `OpenAIResponseTool`

Requested tool; only web_search* types have an effect.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string` | Oui | Tool type, e.g. web_search or web_search_preview. |

### `OpenAIResponse`

OpenAI Responses API response object.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Oui | Response id (resp_ + chat id); pass it as previous_response_id to continue the conversation. |
| `object` | `string — response` | Oui | Object type. |
| `created_at` | `integer (int64)` | Oui | Creation time, epoch seconds. |
| `status` | `string — in_progress, completed, failed` | Oui | Response status. |
| `model` | `string` | Oui | Model that generated the response. |
| `output` | `array<OpenAIResponseMessageItem>` | Oui | Output items: empty while in progress or on failure, else the assistant message. |
| `error` | `OpenAIResponseError` | Non | Error when status is failed; null otherwise (always written). |
| `incomplete_details` | `null` | Oui | Always null. |
| `instructions` | `['string', 'null']` | Oui | Always null: instructions are ignored. |
| `metadata` | `object<string, string>` | Oui | Always empty. |
| `parallel_tool_calls` | `boolean` | Oui | Always false. |
| `previous_response_id` | `['string', 'null']` | Oui | previous_response_id of the request. |
| `store` | `boolean` | Oui | Always true: the conversation is stored as a chat. |
| `tool_choice` | `string — auto` | Oui | Always auto. |
| `tools` | `array<—>` | Oui | Always empty: tools are not echoed. |
| `usage` | `OpenAIResponseUsage` | Non | Token usage when status is completed; null otherwise (always written). |

### `OpenAIResponseError`

Error of a failed response.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `code` | `string` | Oui | Error code: the chat stream error code, cancelled, or server_error. |
| `message` | `string` | Oui | Human-readable message. |

### `OpenAIResponseInputTokensDetails`

Input token breakdown.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `cached_tokens` | `integer (int32)` | Oui | Cached input tokens (always 0). |

### `OpenAIResponseMessageItem`

Assistant message output item.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — message` | Oui | Item type. |
| `id` | `string` | Oui | Item id (msg_...). |
| `status` | `string — in_progress, completed` | Oui | Item status. |
| `role` | `string — assistant` | Oui | Always assistant. |
| `content` | `array<OpenAIResponseOutputText>` | Oui | Content parts: empty while in progress, else one output_text part. |

### `OpenAIResponseOutputText`

Text content part of the assistant message.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — output_text` | Oui | Part type. |
| `text` | `string` | Oui | Text of the part. |
| `annotations` | `array<—>` | Oui | Always empty. |

### `OpenAIResponseOutputTokensDetails`

Output token breakdown.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `reasoning_tokens` | `integer (int32)` | Oui | Reasoning tokens. |

### `OpenAIResponseUsage`

Token usage of a completed response.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `input_tokens` | `integer (int32)` | Oui | Input tokens. |
| `input_tokens_details` | `OpenAIResponseInputTokensDetails` | Oui | Input token breakdown. |
| `output_tokens` | `integer (int32)` | Oui | Output tokens. |
| `output_tokens_details` | `OpenAIResponseOutputTokensDetails` | Oui | Output token breakdown. |
| `total_tokens` | `integer (int32)` | Oui | Total tokens. |

### `OpenAIResponseCompletedEvent`

Terminal event: the response completed. The stream ends after it.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.completed` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `response` | `OpenAIResponse` | Oui | The final response (status completed, output, usage). |

### `OpenAIResponseContentPartAddedEvent`

The output_text content part of the message started.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.content_part.added` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `item_id` | `string` | Oui | Id of the message item. |
| `output_index` | `integer (int32)` | Oui | Index of the item in output (always 0). |
| `content_index` | `integer (int32)` | Oui | Index of the part in the item content (always 0). |
| `part` | `OpenAIResponseOutputText` | Oui | The part, with empty text. |

### `OpenAIResponseContentPartDoneEvent`

The output_text content part is complete.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.content_part.done` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `item_id` | `string` | Oui | Id of the message item. |
| `output_index` | `integer (int32)` | Oui | Index of the item in output (always 0). |
| `content_index` | `integer (int32)` | Oui | Index of the part in the item content (always 0). |
| `part` | `OpenAIResponseOutputText` | Oui | The part, with the full text. |

### `OpenAIResponseCreatedEvent`

The response was created (status in_progress). Always the first event.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.created` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `response` | `OpenAIResponse` | Oui | The response, status in_progress, empty output. |

### `OpenAIResponseFailedEvent`

Terminal event: the generation failed or was cancelled. The stream ends after it.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.failed` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `response` | `OpenAIResponse` | Oui | The final response (status failed, error). |

### `OpenAIResponseInProgressEvent`

The response is being generated. Always the second event.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.in_progress` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `response` | `OpenAIResponse` | Oui | The response, status in_progress, empty output. |

### `OpenAIResponseOutputItemAddedEvent`

The assistant message item started (status in_progress, no content yet).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_item.added` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `output_index` | `integer (int32)` | Oui | Index of the item in output (always 0). |
| `item` | `OpenAIResponseMessageItem` | Oui | The message item, status in_progress, empty content. |

### `OpenAIResponseOutputItemDoneEvent`

The assistant message item is complete.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_item.done` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `output_index` | `integer (int32)` | Oui | Index of the item in output (always 0). |
| `item` | `OpenAIResponseMessageItem` | Oui | The message item, status completed, with its text. |

### `OpenAIResponseOutputTextDeltaEvent`

A chunk of assistant text to append.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_text.delta` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `item_id` | `string` | Oui | Id of the message item. |
| `output_index` | `integer (int32)` | Oui | Index of the item in output (always 0). |
| `content_index` | `integer (int32)` | Oui | Index of the part in the item content (always 0). |
| `delta` | `string` | Oui | Text to append. |
| `logprobs` | `array<—>` | Oui | Always empty: log probabilities are not exposed. |

### `OpenAIResponseOutputTextDoneEvent`

The assistant text is complete.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_text.done` | Oui | Event discriminator, equal to the SSE event name. |
| `sequence_number` | `integer (int64)` | Oui | Position of the event in the stream, starting at 0. |
| `item_id` | `string` | Oui | Id of the message item. |
| `output_index` | `integer (int32)` | Oui | Index of the item in output (always 0). |
| `content_index` | `integer (int32)` | Oui | Index of the part in the item content (always 0). |
| `text` | `string` | Oui | Full text of the part. |

### `OpenAIResponseStreamEvent`

Event of the /v1/responses SSE stream, discriminated by type (= SSE event name).

- **Type :** `oneOf(OpenAIResponseCreatedEvent | OpenAIResponseInProgressEvent | OpenAIResponseOutputItemAddedEvent | OpenAIResponseContentPartAddedEvent | OpenAIResponseOutputTextDeltaEvent | OpenAIResponseOutputTextDoneEvent | OpenAIResponseContentPartDoneEvent | OpenAIResponseOutputItemDoneEvent | OpenAIResponseCompletedEvent | OpenAIResponseFailedEvent)`

- **oneOf :** `OpenAIResponseCreatedEvent` | `OpenAIResponseInProgressEvent` | `OpenAIResponseOutputItemAddedEvent` | `OpenAIResponseContentPartAddedEvent` | `OpenAIResponseOutputTextDeltaEvent` | `OpenAIResponseOutputTextDoneEvent` | `OpenAIResponseContentPartDoneEvent` | `OpenAIResponseOutputItemDoneEvent` | `OpenAIResponseCompletedEvent` | `OpenAIResponseFailedEvent`

### `UserDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `integer (int32)` | Non |  |
| `name` | `string` | Non |  |
| `email` | `string` | Non |  |
| `avatar` | `string` | Non |  |
| `providerAccountId` | `string` | Non |  |
| `pets` | `string — none, apupepe, claude-pixel, codix, dario, goblin-lp, luoxiaohei2d, mini-elon, mini-sama, bear, bunny, cat, deer, dino, fox, frog, hamster, hedgehog, koala, otter, owl, panda, penguin, pug, raccoon, redpanda, sheep, sloth, tiger, afro, astronaut, bald, ballerina, beard, builder, cap, chef, glasses, grandpa, granny, hijabi, kamran, nurse, pirate, scientist, sikh, skater, wizard, clockwork, crt, cube, drone, gearbot, knight, lantern, postbot, radio, rocket, scout, toaster, tv, lekkerelou` | Non |  |
| `theme` | `string — light, gris, dark, gradien, graphite, aurora, synthwave, lagoon, ember, matcha, midnight, rose, citrus, ocean, dusk, obsidian, amethyst, spruce, ruby, cobalt` | Non |  |
| `language` | `string — en, fr` | Non |  |
| `speechToTextLanguage` | `string — en, fr` | Non |  |
| `lastChangelogViewedAt` | `string (date-time)` | Non |  |
| `tokenUsage` | `TokenUsage` | Non |  |

### `RateLimitPowerUpDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `active` | `boolean` | Non |  |
| `expiresAt` | `string (date-time)` | Non |  |

### `PushSubscriptionKeysDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `p256dh` | `string` | Oui |  |
| `auth` | `string` | Oui |  |

### `PushSubscriptionUpsertRequestDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `endpoint` | `string` | Oui |  |
| `expirationTime` | `integer (int64)` | Non |  |
| `keys` | `PushSubscriptionKeysDto` | Oui |  |
| `userAgent` | `string` | Non |  |
| `deviceLabel` | `string` | Non |  |

### `PushSubscriptionUpsertResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `subscribed` | `boolean` | Non |  |

### `PasskeyChallengeDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `requestId` | `string` | Non |  |
| `options` | `JsonNode` | Non |  |

### `PasskeyFinishDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `requestId` | `string` | Non |  |
| `credential` | `JsonNode` | Non |  |

### `PasskeyVerificationDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `verifiedUntil` | `string (date-time)` | Non |  |

### `PasskeyDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `name` | `string` | Non |  |
| `rpId` | `string` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `lastUsedAt` | `string (date-time)` | Non |  |

### `PasskeyAdminVerificationDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `required` | `boolean` | Non |  |
| `verifiedUntil` | `string (date-time)` | Non |  |
| `idleUntil` | `string (date-time)` | Non |  |
| `serverTime` | `string (date-time)` | Non |  |

### `UserInviteRequestDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `email` | `string (email)` | Oui |  |

### `UserReferralInviteDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `inviterUserId` | `integer (int32)` | Non |  |
| `invitedEmail` | `string` | Non |  |
| `status` | `string — PENDING, SENT, FAILED, ACCEPTED` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `sentAt` | `string (date-time)` | Non |  |
| `acceptedAt` | `string (date-time)` | Non |  |

### `FeedbackExperienceSaveDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `rating` | `string — positive, neutral, negative` | Non |  |
| `doNotShowAgain` | `boolean` | Non |  |

### `FeedbackExperienceDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `key` | `string (uuid)` | Non |  |
| `title` | `string` | Non |  |
| `description` | `string` | Non |  |

### `FeedbackExperienceResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `experience` | `FeedbackExperienceDto` | Non |  |
| `state` | `FeedbackExperienceStateDto` | Non |  |

### `FeedbackExperienceStateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `experienceId` | `string (uuid)` | Non |  |
| `seen` | `boolean` | Non |  |
| `doNotShowAgain` | `boolean` | Non |  |
| `rating` | `string — positive, neutral, negative` | Non |  |
| `seenAt` | `string (date-time)` | Non |  |
| `respondedAt` | `string (date-time)` | Non |  |

### `ApiBudgetUsage`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `usedUsd` | `number (double)` | Non |  |
| `limitUsd` | `number (double)` | Non |  |
| `remainingUsd` | `number (double)` | Non |  |
| `resetAt` | `string (date-time)` | Non |  |
| `accountingUncertain` | `boolean` | Non |  |

### `ApiKeyDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `key` | `string` | Non |  |
| `maskedKey` | `string` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `lastUsedAt` | `string (date-time)` | Non |  |
| `budget` | `ApiBudgetUsage` | Non |  |

### `JsonFieldString`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `isMissing` | `boolean` | Oui |  |
| `isNull` | `boolean` | Oui |  |

### `JsonValue`

- **Type :** `allOf(JsonFieldString & JsonFieldListModel & JsonFieldListSkillVersion & JsonFieldBoolean)`

- **Composition :** `JsonFieldString` + `JsonFieldListModel` + `JsonFieldListSkillVersion` + `JsonFieldBoolean`

### `SkillUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `default_version` | `object` | Non |  |
| `defaultVersion` | `object` | Non |  |
| `flags` | `object` | Non |  |
| `enabled` | `object` | Non |  |

### `KnownValue`

- **Type :** `allOf(JsonFieldString & JsonFieldListModel & JsonFieldListSkillVersion & JsonFieldBoolean)`

- **Composition :** `JsonFieldString` + `JsonFieldListModel` + `JsonFieldListSkillVersion` + `JsonFieldBoolean`

### `SkillShareCreateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userEmail` | `string` | Oui |  |

### `SkillShareAccessDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userId` | `integer (int32)` | Non |  |
| `userEmail` | `string` | Non |  |
| `owner` | `boolean` | Non |  |

### `SkillSharedUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `enabled` | `—` | Non |  |

### `ProjectCreateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Oui |  |
| `customInstructions` | `string` | Non |  |

### `ProjectDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `name` | `string` | Non |  |
| `ownerId` | `integer (int32)` | Non |  |
| `customInstructions` | `string` | Non |  |
| `flags` | `integer (int32)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |

### `ProjectShareCreateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userEmail` | `string` | Oui |  |

### `ProjectShareAccessDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userId` | `integer (int32)` | Non |  |
| `userEmail` | `string` | Non |  |
| `permission` | `string — View, Write` | Non |  |
| `owner` | `boolean` | Non |  |

### `McpServerCreateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `server_label` | `string` | Oui |  |
| `server_description` | `string` | Non |  |
| `server_url` | `string` | Oui |  |
| `auth_type` | `string` | Non |  |
| `oauth_scopes` | `array<string>` | Non |  |
| `allowed_tools` | `array<string>` | Non |  |
| `require_approval` | `string` | Non |  |
| `defer_loading` | `boolean` | Non |  |
| `enabled` | `boolean` | Non |  |
| `authorization` | `string` | Non |  |
| `headers` | `object<string, string>` | Non |  |

### `McpServerDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `object` | `string` | Non |  |
| `server_label` | `string` | Non |  |
| `server_description` | `string` | Non |  |
| `server_url` | `string` | Non |  |
| `auth_type` | `string` | Non |  |
| `oauth_status` | `string` | Non |  |
| `oauth_scopes` | `array<string>` | Non |  |
| `allowed_tools` | `array<string>` | Non |  |
| `available_tools` | `array<McpToolDto>` | Non |  |
| `require_approval` | `string` | Non |  |
| `defer_loading` | `boolean` | Non |  |
| `enabled` | `boolean` | Non |  |
| `has_authorization` | `boolean` | Non |  |
| `credential_header_names` | `array<string>` | Non |  |
| `managed_by` | `string` | Non |  |
| `created_at` | `string (date-time)` | Non |  |
| `updated_at` | `string (date-time)` | Non |  |

### `McpToolDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Non |  |
| `title` | `string` | Non |  |
| `description` | `string` | Non |  |
| `annotations` | `object<string, —>` | Non |  |
| `input_schema` | `object<string, —>` | Non |  |

### `McpServerUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `server_label` | `string` | Non |  |
| `server_description` | `string` | Non |  |
| `server_url` | `string` | Non |  |
| `auth_type` | `string` | Non |  |
| `oauth_scopes` | `array<string>` | Non |  |
| `allowed_tools` | `array<string>` | Non |  |
| `require_approval` | `string` | Non |  |
| `defer_loading` | `boolean` | Non |  |
| `enabled` | `boolean` | Non |  |
| `authorization` | `string` | Non |  |
| `headers` | `object<string, string>` | Non |  |
| `clear_authorization` | `boolean` | Non |  |
| `clear_headers` | `boolean` | Non |  |

### `McpOAuthStartDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `authorization_url` | `string` | Non |  |
| `state` | `string` | Non |  |

### `McpOAuthCompleteDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `code` | `string` | Oui |  |
| `state` | `string` | Oui |  |

### `LockedChatPinDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `pin` | `string` | Non |  |

### `LockedChatAccessDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `accessToken` | `string` | Non |  |
| `idleTimeoutSeconds` | `integer (int64)` | Non |  |

### `FileObject`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `JsonFieldString` | Oui |  |
| `bytes` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `created_at` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `filename` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `purpose` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `status` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `expires_at` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `status_details` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `FilesV2MigrationDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `migrated` | `boolean` | Non |  |
| `legacyFileCount` | `integer (int32)` | Non |  |
| `migratedCount` | `integer (int32)` | Non |  |
| `failedCount` | `integer (int32)` | Non |  |

### `DeskDockDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `object` | `string` | Non |  |
| `state` | `string` | Non |  |
| `mcp_server_id` | `string` | Non |  |
| `vnc_url` | `string` | Non |  |
| `vnc_password` | `string` | Non |  |
| `last_activity_at` | `string (date-time)` | Non |  |
| `created_at` | `string (date-time)` | Non |  |

### `ConversationImportRequestDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `link` | `string` | Oui |  |
| `model` | `string` | Oui |  |

### `ConversationImportResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `chatId` | `string (uuid)` | Non |  |
| `title` | `string` | Non |  |
| `source` | `string` | Non |  |
| `sourceConversationId` | `string` | Non |  |
| `sourceModel` | `string` | Non |  |
| `localModel` | `string` | Non |  |
| `importedMessagesCount` | `integer (int32)` | Non |  |
| `importedAt` | `string (date-time)` | Non |  |

### `ChatMessageRequestDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `content` | `string` | Non |  |
| `files` | `array<string>` | Non |  |
| `enableWebSearch` | `boolean` | Non |  |
| `agentId` | `integer (int32)` | Non |  |
| `clientTools` | `array<string>` | Non |  |
| `toolResults` | `array<ChatToolResultInputDto>` | Non |  |

### `ChatToolResultInputDto`

Result of a client tool call (see clientTools).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `callId` | `string` | Oui | callId of the pending tool call this result answers. |
| `output` | `string` | Non | Output of the tool, as text (cut by the backend beyond 40 000 characters). |
| `isError` | `boolean` | Non | True when the tool failed or was refused by the user. |

### `ChatStreamCancelled`

Terminal event: the generation was cancelled by the user.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — cancelled` | Oui | Event discriminator, equal to the SSE event name. |
| `chat_id` | `string (uuid)` | Oui | Chat id. |

### `ChatStreamChat`

Chat snapshot sent at the start of a generation.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `title` | `string` | Non |  |
| `flags` | `integer (int32)` | Oui |  |
| `isPrivate` | `boolean` | Oui |  |
| `isPinned` | `boolean` | Oui |  |
| `isEphemeral` | `boolean` | Oui |  |
| `createdAt` | `string (date-time)` | Non |  |
| `lastMessageAt` | `string (date-time)` | Non |  |
| `agent` | `ChatStreamChatModel` | Oui |  |
| `tokenUsage` | `TokenUsage` | Oui |  |

### `ChatStreamChatCreated`

Chat snapshot sent once the user message is stored (the chat may have just been created).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.created` | Oui | Event discriminator, equal to the SSE event name. |
| `chat_id` | `string` | Non | Chat id. |
| `user_message_id` | `string` | Non | Id of the stored user message. |
| `chat` | `ChatStreamChat` | Oui | Chat snapshot used by the sidebar (camelCase, like the REST chat DTOs). |

### `ChatStreamChatModel`

Model of the chat.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `integer (int32)` | Non |  |
| `name` | `string` | Non |  |
| `namespace` | `string` | Non |  |
| `description` | `string` | Non |  |
| `model` | `string` | Non |  |
| `modelProvider` | `string` | Non |  |
| `isActive` | `boolean` | Non |  |
| `isDefault` | `boolean` | Non |  |

### `ChatStreamChatTitle`

Generated chat title (may arrive at any time before the terminal event).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — chat.title` | Oui | Event discriminator, equal to the SSE event name. |
| `chat_id` | `string` | Oui | Chat id. |
| `title` | `string` | Oui | New title. |

### `ChatStreamCompleted`

Terminal event: generation finished and persisted.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — completed` | Oui | Event discriminator, equal to the SSE event name. |
| `chat_id` | `string (uuid)` | Oui | Chat id. |
| `message` | `ChatMessageDto` | Non | Persisted assistant message (absent when no assistant message was produced). |

### `ChatStreamContentPart`

Text content part (output_text, summary_text, reasoning_text, refusal).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string` | Oui | Part type, e.g. output_text, summary_text, reasoning_text. |
| `text` | `string` | Non | Text of the part. |

### `ChatStreamContentPartAdded`

A content part started.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.content_part.added` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `content_index` | `integer (int32)` | Non | Content part index. |
| `part` | `ChatStreamContentPart` | Non | Content part. |

### `ChatStreamContentPartDone`

A content part finished.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.content_part.done` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `content_index` | `integer (int32)` | Non | Content part index. |
| `part` | `ChatStreamContentPart` | Non | Content part. |

### `ChatStreamError`

Terminal (or upstream-relayed) error. Clients dispatch on code; message is human readable.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — error` | Oui | Event discriminator, equal to the SSE event name. |
| `code` | `string` | Oui | Stable error code (CHAT_LOCKED, CHAT_DELETED, CHAT_ARCHIVED, CONTENT_POLICY_VIOLATION, MCP_TOO_MANY_TOOLS, UPSTREAM_UNREACHABLE, UPSTREAM_SERVER_ERROR, UPSTREAM_TIMEOUT, BACKEND_TIMEOUT, STREAM_LEASE_LOST, GENERATION_INTERRUPTED, STREAM_RELAY_UNAVAILABLE, STREAM_FAILED, or an upstream provider code). |
| `message` | `string` | Oui | Human readable message. |
| `retryable` | `boolean` | Oui | Whether retrying the same request may succeed. |
| `origin` | `string` | Non | backend or upstream. |
| `chat_id` | `string (uuid)` | Non | Chat id when known. |
| `chat_flagged` | `boolean` | Non | The chat was flagged by moderation and is now locked. |
| `account_disabled` | `boolean` | Non | The account was disabled by moderation. |
| `safety_classification_id` | `string (uuid)` | Non | Safety classification created for this incident. |
| `timeout_ms` | `integer (int64)` | Non | Timeout that expired, for timeout codes. |
| `param` | `string` | Non | Upstream parameter the error refers to. |

### `ChatStreamEvent`

Event of a chat SSE stream, discriminated by type (= SSE event name).

- **Type :** `oneOf(ChatStreamStreamOpen | ChatStreamChatCreated | ChatStreamChatTitle | ChatStreamCompleted | ChatStreamCancelled | ChatStreamError | ChatStreamTranscribeAudioStatus | ChatStreamOutputTextDelta | ChatStreamOutputTextDone | ChatStreamContentPartAdded | ChatStreamContentPartDone | ChatStreamOutputItemAdded | ChatStreamOutputItemDone | ChatStreamFunctionCallArgumentsDelta | ChatStreamFunctionCallArgumentsDone | ChatStreamReasoningSummaryTextDelta | ChatStreamWebSearchCallInProgress | ChatStreamWebSearchCallSearching | ChatStreamWebSearchCallCompleted | ChatStreamMcpCallInProgress | ChatStreamMcpCallCompleted | ChatStreamMcpCallFailed | ChatStreamMcpCallArgumentsDone | ChatStreamResponseCompleted | ChatStreamResponseFailed | ChatStreamResponseQueued)`

- **oneOf :** `ChatStreamStreamOpen` | `ChatStreamChatCreated` | `ChatStreamChatTitle` | `ChatStreamCompleted` | `ChatStreamCancelled` | `ChatStreamError` | `ChatStreamTranscribeAudioStatus` | `ChatStreamOutputTextDelta` | `ChatStreamOutputTextDone` | `ChatStreamContentPartAdded` | `ChatStreamContentPartDone` | `ChatStreamOutputItemAdded` | `ChatStreamOutputItemDone` | `ChatStreamFunctionCallArgumentsDelta` | `ChatStreamFunctionCallArgumentsDone` | `ChatStreamReasoningSummaryTextDelta` | `ChatStreamWebSearchCallInProgress` | `ChatStreamWebSearchCallSearching` | `ChatStreamWebSearchCallCompleted` | `ChatStreamMcpCallInProgress` | `ChatStreamMcpCallCompleted` | `ChatStreamMcpCallFailed` | `ChatStreamMcpCallArgumentsDone` | `ChatStreamResponseCompleted` | `ChatStreamResponseFailed` | `ChatStreamResponseQueued`

### `ChatStreamFunctionCallArgumentsDelta`

Chunk of a function call arguments JSON.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.function_call_arguments.delta` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `delta` | `string` | Oui | Arguments chunk. |

### `ChatStreamFunctionCallArgumentsDone`

Complete function call arguments JSON.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.function_call_arguments.done` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `arguments` | `string` | Non | Arguments JSON. |

### `ChatStreamFunctionCallItem`

Function (backend tool) call.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — function_call` | Oui | Item discriminator. |
| `id` | `string` | Non | Item id. |
| `call_id` | `string` | Non | Call id used to match the tool output. |
| `name` | `string` | Non | Tool name. |
| `arguments` | `string` | Non | Arguments JSON. |
| `status` | `string` | Non | in_progress or completed. |

### `ChatStreamImageGenerationCallItem`

Image generation call (the image itself is delivered with the completed message).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — image_generation_call` | Oui | Item discriminator. |
| `id` | `string` | Oui | Item id. |
| `status` | `string` | Non | in_progress, generating, completed or failed. |
| `revised_prompt` | `string` | Non | Prompt actually used by the image model. |
| `result_available` | `boolean` | Non | True when the image was generated; it is attached to the completed message. |

### `ChatStreamMcpCallArgumentsDone`

Complete MCP tool call arguments JSON.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.mcp_call_arguments.done` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `arguments` | `string` | Non | Arguments JSON. |

### `ChatStreamMcpCallCompleted`

MCP tool call succeeded.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.mcp_call.completed` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |

### `ChatStreamMcpCallFailed`

MCP tool call failed.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.mcp_call.failed` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |

### `ChatStreamMcpCallInProgress`

MCP tool call started.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.mcp_call.in_progress` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |

### `ChatStreamMcpCallItem`

Call to a remote MCP server tool.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — mcp_call` | Oui | Item discriminator. |
| `id` | `string` | Oui | Item id. |
| `name` | `string` | Non | Tool name. |
| `server_label` | `string` | Non | MCP server label. |
| `arguments` | `string` | Non | Arguments JSON. |
| `status` | `string` | Non | in_progress, completed or failed. |
| `output` | `string` | Non | Tool output. |
| `error` | `string` | Non | Error message when the call failed. |

### `ChatStreamMcpListToolsItem`

Listing of the tools of a remote MCP server.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — mcp_list_tools` | Oui | Item discriminator. |
| `id` | `string` | Oui | Item id. |
| `server_label` | `string` | Non | MCP server label. |
| `tools` | `array<ChatStreamMcpListedTool>` | Non | Listed tools. |

### `ChatStreamMcpListedTool`

Tool exposed by an MCP server.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Non | Tool name. |
| `description` | `string` | Non | Tool description. |

### `ChatStreamMessageItem`

Assistant message item.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — message` | Oui | Item discriminator. |
| `id` | `string` | Non | Item id. |
| `status` | `string` | Non | in_progress or completed. |
| `role` | `string` | Non | assistant. |
| `content` | `array<ChatStreamContentPart>` | Non | Message content parts. |

### `ChatStreamOutputItem`

Output item, discriminated by type.

- **Type :** `oneOf(ChatStreamMessageItem | ChatStreamReasoningItem | ChatStreamFunctionCallItem | ChatStreamMcpCallItem | ChatStreamMcpListToolsItem | ChatStreamWebSearchCallItem | ChatStreamImageGenerationCallItem)`

- **oneOf :** `ChatStreamMessageItem` | `ChatStreamReasoningItem` | `ChatStreamFunctionCallItem` | `ChatStreamMcpCallItem` | `ChatStreamMcpListToolsItem` | `ChatStreamWebSearchCallItem` | `ChatStreamImageGenerationCallItem`

### `ChatStreamOutputItemAdded`

An output item (reasoning, tool call, message...) started.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_item.added` | Oui | Event discriminator, equal to the SSE event name. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `item` | `ChatStreamOutputItem` | Oui | The item. |

### `ChatStreamOutputItemDone`

An output item finished.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_item.done` | Oui | Event discriminator, equal to the SSE event name. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `item` | `ChatStreamOutputItem` | Oui | The item. |

### `ChatStreamOutputTextDelta`

Assistant text chunk.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_text.delta` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `content_index` | `integer (int32)` | Non | Content part index. |
| `delta` | `string` | Oui | Text to append. |

### `ChatStreamOutputTextDone`

Full text of a content part.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.output_text.done` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `content_index` | `integer (int32)` | Non | Content part index. |
| `text` | `string` | Non | Full text. |

### `ChatStreamReasoningItem`

Reasoning item (summary and/or raw reasoning text).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — reasoning` | Oui | Item discriminator. |
| `id` | `string` | Oui | Item id. |
| `status` | `string` | Non | in_progress or completed. |
| `summary` | `array<ChatStreamContentPart>` | Non | Reasoning summary parts. |
| `content` | `array<ChatStreamContentPart>` | Non | Raw reasoning parts. |

### `ChatStreamReasoningSummaryTextDelta`

Reasoning summary chunk.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.reasoning_summary_text.delta` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |
| `summary_index` | `integer (int32)` | Non | Summary part index. |
| `delta` | `string` | Oui | Text to append. |

### `ChatStreamResponseCompleted`

Provider response finished (not terminal: wait for completed).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.completed` | Oui | Event discriminator, equal to the SSE event name. |
| `response` | `ChatStreamUpstreamResponse` | Non | Provider response summary. |

### `ChatStreamResponseFailed`

Provider response failed (an error event follows).

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.failed` | Oui | Event discriminator, equal to the SSE event name. |
| `response` | `ChatStreamUpstreamResponse` | Non | Provider response summary. |

### `ChatStreamResponseQueued`

High demand at the provider: the response is queued and will be delivered as soon as possible.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.queued` | Oui | Event discriminator, equal to the SSE event name. |
| `reason` | `string` | Non | Why the request is queued, e.g. rate_limited. |
| `retry_after_seconds` | `integer (int32)` | Non | Estimated seconds before the next attempt. |
| `queued_seconds` | `integer (int32)` | Non | Seconds already spent in the queue. |

### `ChatStreamStreamOpen`

First event of a stream: the generation is accepted.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — stream.open` | Oui | Event discriminator, equal to the SSE event name. |
| `chat_id` | `string (uuid)` | Oui | Chat being generated. |
| `first_response_timeout_ms` | `integer (int64)` | Oui | Delay after which the backend gives up if the provider has not answered. |

### `ChatStreamTranscribeAudioStatus`

Progress of the transcribeAudio tool.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — tool-transcribeAudio.status` | Oui | Event discriminator, equal to the SSE event name. |
| `file_id` | `string` | Non | Transcribed file id. |
| `filename` | `string` | Non | File name. |
| `status` | `string` | Non | completed, uploading, submitted, processing or error. |
| `assembly_status` | `string` | Non | Raw status of the transcription provider. |
| `attempt` | `integer (int32)` | Non | Current polling attempt. |
| `max_attempts` | `integer (int32)` | Non | Maximum polling attempts. |
| `assembly_transcript_id` | `string` | Non | Transcription provider job id. |
| `message` | `string` | Non | Details (errors). |

### `ChatStreamUpstreamError`

Provider error.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `code` | `string` | Non | Provider error code. |
| `message` | `string` | Non | Provider error message. |

### `ChatStreamUpstreamResponse`

Provider response summary.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non | Provider response id. |
| `status` | `string` | Non | Provider response status. |
| `error` | `ChatStreamUpstreamError` | Non | Provider error, for response.failed. |

### `ChatStreamWebSearchAction`

Web search action.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string` | Oui | search, open_page or find_in_page. |
| `query` | `string` | Non | Search query (search). |
| `queries` | `array<string>` | Non | All queries issued (search). |
| `sources` | `array<ChatStreamWebSearchSource>` | Non | Sources consulted (search). |
| `url` | `string` | Non | Opened / searched page (open_page, find_in_page). |
| `pattern` | `string` | Non | Searched pattern (find_in_page). |

### `ChatStreamWebSearchCallCompleted`

Web search finished.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.web_search_call.completed` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |

### `ChatStreamWebSearchCallInProgress`

Web search started.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.web_search_call.in_progress` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |

### `ChatStreamWebSearchCallItem`

Web search call.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — web_search_call` | Oui | Item discriminator. |
| `id` | `string` | Non | Item id. |
| `status` | `string` | Non | in_progress, searching, completed, failed or incomplete. |
| `action` | `ChatStreamWebSearchAction` | Non | What the search did (absent while in progress). |

### `ChatStreamWebSearchCallSearching`

Web search running.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string — response.web_search_call.searching` | Oui | Event discriminator, equal to the SSE event name. |
| `item_id` | `string` | Non | Output item id. |
| `output_index` | `integer (int32)` | Non | Output item index. |

### `ChatStreamWebSearchSource`

Web search source.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `url` | `string` | Non | Source URL. |
| `title` | `string` | Non | Source title. |

### `ChatShareCreateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userId` | `integer (int32)` | Non |  |
| `userEmail` | `string` | Non |  |
| `permission` | `string — View, Write` | Oui |  |

### `ChatShareAccessDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userId` | `integer (int32)` | Non |  |
| `userEmail` | `string` | Non |  |
| `permission` | `string — View, Write` | Non |  |
| `owner` | `boolean` | Non |  |

### `Category`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `key` | `string — system_prompt, tools, rules, skills, mcp, conversation` | Non | Categorie. |
| `tokens` | `integer (int32)` | Non | Tokens de la categorie. |

### `ChatContextUsageDto`

Occupation du contexte du modele pour la prochaine requete d'un chat.

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `model` | `string` | Non | Identifiant du modele du chat. |
| `modelName` | `string` | Non | Nom affiche du modele. |
| `contextWindow` | `integer (int32)` | Non | Taille du contexte du modele en tokens, null si inconnue. |
| `usedTokens` | `integer (int32)` | Non | Tokens occupes : somme des categories. |
| `freeTokens` | `integer (int32)` | Non | Tokens encore libres, null si la taille du contexte est inconnue. |
| `usagePercent` | `number (double)` | Non | Part du contexte occupee en pourcentage (1 decimale), null si la taille du contexte est inconnue. |
| `compactThreshold` | `integer (int32)` | Non | Seuil en tokens au-dela duquel le fournisseur compacte la conversation, null sans compaction. |
| `measured` | `boolean` | Non | true si la conversation vient de l'usage mesure par le fournisseur au dernier tour ; false si elle est estimee (chat sans reponse mesuree). |
| `categories` | `array<Category>` | Non | Repartition par categorie, toujours dans le meme ordre, categories vides incluses. |

### `ChatCreateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `chatId` | `string (uuid)` | Non |  |
| `agentId` | `integer (int32)` | Oui |  |
| `initialContent` | `string` | Non |  |
| `files` | `array<string>` | Non |  |
| `enableWebSearch` | `boolean` | Non |  |
| `projectId` | `string (uuid)` | Non |  |
| `clientTools` | `array<string>` | Non |  |

### `AdChallengeCompleteResponse`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `status` | `string` | Non |  |
| `expiresAt` | `string (date-time)` | Non |  |

### `RateLimitCreditsDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `availableCount` | `integer (int64)` | Non |  |
| `resets` | `array<RateLimitResetDto>` | Non |  |

### `RateLimitResetDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `grantedAt` | `string (date-time)` | Non |  |
| `expiresAt` | `string (date-time)` | Non |  |
| `durationDays` | `integer (int32)` | Non |  |

### `LocalizedTextDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `fr` | `string` | Oui |  |
| `en` | `string` | Oui |  |

### `PatchNoteDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `year` | `integer (int32)` | Non |  |
| `month` | `integer (int32)` | Non |  |
| `name` | `string` | Non |  |
| `title` | `LocalizedTextDto` | Non |  |
| `content` | `LocalizedTextDto` | Non |  |
| `feedbackExperienceId` | `string (uuid)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `updatedAt` | `string (date-time)` | Non |  |

### `PasskeyRenameDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Non |  |

### `NotificationPreferencesDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `appUpdates` | `boolean` | Non |  |
| `offersAndSubscriptions` | `boolean` | Non |  |

### `UserPersonalizationUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `gptReasoning` | `string — none, minimal, low, medium, high, xhigh` | Non |  |
| `customInstructions` | `string` | Non |  |
| `defaultModelId` | `integer (int32)` | Non |  |
| `adsFrequency` | `string — none, 5min, 15min, 30min, 1h, 3h, 12h, 24h` | Non |  |
| `memoryEnabled` | `boolean` | Non |  |
| `imageGenerationModel` | `string — gpt-image-2.5-sunburst, gpt-image-2.5-flare, gpt-image-2.6-sunburst, gpt-image-2.6-flare, gpt-image-2` | Non |  |
| `webSearchMode` | `string — open, filtered, disabled` | Non |  |
| `documentToolsEnabled` | `boolean` | Non |  |
| `imageGenerationToolEnabled` | `boolean` | Non |  |
| `sidebarPinnedItems` | `array<string>` | Non |  |
| `resetSidebarPinnedItems` | `boolean` | Non |  |
| `uxAnalyticsEnabled` | `boolean` | Non |  |
| `crashReportEnabled` | `boolean` | Non |  |
| `promptCompression` | `string — off, lite, standard, ultra` | Non |  |

### `UserPersonalizationDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `gptReasoning` | `string — none, minimal, low, medium, high, xhigh` | Non |  |
| `customInstructions` | `string` | Non |  |
| `defaultModelId` | `integer (int32)` | Non |  |
| `adsFrequency` | `string — none, 5min, 15min, 30min, 1h, 3h, 12h, 24h` | Non |  |
| `memoryEnabled` | `boolean` | Non |  |
| `imageGenerationModel` | `string — gpt-image-2.5-sunburst, gpt-image-2.5-flare, gpt-image-2.6-sunburst, gpt-image-2.6-flare, gpt-image-2` | Non |  |
| `webSearchMode` | `string — open, filtered, disabled` | Non |  |
| `documentToolsEnabled` | `boolean` | Non |  |
| `imageGenerationToolEnabled` | `boolean` | Non |  |
| `sidebarPinnedItems` | `array<string>` | Non |  |
| `uxAnalyticsEnabled` | `boolean` | Non |  |
| `crashReportEnabled` | `boolean` | Non |  |
| `promptCompression` | `string — off, lite, standard, ultra` | Non |  |

### `UserUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Non |  |
| `pets` | `string — none, apupepe, claude-pixel, codix, dario, goblin-lp, luoxiaohei2d, mini-elon, mini-sama, bear, bunny, cat, deer, dino, fox, frog, hamster, hedgehog, koala, otter, owl, panda, penguin, pug, raccoon, redpanda, sheep, sloth, tiger, afro, astronaut, bald, ballerina, beard, builder, cap, chef, glasses, grandpa, granny, hijabi, kamran, nurse, pirate, scientist, sikh, skater, wizard, clockwork, crt, cube, drone, gearbot, knight, lantern, postbot, radio, rocket, scout, toaster, tv, lekkerelou` | Non |  |
| `theme` | `string — light, gris, dark, gradien, graphite, aurora, synthwave, lagoon, ember, matcha, midnight, rose, citrus, ocean, dusk, obsidian, amethyst, spruce, ruby, cobalt` | Non |  |
| `language` | `string — en, fr` | Non |  |
| `speechToTextLanguage` | `string — en, fr` | Non |  |
| `lastChangelogViewedAt` | `string (date-time)` | Non |  |
| `flags` | `integer (int32)` | Non |  |

### `ProjectUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Non |  |
| `flags` | `integer (int32)` | Non |  |
| `customInstructions` | `string` | Non |  |

### `VoteDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `isUpvoted` | `boolean` | Oui |  |

### `ChatUpdateDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `title` | `string` | Non |  |
| `isPrivate` | `boolean` | Non |  |

### `ChatDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `title` | `string` | Non |  |
| `flags` | `integer (int32)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `agentId` | `integer (int32)` | Non |  |
| `model` | `string` | Non |  |
| `modelProvider` | `string` | Non |  |
| `userId` | `integer (int32)` | Non |  |
| `projectId` | `string (uuid)` | Non |  |
| `lastMessageAt` | `string (date-time)` | Non |  |
| `promptTokenCount` | `integer (int32)` | Non |  |
| `candidatesTokenCount` | `integer (int32)` | Non |  |
| `totalTokenCount` | `integer (int32)` | Non |  |
| `reasoningTokenCount` | `integer (int32)` | Non |  |
| `remoteConversationId` | `string` | Non |  |
| `remoteLastResponseId` | `string` | Non |  |
| `agent` | `ModelDefinition` | Non |  |
| `user` | `User` | Non |  |
| `chatMessages` | `array<ChatMessageDto>` | Non |  |
| `tokenUsage` | `TokenUsage` | Non |  |
| `chatFlags` | `array<string>` | Non |  |
| `isEphemeral` | `boolean` | Non |  |
| `isApi` | `boolean` | Non |  |
| `isDeleted` | `boolean` | Non |  |
| `isArchived` | `boolean` | Non |  |
| `isPrivate` | `boolean` | Non |  |
| `isPinned` | `boolean` | Non |  |

### `User`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `integer (int32)` | Non |  |
| `name` | `string` | Non |  |
| `email` | `string` | Non |  |
| `providerAccountId` | `string` | Non |  |
| `flags` | `integer (int32)` | Non |  |
| `pets` | `string — none, apupepe, claude-pixel, codix, dario, goblin-lp, luoxiaohei2d, mini-elon, mini-sama, bear, bunny, cat, deer, dino, fox, frog, hamster, hedgehog, koala, otter, owl, panda, penguin, pug, raccoon, redpanda, sheep, sloth, tiger, afro, astronaut, bald, ballerina, beard, builder, cap, chef, glasses, grandpa, granny, hijabi, kamran, nurse, pirate, scientist, sikh, skater, wizard, clockwork, crt, cube, drone, gearbot, knight, lantern, postbot, radio, rocket, scout, toaster, tv, lekkerelou` | Non |  |
| `theme` | `string — light, gris, dark, gradien, graphite, aurora, synthwave, lagoon, ember, matcha, midnight, rose, citrus, ocean, dusk, obsidian, amethyst, spruce, ruby, cobalt` | Non |  |
| `language` | `string — en, fr` | Non |  |
| `speechToTextLanguage` | `string — en, fr` | Non |  |
| `lastChangelogViewedAt` | `string (date-time)` | Non |  |
| `lastActiveAt` | `string (date-time)` | Non |  |
| `tokenUsage` | `TokenUsage` | Non |  |
| `userFlags` | `array<string>` | Non |  |

### `ChatShareUpdateByTargetDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userId` | `integer (int32)` | Non |  |
| `userEmail` | `string` | Non |  |
| `permission` | `string — View, Write` | Oui |  |

### `ChatMessageEditDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `content` | `string` | Oui |  |

### `ChatDetailDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `projectId` | `string (uuid)` | Non |  |
| `title` | `string` | Non |  |
| `flags` | `integer (int32)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `agent` | `ModelIdDto` | Non |  |
| `chatMessages` | `array<ChatMessageDto>` | Non |  |
| `lastMessageAt` | `string (date-time)` | Non |  |

### `ModelIdDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `integer (int32)` | Non |  |

### `JsonFieldListModel`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `isMissing` | `boolean` | Oui |  |
| `isNull` | `boolean` | Oui |  |

### `ModelListPageResponse`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `data` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `WebSearchAuditEntryDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `messageId` | `string (uuid)` | Non |  |
| `chatId` | `string (uuid)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `domains` | `array<string>` | Non |  |
| `calls` | `JsonNode` | Non |  |

### `WebSearchAuditPageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `entries` | `array<WebSearchAuditEntryDto>` | Non |  |
| `hasMore` | `boolean` | Non |  |
| `nextCursor` | `string` | Non |  |

### `BudgetUsage`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `usedPercent` | `number (double)` | Non |  |
| `remainingPercent` | `number (double)` | Non |  |
| `resetAt` | `string (date-time)` | Non |  |
| `accountingUncertain` | `boolean` | Non |  |
| `providerShares` | `array<ProviderShareUsage>` | Non |  |

### `ProviderShareUsage`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `provider` | `string` | Non |  |
| `usedPercent` | `number (double)` | Non |  |
| `remainingPercent` | `number (double)` | Non |  |
| `resetAt` | `string (date-time)` | Non |  |

### `UserRateLimitUsageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `type` | `string` | Non |  |
| `bucket` | `string` | Non |  |
| `limit` | `integer (int64)` | Non |  |
| `used` | `integer (int64)` | Non |  |
| `remaining` | `integer (int64)` | Non |  |
| `resetAt` | `string (date-time)` | Non |  |
| `usedPercent` | `number (double)` | Non |  |
| `remainingPercent` | `number (double)` | Non |  |

### `UserUsageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `rateLimits` | `array<UserRateLimitUsageDto>` | Non |  |
| `rateLimitPowerUpActive` | `boolean` | Non |  |
| `chatBudget` | `BudgetUsage` | Non |  |

### `UserDailyTokenUsageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `date` | `string (date)` | Non |  |
| `inputTokens` | `integer (int64)` | Non |  |
| `outputTokens` | `integer (int64)` | Non |  |
| `totalTokens` | `integer (int64)` | Non |  |
| `reasoningTokens` | `integer (int64)` | Non |  |

### `UserTokenUsageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `promptTokenCount` | `integer (int32)` | Non |  |
| `candidatesTokenCount` | `integer (int32)` | Non |  |
| `totalTokenCount` | `integer (int32)` | Non |  |
| `reasoningTokenCount` | `integer (int32)` | Non |  |
| `last7DaysTokenUsage` | `array<UserDailyTokenUsageDto>` | Non |  |

### `UserSessionDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `since` | `string` | Non |  |
| `os` | `string` | Non |  |
| `location` | `string` | Non |  |
| `lastActiveAt` | `string` | Non |  |

### `VapidPublicKeyResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `publicKey` | `string` | Non |  |

### `UserFlagDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `name` | `string` | Non |  |
| `description` | `string` | Non |  |

### `UserSurveyDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `key` | `string (uuid)` | Non |  |
| `prompt` | `string` | Non |  |
| `cta` | `string` | Non |  |
| `url` | `string` | Non |  |

### `UserSurveyResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `survey` | `UserSurveyDto` | Non |  |

### `SavedMessagesPageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `savedMessages` | `array<SavedMessageDto>` | Non |  |
| `hasMore` | `boolean` | Non |  |
| `nextCursor` | `string` | Non |  |

### `UserMemoriesDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `count` | `integer (int32)` | Non |  |
| `totalSizeBytes` | `integer (int64)` | Non |  |
| `memories` | `array<UserMemoryDto>` | Non |  |

### `UserMemoryDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `path` | `string` | Non |  |
| `name` | `string` | Non |  |
| `sizeBytes` | `integer (int64)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `updatedAt` | `string (date-time)` | Non |  |

### `UserMemoryContentDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `path` | `string` | Non |  |
| `name` | `string` | Non |  |
| `sizeBytes` | `integer (int64)` | Non |  |
| `createdAt` | `string (date-time)` | Non |  |
| `updatedAt` | `string (date-time)` | Non |  |
| `content` | `string` | Non |  |

### `JsonFieldBoolean`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `isMissing` | `boolean` | Oui |  |
| `isNull` | `boolean` | Oui |  |

### `SkillList`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `data` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `first_id` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `has_more` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `last_id` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `JsonFieldListSkillVersion`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `isMissing` | `boolean` | Oui |  |
| `isNull` | `boolean` | Oui |  |

### `SkillVersionList`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `data` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `first_id` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `has_more` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `last_id` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `AccountStanding`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `state` | `integer (int32) — 100, 200, 500` | Non |  |

### `ProjectMetadata`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `name` | `string` | Non |  |

### `SafetyClassificationDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string (uuid)` | Non |  |
| `classification_type` | `integer (int32) — 1, 100, 200, 300, 400, 500, 1000` | Non |  |
| `description` | `string` | Non |  |
| `explainer_link` | `string` | Non |  |
| `actions` | `array<SafetyActionDto>` | Non |  |
| `max_expiration_time` | `string (date-time)` | Non |  |
| `flagged_content` | `array<SafetyFlaggedContentDto>` | Non |  |
| `appeal_status` | `SafetyAppealDto` | Non |  |
| `is_appeal_eligible` | `boolean` | Non |  |
| `project_metadata` | `ProjectMetadata` | Non |  |
| `created_at` | `string (date-time)` | Non |  |

### `SafetyHubDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `classifications` | `array<SafetyClassificationDto>` | Non |  |
| `project_classifications` | `array<SafetyClassificationDto>` | Non |  |
| `account_standing` | `AccountStanding` | Non |  |
| `is_appeal_eligible` | `boolean` | Non |  |
| `username` | `string` | Non |  |
| `account_disabled` | `boolean` | Non |  |

### `VersionDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `commit` | `string` | Non |  |
| `shortCommit` | `string` | Non |  |
| `startedAt` | `string (date-time)` | Non |  |

### `Check`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `status` | `string` | Non |  |
| `message` | `string` | Non |  |
| `responseTimeMs` | `number (double)` | Non |  |
| `avgResponseTimeMs5m` | `number (double)` | Non |  |
| `samples5m` | `integer (int64)` | Non |  |

### `PublicHealthDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `checkedAt` | `string (date-time)` | Non |  |
| `status` | `string` | Non |  |
| `app` | `Check` | Non |  |
| `database` | `Check` | Non |  |
| `redis` | `Check` | Non |  |
| `webdav` | `Check` | Non |  |
| `jaeger` | `Check` | Non |  |

### `StreamingResponseBody`

- **Type :** `—`

### `PublicAlertDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `type` | `string` | Non |  |
| `severity` | `string` | Non |  |
| `title` | `string` | Non |  |
| `message` | `string` | Non |  |
| `placements` | `array<string>` | Non |  |
| `dismissible` | `boolean` | Non |  |
| `dismissalKey` | `string` | Non |  |
| `updatedAt` | `string (date-time)` | Non |  |

### `PublicAlertsDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `alerts` | `array<PublicAlertDto>` | Non |  |

### `ChatHistoryDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `chats` | `array<ChatSummaryDto>` | Non |  |
| `hasMore` | `boolean` | Non |  |

### `Admission`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `trackedSince` | `string (date-time)` | Non |  |
| `generatedAt` | `string (date-time)` | Non |  |
| `admittedTotal` | `integer (int64)` | Non |  |
| `rejectedTotal` | `integer (int64)` | Non |  |
| `rejectionPercent` | `number (double)` | Non |  |
| `windows` | `array<UserImpactWindow>` | Non |  |

### `ChatStreamLimitMetricsDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `limitPerUser` | `integer (int32)` | Non |  |
| `current` | `Current` | Non |  |
| `admission` | `Admission` | Non |  |

### `Current`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `activeStreams` | `integer (int64)` | Non |  |
| `activeUsers` | `integer (int64)` | Non |  |
| `usersAtLimit` | `integer (int64)` | Non |  |
| `oldestAgeSeconds` | `number (double)` | Non |  |
| `phases` | `object<string, integer>` | Non |  |

### `UserImpactWindow`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `windowSeconds` | `integer (int64)` | Non |  |
| `attemptingUsers` | `integer (int64)` | Non |  |
| `rejectedUsers` | `integer (int64)` | Non |  |
| `affectedUsersPercent` | `number (double)` | Non |  |

### `McpServerListDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `object` | `string` | Non |  |
| `data` | `array<McpServerDto>` | Non |  |

### `LockedChatStatusDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `hasPin` | `boolean` | Non |  |

### `FilesV2ListResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `object` | `string` | Non |  |
| `data` | `array<FileObject>` | Non |  |
| `first_id` | `string` | Non |  |
| `last_id` | `string` | Non |  |
| `has_more` | `boolean` | Non |  |

### `FilesV2UsageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `filesBytes` | `integer (int64)` | Non |  |
| `filesGb` | `number (double)` | Non |  |
| `skillsBytes` | `integer (int64)` | Non |  |
| `skillsGb` | `number (double)` | Non |  |
| `usedBytes` | `integer (int64)` | Non |  |
| `usedGb` | `number (double)` | Non |  |
| `maxBytes` | `integer (int64)` | Non |  |
| `maxGb` | `number (double)` | Non |  |
| `remainingBytes` | `integer (int64)` | Non |  |
| `remainingGb` | `number (double)` | Non |  |

### `FileContentResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `uuid` | `string (uuid)` | Non |  |
| `pathname` | `string` | Non |  |
| `contentType` | `string` | Non |  |
| `base64Data` | `string` | Non |  |
| `url` | `string` | Non |  |

### `ChatUsageDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `tokenUsage` | `TokenUsage` | Non |  |
| `contextUsagePercent` | `integer (int32)` | Non |  |

### `ModelDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `integer (int32)` | Non |  |
| `name` | `string` | Non |  |
| `namespace` | `string` | Non |  |
| `description` | `string` | Non |  |
| `model` | `string` | Non |  |
| `modelProvider` | `string` | Non |  |
| `isActive` | `boolean` | Non |  |
| `isDefault` | `boolean` | Non |  |
| `contextWindow` | `integer (int32)` | Non |  |
| `compactThreshold` | `integer (int32)` | Non |  |

### `PushSubscriptionDeleteRequestDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `endpoint` | `string` | Oui |  |

### `PushSubscriptionDeleteResponseDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `subscribed` | `boolean` | Non |  |

### `DeletedSkill`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `JsonFieldString` | Oui |  |
| `deleted` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `DeletedSkillVersion`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `JsonFieldString` | Oui |  |
| `deleted` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `version` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `McpServerDeletedDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `string` | Non |  |
| `object` | `string` | Non |  |
| `deleted` | `boolean` | Non |  |

### `FileDeleted`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `id` | `JsonFieldString` | Oui |  |
| `deleted` | `oneOf(JsonValue | KnownValue)` | Oui |  |
| `object` | `JsonValue` | Oui |  |
| `isValid` | `boolean` | Oui |  |

### `ChatShareTargetDto`

| Champ | Type | Obligatoire | Description |
|---|---|---:|---|
| `userId` | `integer (int32)` | Non |  |
| `userEmail` | `string` | Non |  |

## Exemples d'utilisation

### 1. Consulter les modèles (format OpenAI)

```bash
curl -X GET "https://api.francestudent.org/v1/models" \
  -H "authorization: $FRANCESTUDENT_TOKEN" \
  -H "Accept: application/json"
```

### 2. Créer un projet

```bash
curl -X POST "https://api.francestudent.org/projects" \
  -H "authorization: $FRANCESTUDENT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"Mon projet"}'
```

### 3. Créer une réponse via l'API OpenAI Responses

```bash
curl -X POST "https://api.francestudent.org/v1/responses" \
  -H "authorization: $FRANCESTUDENT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "input": "Bonjour !",
    "stream": false
  }'
```

### 4. Créer un chat en streaming

```bash
curl -N -X POST "https://api.francestudent.org/chats/stream" \
  -H "authorization: $FRANCESTUDENT_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -d '{ /* compléter avec les champs du schéma ChatCreateDto */ }'
```

## Limites de la documentation

- Cette documentation est générée exclusivement depuis le document OpenAPI transmis.
- Certains endpoints ne déclarent qu'une réponse `200`; les erreurs possibles, leurs formats et leurs codes HTTP ne sont donc pas exhaustivement documentés.
- Certains schémas complexes utilisent des unions ou des compositions OpenAPI. Consultez leur définition dans la spécification d'origine pour les contraintes avancées.
- Les exemples de corps de requête sont illustratifs : vérifiez les champs obligatoires dans les schémas correspondants avant exécution.
- La présence d'une route dans cette documentation ne signifie pas que l'utilisateur dispose des permissions nécessaires pour l'appeler.

---

*Généré automatiquement depuis la spécification fournie — 111 routes et 200 schémas.*
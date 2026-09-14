# Planning Ménage — Studios Airbnb

**Version : 4.11.1** — Septembre 2026

Application web de planning des interventions ménage pour plusieurs organisations (studios Airbnb), avec authentification par rôle, données isolées par organisation sous Firebase, synchronisation iCal, notifications Telegram, **comptes rendus terrain** (heures, commentaire et commande partagés), **export Excel** enrichi, **procédures & préparation studio** (étapes par studio avec photos légères), **consultation procédure côté calendrier** pour les intervenantes assignées (onglet dédié, coches par départ, notes persistantes, suggestions) et **validation des suggestions** dans l’admin. **v4.6.0** : **Super Administration** (`superadmin.html`) — page autonome, login **SHA-256** contre **`/superAdmin/credentials`** (`username`, `pwdHash`), menu **Comptes** / **Organisations** / **Paramètres** / **Sécurité** ; liste des organisations chargée depuis **`/organizations`** dans **`index.html`**, **`admin.html`**, **`compte.html`** (fallback tesson/nade si besoin) ; flux iCal lus depuis **`/orgs/{orgId}/icalFeeds`** (`[{ url, studio, locked? }]`) par **`sync-ical.js`** ; **`notify-departs.js`** et **`purge-unavailability.js`** parcourent les orgs via **`/organizations`** (fallback tesson/nade si erreur ou liste vide) ; scripts d’init **`init-superadmin.js`**, **`init-ical-feeds.js`**. **v4.6.1 (Phase 2 complète)** : suppression d’**organisation** (cascade RTDB ciblée + **Storage** `orgs/{orgId}/`, re-auth Super Admin) ; **N studios** — création / renommage / suppression (**Super Admin**), renommage seul (**admin.html** vue Organisation, champs **`#studios-fields`**) ; **URLs iCal** par studio depuis **Super Admin** (re-auth) ; **`index.html`** — calendrier **N** studios, palette **`STUDIO_COLORS`** (couleurs cycliques) ; **`admin.html`** — procédures et exports alignés sur **`A.studioNames`**. **v4.6.2** : refonte **Super Admin** vue **Organisations** (accordéon **studios** / **comptes**, toggles **🔐💬** et badge **👤** sur la ligne org, badge **étapes** par studio) ; entrées menu **Comptes** / **Paramètres** **masquées** (code conservé) ; **`admin.html`** — retrait des réglages **auth** / **Telegram** / **org. par défaut** (gérés côté Super Admin / Firebase). **v4.6.3** : demandes de **suppression de studio** (admin → Super Admin, nœud **`/pendingDeletionRequests`**), **pastilles orange** (accueil hors app, planning si suggestions procédure, halo menu **Procédure** admin), **iCal** côté **admin** + verrouillage **`locked`** côté **Super Admin**, **+ Ajouter un studio** (admin), correctifs **liste orgs** (hydratation accordéon, sablier ⏳), **`telegramEnabled: false`** par défaut à la création d’org, UX **Super Admin** (login smartphone, topbar, **✏️** libellé, slug retiré de la ligne) — détail § **Historique des versions — v4.6.3**. **v4.7.0** : registre global **`/accounts/{id}`** (identité **`name`** / **`prenom`**, **`pwdHash`** SHA-256, **`orgs.{orgId}.roles`**, **`defaultOrg`**, champs optionnels **`pseudo`**, **`tel`**) en complément du legacy **`/orgs/{orgId}/adminConfig/accounts`** ; connexion **`index.html`** : **`<select id="login-name">`** rempli dans **`showLogin()`** depuis **`get(ref(db,'accounts'))`** (libellés distincts **`name`** ou **`prenom`**, tri **`fr`**) puis **`doLogin`** : essai **global** (**SHA-256**) puis **legacy** (**`hashSimple`**) — tant que le select n’énumère que **`/accounts`**, un compte **uniquement** legacy sans homonyme global reste **non sélectionnable** (voir **`patch-legacy-accounts.js`** ou évolution UI) ; cold start **sans** écran org obligatoire (**`menage_org_v1`** = première org **`/organizations`** ou **`tesson`**) ; sélecteur **Organisation** sur l’écran connexion ; scripts **`init-accounts.js`**, **`check-accounts.js`**, **`patch-legacy-accounts.js`** ; **`init-accounts-migration.js`** retiré du dépôt (nom dans **`.gitignore`** pour éviter un re-commit) ; suppression **`login-test.html`** ; **Super Admin** : panneau comptes **`/accounts`**. **v4.5.5** : calendriers **indisponibilités** sur **`compte.html`** et **`admin.html`** — la grille peut **s’élargir** pour afficher **« par … »** lisiblement (**`minmax(min-content, 1fr)`**) ; la vue utilise **`.section.section--unavail`** (**fond et bordure retirés**, sans barre de défilement) pour éviter tout décalage visuel ; case à cocher **« Afficher le détail (par qui) »** (défaut décochée), préférence **`localStorage`** **`menage_unavail_showby_v1`** (partagée entre les deux pages). **v4.5.4** : traçabilité des **étapes** de procédure (admin + calendrier), **copie** d’étape avec report des métadonnées, **indicateur** des suggestions en attente dans la modale ménage (onglet Procédure), **animation** des pastilles **Indispo**. **Note d’assignation** côté calendrier (**`note`** + traçage **`noteBy`**, indicateur **point bleu pulsant** sur les départs, lecture seule pour les ménagères) — détail § **`/assignments`** et § **index.html** ci-dessous. **v4.5.x** : **indisponibilités** — saisie sur **`compte.html`**, pastilles + filtre **Indispo** sur **`index.html`**, **vue admin** **`#indisponibilites`** (édition par intervenante **v4.5.1**, résumé global **v4.5.2**, traçabilité **`by` v4.5.3**), clés **`YYYY-MM-DD` en date locale** ; la **purge automatique** compare les mêmes clés au **seuil UTC** (voir § **`/unavailability`**).

---

## Liens

| Lien | Description |
|------|-------------|
| [Calendrier](https://jonathantesson.github.io/planning-menage/) | Interface principale |
| [Administration](https://jonathantesson.github.io/planning-menage/admin.html) | Back-office (session + rôle admin + org choisie sur le calendrier) |
| [Mon compte](https://jonathantesson.github.io/planning-menage/compte.html) | Espace intervenante (session ménagère, hors admin) — lien depuis le prénom sur le calendrier |
| [Super Administration](https://jonathantesson.github.io/planning-menage/superadmin.html) | Interface Super Admin (login dédié, hors session planning) — aussi via le **texte de synchronisation** en topbar sur le calendrier |
| [GitHub Actions](https://github.com/JonathanTesson/planning-menage/actions) | Sync iCal, notifications, purge indisponibilités |

---

## Super Administration (`superadmin.html`)

Page **autonome** (pas de session planning partagée) : accès depuis le **texte de synchronisation** (lien) en topbar sur **`index.html`**, ou URL directe.

- **Login** :
  - **Firebase Authentication** : bouton « Se connecter avec Google » (principal) + email / mot de passe (secondaire).
  - Accès réservé à **`tessonjonathan@gmail.com`** (constante **`SA_ALLOWED_EMAIL`** hardcodée).
  - Session gérée par **Firebase Auth** (plus de **`sessionStorage`** **`sa_session`**).
  - **Déconnexion** → retour écran login superadmin (pas de redirection vers **`index.html`**).
  - **Opérations sensibles** (suppression studio/org, iCal) → re-auth **`reauthenticateWithPopup`** (Google) ou **`reauthenticateWithCredential`** (email/mdp) selon le provider actif.
- **Menu latéral** : **Organisations** (vue par défaut) — **accordéon** par org sur **`/organizations`** : **renommage du libellé** (**✏️**, modale, slug inchangé, écriture **`/organizations/{orgId}`** **`{ label }`**) ; **ID base de données (slug)** à la création d’org ; toggles **authentification** / **Telegram** sur la ligne d’org, badge **👤** ouvrant le panneau **comptes** (**v4.8.0** : lecture / édition sur **`/accounts`** pour l’identité et les rôles par org ; MDP **SHA-256**) ; **studios** (**N** noms, **+** ajout, enregistrement, suppression avec purge **`procedures/{i}`** RTDB + Storage) ; **badge étapes** par studio ; suppression d’**org** 🗑️ (re-auth, cascade partielle RTDB + Storage **`orgs/{orgId}/`**). Les entrées **Comptes** et **Paramètres** sont **masquées** depuis **v4.6.2** (`display:none` ; vues et JS inchangés, hash **`#comptes`** / **`#parametres`**). **Invitations** (**v4.9.3**) : génération de **liens uniques** (**`invitation.html?t=…`**, token **24** caractères base64url, **144** bits d’entropie), schéma RTDB **`/inviteTokens/{token}`**, modales (validité **7 / 30 / 90** jours, affichage du lien, **envoi guidé** avec message d'invitation pré-rédigé, révocation, **suppression définitive** pour les liens utilisés / révoqués / expirés), badges **Actif** / **Expiré** (affichage seul) / **Utilisé** / **Révoqué** — feature invitation par token complète depuis v4.9.5 : page invitation.html (6 étapes : validation token, création compte Firebase Auth email/mdp ou Google, organisation, studios, URLs iCal optionnelles, confirmation), Cloud Functions inviteToken.validate (publique, pré-auth) et inviteToken.consume (création atomique org + compte + studios + iCal + marquage token used), correction session multi-org dans index.html (bootstrap + resolveSessionFromFirebaseUser). **Sécurité** : identifiants Super Admin.
- **iCal** : bouton **🔗 URL iCal** par studio (affichage **🔑** atténué si **`locked: true`** côté base) → modale **re-auth** Super Admin + saisie URL + cadenas **verrou / déverrou** pour les admins du planning ; données **`/orgs/{orgId}/icalFeeds`** (champs **`url`**, **`studio`**, optionnel **`locked`**).
- **Initialisation** : **`init-superadmin.js`** (one-shot) pour **`/superAdmin/credentials`** et **`/organizations/tesson`** & **`nade`** si absents.

---

## Organisations (orgId → libellé)

La **liste canonique** est **`/organizations/{orgId}`** → objet **`{ label }`**. Les pages **`index.html`**, **`admin.html`** et **`compte.html`** chargent cette liste au démarrage (Firebase) ; en cas d’erreur ou de nœud vide, **fallback** tesson / nade. Les scripts **`sync-ical.js`**, **`notify-departs.js`** et **`purge-unavailability.js`** lisent **`/organizations`** avec le même **fallback** si la liste est vide ou illisible.

| orgId (exemples) | Libellé affiché (exemples) |
|--------------------|----------------------------|
| `tesson`           | Studio Tesson              |
| `nade`             | Studio Nade                |

L’**organisation par défaut** proposée à la connexion dépend de **`defaultOrgId`** dans **`adminConfig`** et de la liste chargée ; la valeur **`tesson`** reste un **défaut** courant dans le code lorsque rien n’est configuré. Depuis **v4.6.2**, il n’y a **plus d’UI** dans **`admin.html`** pour ce champ (réglage via **Firebase** ou **Super Admin** → vue Paramètres, masquée dans le menu mais accessible en **`#parametres`**) ; effet applicatif à consolider en **Phase 3** (voir **Améliorations prévues**).

---

## Authentification (Phase 2 — v4.9.2)

- **Firebase Authentication** en place sur les **4** pages (email/password + Google Sign-In).
- **`index.html`** : login email+mdp ou Google → **`resolveSessionFromFirebaseUser()`** → matching par **`authUid`** dans **`/accounts`** → org déterminée par **`localStorage`** si valide et présente dans **`matched.orgs`**, sinon **`defaultOrg`** → **`showApp()`**. **Fallback legacy** : si Firebase Auth échoue, tentative SHA-256 sur **`pwdHash`** dans **`/accounts`**.
- **`admin.html`** + **`compte.html`** : **`authStateReady()`** + **`auth.currentUser`** → lookup **`authUid`** dans **`/accounts`** → fallback **`localStorage`** session pendant transition.
- **`superadmin.html`** : Firebase Auth Google/email, email autorisé hardcodé (**`SA_ALLOWED_EMAIL = 'tessonjonathan@gmail.com'`**), re-auth sur opérations sensibles.
- **Règles RTDB** : `{ ".read": "auth != null", ".write": "auth != null" }` — exception : **`/organizations`** en **`.read: true`** (noms des orgs publics).
- **`needsPasswordChange`** : champ dans **`/accounts/{id}`** — si **`true`** au premier login → modale bloquante avant accès au calendrier.
- **Scripts de migration** (one-shot, déjà exécutés) : **`migrate-to-firebase-auth.js`** + **`update-accounts-auth.js`**.
- **Corrections en session** (bugs identifiés après la mise en prod **v4.9.0**) :
  - **Race `S.cleanerList`** : **`loaded.adminConfig = true`** est positionné **dans** le **`.then()`** de **`refreshCleanerList()`** dans le listener **`onValue(adminConfig)`** (évite un **`render()`** alors que la liste des intervenantes n’est pas encore à jour).
  - **Snapshot `adminConfig` vide** : le listener ne force plus **`authEnabled: false`** ni **`accounts: []`** — on conserve l’objet **`S.adminConfig`** existant (**spread**), seul **`defaultOrgId`** est réaligné (y compris sur erreur de lecture).
  - **`refreshCleanerList()`** : appels **`await`** ajoutés dans **`resolveSessionFromFirebaseUser()`**, **`checkAuth()`** et **`doLogin`** (fallback legacy) pour fiabiliser les **couleurs** et le **switch d’org** après connexion ; le listener **`adminConfig`** déclenche toujours **`refreshCleanerList()`** avec la séquence ci-dessus.
  - **`onAuthStateChanged`** : garde pour **ne pas** rappeler **`resolveSessionFromFirebaseUser()`** quand la session est déjà établie pour le même **`uid`** (supprime le double rendu après **Google Sign-In**).
- **Phase 2.5** (à venir) : Cloud Function pour synchroniser création/suppression **Firebase Auth** ↔ **RTDB** depuis l’UI admin. **Précision :** les comptes créés depuis **`superadmin.html`** ne sont **pas** provisionnés dans **Firebase Auth** ; le login **email / mot de passe** sur **`index.html`** ne fonctionne alors que via le **fallback legacy** (**SHA-256**, champ **`pwdHash`** sous **`/accounts`** en RTDB). La **Cloud Function** sera nécessaire pour **synchroniser** ces comptes (création / suppression / alignement) avec Firebase Auth.

---

## Architecture du projet

```
planning-menage/
├── index.html           → Calendrier principal
├── admin.html           → Back-office administration
├── compte.html          → Tableau de bord + compte (intervenantes, hors admin)
├── superadmin.html      → Super Administration (login, orgs, invitations v4.9.3, sécurité ; comptes/paramètres masqués au menu depuis v4.6.2)
├── invitation.html      → Parcours d'inscription par token (v4.9.6 — 6 étapes : validation token → compte → org → studios → iCal → confirmation)
├── fonctions.js         → Utilitaires JS partagés (purs) et générateurs HTML des popups compte (`build*ModalHTML`)
├── styles.css           → Feuille de styles partagée (boutons, topbar, modales de base, popups `shared-*`)
├── storage-cors.example.json → Exemple CORS bucket Storage (optionnel, si uploads / SDK bloqués en local)
├── sync-ical.js         → Sync iCal → Firebase par organisation (cron)
├── notify-departs.js    → Notifications Telegram départs du jour (cron)
├── purge-unavailability.js → Supprime indisponibilités > 3 ans (UTC) sous /unavailability/ (cron mensuel)
├── init-superadmin.js   → Init one-shot : /superAdmin/credentials + /organizations (tesson, nade)
├── init-ical-feeds.js   → Init one-shot : /orgs/{orgId}/icalFeeds (SKIP si déjà présent)
├── migrate-to-firebase-auth.js → Migration one-shot : création des comptes Firebase Auth depuis /accounts
├── migration-passwords.template.js → Template mots de passe temporaires (versionné, sans mots de passe réels)
├── update-accounts-auth.js → Script one-shot : mise à jour emails + suppressions dans Firebase Auth et RTDB
├── update-accounts-auth.template.js → Template des opérations (versionné)
├── init-accounts.js     → Init one-shot : compte de test sous /accounts (SHA-256) (remplacé par migrate-to-firebase-auth.js pour les migrations Firebase Auth)
├── check-accounts.js    → Audit console : cohérence /accounts vs legacy par org (outil d'audit/migration ponctuel)
├── patch-legacy-accounts.js → One-shot : réaligne adminConfig.accounts[] depuis /accounts (outil d'audit/migration ponctuel)
├── migrate.js           → Script one-shot : copie racine → /orgs/tesson/ (manuel)
├── functions/
│   ├── index.js         → Cloud Functions v2 (us-central1) : `adminAuth` (onCall, gestion comptes Firebase Auth), `inviteToken` (onCall, validate/consume — inscription par token), `nextIntervenante` (onRequest GET, ajoutée Septembre 2026 — voir § dédiée ci-dessous)
│   ├── package.json     → Dépendances (firebase-admin, firebase-functions), engine node 20
│   └── .env             → Secrets des Cloud Functions (NEXT_INTERVENANTE_KEY…), non commité (functions/.gitignore dédié)
├── .gitignore           → Ignore les JSON Firebase/ (local) + init-accounts-migration.js (fichier supprimé du dépôt)
├── .github/workflows/
│   ├── sync-ical.yml
│   ├── notify-departs.yml
│   └── purge-unavailability.yml
└── README.md
```

### Architecture partagée (à suivre pour toute évolution future)

- **Fonctions utilitaires** réutilisables sur plusieurs pages → les ajouter dans **`fonctions.js`** en **export** de fonctions **pures** (sans DOM ni Firebase).
- **Classes CSS** communes à plusieurs pages → les ajouter dans **`styles.css`** plutôt que de les dupliquer dans chaque `<style>` interne.
- **Popups partagées** entre pages → générer le HTML dans **`fonctions.js`** via une fonction **`buildXxxModalHTML()`**, injecter au démarrage avec **`document.body.insertAdjacentHTML('beforeend', …)`**, utiliser des **IDs standardisés** (`shared-*`) et câbler les événements dans chaque page.
- **CSS spécifique à une seule page** → rester dans le `<style>` interne du fichier concerné.
- **Popups spécifiques à une seule page** → rester en HTML statique dans le fichier concerné.

---

## Firebase multi-organisations

Toutes les données « métier » vivent sous **`/orgs/{orgId}/`**. La **liste des organisations** (ids + libellés) est sous **`/organizations/{orgId}`** → **`{ label }`**. Les **URLs des flux iCal** par org sont sous **`/orgs/{orgId}/icalFeeds`** → tableau **`[{ url, studio }]`** (consommé par **`sync-ical.js`**). Ancienne racine (`/config`, `/reservations`, …) : **ne pas supprimer** tant que la migration n’est pas validée ; utiliser **`migrate.js`** pour copier vers **`/orgs/tesson/`**.

```
/organizations
  /{orgId}       → { label }

/superAdmin
  /credentials   → { username, pwdHash } (mot de passe Super Admin : SHA-256 hex)

/accounts (**v4.8.0** — **source unique** des comptes ; clés auto ou fixes selon script)
  /{accountId}   → { name, prenom?, pwdHash (SHA-256 hex), defaultOrg, orgs: { [orgId]: { roles: ['menage'|'admin', …] } }, pseudo?, tel?, … }
                 → Le legacy **`/orgs/{orgId}/adminConfig/accounts[]`** a été **supprimé** de Firebase en v4.8.0.

/orgs
  /tesson
    /config        → studioNames[] (N libellés, cleaners), peut être [] à la création d’org
    /icalFeeds     → [{ url, studio, locked? }] (sync iCal — v4.6.x ; **locked** = verrouillage édition URL côté **admin**)
    /reservations  → réservations Airbnb
    /assignments   → assignations
    /adminConfig     → auth, defaultOrgId, telegramEnabled, … (sans tableau comptes en RTDB depuis v4.8.0 — source **`/accounts`**)
    /lastSync        → dernière sync iCal
    /activityLog     → journal d’activité
    /cleaningReports → comptes rendus par uid réservation (détail § v4.1 + v4.3 ci-dessous)
    /procedures      → procédures ménage par studio (détail § v4.2 + v4.3 ci-dessous)
    /procedureSuggestions → suggestions d’étapes en attente de validation (v4.3)
    /unavailability     → indisponibilités par prénom (v4.5.0 — UI calendrier + compte)
    /cancelledAssignments → assignations archivées suite à une annulation voyageur (v4.11.0, par studio)
  /nade
    (même structure, dont **icalFeeds** ; remplie selon sync iCal et utilisation)
```

### `/unavailability` — indisponibilités (**v4.5.0**, traçabilité **v4.5.3**)

```
/orgs/{orgId}/unavailability/{prenom}/dates/{YYYY-MM-DD} → true   (historique, encore pris en charge)
                                                      → { "by": "Prénom ou libellé" }   (saisie actuelle)
```

- **Absent** = disponible : pas de valeur **`false`** en base ; pour annuler une indispo, le nœud date est **supprimé** (`remove`) — la traçabilité disparaît avec.
- **Rétrocompatibilité** : les entrées encore stockées comme **`true`** restent des indispos valides ; l’UI n’affiche pas de ligne **« par … »** pour ces dates. Les nouvelles écritures depuis **`compte.html`** / **`admin.html`** utilisent **`{ by: … }`** (`by` = prénom de la ménagère, prénom de l’admin connecté, ou la chaîne **`"admin"`** en mode sans authentification sur l’admin).
- **Saisie (app)** : les clés **`YYYY-MM-DD`** sont celles du **calendrier local** du navigateur (même convention que le reste du planning : jour civil local). **`compte.html`** limite la navigation mois à **± 3 ans** autour du mois courant (local) ; les **jours passés** sont en lecture seule sur le mini-calendrier.
- **Affichage (`index.html`)** : listener sur **`/orgs/{orgId}/unavailability/`** ; normalisation en mémoire : pour chaque date indispo, **`{ by: string | null }`** (le **`by`** est **`null`** si la base contenait encore **`true`**). Pastilles et modale d’info ; si **`by`** est renseigné, la modale affiche **« par … »**.
- **Calendriers indispo (`compte.html`, `admin.html`)** : cases rouges ; libellé **« par [by] »** (petit texte gris) **uniquement si** la case **« Afficher le détail (par qui) »** est cochée (**v4.5.5**, préférence **`menage_unavail_showby_v1`** — défaut décoché) **et** que la valeur a un auteur **`by`** ; pas de texte pour l’ancien format **`true`**. Colonnes **`minmax(min-content, 1fr)`** ; **`.section.section--unavail`** : pas de fond ni bordure de carte autour de cette vue (pas de barre de défilement). Côté **admin**, une seule préférence pour toute la vue (indépendante de l’intervenante sélectionnée). Le **résumé des indispos futures** (**v4.5.2**) compte uniquement les **dates**, pas le champ **`by`**.
- **Purge (`purge-unavailability.js`)** : supprime le **nœud date** entier ; compatible **`true`** et **`{ by }`** ; parcourt les orgs depuis **`/organizations`** (**v4.6.x**, avec fallback tesson/nade).
- **Purge (détail)** : compare chaque clé **`YYYY-MM-DD`** au seuil **aujourd’hui UTC − 3 ans** (chaînes **`YYYY-MM-DD`** comparées lexicographiquement). C’est **volontairement UTC** côté cron, alors que la **saisie** est **locale** : en pratique les écarts de fuseau n’affectent que les entrées proches de la frontière des 3 ans ; documenté ici pour éviter toute confusion.
- Si le nœud **`unavailability`** est **absent** pour une org, le script de purge **ignore** silencieusement cette org ; l’UI fonctionne avec un objet vide.

### `/cancelledAssignments` — archive d'assignation suite à annulation voyageur (**v4.11.0**)

```
/orgs/{orgId}/cancelledAssignments/{studioIndex}/{ancienUid} → { start, end, c1, c2, cancelledAt }
```

- **Problème traité** : quand un voyageur annule sa réservation, `sync-ical.js` supprime l'entrée sous `/reservations` (comme avant) — mais si une intervenante était assignée et qu'une **nouvelle** réservation retombe ensuite sur (à peu près) les mêmes dates, elle arrive avec un nouvel `uid` et donc **aucune** assignation ; l'admin n'avait jusqu'ici aucun moyen de savoir qui était prévue.
- **Écriture** : uniquement par **`sync-ical.js`**, au moment où il détecte l'annulation (`existing[uid]` disparu du flux iCal, `r.end >= today`), et **seulement si** l'assignation annulée avait `c1` et/ou `c2` renseigné (formats legacy `cleaner` / chaîne simple normalisés). `start`/`end` sont les dates **d'origine** de la réservation annulée (nécessaires puisque `/reservations/{uid}` est supprimé et ne les porte plus). Écriture **ciblée sur cette seule clé** — `sync-ical.js` ne réécrit jamais le nœud `/cancelledAssignments` en entier, ni le nœud `/assignments` en entier (voir point suivant), pour ne jamais entrer en conflit avec `saveAssignments()` côté navigateur (qui réécrit tout `/assignments` à chaque enregistrement d'assignation admin).
- **Nettoyage de l'orpheline** : au même moment, `sync-ical.js` supprime **`/assignments/{ancienUid}`** (suppression ciblée sur cette seule clé) — jusqu'ici cette entrée restait orpheline indéfiniment en base (bug préexistant, corrigé au passage).
- **Purge automatique** : à **chaque exécution** de `sync-ical.js` (cron horaire), toute archive dont `end` est déjà passée est supprimée (`purgeExpiredCancelledAssignments`), qu'elle ait servi ou non — pas besoin d'ouvrir l'app pour que ça se nettoie.
- **Lecture / affichage (`index.html`)** : listener sur `/orgs/{orgId}/cancelledAssignments` → `S.cancelledAssignments`. À l'ouverture de la modale **Assigner les intervenantes** pour une réservation **sans** assignation actuelle, `findCancelledAssignmentMatch(r)` cherche une archive sur le **même studio** :
  - arrivée **et** départ identiques → badge vert **« Dates identiques »** ;
  - une seule des deux dates en commun → badge orange **« Dates légèrement différentes »**, avec les deux plages affichées ;
  - aucune date en commun → rien n'est affiché.
  - En cas de chevauchement de plusieurs archives valides (rare), seule la plus récente (`cancelledAt`) est retenue — cas jugé trop rare pour être arbitré plus finement.
  - Bouton **« Réaffecter … »** : pré-remplit `Intervenante 1` / `Intervenante 2` avec les noms archivés (uniquement s'ils existent encore dans la liste des intervenantes actives) ; l'admin valide ensuite normalement via **Enregistrer**.
- **Suppression de l'archive** : dès que **n'importe quelle** assignation est enregistrée sur ce départ (l'intervenante suggérée ou une autre), l'archive correspondante est supprimée côté client (écriture ciblée sur sa seule clé) — elle ne sert qu'une fois.
- **Si aucune intervenante n'était assignée** au moment de l'annulation : rien n'est archivé, comportement inchangé.

### `/assignments` — note d’assignation (**v4.3.4**), ménage décalé (**v4.10.0**)

Sous **`/orgs/{orgId}/assignments/{uidRéservation}`**, l’objet d’assignation comporte en pratique **`c1`**, **`c2`** (ou format historique : valeur chaîne unique pour une seule intervenante), **`note`** (texte libre, ex. consigne clé), depuis la v4.3.4 **`noteBy`**, et depuis la **v4.10.0** **`menageDate`** / **`menageDateBy`** :

| Champ | Rôle |
|--------|------|
| `note` | Saisie dans la modale **Assigner les intervenantes** sur **`index.html`** (comptes admin ou mode sans auth). |
| `noteBy` | Renseigné **uniquement** si `note` est non vide après trim : prénom ou libellé d’acteur au moment de l’enregistrement (**`assignActorLabel()`** — admin connecté, ou **« Mode ouvert »** sans auth). Si la note est vide : **`noteBy: null`** (efface un ancien auteur). **Données existantes** sans `noteBy` : l’UI affiche **« l’administration »** comme source de la note. Lors d’un **M’assigner** / **Me retirer**, **`noteBy`** est **conservé** si présent (la note n’est pas modifiée par les ménagères). |
| `menageDate` | **v4.10.0** — date **`YYYY-MM-DD`** (locale) à laquelle le **ménage** doit réellement avoir lieu, quand elle diffère de la date de départ (ex. pas de réservation juste après, ou regroupement de deux ménages). `null` / absent = pas de décalage, le ménage a lieu le jour du départ (comportement historique, inchangé). Saisie dans la modale **Assigner les intervenantes** sur **`index.html`** (bouton **🧹 Décaler l’intervention de ménage**), bornée par un `<input type="date">` natif : `min` = date de départ, `max` = veille de la **prochaine arrivée** sur le studio (**`nextArrivalAfter`**) — dates au‑delà **grisées** dans le sélecteur, et **doublement vérifiées** à l’enregistrement (**`_sa()`**) pour bloquer toute date invalide qui contournerait le `max` (saisie clavier). Une date **égale** à la date de départ équivaut à « pas de décalage » (`null`). |
| `menageDateBy` | Renseigné **uniquement** si `menageDate` est défini : prénom ou libellé d’acteur (**`assignActorLabel()`**) au moment du décalage. `null` si le décalage est annulé (**`✕ Annuler le décalage`**). |

**Date effective** (`menageDate` si présent, sinon date de départ) — fonction `menageEffectiveDate(r)` dupliquée (même pattern que `getAssignment`/`getAssignmentSlots`) sur **`index.html`**, **`compte.html`** et **`admin.html`**, utilisée partout où une intervention est rattachée à un mois ou triée par date : KPIs et historique de **`compte.html`**, statistiques dashboard et **Historique des interventions** + **export Excel** de **`admin.html`** (voir détails § **index.html — Calendrier**, § **compte.html**, § **admin.html** ci-dessous). **`notify-departs.js`** ne change pas de logique de déclenchement (toujours le jour réel du départ) : seul le texte du message Telegram indique le décalage. La Cloud Function **`nextIntervenante`** sélectionne le prochain ménage d'un studio sur cette même **date effective** (pas uniquement `menageDate` du prochain départ brut — corrigé après un bug en Septembre 2026, voir § **functions/index.js**).

### Champ optionnel `sharedWith` (comptes)

Dans **`adminConfig.accounts[]`**, chaque compte peut inclure :

```json
"sharedWith": ["tesson", "nade"]
```

Signification prévue : l’intervenante intervient dans **plusieurs** organisations. **Non utilisé par l’interface actuelle** ; les nouveaux comptes créés depuis l’admin ont `sharedWith: []`. Réservé à une évolution future (pas de bouton « voir mes autres orgs » dans cette version).

### `/cleaningReports` — comptes rendus terrain (v4.1)

Sous **`/orgs/{orgId}/cleaningReports/{uidRéservation}`** (même `uid` que dans les réservations / assignations) :

| Champ | Rôle |
|--------|------|
| `comment` | Texte **commun** au départ (commentaire) ; visible et modifiable par toutes les intervenantes assignées ; dernière sauvegarde gagne. |
| `order` | Texte **commun** (commande produits / matériel), mêmes règles. |
| `assignSig` | Empreinte JSON de la paire `[intervenante1, intervenante2]` pour invalider les données si l’assignation ne correspond plus. |
| `hours/{Prénom}` | `{ h, m }` — **durée personnelle** ; seule la personne concernée voit et modifie ses heures dans l’app. |
| `stepFeedback/{stepId}/checked` | **v4.3** — booléen ; coches **« Fait »** sur la procédure pour ce départ, **partagées** entre les deux intervenantes assignées (temps réel). Conservé lors des changements d’assignation (comme les heures restent filtrées par prénom). |

**Comportement** : si une **deuxième** intervenante est ajoutée sur le même départ, les champs communs, les **stepFeedback** et les heures des personnes **toujours** assignées sont **conservés** ; seules les heures des personnes **retirées** du départ sont supprimées. Si la réservation disparaît (sync iCal), l’entrée correspondante est purgée côté client (**stepFeedback** inclus). Les **règles Realtime Database** doivent autoriser la lecture/écriture sur ce chemin (comme pour `assignments` / `reservations` selon votre config).

### `/procedures` — préparation studio (v4.2, édition admin ; consultation & notes v4.3)

Sous **`/orgs/{orgId}/procedures/{studioIndex}/`** (`studioIndex` : `0`, `1`, … aligné sur les noms de studios dans `config`) :

| Emplacement | Rôle |
|-------------|------|
| `steps/{stepId}` | Objet étape : `id`, `order`, `shortDesc`, `longDesc`, `photoUrl` (URL Firebase Storage après upload). **v4.5.4 — traçabilité** : `createdBy`, `createdAt` (chaîne **`YYYY-MM-DD`**, date locale), `updatedBy`, `updatedAt` (idem) — remplis à la création / lors d’une modification de texte ou de photo ; **pas** lors du réordonnancement **▲▼**. Données absentes en base : affichage **« — »** sans erreur. |
| `steps/{stepId}/ratings/{Prénom}` | **v4.3** — entier **1**, **2** ou **3** : note personnelle et **persistante** par intervenante (survit à la fin de la réservation). Moyenne affichée dans l’admin (demi-étoiles, arrondi `Math.round(avg*2)/2`). |

**Firebase Storage** (SDK modulaire v10 dans `admin.html` et **index.html** pour les suggestions) : fichiers JPEG **`orgs/{orgId}/procedures/{studioIndex}/{stepId}.jpg`**. Compression navigateur avant envoi (largeur max **640 px**, qualité **~0,48**).

**Interface admin** : la zone procédures s’ouvre via le menu latéral (burger), entrée **Procédure** (libellé court ; le titre de page reste « Procédures & préparation studio »). Pas d’onglets en tête de page. Hashes d’URL possibles : **`#procedures`**, **`#procedures-section`** (ancien lien). À la fermeture du menu, le focus repasse sur le burger (accessibilité). Voir § **admin.html** ci-dessous pour le détail des vues.

**Comportement UI (procédures)** :
- **Nouvelle étape** (`+ Ajouter une étape`) : insérée **en haut** de la liste du studio (les plus récentes en premier dans l’affichage).
- **Ordre** : boutons **▲ / ▼** sur **tous** les écrans (pas de glisser-déposer).
- **Photo** : une seule zone cliquable (aperçu ou icône dans le cadre) ; remplacement avec **modale intégrée** (pas de `window.confirm` du navigateur).
- **Copier** : duplique **description courte et détails** vers un autre studio ; **pas de photo** (`photoUrl` vide) — la modale l’indique et le toast de succès le rappelle (**v4.3.2**) ; ajouter une image sur la nouvelle étape au besoin. Le menu **Studio** reste sur le studio en cours d’édition. **v4.5.4 (affinement)** : si l’étape source a **`createdBy`** / **`createdAt`**, ils sont **recopiés** sur la nouvelle étape ; **`updatedBy`** / **`updatedAt`** sont toujours renseignés (**`adminActor()`**, date locale) pour tracer **qui a copié**. Si l’étape source n’a **pas** de **`createdBy`** (ancienne donnée), ces champs ne sont **pas** écrits (affichage **« — »** pour la création).
- **Remplacer la photo** : enregistrement sur le chemin `…/procedures/{studio}/{stepId}.jpg` de l’étape concernée.
- **Suppression** : modale intégrée ; retrait de l’étape en base (y compris les **ratings** de l’étape), suppression du fichier image procédure, et **nettoyage multi-chemin** de tous les `cleaningReports/*/stepFeedback/{stepId}` pour cette étape.
- **Suggestions (v4.3)** : en tête de liste par studio, cartes **orange**. Métadonnées dans **`procedureSuggestions/`** ; **même fichier Storage que les étapes** : **`orgs/{orgId}/procedures/{studio}/{suggestionId}.jpg`**. **Valider** : l’étape est créée avec **`id` = `suggestionId`** (pas de nouveau `push`) pour garder le même chemin JPEG ; **`photoUrl`** repris depuis la suggestion ; suppression du nœud **`procedureSuggestions`**. **v4.5.4** : pour une **nouvelle** étape issue de suggestion, **`createdBy`** / **`createdAt`** reprennent **`suggestedBy`** et la date locale dérivée du timestamp **`createdAt`** de la suggestion ; pas de **`updatedBy` / `updatedAt`** à la validation. **Supprimer** : RTDB + `deleteObject` sur ce même chemin si besoin. **Héritage** : **`stepId`** → **`update`** puis suppression suggestion ; refus → **`procedureRemoveStepCompletely`** + suggestion.
- **Moyenne des notes** : sous le bouton corbeille, trois étoiles non cliquables (demi-étoiles, gris si aucune note).
- **Traçabilité des étapes (v4.5.4)** : texte **création / modification** (9px, italique, `#bbb`) affiché dans la **colonne centrale** de la ligne d’étape (**`.proc-step-body`**), **sous le textarea** des détails (`longDesc`) — pas dans la colonne photo, pour utiliser toute la largeur du bloc texte.
- **Liste des étapes** : lorsque le studio affiché ne change pas, le rendu des lignes d’étapes reste **incrémental** (mise à jour des champs sans recréer les vignettes photo) pour éviter de **recharger** les images à chaque enregistrement des descriptions. Les **suggestions** (encadré orange) sont dans un bloc **à part** : leur **HTML** n’est régénéré que lorsque les données des suggestions affichées changent (signature), pas à chaque mise à jour des étapes officielles.

**Affichage côté calendrier** (`index.html`, **v4.3+**) : **uniquement** pour une **intervenante connectée** (compte ménage, auth activée) **déjà assignée** au départ. La modale **Mon intervention** comporte un second onglet **Procédure** : liste des étapes du studio, case **Fait** (temps réel via un seul `onValue` sur `stepFeedback`), étoiles 1–3 (persistantes, clic sur la note active la retire ; pas de bloc d’aide textuel sur la signification des notes — interface allégée **v4.3.2**). **v4.5.4** : à droite des étoiles, ligne de traçabilité (**création / modification**, même libellés que l’admin, style 9px italique `#bbb`). **Indicateur suggestions en attente** : à **gauche** du bouton **+**, visible seulement si la ménagère a au moins une entrée dans **`procedureSuggestions`** pour le **studio du départ** (`studioIndex` + `suggestedBy` = prénom connecté) — **`onValue`** sur **`/orgs/{orgId}/procedureSuggestions`** à l’**ouverture** de la modale (comme **`stepFeedback`**), désabonnement à la **fermeture** ; icône SVG **flèche circulaire** orange **`#F59E0B`** (~36px), **rotation continue** (~1,5s, linear), **nombre** au centre, **tooltip** du type *« N suggestion(s) en cours de validation »*. Bouton **+** : sous-modale **suggérer une étape** (photo optionnelle, même compression que l’admin) avec **état « Envoi en cours… »** (champs et boutons désactivés, message d’attente, anti double-clic) et toast court **« Suggestion envoyée. »** après succès. **Pas** d’onglet procédure si la ménagère n’est pas assignée ; en **mode sans auth** (vue admin sur le calendrier), comportement inchangé — pas d’onglet procédure.

### `/procedureSuggestions` — file d’attente (v4.3)

Sous **`/orgs/{orgId}/procedureSuggestions/{suggestionId}`** :

| Champ | Rôle |
|--------|------|
| `studioIndex` | `0` ou `1` (studio cible). |
| `shortDesc` | Description courte. |
| `longDesc` | Détails (peut être vide). |
| `photoUrl` | URL après upload, ou chaîne vide. |
| `suggestedBy` | Prénom (compte). |
| `createdAt` | Horodatage ms. |

**Storage** : **`orgs/{orgId}/procedures/{studioIndex}/{suggestionId}.jpg`** — identique aux photos d’étapes admin (`{stepId}.jpg`), l’id de suggestion devient l’id d’étape à la validation.

**Lecture côté calendrier** : lorsque la modale **Mon intervention** (intervenante assignée) est ouverte, **`index.html`** s’abonne aussi à **`/orgs/{orgId}/procedureSuggestions`** pour alimenter l’**indicateur** de suggestions en attente (voir § **Affichage côté calendrier** ci-dessus) ; l’abonnement est retiré à la fermeture de la modale.

**Héritage** : anciennes entrées avec **`stepId`** + brouillon sous **`procedures/`** — encore gérées à la validation / au refus (voir comportement admin ci-dessus).

#### Rétrospective — pourquoi la validation cassait, et comment c’est réglé (v4.3.1)

À garder en tête pour toute évolution future (chemins Storage, `getBytes`, etc.) :

1. **Échec principal au début** : après un **`push()`** sur **`steps`**, la nouvelle étape avait un **`stepId` différent** du **`suggestionId`**. Pour « garder » la photo, le code faisait **`getBytes`** sur le fichier de la suggestion puis **`uploadBytes`** vers **`…/procedures/{studio}/{nouveauStepId}.jpg`**. Dès que cette chaîne échouait (souvent : **CORS** ou accès Storage depuis le navigateur, règles, token, réseau), **toute** la validation tombait — y compris la création de l’étape en texte. D’où la première stabilisation : valider **sans** recopie de fichier (étape créée, photo ignorée).

2. **Pourquoi des dossiers Storage à part** : tant que l’id du fichier (`suggestionId`) **n’est pas** l’id de l’étape (`stepId` issu d’un autre `push`), on ne peut pas utiliser **exactement** le même chemin que l’admin (`…/{studio}/{stepId}.jpg`) **sans** renommer ou recopier. D’où des essais avec des racines ou sous-dossiers dédiés (`procedureSuggestions/`, puis `…/suggest/`), ce qui fonctionnait mais multipliait les conventions.

3. **Modèle actuel (celui qui marche avec photo)** : le calendrier upload le JPEG sous **`orgs/{orgId}/procedures/{studio}/{suggestionId}.jpg`**, **identique** à une photo d’étape admin. À la **validation**, on **ne crée pas** l’étape avec un nouveau `push()` : on écrit **`procedures/{studio}/steps/{suggestionId}`** avec **`id = suggestionId`**, on recopie **`photoUrl`** depuis la suggestion, puis on supprime **`procedureSuggestions/{suggestionId}`**. Le fichier Storage **reste au même endroit** ; pas de **`getBytes`**, pas de second upload, pas de suppression du JPG à la validation. **Refus** : suppression RTDB + **`deleteObject`** sur ce même chemin (comme pour une étape sans valider).

4. **Données anciennes** : les images déjà enregistrées sous d’**anciens** chemins (ex. racines **`procedureSuggestions/`** ou **`…/suggest/`** d’essais intermédiaires) **ne sont pas migrées** par l’app ; l’URL en base peut encore pointer vers ces fichiers jusqu’à nettoyage manuel dans la console Firebase Storage si besoin.

**Règles** : l’app utilise une auth « maison » (pas Firebase Auth côté client) ; les règles RTDB / Storage doivent rester cohérentes avec ce modèle (voir commentaire en tête du script dans `admin.html` et § **Sécurité v4.3.0** ci-dessous).

---

## Migration depuis la racine

1. Sauvegarder / exporter Firebase si besoin.
2. Avec la variable d’environnement **`FIREBASE_SERVICE_ACCOUNT`** (JSON du compte de service, comme pour les Actions) :
   ```bash
   node migrate.js
   ```
3. Lire le **résumé console** (chaque clé : copié / absent / erreur).
4. Tester l’app en choisissant l’org **tesson** sur le calendrier.
5. **Ne supprimer la racine** (`/config`, `/reservations`, …) qu’après validation manuelle.

---

## Ajouter une nouvelle organisation

1. **Super Admin** (`superadmin.html`) : vue **Organisations** — **+ Créer une organisation** (slug + libellé) écrit **`/organizations/{orgId}`**, initialise **`/orgs/{orgId}/config`** et **`/orgs/{orgId}/adminConfig`**, ou bien créer les nœuds équivalents à la main dans Firebase.
2. **Flux iCal** : renseigner **`/orgs/{orgId}/icalFeeds`** avec un tableau **`[{ url, studio }, …]`** (script **`init-ical-feeds.js`** pour les orgs existantes en one-shot, ou édition console).
3. **Admin** : l’option « Org. par défaut » liste les orgs depuis **`/organizations`** ; fixer **`defaultOrgId`** si besoin.
4. **Comptes** : créer les comptes dans l’**admin** de l’org ou via le **Super Admin** (panneau comptes de la vue **Organisations**) ; en **v4.7.0**, viser aussi une entrée cohérente sous **`/accounts`** (ou exécuter **`patch-legacy-accounts.js`** après création globale) pour que connexion **`index.html`** et **`compte.html`** restent alignés.

---

## Fonctionnalités

### index.html — Calendrier

**Organisation**
- **v4.7.0** — Premier accès (pas de `menage_org_v1` dans `localStorage`) : l’app initialise **`menage_org_v1`** à la **première organisation** renvoyée par **`/organizations`** (ou **`tesson`** en secours), puis charge l’app **sans** afficher l’écran **Organisation d’abord** ; l’écran **`#org-first-screen`** et les fonctions **`showOrgFirst` / `confirmOrgFirst`** restent dans le code pour d’éventuels flux manuels mais ne sont **plus** invoqués au démarrage.
- **Topbar** (**v4.6.3**) : sur les écrans **Organisation**, **Connexion** et **Organisation non configurée**, le titre affiche **Accueil** et le sous-titre studios (**`#topbar-sub`**) est vide ; après **`showApp()`**, titre **Planning Ménage** et sous-titre = noms des studios. Le texte de **synchronisation** (à droite) est un **lien** vers **`superadmin.html`**.
- **Pastilles orange titre** (**v4.6.3**) : à côté du titre après **`showApp()`**, **`#pending-suggestions-pip`** signale encore les suggestions procédure en attente pour **admin** ou **sans auth**. **v4.9.10** : la **même** pastille (**`paintSuggestionsPip`**) signale aussi l’absence sur le **mois civil actuel** d’au moins une réservation avec **nombre de voyageurs valide** (1–8) dans **`assignments`** — mis à jour sur **`assignments`** / **`reservations`** et **`procedureSuggestions`**.
- Connexion (**v4.7.0**) : **Organisation** en premier (**`#login-org`**, **`onLoginOrgChange`** → mise à jour **`menage_org_v1`** + **`sessionStorage`** **`menage_org_change_gate`** + **rechargement** pour attacher Firebase à la bonne org). **Nom** : **`<select id="login-name">`** (libellé **Nom** au-dessus) ; à l’affichage du login, **`showLogin()`** appelle **`get(ref(db,'accounts'))`**, parcourt les lignes, ajoute chaque libellé non vide **`String(row.name).trim() || String(row.prenom).trim()`** dans un **`Set`**, trie en **`fr`**, puis injecte des **`<option value="…">`** après la ligne **`-`** (`value` vide). Mot de passe : **`#login-pwd`**, envoi **`doLogin()`** — d’abord candidats **`/accounts`** dont **`name`** ou **`prenom`** égale la valeur du select et **`pwdHash`** (SHA-256 hex du mot de passe saisi), sinon compte legacy **`adminConfig.accounts`** avec **`hashSimple`**. Tant que le select ne liste que **`/accounts`**, un intervenant **uniquement** legacy sans entrée **`/accounts`** correspondante **n’apparaît pas** dans le menu (aligner avec **`patch-legacy-accounts.js`** ou faire évoluer le remplissage du select).
- Clé locale : **`menage_org_v1`** (id technique : `tesson`, `nade`, …).
- Toutes les lectures / écritures Firebase sont préfixées par **`/orgs/{orgId}/`**.
- Si l’utilisateur change d’organisation sur l’écran de connexion, la page **se recharge** après mise à jour du stockage, pour rebrancher Firebase sur la bonne org (évite liste de prénoms / données d’une autre org). Pendant ce reload, un écran plein **« Changement d’organisation »** (sessionStorage `menage_org_change_gate`) évite l’éclair du calendrier ; **`#main-app`** reste masqué dans le HTML jusqu’à **`showApp()`**.
- **Aucun compte** dans `adminConfig` pour cette org : écran **Organisation non configurée** avec liens vers **`admin.html`** et bouton **Changer d’organisation** (efface `menage_org_v1` + recharge). Le chargement attend aussi **`adminConfig`** avant de décider auth / écran.
- **Auth désactivée** (`authEnabled: false`) : badge **Admin** (lien **`admin.html`**) et bouton **Accueil** (efface `menage_org_v1` + `menage_session_v1` + recharge) pour revenir au choix d’organisation ; le bouton **Déco.** reste masqué en mode ouvert.

**Authentification** (par org)
- Case à cocher **« Activer l’authentification »** dans l’admin de **l’org concernée** ; session **`menage_session_v1`** globale (prénom), combinée à **`menage_org_v1`** pour savoir quelle base lire.
- Badge en-tête : **lien** vers **`admin.html`** si rôle 👑 ou mode sans auth (**Admin**) ; **bouton** prénom (style discret) vers **`compte.html`** si compte ménage sans rôle admin (**v4.4.0** : tableau de bord + mot de passe sur page dédiée, plus de modale « Mon compte »). Pour tester **`admin.html`** ou **`compte.html`** en local, le serveur statique doit rester actif (ex. `python -m http.server 5173`) : le calendrier peut sembler vivant via Firebase alors qu’une navigation vers une autre page locale échoue si le serveur est arrêté.

**Calendrier**
- Affichage **S1 / S2** inchangé (noms de studios viennent de `/orgs/{orgId}/config`).
- **Départs** : si l’assignation a une **`note`** non vide (après trim), le bloc départ affiche un **point bleu pulsant** après le libellé (ex. `Départ S1` + point) — visible par tous (admin et ménagères).
- **Comptes rendus (rôle ménage, départ où l’on est assignée)** : modale avec onglets **Mon intervention** et **Procédure** (v4.3) — durée personnelle (heures + minutes), champs **communs** commande / commentaire, enregistrement dans **`cleaningReports`** ; onglet **Procédure** : étapes du studio, coches **Fait** (**`stepFeedback`**, temps réel), notes 1–3 persistantes (**`ratings/{Prénom}`**), suggestion d’étape (**+**), **compteur de suggestions en attente** (listener **`procedureSuggestions`**, voir § **`/procedures`**) ; **v4.3.4** : si une **note d’assignation** existe, **3ᵉ onglet** (orange, largeur réduite — libellé = **point bleu pulsant**, info optionnelle) : texte **en lecture seule** (« Note de [noteBy ou l’administration] »). Onglet par défaut : **Mon intervention**. Si non assignée, pop-up **M’assigner** uniquement (pas d’onglet procédure) ; **v4.3.4** : si une note existe, encart discret **lecture seule** sous les dates, avant les boutons (point pulsant en haut à droite du cadre). Croix de fermeture en haut à droite ; fermeture automatique après **Enregistrer** sur l’onglet intervention.
- **Badge** du prénom sous le départ : **contour noir** si des heures ont été enregistrées pour cette personne sur ce départ.
- **Indisponibilités (v4.5.0)** : troisième bouton **Indispo** dans la carte filtres (**Arrivées** / **Départs** / **Indispo**), état **`S.showUnavailability`** (désactivé par défaut) ; actif en rouge **`#E24B4A`**. Listener **`/orgs/{orgId}/unavailability/`** → **`S.unavailability`** normalisé (**`dates`** → **`{ by }`**, rétrocompat **`true`**). **Pastilles** en haut à droite de chaque case jour si **Indispo** est actif : **indépendant** de **`filterType`** (y compris si ni arrivées ni départs) ; périmètre = ménagère du **filtre prénom** si sélectionnée, sinon toutes les **`menage`**. Pastille : couleur **`cleanerColor`**, initiales blanches, barre oblique (indispo) ; **contour intérieur** animé ( **`box-shadow` inset** couleur bordure indispo **`#e8a8a8`**, pulsation d’opacité ~2s, ease-in-out) ; clic → modale lecture seule (**`stopPropagation`**) avec **« par … »** si traçabilité présente (**v4.5.3**). Clés jour = **date locale** **`YYYY-MM-DD`**.
- **Conflit assignation × indispo (v4.9.10)** : si **`c1`** ou **`c2`** est assignée sur un **départ ce jour‑là** (**`getCheckouts`** + même filtre **`filterCleaner`** que l’affichage des lignes départ) et que cette même personne a une entrée **indispo** (**`unavailLocalPresent`**) pour la **date locale** du jour, la **case jour** (**`.day-cell`**) prend la classe **`day-cell--assign-indispo-warn`** (bordure rouge **`#E24B4A`**, survol titre explicatif) — **sans** masquer ou modifier les autres affichages. **Affichée même si le bouton filtres « Indispo » est désactivé**.
- **Ménage décalé (v4.10.0, borne assouplie en v4.11.1)** : dans la modale **Assigner les intervenantes**, section **Ménage** — bouton **🧹 Décaler l’intervention de ménage** / **🧹 Modifier le décalage** ouvrant un panneau avec un sélecteur de date (`min` = départ, `max` = **jour de la prochaine arrivée inclus** sur le studio — les arrivées ayant lieu à 16h00, le ménage peut être décalé jusqu'à ce jour-là, dates au-delà grisées nativement) et un bouton **✕ Annuler le décalage**. Si la date choisie tombe exactement le jour de la prochaine arrivée, un avertissement rouge apparaît sous le champ (**`#mmd-arrival-warn`**, géré par **`window._checkMenageArrivalWarn`**) : « Ce jour-là, le ménage devra être terminé avant 16h00 ». Écrit **`menageDate`** / **`menageDateBy`** sous l’assignation (voir § **`/assignments`**). **Affichage calendrier** : le jour du **départ**, si un décalage existe, les noms d’intervenantes et le point de note sont masqués sur le bloc départ (remplacés par une pastille 🧹) et le bloc prend la classe **`checkout--decaled`** (fond ocre) ; sur le **jour du ménage décalé**, un bloc dédié **`.resa-block.menage`** (« 🧹 Ménage S… », fond bleu clair) affiche les mêmes badges d’intervenantes, filtré comme les autres blocs par **`S.filterCleaner`**. **Légende** : entrée **« 🧹 Ménage décalé »**. **Conflit assignation × indispo** : ignoré sur le jour de départ si un décalage existe (**`departDayHasAssignIndispoConflict`**), vérifié à la place sur le jour du ménage décalé (**`getMenageDecalsForDay`**). Modale (vue ménagère et admin) : ligne **« 🧹 Ménage prévu le … »** sous les dates si un décalage est actif. **Garde-fou** : à l’enregistrement (**`_sa()`**), toute date de ménage tombant **après** la prochaine arrivée est refusée (toast d’erreur, rien n’est écrit) — même si elle a contourné le `max` du sélecteur (saisie clavier) ; l’égalité (jour de l’arrivée) est autorisée depuis v4.11.1. Fonctions ajoutées : **`getAssignment`** (champs **`menageDate`**/**`menageDateBy`**), **`rawAssignmentObj`** (fusion préservant tous les champs existants — **`voyageurs`** inclus — lors d’un **M’assigner**/**Me retirer**/assignation admin), **`getMenageDecalsForDay`**, **`fmtShortDate`**, **`nextArrivalAfter`**, **`window._toggleMenageDecal`**, **`window._clearMenageDecal`**, **`window._checkMenageArrivalWarn`** (v4.11.1).

### compte.html — Espace intervenante

- **Accès** : session **`menage_session_v1`** (prénom) + org **`menage_org_v1`** ; sinon redirection vers **`index.html`**. Comptes **admin** : redirection vers **`index.html`** (page réservée aux intervenantes sans rôle admin). **v4.7.0** : le déverrouillage et le **changement de mot de passe** sur cette page s’appuient encore sur **`adminConfig.accounts`** (legacy) : un utilisateur **uniquement** présent dans **`/accounts`** sans ligne legacy correspondante peut être **redirigé** ou ne pas voir le formulaire MDP tant que le legacy n’est pas aligné (ex. script **`patch-legacy-accounts.js`**).
- **Topbar** : prénom, indicateur sync, **Retour** vers **`index.html`** (session conservée) ; pas de bouton déconnexion (déco sur le calendrier).
- **Menu burger** : **Dashboard** (défaut), **Compte**, **Indisponibilités** (**v4.5.0**) ; hashes **`#dashboard`**, **`#compte`**, **`#indisponibilites`**.
- **Dashboard** : mois (← / libellé / → comme l’admin), KPIs **Interventions ce mois** (une réservation = une intervention si assignée en **c1** ou **c2**), **Prochaine intervention** (**v4.10.0** — renommé depuis **Prochain départ** ; mêmes libellés que le KPI calendrier *sans intervenante* : **Aujourd’hui**, **Demain**, **J-*n***, **Aucun**), **Heures totales ce mois** (somme **`cleaningReports`** pour ce prénom uniquement si **`assignSig`** correspond à l’assignation actuelle — comme **`cleaningReportViewFor`** sur **`index.html`**). **v4.10.0** : les trois KPIs et le tableau d’historique se basent sur la **date effective** (**`menageEffectiveDate`** — date de ménage décalée si elle existe, sinon date de départ) plutôt que sur la date de départ brute, pour qu’une intervention décalée compte sur le **mois où le ménage a réellement lieu**. Tableau d’historique du mois : colonne **« Date ménage »** (**jj/mm/aa**, date effective), studio **S1** / **S2**, heures ou **Non renseigné**, trié par date effective décroissante.
- **Vue Compte** : changement de mot de passe (même règles qu’avant sur **`index.html`**, écriture **`adminConfig`**, entrée journal **`activityLog`**).
- **Vue Indisponibilités (v4.5.0)** : mois **découplé** du Dashboard ; navigation bornée **± 3 ans** (local) avec boutons **←** / **→** grisés aux limites. Calendrier mensuel : jours hors mois et passés non modifiables ; passés avec indispo en fond rouge pâle (lecture seule) ; **aujourd’hui et futur** : bascule **`set` / `remove`** sur **`…/unavailability/{prénom}/dates/{YYYY-MM-DD}`** — écriture **`{ by: prénom ménagère }`** (**v4.5.3**), rétrocompat lecture **`true`**. **Optimistic UI** + **toast + rollback** si erreur Firebase. Listener **`onValue`** sur **`dates`**. **v4.5.2** : sous la note d’aide, ligne **« Vous avez X … à venir »** si **X ≥ 1**. **v4.5.5** : entre la note d’aide et ce compteur, case **« Afficher le détail (par qui) »** (**`menage_unavail_showby_v1`**, défaut décochée) ; **« par [by] »** dans les cases rouges seulement si cochée ; **`.section.section--unavail`** sans fond ni bordure (grille peut s’élargir, pas de scroll forcé).

### admin.html — Back-office

- La **note** sur une réservation (champ **Note** de la modale d’assignation) est saisie depuis **`index.html`** (pas depuis une vue dédiée de l’admin). **`noteBy`** est enregistré côté **`index.html`** lors de l’enregistrement admin — voir § **`/assignments`**.
- **Sans** `menage_org_v1` valide : **redirection vers `index.html`**.
- Toutes les opérations Firebase sous **`/orgs/{orgId}/`** pour l’org choisie sur le calendrier.
- **Topbar** : titre **Administration** et **nom de l’organisation** uniquement (sans suffixe « Planning Ménage ») ; **menu burger** à gauche ; retour **focus** sur le burger à la fermeture du tiroir (accessibilité).
- **Navigation latérale** (ordre du haut vers le bas) — une **vue pleine page** par entrée, sans sous-menus :
  1. **Dashboard** — statistiques du mois, **export Excel** (aperçu optionnel), **historique des interventions**, bouton **Se déconnecter**.
  2. **Procédure** — **Procédures & préparation studio** (étapes par studio, photos Storage + texte RTDB, suggestions orange en tête de liste, moyenne des notes par étape ; **v4.5.4** : traçabilité affichée sous les champs texte de chaque étape, copie d’étape avec report / mise à jour des métadonnées), voir § `/procedures` et `/procedureSuggestions` ci-dessus. Halo animé (**`nav-pending-pulse`**) sur le lien menu **« Procédure »** lorsqu’il existe au moins une entrée **`procedureSuggestions`** pour l’org (**`paintProcedureSuggestionsNav`**).
  3. **Comptes** — authentification, **Org. par défaut**, Telegram, liste des comptes, **journal d’activité**.
  4. **Organisation** — **Studios** (noms affichés S1 / S2 sur le calendrier) ; **v4.9.9** : **`adminPersistedStudioCount`** (taille **`config/studioNames`** côté Firebase) — **« Demande de suppression »** **`disabled`** + style grisé pour les studios **non encore enregistrés** (indices **≥** compteur jusqu’à **Enregistrer**) ; **+ Ajouter un studio** : plusieurs ajouts **en local** avant sauvegarde (liste construite depuis les champs + **`A.studioNames`**, sans **`get`** serveur à chaque clic).
  5. **Légende** — **Légende & synchronisation** (points du calendrier, rôles 🧹 / 👑, sync, version affichée en bas).
  6. **Indisponibilités** (**v4.5.1**, résumé **v4.5.2**, traçabilité **v4.5.3**) — liste déroulante des comptes **`menage: true`**, calendrier mensuel aligné sur **`compte.html`** (navigation **± 3 ans** locale, mêmes styles / contraintes / chemin Firebase **`unavailability/{prenom}/dates/{YYYY-MM-DD}`**) ; **`onValue`** sur le nœud **`dates`** de la personne sélectionnée, rebond lors du changement d’intervenante. **Écriture** : **`{ by: prénom admin }`** ou **`"admin"`** si auth désactivée (**v4.5.3**). **v4.5.2** : en bas de la vue, **résumé global** (indépendant de la liste déroulante) : toutes les ménagères ayant au moins une indispo **à venir** (date **≥** aujourd’hui, local), tri décroissant par nombre de jours, libellé du type **« Prénom — N … à venir »** avec couleur **`cleanerColor`** ; données issues d’un **`onValue`** sur **`/orgs/{orgId}/unavailability/`** (normalisation **`dates`**, comme **`index.html`**). **v4.5.5** : entre la note d’aide et ce résumé, case **« Afficher le détail (par qui) »** (préférence **`menage_unavail_showby_v1`** partagée avec **`compte.html`**, un seul réglage pour toute la vue) ; **« par [by] »** dans les cases rouges si cochée ; **`.section.section--unavail`** comme sur **`compte.html`**.
  7. **Résa** (**v4.9.2**, UX **v4.9.9**, alertes **v4.9.10**) — réservations du mois (même périmètre que le planning) : tableau **Arrivée / Nuits / Studio / Voyageurs** ; **v4.9.9** : en-tête **« 📅 Résa »** sur une ligne avec le sélecteur de mois (libellé **mois + année** sur le bouton central) ; **filtre d’affichage par studio** (icône à côté de la colonne **Studio** : cases à cocher, toutes cochées par défaut, **`sessionStorage`** par org **`menage_admin_resa_studio_hidden_v1__{orgId}`**) ; enregistrement **voyageurs** via **`data-resa-uid`** sur la ligne (compatible lignes masquées). **v4.9.10** : **halos menu** (**`nav-pending-pulse`**) — lien **« Réservations »** si au moins une réservation du **mois civil actuel** (date du navigateur) chevauche un départ sans **voyageurs** valides (**`adminResaVoyageursCurrent`**, 1–8) ; halo sur la **colonne Arrivée** uniquement (**`admin-resa-pending-voyageurs`**) lorsque le **mois affiché** dans cette vue est le **mois civil actuel** et que la ligne n’a pas de voyageurs renseignés — **sans** halo sur le **select Voyageurs**.
- **Hashes d’URL** (optionnels) : **`#dashboard`** (équivalent page d’accueil admin), **`#procedures`**, **`#comptes`**, **`#organisation`**, **`#legend`**, **`#indisponibilites`**, **`#reservations`** ; **`#general`** est encore accepté et équivalent à **`#dashboard`** ; sans hash, la vue par défaut est le **Dashboard**.
- Rubrique **Comptes** : une ligne par réglage — **authentification** et **Notifications Telegram** sont des **cases à cocher** (même style), avec texte d’aide ; **Org. par défaut** avec liste déroulante dessous. **`telegramEnabled`** dans **`adminConfig`** : si désactivé pour une org, **`sync-ical.js`** et **`notify-departs.js`** n’envoient **pas** de messages Telegram pour cette org (Firebase reste mis à jour pour la sync iCal).
- **Modale « Nouveau compte »** : les champs **Prénom**, **Nom** et **Email** ont une **bordure orange** pour signaler qu’ils servent à la **détection de doublon** dans **`/accounts`** global ; en cas de doublon, une **modale intégrée** propose d’**associer** le compte existant à l’org (plus de **`confirm()`** navigateur).
- La signification des icônes **🧹** (ménage) et **👑** (admin) est rappelée dans la vue **Légende** (texte du type « Comptes (rubrique Comptes du menu) » pour renvoyer vers la bonne vue).
- **Org. par défaut** : enregistré dans **`adminConfig.defaultOrgId`** (pré-sélection sur le login).
- **Historique des interventions** : tableau avec date courte **jj/mm/aa**, studio **S1** / **S2**, intervenantes, et colonne **Heures** (somme des durées saisies pour la ligne, vide si aucune) ; mise à jour si **`cleaningReports`** change. **v4.10.0** : filtre « déjà passé », regroupement par mois et tri/affichage de la date basés sur la **date effective** (**`menageEffectiveDate`** — voir § **`/assignments`**) plutôt que la date de départ — une intervention décalée n’apparaît dans l’historique qu’une fois le ménage réellement passé, et est classée dans le mois où il a eu lieu. Libellé de groupe **« … intervention(s) »** (au lieu de **« … départ(s) »**).
- **Export Excel** — feuille **Détail interventions** : colonnes dans l’ordre **Date ménage** (**v4.10.0** — renommée depuis **Date départ**, valeur = date effective), **Studio**, **Intervenante 1**, **Intervenante 2**, **Intervenante 1 durée**, **Intervenante 2 durée**, **Commande**, **Commentaire** (durées au format Excel `[h]:mm`, tri par date effective). Feuille **Récap par intervenante** : colonne **Total heures** (somme sur la période exportée, même format). **v4.10.0** : le filtre du mois sélectionné (**`exportSelected`**) et le filtre « historique complet = déjà passé » (**`exportAll`**) utilisent également la date effective, comme les statistiques du dashboard (**`renderStats`** — cartes **Total** / **Assignés** / **Manquants** + compteur par intervenante, mois basé sur la date effective).

### sync-ical.js

- Construit la liste des orgs via **`loadOrgSync(token)`** : lecture **`/organizations`**, puis pour chaque id lecture **`/orgs/{orgId}/icalFeeds`** → tableau **`[{ url, studio }]`** (normalisé en tableau côté script).
- Si une org n’a **aucune** URL valide dans **`icalFeeds`**, la sync pour cette org est **ignorée** (aucune écriture réservations / lastSync pour elle).
- Écrit sous **`/orgs/{orgId}/reservations`** et **`/orgs/{orgId}/lastSync`**.
- Notifications Telegram : préfixe avec le **libellé** de l’organisation ; **désactivables par org** via **`adminConfig.telegramEnabled`** (défaut : activé si absent).

### notify-departs.js

- Parcourt les orgs renvoyées par **`loadOrgs(token)`** (lecture **`/organizations`**, tri par libellé ; **fallback** tesson/nade si erreur ou liste vide).
- Lit **`/orgs/{orgId}/reservations`**, **`assignments`**, **`config`**, **`adminConfig`** (pour **`telegramEnabled`**).
- Un message Telegram par départ du jour, avec le **libellé org** dans le titre (sauf si Telegram est désactivé pour cette org).
- **Ménage décalé (v4.10.0)** : le **déclenchement** reste inchangé (toujours le jour réel du départ, `r.end === today`) — seul le **texte** du message change si l’assignation porte une **`menageDate`** différente de la date de départ : la ligne intervenante affiche **« 🧹 Intervenante : Prénom (décalé au jj/mm/aaaa) »** au lieu de **« 🧹 Intervenante : Prénom »**.

### purge-unavailability.js (**v4.4.0**, orgs dynamiques **v4.6.x**)

- Parcourt les orgs renvoyées par **`loadOrgs(token)`** (même logique que **`notify-departs.js`** : **`/organizations`** + fallback tesson/nade).
- Lit **`/orgs/{orgId}/unavailability`** ; si le nœud est absent, **aucune** action pour cette org.
- Supprime les entrées **`…/unavailability/{prenom}/dates/{YYYY-MM-DD}`** dont la date est **strictement &lt;** (aujourd’hui **UTC** − 3 ans). Secret **`FIREBASE_SERVICE_ACCOUNT`** uniquement.
- Workflow : **`.github/workflows/purge-unavailability.yml`** — planification **1er de chaque mois à 3h00 UTC**, Node **20**, **`workflow_dispatch`** possible.

### functions/index.js — Cloud Functions

- **`adminAuth`** (`onCall`, région `us-central1`, CORS restreint aux origines de l'app) : création / suppression / changement de mot de passe des comptes Firebase Auth, appelée par **`superadmin.html`**. ⚠️ pas encore de contrôle de rôle côté serveur (tout utilisateur Firebase Auth authentifié peut l'appeler) — TODO **v4.10.0** (voir historique v4.9.1).
- **`inviteToken`** (`onCall`) : `validate` (public, pré-auth, vérifie statut + expiration d'un token) et `consume` (création atomique compte Firebase Auth + org + studios + iCal + marquage token `used`) pour le parcours **`invitation.html`**.
- **`nextIntervenante`** (`onRequest`, GET — **ajoutée en Septembre 2026, hors cycle de version de l'app**, aucune modification des 4 pages HTML) : endpoint **public mais sécurisé par clé partagée** (`?key=...`), **lecture seule**, sans aucun impact sur l'app ni sur les autres Cloud Functions. Pour un studio donné de l'org "tesson", calcule pour chaque réservation du studio sa **date effective** (`menageDate` de son assignation si un décalage existe, sinon sa date de départ réelle) et renvoie celle dont la date effective future est la plus proche, ainsi que les intervenantes assignées (`assignments/{uid}.c1`/`c2`).
  - **Requête** : `GET /nextIntervenante?studio=1&org=tesson&key=...` (`org` optionnel, défaut `tesson`).
  - **Réponse** : `{ studio, date: "YYYY-MM-DD" | null, intervenantes: [...] }`.
  - **Secret** : `NEXT_INTERVENANTE_KEY` dans `functions/.env` (non commité — `functions/.gitignore` dédié), chargé automatiquement par Firebase Functions v2 au déploiement.
  - **Déploiement isolé** : `firebase deploy --only functions:nextIntervenante` (n'affecte pas `adminAuth` / `inviteToken`).
  - **Bug corrigé après mise en prod (v1)** : la version initiale cherchait le départ juste avant la *prochaine arrivée*, ce qui retombait sur un départ déjà passé quand un studio restait vide un moment (mauvaise assignation renvoyée). Corrigé en cherchant simplement le **prochain départ** (`end >= aujourd'hui`), indépendamment de la prochaine arrivée.
  - **Ménage décalé (v4.10.0)** puis **bug corrigé après mise en prod (v2, Septembre 2026)** : la première version du support `menageDate` renvoyait la date décalée uniquement si elle appartenait au **prochain départ sélectionné par date de départ brute** (`end >= aujourd'hui`) — un départ déjà passé (`end < aujourd'hui`) dont le ménage décalé n'avait **pas encore eu lieu** était donc ignoré, la fonction sautant directement au départ suivant (mauvaise date **et** mauvaise intervenante renvoyées). Corrigé en sélectionnant le prochain ménage sur la **date effective de chaque réservation du studio**, et non plus sur la date de départ seule — voir § **`/assignments`**.
  - **Consommateurs externes** (hors dépôt, domotique personnelle) : sensor REST Home Assistant (polling horaire) formulant en français « X intervient aujourd'hui / demain / dans N jours » (futur) ou « X est intervenue aujourd'hui » (passé, après 16h — horaire habituel de ménage 10h-16h) ; republié en MQTT vers Jeedom (topics `ha_to_jeedom/studio_x/intervenante` et `ha_to_jeedom/studio_y/intervenante` — convention `studio_x` = Studio 1, `studio_y` = Studio 2, héritée du pont MQTT existant).

---

## Infrastructure technique

### GitHub Actions — Secrets requis

Les workflows (`.github/workflows/*.yml`) lisent les valeurs sensibles **uniquement** via les [**secrets du dépôt GitHub**](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) (*Settings → Secrets and variables → Actions*). Elles ne sont **pas** commitées dans le dépôt : chaque secret est injecté à l’exécution sous la forme `${{ secrets.NOM_DU_SECRET }}`.

- `FIREBASE_SERVICE_ACCOUNT` : JSON complet du compte de service Firebase (utilisé par `sync-ical.js`, `notify-departs.js`, `purge-unavailability.js`, `init-superadmin.js`, `init-ical-feeds.js`, `init-accounts.js`, `check-accounts.js`, `patch-legacy-accounts.js`, `migrate.js`)
- `TELEGRAM_BOT_TOKEN` : token du bot @TessonLocationbot (utilisé par `sync-ical.js` et `notify-departs.js`)

### GitHub Actions — Node runtime (à surveiller, rien d'urgent — Septembre 2026)

Deux sujets Node distincts repérés sur les workflows (`.github/workflows/*.yml`), aucun des deux ne casse quoi que ce soit aujourd'hui (run `sync-ical.yml` #1742 vérifié en production sans erreur) :

- **Moteur d'exécution des actions** (`actions/checkout@v4`, `actions/setup-node@v4`) : GitHub déprécie Node 20 comme runtime interne de ses actions et bascule automatiquement sur Node 24 en attendant (warning visible dans les logs de run, sans impact fonctionnel). Correctif définitif le jour où on veut faire le ménage : monter ces actions vers une version plus récente (`@v5`) dans les fichiers `.yml`.
- **Node qui exécute nos scripts** (`node-version: '20'` dans les workflows, ex. `sync-ical.yml`) : sujet séparé, sans lien avec le point ci-dessus. Node 20 est décommissionné le 30/10/2026 (même échéance que pour les Cloud Functions, voir § **Runtime des Cloud Functions**). À bumper vers `'22'` avant cette date, sans urgence particulière (plus d'un an de marge au moment de la rédaction).

### Secrets des Cloud Functions (déploiement direct, hors CI)

Depuis l'ajout de **`nextIntervenante`** (Septembre 2026), certaines Cloud Functions ont besoin d'un secret **au moment du déploiement**, indépendamment des Actions GitHub : fichier **`functions/.env`** (non commité, **`functions/.gitignore`** dédié — `node_modules/`, `.env`, `.env.*`), chargé **automatiquement** par Firebase Functions v2 lors de `firebase deploy`. Exemple : `NEXT_INTERVENANTE_KEY=...`. Ce mécanisme est **distinct** des secrets GitHub Actions ci-dessus (qui servent aux scripts Node exécutés en CI, pas aux Cloud Functions elles-mêmes).

### Runtime des Cloud Functions

**Node.js 22** (2nd Gen), pour les 3 fonctions (`adminAuth`, `inviteToken`, `nextIntervenante`) — migré depuis Node 20 en **Septembre 2026** (Node 20 déprécié depuis le 30/04/2026, décommission au 30/10/2026 ; Node 22 supporté jusqu'à fin 2027). Version fixée à **deux endroits qui doivent rester synchronisés** : `firebase.json` (`functions.runtime`) **et** `functions/package.json` (`engines.node`) — `firebase.json` a priorité s'ils divergent. **Piège de déploiement observé** : Firebase CLI compare le **code source** pour décider si une fonction doit être redéployée (`Skipping the deploy of unchanged functions`) ; un changement de runtime seul (sans toucher `functions/index.js`) n'est **pas** détecté comme un changement, `--force` ne suffit pas non plus — il faut modifier le code source (même un simple commentaire) pour forcer un vrai redéploiement. Dépendances (`firebase-admin ^12`, `firebase-functions ^5`) **non mises à jour** lors de cette migration — restent fonctionnelles sur Node 22, mais `npm` signale des versions plus récentes disponibles à chaque déploiement (`firebase-admin` v14+ exige Node 22 et supprime le namespace legacy `require("firebase-admin")` en faveur d'imports modulaires — mise à jour non triviale, reportée).

### Telegram

- Bot : @TessonLocationbot  
- Groupe : chat_id `-1002590523626`  

### Sécurité

- Accès restreint au domaine de production (Google Cloud Console) quand configuré.  
- Données sensibles : côté CI, tout passe par les **secrets GitHub** ci-dessus ; en local, **`migrate.js`** et les scripts Node utilisent la variable d’environnement `FIREBASE_SERVICE_ACCOUNT` (ou équivalent), sans la versionner.
- **URLs iCal** : depuis **v4.6.x**, elles sont stockées dans **`/orgs/{orgId}/icalFeeds`** (plus dans **`sync-ical.js`**), éditables aussi depuis **Super Admin**. Pensez aux **règles RTDB** et **Storage** (liste / suppression sous **`orgs/{orgId}/`**). Pour un dépôt public, évitez toutefois de **committer** des secrets ailleurs ; voir **Améliorations prévues** (Phase 3).
- Penser à inclure **`/organizations`**, **`/accounts`** (**v4.7.0**), **`/orgs/{orgId}/icalFeeds`**, **`/superAdmin/credentials`** (selon votre modèle de sécurité), **`/orgs/{orgId}/cleaningReports`** (et sous-chemins **`stepFeedback`**, **`procedureSuggestions`**, **`procedures/.../ratings`**) dans les **règles Realtime Database** si elles ne sont pas déjà couvertes par une règle large (sinon les comptes rendus / procédure ne s’enregistrent pas). Idem pour **`unavailability`** (lecture utile pour le calendrier ; écriture par chaque ménagère sur son sous-chemin **`dates`** si vous affinez les règles).
- **Firebase Storage** : autoriser **`orgs/{orgId}/procedures/...`** (un seul schéma : **`{studio}/{id}.jpg`** pour étape ou suggestion).

#### Sécurité v4.3.0 — exemples de règles (console Firebase)

Les règles ne sont **pas** versionnées dans ce dépôt ; copier-coller des blocs adaptés si vous n’utilisez pas déjà une règle large sur `orgs/{orgId}`.

**Realtime Database** (exemple si vous affinez par enfant ; à fusionner avec votre arbre existant) :

```json
{
  "rules": {
    "orgs": {
      "$orgId": {
        "procedureSuggestions": {
          ".read": true,
          ".write": true
        },
        "cleaningReports": {
          "$uid": {
            "stepFeedback": {
              "$stepId": {
                "checked": {
                  ".read": true,
                  ".write": true
                }
              }
            }
          }
        },
        "procedures": {
          "$studio": {
            "steps": {
              "$stepId": {
                "ratings": {
                  "$name": {
                    ".read": true,
                    ".write": true
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

Souvent, une règle du type **`orgs/{orgId}/.read` / `.write`** couvre déjà ces nœuds sans ajout explicite.

**Storage** (règles type) :

```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /orgs/{orgId}/procedures/{allPaths=**} {
      allow read, write: if true;
    }
  }
}
```

Remplacer les `if true` par une contrainte (domaine, App Check, etc.) lorsque vous durcissez la sécurité.

### CORS — Firebase Storage (optionnel, dépannage local)

Si des **uploads** ou appels Storage depuis l’admin **ou le calendrier** (suggestions avec photo, v4.3) échouent en local (`http://127.0.0.1:…`) avec *blocked by CORS policy*, vous pouvez configurer le bucket :

1. **Nom du bucket** : Firebase Console → **Storage**.
2. Adapter **`storage-cors.example.json`** (origines).
3. `gsutil cors set storage-cors.example.json gs://planning-menage-18b09.firebasestorage.app` (voir bucket réel dans la console).

---

## Studios (affichage calendrier)

Le **nombre** de studios et les **libellés** par défaut sont fixés dans **Super Admin** (vue Organisations). Les **libellés** sont **renommables** dans **admin.html** → vue **Organisation** (champs dynamiques **`#studios-fields`**, enregistrés dans **`/orgs/{orgId}/config/studioNames`**). **Ajout de studio** (**+ Ajouter un studio**) — **v4.9.9** : enchaînement de **plusieurs** ajouts **avant** **Enregistrer** (liste locale, pas un rechargement serveur à chaque clic). **Demande de suppression** (avec annulation) côté **admin** — **v4.9.9** : bouton **inactif** tant que le studio n’existe pas encore dans **`config/studioNames`** (évite une demande sur un index « fantôme »). Traitement côté **Super Admin** (suppression studio / org, nœud **`deletionRequests/studios`**, drapeau global **`/pendingDeletionRequests`**).

Sur **`index.html`**, le calendrier boucle sur **`S.studioNames.length`** ; les couleurs d’arrivée par studio viennent de la palette **`STUDIO_COLORS`** (six couleurs, cyclées par index). Les **départs** restent en style global **checkout** (ambre). La **légende** sous le calendrier liste les **N** studios avec la pastille de couleur correspondante.

---

## Intervenantes (comptes)

**Source unique (v4.8.0)** : identité et rôles sous **`/accounts/{id}`**. Le tableau legacy **`/orgs/{orgId}/adminConfig/accounts[]`** est supprimé. Gestion dans **admin.html** → vue **Comptes** et **superadmin.html** → vue **Organisations**. Optionnellement **`sharedWith`** (voir plus haut).

---

## Améliorations prévues

1. **Code d'accès simple** sur index.html  
2. **Sécurisation Firebase** — règles RTDB / Storage plus strictes  
3. ~~**Exploitation de `sharedWith`**~~ — reporté sous **Phase 3** (UI + agrégation multi-org)  
4. ~~**Consultation des procédures** depuis le calendrier (`index.html`)~~ — **fait en v4.3** (onglet Procédure pour intervenantes assignées)  
5. **Application mobile native** — notifications push  
6. ~~**URLs iCal Airbnb** — stockage hors `sync-ical.js`~~ — **fait en v4.6.x** (`/orgs/{orgId}/icalFeeds` + Super Admin + **`init-ical-feeds.js`**)  
7. ~~**Phase 2 — Studios dynamiques**~~ — **fait en v4.6.1** (N studios, iCal par studio, suppression d’org, calendrier N + palette, admin N champs)  
8. **Phase 3** — **Finaliser** le refactoring des vues **Comptes** et **Paramètres** encore présentes mais **masquées** dans **superadmin.html** (aujourd’hui `display:none` + navigation par hash) ; **`defaultOrgId` global** à la racine Firebase (remplace l’effet dispersé du champ par org) ; **gestion `sharedWith`** (UI + règles RTDB) ; **« Visible sur calendrier »** par studio (filtrage affichage) ; **hub multi-plannings** (enfants, crèche, etc., réutilisation du socle multi-org)  
9. ~~**Factorisation UI des modales compte (admin / super admin)**~~ — **fait en v4.8.2** : HTML commun via **`fonctions.js`** (`buildAddAccountModalHTML`, `buildConfirmAssocModalHTML`, `buildEditAccountModalHTML`), styles dans **`styles.css`**, IDs **`shared-acc-*`** / **`shared-edit-*`**. Reste pour **Phase 3** (optionnel) : **factoriser la logique métier** dupliquée (validation, écritures Firebase) dans un module commun.

---
## Maintien des workflows GitHub Actions

L'application étant terminée, le repo ne reçoit plus de commits réguliers.
Or GitHub désactive automatiquement les workflows programmés après 60 jours sans activité.

Pour éviter cela, un workflow `keepalive.yml` tourne le 1er de chaque mois et effectue
un commit automatique vide. Cela réinitialise le compteur d'inactivité et maintient
tous les workflows actifs indéfiniment, notamment `sync-ical.yml` qui synchronise
les calendriers Airbnb vers Firebase.

Ne pas supprimer `keepalive.yml` sous peine de perdre la synchronisation iCal.
## Comment reprendre le développement avec Claude

```
Projet : Planning Ménage Airbnb
Version : 4.11.1
Dernière version stable : v4.11.1
Dernière étape complétée : v4.11.1 — Ménage décalé, borne assouplie :
  les arrivées ayant lieu à 16h00, le sélecteur de date (index.html,
  modale Assigner les intervenantes) autorise désormais le jour même de
  la prochaine arrivée comme date de ménage décalé (auparavant bloqué
  la veille). Avertissement rouge sous le champ si cette date est
  choisie ("devra être terminé avant 16h00"), géré par la nouvelle
  fonction window._checkMenageArrivalWarn. Garde-fou _sa() ajusté en
  cohérence (refuse seulement les dates après l'arrivée, plus
  l'égalité). Seul index.html touché (APP_VERSION 4.11.1) ; aucun
  changement de schéma Firebase, aucun impact sur admin.html,
  compte.html, notify-departs.js ni la Cloud Function nextIntervenante.
Précédente étape complétée : v4.11.0 — Archive d'assignation suite à annulation
  voyageur (/orgs/{orgId}/cancelledAssignments/{studioIndex}/{ancienUid}) :
  sync-ical.js archive c1/c2 (formats legacy normalisés) au moment où il
  détecte une annulation avec assignation, uniquement par écriture ciblée
  sur cette clé (jamais de réécriture du nœud /assignments ou
  /cancelledAssignments entier, pour ne pas entrer en collision avec
  saveAssignments() côté navigateur) ; supprime au passage l'assignation
  orpheline correspondante (bug préexistant corrigé) ; purge automatique
  des archives expirées à chaque sync horaire. Côté index.html, la modale
  Assigner les intervenantes propose l'intervenante archivée avec un badge
  vert (dates identiques) ou orange (au moins une date en commun) si le
  départ n'a personne d'assigné ; bouton Réaffecter pré-remplissant les
  champs ; l'archive est supprimée dès qu'une assignation est enregistrée
  sur ce départ (voir § /cancelledAssignments ci-dessus).
Encore avant : v4.10.0 — Ménage décalé (menageDate/menageDateBy
  sous /assignments) : décalage depuis index.html avec sélecteur de date
  borné (max = veille prochaine arrivée, grisage natif + garde-fou à
  l'enregistrement) ; date effective répercutée sur les KPIs et l'historique
  de compte.html, les stats/historique/export Excel de admin.html, et le
  texte (pas le déclenchement) de notify-departs.js ; nextIntervenante
  (Cloud Function) renvoie menageDate quand défini ; correctif préexistant
  saveAssignments (_sa/_assignSelf/_removeSelf fusionnaient mal, effaçant
  voyageurs) ; APP_VERSION réaligné sur les 4 HTML (compte.html et
  superadmin.html étaient restées en 4.9.6).
Ajout hors cycle de version (Septembre 2026, sans impact sur les 4 HTML) :
  Cloud Function nextIntervenante (functions/index.js) — lecture seule,
  sécurisée par clé partagée (functions/.env), consommée par Home Assistant
  / Jeedom pour afficher la prochaine intervenante par studio (voir §
  functions/index.js — Cloud Functions ci-dessus). Corrigée une 2e fois
  (hors cycle, Septembre 2026) juste après la sortie de v4.10.0 : le choix
  du prochain ménage se base maintenant sur la date effective de chaque
  réservation du studio (menageDate si décalage, sinon date de départ) au
  lieu de la date de départ brute — un départ passé avec ménage décalé pas
  encore fait était sinon ignoré (mauvaise date + mauvaise intervenante
  renvoyées à Home Assistant). Déployée et vérifiée en production.
  Runtime des 3 Cloud Functions migré Node.js 20 → 22 (Septembre 2026,
  avant décommission Node 20 le 30/10/2026) — firebase.json
  (functions.runtime) + functions/package.json (engines.node), voir §
  Runtime des Cloud Functions ci-dessus pour le piège de déploiement
  rencontré (redéploiement "skippé" tant que le code source ne change
  pas). Déployé et vérifié (adminAuth via génération de lien
  d'invitation superadmin, nextIntervenante via Home Assistant).
  firebase-admin / firebase-functions non mis à jour (reporté).
Prochaine étape : mise à jour firebase-admin / firebase-functions vers
  leurs dernières versions (nécessite de réécrire les imports en
  version modulaire — firebase-admin v14 supprime le namespace legacy) ;
  puis v4.10.1 — Sécurité (verrou rôle serveur sur CF adminAuth,
  durcissement règles RTDB /inviteTokens, suppression fallback SHA-256
  login)
GitHub : https://github.com/JonathanTesson/planning-menage
App : https://jonathantesson.github.io/planning-menage/
Admin : https://jonathantesson.github.io/planning-menage/admin.html
Compte : https://jonathantesson.github.io/planning-menage/compte.html
Super Admin : https://jonathantesson.github.io/planning-menage/superadmin.html
Invitation : https://jonathantesson.github.io/planning-menage/invitation.html
Fichiers : index.html (v4.11.1), admin.html (v4.10.0), compte.html (v4.10.0),
  superadmin.html (v4.10.0), invitation.html (v4.9.6),
  fonctions.js, styles.css, sync-ical.js (archive cancelledAssignments,
  non versionné par APP_VERSION), functions/index.js (CF inviteToken
  validate+consume + adminAuth + nextIntervenante)
README : https://github.com/JonathanTesson/planning-menage/blob/main/README.md
```

---

## Historique des versions

### v4.11.1 — Septembre 2026

**Ménage décalé — borne assouplie au jour de la prochaine arrivée.** Les arrivées ayant lieu à 16h00, il est techniquement possible de terminer un ménage décalé le matin même de la nouvelle arrivée. Le sélecteur de date interdisait jusqu'ici ce jour (bloqué à la veille) — correction chirurgicale sans impact sur le reste de la fonctionnalité.

- **`index.html`** : `menageMaxDate` passe de "veille de la prochaine arrivée" à "jour de la prochaine arrivée" (`max` du sélecteur natif). Texte d'aide sous le champ mis à jour (« Possible jusqu'au [date] inclus »). Nouvel avertissement rouge (`#mmd-arrival-warn`, classe `.menage-decal-warn-arrival`) affiché uniquement si la date choisie correspond exactement au jour de l'arrivée : « Ce jour-là, le ménage devra être terminé avant 16h00 » — géré par la nouvelle fonction `window._checkMenageArrivalWarn(el, maxDate)`, appelée à chaque `onchange` du champ `#mmd` ; masqué automatiquement par `window._clearMenageDecal()` lors d'une annulation de décalage. Garde-fou `_sa()` ajusté en cohérence : refuse désormais uniquement les dates **après** la prochaine arrivée (`>`), l'égalité étant autorisée.
- **Périmètre** : seul `index.html` modifié. Aucun changement de schéma Firebase (`menageDate` reste une simple date `YYYY-MM-DD`), aucun impact sur `admin.html`, `compte.html`, `notify-departs.js` ni la Cloud Function `nextIntervenante` (qui utilise déjà la date effective indépendamment de sa coïncidence avec une arrivée).
- **`APP_VERSION`** : **4.11.1** dans `index.html` uniquement (`admin.html`, `compte.html`, `superadmin.html` inchangés, restent en 4.10.0).

### v4.11.0 — Septembre 2026

**Archive d'assignation suite à annulation voyageur** — quand un voyageur annule sa réservation, l'intervenante qui y était assignée n'était jusqu'ici plus retrouvable si une nouvelle réservation retombait sur les mêmes dates (nouvel `uid` iCal, donc aucune assignation). Voir § **`/cancelledAssignments`** ci-dessus pour le détail complet du schéma et de la logique.

- **`sync-ical.js`** : au moment où il détecte une annulation avec assignation, archive `c1`/`c2` (formats legacy normalisés) sous `/orgs/{orgId}/cancelledAssignments/{studioIndex}/{ancienUid}` (écriture ciblée sur cette seule clé) et supprime l'assignation orpheline correspondante sous `/assignments/{ancienUid}` (suppression ciblée, jamais de réécriture du nœud entier — correctif d'un bug préexistant où ces orphelines s'accumulaient indéfiniment). Purge automatique des archives expirées à chaque exécution (cron horaire), qu'elles aient servi ou non.
- **`index.html`** — modale **Assigner les intervenantes** : si le départ n'a personne d'assigné et qu'une archive existe pour ce studio avec au moins une date en commun, bloc d'info orange (`findCancelledAssignmentMatch`) — badge vert **« Dates identiques »** si arrivée et départ correspondent exactement, badge orange **« Dates légèrement différentes »** sinon (les deux plages sont affichées) ; bouton **Réaffecter** pré-remplissant Intervenante 1 / 2 (uniquement avec des noms encore actifs) ; l'admin valide ensuite via **Enregistrer** comme d'habitude. L'archive est supprimée dès qu'une assignation (celle suggérée ou une autre) est enregistrée sur ce départ.
- **Cas non traité volontairement** : chevauchement de plusieurs annulations archivées sur le même studio — seule la plus récente (`cancelledAt`) est proposée, jugé trop rare pour être arbitré plus finement.
- **`APP_VERSION`** : **4.11.0** dans `index.html` (seul fichier HTML touché sur cette livraison ; `admin.html`, `compte.html`, `superadmin.html` inchangés, restent en 4.10.0).

### v4.10.0 — Septembre 2026

**Ménage décalé** — possibilité de décaler le jour du ménage par rapport à la date de départ (studio vide un moment, regroupement de deux ménages), sans casser le fonctionnement existant lorsqu'aucun décalage n'est utilisé.

- **`index.html`** : nouveau champ **`menageDate`** / **`menageDateBy`** sous **`/assignments`** (voir § **`/assignments`**) ; modale **Assigner les intervenantes** — section **Ménage** avec bouton **🧹 Décaler l'intervention de ménage** et sélecteur de date natif borné (`min` = départ, `max` = veille de la prochaine arrivée sur le studio, dates au-delà **grisées** dans le sélecteur + **validation à l'enregistrement** en garde-fou) ; affichage calendrier : bloc départ discret (**`checkout--decaled`**) + bloc dédié **`.resa-block.menage`** sur le jour du ménage décalé, badges intervenantes, filtre **`filterCleaner`**, légende **« 🧹 Ménage décalé »** ; conflit assignation × indispo vérifié sur le bon jour selon décalage ou non.
- **Correctif préexistant** (découvert en auditant les effets de bord avant cette fonctionnalité) : **`_sa`**, **`_assignSelf`**, **`_removeSelf`** reconstruisaient l'objet d'assignation au lieu de le fusionner, effaçant silencieusement des champs comme **`voyageurs`** (saisi séparément depuis **`admin.html`**) à chaque modification d'assignation. Corrigé par fusion systématique via **`rawAssignmentObj(key)`** — préserve tous les champs existants, y compris ceux inconnus de la page.
- **`compte.html`** : KPI **Prochaine intervention** (renommé depuis **Prochain départ**) et **Interventions ce mois** + tableau d'historique (colonne **« Date ménage »**) basés sur la **date effective** (**`menageEffectiveDate`**) plutôt que la date de départ brute.
- **`admin.html`** : même bascule sur la **date effective** pour les statistiques du dashboard (**Total** / **Assignés** / **Manquants** + compteur par intervenante), l'**Historique des interventions** (filtre « déjà passé », regroupement par mois, tri, date affichée) et l'**export Excel** (colonne **« Date ménage »** renommée depuis **« Date départ »**, filtres mois sélectionné et historique complet).
- **`notify-departs.js`** : déclenchement inchangé (toujours le jour réel du départ) ; texte adapté si décalage — **« 🧹 Intervenante : Prénom (décalé au jj/mm/aaaa) »**.
- **`functions/index.js`** — **`nextIntervenante`** (hors cycle de version, voir § **functions/index.js**) : renvoie **`menageDate`** à la place de la date de départ quand il est défini.
- **`styles.css`** : styles **`input[type=date]`** partagés (`.modal-field`), y compris surcharges **`::-webkit-datetime-edit*`** pour aligner l'apparence du sélecteur natif sur les autres champs de formulaire.
- **`APP_VERSION`** : **4.10.0** dans les 4 HTML (alignement — **`compte.html`** et **`superadmin.html`** étaient restées en **4.9.6**, non touchées par un cycle de version depuis).

### v4.9.10 — Mai 2026

- **`admin.html` — Menu « Réservations »** : classe **`has-pending-voyageurs`** + même animation **`nav-pending-pulse`** que **Procédure** lorsqu’au moins une réservation **chevauche le mois civil actuel** (date système navigateur) et n’a pas de **`voyageurs`** valides (1–8) dans **`assignments`** (**`paintReservationsVoyageursNav`**) ; mise à jour sur **`onValue(assignments)`** et **`onValue(reservations)`** ainsi qu’avec **`paintProcedureSuggestionsNav`** au chargement **`renderAdminContent`**.
- **`admin.html` — Vue Résa (tableau)** : pour le **mois affiché = mois civil actuel** uniquement, la **cellule « Arrivée »** entoure la date (**`admin-resa-pending-voyageurs`**) lorsque les voyageurs manquent ; **sans** halo sur le **select Voyageurs**.
- **`index.html` — Pastille orange titre (`#pending-suggestions-pip`)** : même logique **voyageurs mois civil actuel** + suggestions procédure existantes (**`indexHasMissingVoyageursCurrentMonth`**, **`indexResaVoyageursCurrent`**), visible pour **admin** ou **sans auth** ; **`paintSuggestionsPip`** également sur **`assignments`** / **`reservations`**.
- **`index.html` — Planning** : conflit **départ jour J** (**`getCheckouts`** + filtres **`filterCleaner`** alignés sur l’affichage départs) ∩ **indispo même date locale** ⇒ **`day-cell--assign-indispo-warn`** (bordure rouge, titre au survol) **sans** obliger le filtre **« Indispo »**.
- **`APP_VERSION`** : **4.9.10** dans **`index.html`** et **`admin.html`**.

### v4.9.9 — Mai 2026

- **`admin.html` — Vue Résa (`#reservations`)** : filtre d’**affichage** par studio (bouton à côté de l’en-tête **Studio** : cases à cocher, toutes cochées par défaut ; préférence **`sessionStorage`** par org **`menage_admin_resa_studio_hidden_v1__{orgId}`**) ; au moins un studio reste visible ; en-tête compact **« 📅 Résa »** + sélecteur de mois sur une ligne (libellé **mois + année** sur le bouton central) ; suppression du paragraphe d’aide redondant ; **`adminResaVoyageursChange`** basé sur **`data-resa-uid`** sur la ligne du tableau.
- **`admin.html` — Vue Organisation (Studios)** : **`adminPersistedStudioCount`** aligné sur **`config/studioNames`** (listener **`config`** + **`saveNames`**) — **« Demande de suppression »** désactivée et grisée pour les studios **non encore enregistrés** (évite **`deletionRequests/studios/{i}`** sur un index inexistant en base) ; **+ Ajouter un studio** : plusieurs clics **avant Enregistrer** en concaténant la liste locale (valeurs des champs + **`A.studioNames`**) au lieu d’un **`get`** serveur à chaque ajout.
- **`APP_VERSION`** : **4.9.9** dans **`admin.html`** (les autres pages HTML inchangées sur cette livraison).

### v4.9.6 — Avril 2026

- **Super Admin — Suppression d'organisation** : suppression des comptes Firebase Authentication orphelins (sans autre org) lors de la cascade de suppression d'org (`performOrgCascadeDelete`) ; modale de confirmation refactorisée en 2 étapes (saisie du libellé puis re-auth séparée) ; description de confirmation personnalisée avec le nom de l'organisation.
- **Super Admin — Modale re-auth générique** : `buildReauthModalHTML()` dans `fonctions.js` + `openReauthModal({ description, onConfirm, onCancel })` dans `superadmin.html` — les 3 actions sensibles (suppression org, suppression studio, modification iCal) passent par cette modale unique ; affichage Google ou mot de passe selon le provider actif ; feedback visuel après re-auth Google (bouton vert ✓, libellé "Valider").
- **Super Admin — Invitation** : `telegramEnabled: false` ajouté dans `adminConfig` à la création d'org via `inviteToken.consume` (Cloud Function).
- **Calendrier (`index.html`)** : fin des allers-retours sablier / planning (retour depuis l’admin, changement d’organisation) ; `showApp()` uniquement quand les données org sont prêtes (`fbReady`) ; `resolveSessionFromFirebaseUser` ne déclenche plus `showApp()` (délégation aux appelants) ; `await checkAuth()` dans `routeAfterFirebaseReady` ; repli connexion email / Google si `fbReady` déjà vrai.
- **`superadmin.html`** : sablier pendant la connexion et le chargement après auth ; premier affichage sans flash du formulaire login quand une session Firebase autorisée est déjà présente ; repli **timeout** (~28 s) et balise **`noscript`** si JavaScript est désactivé.
- **`admin.html` (vue Organisation — Studios)** : modale d’aide **« ? »** (où trouver l’URL iCal sur Airbnb) ; liste des studios en **cartes** (`.studio-card`) pour une meilleure lisibilité sur mobile.
- **`invitation.html` (étape 5 — URLs iCal)** : même contenu d’aide en **modale locale** (`invite-help-*`, visibilité `is-visible`).

### v4.9.5 — Avril 2026

- **`invitation.html`** — page d'inscription autonome par token
  (6 étapes avec barre de progression) :
    1. Validation du token (CF **`inviteToken.validate`**, 6 sous-états)
    2. Création de compte (email / mot de passe ou **Google**)
    3. Nom de l'organisation (slug généré automatiquement)
    4. Studios (liste dynamique + / –, réalignement iCal à la suppression)
    5. URLs iCal (optionnelles, une par studio)
    6. Confirmation (CF **`inviteToken.consume`**, récap, redirection)
- **Cloud Function `inviteToken`** — 2 actions déployées (Gen2,
  us-central1) :
    - **`validate`** : publique (pré-auth), vérifie statut + expiration,
      renvoie `{ valid, reason? }` ou `{ valid: true, expiresAt }`
      sans exposer les champs sensibles du token
    - **`consume`** : écriture atomique (org + compte Firebase Auth +
      studios + iCal + marquage token `used`) ; gestion mode
      `password` (createUser) et mode `google` (getUser)
- **Correction session multi-org `index.html`** — `bootstrap()` :
  résolution utilisateur avant init listeners ; `__activeAuthUid` +
  détection `switchedUser` / `switchedOrg` → `location.reload()`
  contrôlé pour éviter tout mélange de données entre sessions dans
  le même onglet
- **`goToPlanning()`** (`invitation.html`) : `signOut` + reconnexion
  automatique (mode password) avant redirection, `setItem` org slug
  en localStorage pour garantir le bon boot d'`index.html`

### v4.9.4 — Avril 2026

- **`invitation.html`** — squelette et étapes 1 à 5 (validation token,
  compte, organisation, studios, iCal)
- Design mobile-first, barre de progression 6 étapes
- Palette d'icônes : 🏠 👤 🏢 🛏️ 🔗 🎉
- Collecte locale uniquement à ce stade (pas d'écriture en base)

### v4.9.3 — Avril 2026

- **Super Admin** — nouvelle vue **Invitations** dans **`superadmin.html`**
- **Génération** de liens uniques (**24** caractères base64url, **144** bits d’entropie)
- **Schéma RTDB** **`/inviteTokens/{token}`** (création, expiration, statut, métadonnées d’usage réservées)
- **Modales** : création (validité **7 / 30 / 90** jours), affichage du lien après génération, **révocation**, **suppression définitive** des liens non actifs (utilisés / révoqués / expirés)
- **Envoi guidé** : bouton 💬 sur les liens actifs ouvrant une modale avec champ destinataire optionnel et message d'invitation pré-rédigé éditable, prêt à coller dans WhatsApp / SMS / email
- **Badges** : **Actif** / **Expiré** (affichage) / **Utilisé** / **Révoqué**
- **Préparation** de la fonctionnalité **invitation par token** — page **`invitation.html`** et consommation du token (Cloud Function) **à venir**

### v4.9.2 — Avril 2026

- **Connexion Google** : affichage de l'écran de chargement (`showAuthLoading`) dès le clic sur « Se connecter avec Google », avant l'ouverture du popup — élimine le blanc d'une seconde après le retour OAuth
- **Filtre intervenantes** : suppression du bouton 👥 « tous le monde » — recliquer sur un nom actif revient à afficher tout le monde (toggle)
- **KPI « Départs assignés ce mois »** : corrigé pour afficher le total du mois entier (plus de filtre `e >= today`) ; le KPI « Non assignés restants » utilise désormais un filtre séparé sur les départs futurs uniquement
- **Admin — Vue Réservations** : nouvelle section dans le menu burger listant les réservations du mois avec navigation mois par mois, colonnes Arrivée / Nuits / Studio / Voyageurs (liste déroulante 1–8, sauvegardée dans `assignments/{uid}/voyageurs`) — UX et filtre par studio : **v4.9.9** (voir § **Historique — v4.9.9**)
- **Pastille voyageurs** : affichée dans les modales « Mon intervention », « M'assigner » et « Assigner les intervenantes » — couleur selon le nombre (1=vert, 2=jaune, 3=orange, 4+=rouge)

### v4.9.1 — Avril 2026

- **Correction `accEditFindGlobal`** : alignement `admin.html` sur `superadmin.html` — filtre sur `row.prenom` **ou** `row.name` pour le rapprochement compte org ↔ `/accounts`
- **`compte.html` — changement de mot de passe** : refonte du flux — si l'utilisateur est connecté via Firebase Auth, utilisation de `reauthenticateWithCredential` + `updatePassword` (SDK client) comme chemin principal ; mise à jour RTDB en bonus ; suppression du message "contacter l'administrateur" pour les comptes avec `authUid`
- **Sécurité CF `adminAuth`** : ⚠️ TODO — la Cloud Function n'impose pas encore de vérification de rôle côté serveur (tout utilisateur Firebase Auth authentifié peut l'appeler). À traiter en v4.10.0.

### v4.9.0 — Avril 2026

- **Firebase Authentication** (email / Google) sur **`index.html`**, **`admin.html`**, **`compte.html`**, **`superadmin.html`**.
- **Règles RTDB** durcies (**`auth != null`**) avec exception lecture publique **`/organizations`**.
- **Emails réels** sur tous les comptes (alignement Auth / RTDB via scripts de migration one-shot).
- **Nettoyage** code mort et incohérences (handlers obsolètes, constantes inutilisées, garde anti double **`logActivity('login')`**, etc.).

### v4.8.2 — Avril 2026

#### Fichiers partagés

- **`fonctions.js`** — module ES : utilitaires purs partagés entre pages (`hashSimple`, `sha256Hex`, `accNormalizeEmail`, `accEntriesFromSnapshotVal`, `accFindIdentityMatch`, `accFindPseudoOwner`, `accFindPseudoOwnerExcluding`, `calcMaxOrder`, `buildAccountPayload`).
- **`styles.css`** — feuille partagée : boutons (`.btn-primary`, `.btn-secondary`, `.btn-cancel`, `.btn-danger`), topbar, toast, sync-dot, modales de base (`.modal-overlay`, `.modal`, `.modal-field`, `.modal-btns`, `.modal-actions`), navigation (`.nav-btn`).

#### Popups unifiées (générateurs HTML dans `fonctions.js`)

- **`buildAddAccountModalHTML()`** — popup « Ajouter un compte » partagée entre **`admin.html`** et **`superadmin.html`**.
- **`buildConfirmAssocModalHTML()`** — popup « Compte existant » pour associer un compte global à une organisation.
- **`buildEditAccountModalHTML()`** — popup « Modifier le compte » avec champs standardisés **`shared-edit-*`**.
- **IDs** **`shared-acc-*`** et **`shared-edit-*`** pour uniformiser la logique JS entre pages.
- **CSS dédié** : `.shared-acc-modal`, `.shared-acc-panel`, `.shared-acc-field`, `.shared-acc-title`, `.shared-acc-req`, `.shared-acc-roles`, `.shared-acc-actions`, `.shared-edit-input-ro`, `.shared-edit-actions`.

#### Intégration dans les quatre fichiers HTML

- **`index.html`**, **`admin.html`**, **`superadmin.html`**, **`compte.html`** chargent **`<link rel="stylesheet" href="styles.css">`**.
- **`admin.html`** et **`superadmin.html`** importent depuis **`./fonctions.js`** et injectent les popups au démarrage avec **`document.body.insertAdjacentHTML('beforeend', buildXxxModalHTML())`**.

#### Lazy loading XLSX (`admin.html`)

- Suppression du chargement synchrone de **`xlsx.full.min.js`** au démarrage (~276 Ko économisés).
- Fonction **`loadXlsx()`** : chargement depuis le CDN uniquement au premier export Excel.
- Toast **« Chargement export... »** affiché uniquement si chargement réel.

#### Bugs corrigés

- Flash « Organisation non configurée » au démarrage : chaînage **`refreshCleanerList().then(afterFbListener)`** dans le callback **`onValue`** **`adminConfig`** (**`index.html`**).
- Couleurs intervenantes incohérentes : tri par champ **`order`** (au lieu d’un ordre legacy vide).
- Écran de transition manquant au changement d’organisation depuis la topbar : **`sessionStorage.setItem(ORG_CHANGE_GATE_KEY, '1')`** avant **`location.reload()`** (**`index.html`**).

#### Nettoyage code mort

- Suppression de **`window.removeAccount`** et **`window.saveAccountPwd`** dans **`admin.html`**.
- Suppression de la règle CSS orpheline **`.toggle-sub`** dans **`admin.html`**.
- Suppression du doublon **`.btn-danger`** dans **`superadmin.html`** (unifié dans **`styles.css`**).
- Suppression du doublon **`.modal-shared-hint`** dans **`compte.html`** (unifié dans **`styles.css`**).
- Nettoyage des imports inutilisés : **`hashSimple`** dans **`admin.html`** ; **`accFindPseudoOwner`** et **`accFindPseudoOwnerExcluding`** dans **`superadmin.html`**.

- **`APP_VERSION` : 4.8.2** dans les quatre fichiers HTML.

### v4.8.0 — Avril 2026
- **Migration complète `/accounts`** — suppression définitive du legacy **`/orgs/{orgId}/adminConfig/accounts[]`** dans Firebase. **`/accounts`** est désormais la source unique pour connexion, planning, admin et super admin.
- **`admin.html`** — **`saveAdminConfig()`** n’écrit plus **`accounts[]`** ; **`verifyAdminAccess()`** lit **`/accounts`** ; cleaners pour stats/export via **`_enrichedAccounts`** ; **`toggleRole()`** écrit **`/accounts/{id}/orgs/{orgId}/roles`**.
- **`superadmin.html`** — **`getAccountsForOrg()`** lit **`/accounts`** filtré par org ; **`saveAccountsArray()`** en no-op ; badge « X comptes » depuis **`/accounts`** ; nettoyage des comptes orphelins à la suppression d’une organisation.
- **`index.html`** — **`S.cleanerList`** chargée depuis **`/accounts`** ; liste login dédupliquée (Map insensible à la casse).
- **`compte.html`** — changement de mot de passe avec double écriture **`/accounts`** (SHA-256).
- **`APP_VERSION` : 4.8.0** dans les quatre fichiers HTML.
- **`admin.html`** — modale de création de compte : **bordures orange** sur les champs **Prénom** / **Nom** / **Email** (champs utilisés pour la détection de doublon).
- **`admin.html`** — remplacement du **`confirm()`** navigateur par une **modale intégrée** (**`#acc-modal-confirm-assoc`**) pour l’association d’un compte existant, alignée sur le comportement de **`superadmin.html`**.

### v4.8.1 — Avril 2026
- **Nettoyage Firebase** : suppression des **7** nœuds racine orphelins post-migration v4.0.0 (**`/activityLog`**, **`/activityLogs`**, **`/lastSync`**, **`/config`**, **`/reservations`**, **`/assignments`**, **`/adminConfig`**) via script one-shot **`cleanup-legacy-root.js`**.
- **Couleurs intervenantes** : nouveau champ **`order`** (0-based) dans **`/accounts/{id}`** ; **`refreshCleanerList()`** trie par **`order`** ; **`superadmin.html`** aligne ses avatars sur **`CLEANER_COLORS`** ; nouveaux comptes reçoivent **`order` = max + 1** automatiquement via **`admin.html`** et **`superadmin.html`** ; script one-shot **`set-accounts-order.js`** pour les comptes existants.
- **Fix flash écran « Organisation non configurée »** : chaînage **`refreshCleanerList().then(afterFbListener)`** dans **`onValue`** **`adminConfig`** (**`index.html`**).
- **UX** : écran **« Changement d’organisation »** affiché lors du switch d’org depuis la **topbar** (**`index.html`**).
- **`APP_VERSION` : 4.8.1** dans les quatre fichiers HTML.

### v4.7.0 — Avril 2026
- **Comptes globaux** — **`/accounts/{id}`** : `name`, `prenom`, `pwdHash` (SHA-256 hex), `defaultOrg`, `orgs.{orgId}.roles`, champs optionnels **`pseudo`**, **`tel`** ; coexistence avec **`/orgs/{orgId}/adminConfig/accounts`** (legacy, `hashSimple`).
- **`index.html`**, **`admin.html`**, **`compte.html`**, **`superadmin.html`** — **`APP_VERSION` : 4.7.0**. Connexion calendrier : **`<select id="login-name">`** alimenté depuis **`/accounts`** dans **`showLogin()`**, puis **`doLogin`** (global SHA-256 puis legacy) ; cold start **sans** écran org obligatoire (**`menage_org_v1`** = première org ou **`tesson`**). Écran **`#org-first-screen`** conservé mais **non** branché au bootstrap (`showOrgFirst` non appelée).
- **`superadmin.html`** — Panneau comptes par org : lecture **`/accounts`**, correspondance **`name`** / **`prenom`**, écritures ciblées sur **`accounts/{id}/...`** + tableau legacy.
- **`compte.html`** — Déverrouillage / MDP : toujours via **`adminConfig.accounts`** (legacy) ; utiliser **`patch-legacy-accounts.js`** si besoin d’alignement avec **`/accounts`**.
- **Scripts** — **`init-accounts.js`** (compte de test **`/accounts`**), **`check-accounts.js`** (rapport cohérence), **`patch-legacy-accounts.js`** (réalignement legacy depuis global).
- **Retrait dépôt** — **`init-accounts-migration.js`** (one-shot déjà exécuté, mots de passe en clair dans l’ancienne version) : fichier supprimé ; entrée **`init-accounts-migration.js`** dans **`.gitignore`** pour éviter un re-commit accidentel.
- **Supprimé** — **`login-test.html`** (page de test retirée du dépôt).

### v4.6.3 — Avril 2026
- **Demandes de suppression de studio** — **`admin.html`** : bouton **Demande de suppression** / **Annuler** par studio (`/orgs/{orgId}/deletionRequests/studios/{i}`), écriture **`/pendingDeletionRequests`** quand il reste au moins une demande dans une org ; **`superadmin.html`** : pastille **orange** sur la ligne org, annulation de demande, suppression studio après re-auth ; recalcul du drapeau **`/pendingDeletionRequests`** après suppression studio ou **suppression d’organisation** (évite un état « bloqué » côté calendrier).
- **`index.html`** — pastille orange sur **Accueil** (hors app principale) si **`/pendingDeletionRequests`** ; pastille sur **Planning Ménage** (admin / sans auth) si **`procedureSuggestions`** non vide ; listener **`onValue`** sur **`procedureSuggestions`** ; **`APP_VERSION` : 4.6.3**.
- **`admin.html`** — halo pulsant sur le lien **Procédure** du menu latéral si suggestions en attente ; édition **URL iCal** par studio (modale, respect du **`locked`** imposé par le Super Admin) ; **+ Ajouter un studio** ; **`APP_VERSION` : 4.6.3**.
- **`superadmin.html`** — **iCal** : champ **`locked`** conservé à l’enregistrement ; cadenas **🔒 / 🔓** dans la modale (état courant) ; libellé bouton **🔑** atténué si verrouillé ; **`telegramEnabled: false`** par défaut à la **création** d’org ; **liste orgs** : réinitialisation **`studiosHydrated`** après **`renderOrgList()`** (réouverture accordéon) ; **`setOrgListLoading`** (⏳ + désactivation **+ Créer**) pendant création / suppression d’org ; renommage **✏️** du libellé org ; slug non affiché sur la ligne ; topbar une ligne **Planning Ménage · v** ; message login **non prévu pour smartphone** ; **`APP_VERSION` : 4.6.3**.
- **`compte.html`** — **`APP_VERSION` : 4.6.3**.

### v4.6.2 — Avril 2026
- **`superadmin.html`** — refonte vue **Organisations** : **accordéon** à deux volets (**comptes** / **studios**) avec état **`studiosOpen` / `accountsOpen`** ; ligne d’org : toggles **🔐** / **💬** (`adminConfig`), badge **👤** + panneau comptes inline, **badge étapes** (cache procédures) ; suppression de l’ancien bouton **« X comptes associés »** ; entrées menu **Comptes** et **Paramètres** **masquées** (`display:none`) ; vue par défaut **Organisations** ; **`APP_VERSION` : 4.6.2**.
- **`admin.html`** — retrait de l’UI **authentification**, **Telegram** et **organisation par défaut** sur la vue Comptes (réglages côté Super Admin / RTDB) ; **`APP_VERSION` : 4.6.2**.
- **`index.html`**, **`compte.html`** — **`APP_VERSION` : 4.6.2**.

### v4.6.1 — Avril 2026
- **Phase 2 complète** : **`superadmin.html`** — suppression d’**organisation** (cascade RTDB partielle : hors réservations / assignations / comptes rendus ; **Storage** sous **`orgs/{orgId}/`**) ; **N studios** (liste dynamique, ajout / renommage / suppression avec procédures + Storage par index) ; **URLs iCal** par studio (modale + re-auth **SHA-256**), cache **`icalCache`** ; création d’org avec **`studioNames: []`**.
- **`index.html`** — boucles calendrier sur **`S.studioNames.length`** ; **`STUDIO_COLORS`** + **`studioColor(si)`** (styles inline arrivées) ; légende **N** studios ; état initial **`studioNames: []`** jusqu’à sync **`config`**.
- **`admin.html`** — vue Organisation : **`renderStudioFields()`** / **`#studios-fields`** ; **`A.studioNames`** initial **`[]`** ; fallbacks procédures **`||[]`**.
- **`APP_VERSION` : 4.6.1** dans **`index.html`**, **`admin.html`**, **`compte.html`**, **`superadmin.html`**.

### v4.6.0 — Avril 2026
- **`superadmin.html`** — Super Administration : login (**SHA-256** vs **`/superAdmin/credentials`** : `username`, `pwdHash`), session **`sessionStorage`** `sa_session`, menu **Comptes** / **Organisations** / **Paramètres** / **Sécurité** ; déconnexion → **`index.html`** ; comptes org avec **`hashSimple`** (compat calendrier).
- **`/organizations`** — liste dynamique pour **`index.html`**, **`admin.html`**, **`compte.html`** (fallback tesson/nade).
- **`/orgs/{orgId}/icalFeeds`** — **`[{ url, studio }]`** consommé par **`sync-ical.js`** ; **`init-ical-feeds.js`** (init one-shot, SKIP si déjà présent).
- **`notify-departs.js`**, **`purge-unavailability.js`** — orgs via **`loadOrgs`** / **`/organizations`** (fallback tesson/nade).
- **`init-superadmin.js`** — credentials Super Admin + entrées **`/organizations`** tesson/nade (documenté § architecture).

### v4.5.5 — Avril 2026
- **`compte.html`** / **`admin.html`** — calendriers **Indisponibilités** : la grille peut **s’élargir** (colonnes **`minmax(min-content, 1fr)`**) pour afficher **« par … »** sans tronquer ; **`.section.section--unavail`** retire le **fond blanc** et la **bordure** de la carte sur cette vue uniquement (**pas de barre de défilement**).
- **Option UI** : case à cocher **« Afficher le détail (par qui) »** (même ligne que les toggles **Comptes** de l’admin), placée entre le texte d’aide et le compteur / résumé ; **défaut décochée** ; préférence **`localStorage`** **`menage_unavail_showby_v1`** (`'1'` = afficher **« par [by] »**). Partagée entre **`compte.html`** et **`admin.html`** ; côté admin, réglage **global** à la vue.
- **`APP_VERSION` : 4.5.5** dans **`index.html`**, **`admin.html`** et **`compte.html`**.

### v4.5.4 — Avril 2026
- **Firebase `/procedures/.../steps/{stepId}`** : champs optionnels **`createdBy`**, **`createdAt`**, **`updatedBy`**, **`updatedAt`** (dates en **`YYYY-MM-DD`** locale). Écriture côté **`admin.html`** à la création d’étape, après blur **shortDesc / longDesc**, après upload / remplacement **photo** ; **pas** après réordonnancement **▲▼**. Helper **`adminActor()`** (prénom session ou **`"admin"`** sans auth). Validation d’une suggestion **nouvelle étape** : **`createdBy` / `createdAt`** issus de **`suggestedBy`** et du timestamp **`createdAt`** de la suggestion (conversion locale) ; pas de **`updated*`** à la validation.
- **Copie d’étape (admin)** : report de **`createdBy` / `createdAt`** si présents sur la source ; **`updatedBy` / `updatedAt`** toujours posés pour tracer l’auteur de la copie ; sans **`createdBy`** source, champs création absents (affichage **« — »**).
- **Affichage admin** : traçabilité dans **`.proc-step-body`**, sous le **textarea** `longDesc` (largeur colonne texte). **Calendrier** : même libellés **à droite des étoiles** dans l’onglet **Procédure** ; **indicateur** suggestions en attente (**`onValue`** **`procedureSuggestions`**, flèche orange animée, compteur, tooltip).
- **`index.html`** : pastilles **Indispo** — **contour intérieur** animé sur **`.unavail-pip`** (couleur alignée sur la bordure indispo **`#e8a8a8`**).
- **`APP_VERSION` : 4.5.4** dans **`index.html`** et **`admin.html`** ; **`compte.html`** reste en **4.5.3** (indisponibilités **v4.5.3** inchangées côté version affichée).

### v4.5.3 — Avril 2026
- **Firebase** : valeurs sous **`…/unavailability/{prenom}/dates/{YYYY-MM-DD}`** — **`{ by: string }`** pour la traçabilité ; **`true`** (historique) toujours lu et affiché comme indispo sans auteur.
- **`compte.html`** / **`admin.html`** : **`set`** avec **`{ by }`** ; calendriers indispo : ligne **« par … »** (9px, italique, gris) en bas des cases rouges si **`by`** connu.
- **`index.html`** : normalisation **`S.unavailability`** avec **`{ by }`** ; modale pastille **Indispo** : **« par … »** si présent.
- **`APP_VERSION` : 4.5.3** dans **`index.html`**, **`admin.html`** et **`compte.html`**.

### v4.5.2 — Avril 2026
- **`admin.html`** : vue **Indisponibilités** — résumé en bas de page des ménagères ayant des indispos **futures** (tri par nombre décroissant, couleurs **`cleanerColor`**). Listener **`onValue`** sur **`/orgs/{orgId}/unavailability/`** pour alimenter ce résumé global (le calendrier par personne conserve son listener **`…/unavailability/{prenom}/dates`**).
- **`compte.html`** : vue **Indisponibilités** — ligne **« Vous avez X … à venir »** si au moins une date future (données du listener **`dates`** existant).
- **`APP_VERSION` : 4.5.2** dans **`index.html`**, **`admin.html`** et **`compte.html`**.

### v4.5.1 — Avril 2026
- **`admin.html`** : entrée menu **Indisponibilités** (après **Légende**), hash **`#indisponibilites`** — calendrier d’indisponibilités par intervenante (**`menage: true`**), même logique / style que **`compte.html`** ; listener **`onValue`** rebond sur changement de sélection.
- **`APP_VERSION` : 4.5.1** dans **`admin.html`**.

### v4.5.0 — Avril 2026
- **Indisponibilités** : schéma **`/orgs/{orgId}/unavailability/{prenom}/dates/{YYYY-MM-DD}`** — saisie en **date locale** ; purge cron en **seuil UTC** sur les clés (documenté § **`/unavailability`**).
- **`compte.html`** : vue **Indisponibilités** (menu burger, **`#indisponibilites`**), calendrier tactile, optimistic + rollback, mois indépendant du Dashboard.
- **`index.html`** : **`S.unavailability`** (normalisation **`dates`**), bouton **Indispo**, pastilles sur le calendrier, modale info ; **`APP_VERSION` : 4.5.0**.

### v4.4.0 — Avril 2026
- **`compte.html`** : page **intervenante** (menu burger) — **Dashboard** (KPIs mois, historique, règle **`assignSig`** pour les heures, prochain départ aligné sur les libellés du calendrier) et **Compte** (mot de passe).
- **`index.html`** : clic sur le **prénom** → **`compte.html`** ; suppression de la modale **Mon compte** et des fonctions **`openAccountMenu`** / **`_saveOwnPassword`**.
- **`purge-unavailability.js`** + **`.github/workflows/purge-unavailability.yml`** : purge mensuelle des indisponibilités **> 3 ans** (UTC), schéma **`/unavailability/{prenom}/dates/{YYYY-MM-DD}`** documenté dans le README.
- **`APP_VERSION` : 4.4.0** dans **`index.html`**.

### v4.3.4 — Avril 2026
- **Calendrier (`index.html`)** — **Note d’assignation** : enregistrement de **`noteBy`** (auteur) lorsque la **note** est non vide à la sauvegarde admin (**`_sa`** / **`assignActorLabel()`**) ; **`noteBy: null`** si la note est vidée.
- **Calendrier** : indicateur **📝** sur le libellé des **départs** lorsqu’une note existe (trim).
- **Ménagère non assignée** : affichage **lecture seule** de la note (auteur **noteBy** ou **l’administration** si absent) dans la pop-up **M’assigner**.
- **Ménagère assignée** : **3ᵉ onglet** **📝** (orange, compact) dans la modale **Mon intervention** si une note existe ; contenu en lecture seule ; onglets principaux **Mon intervention** / **Procédure** inchangés.
- **Self-assign / retrait** : conservation de **`noteBy`** lorsque l’objet assignation est réécrit.
- **`APP_VERSION` : 4.3.4** dans `index.html` et `admin.html`.

### v4.3.3 — Avril 2026
- **Admin (`admin.html`)** : **Procédure** — (1) suppression de **`forceFullRebuild=sugs.length>0`** qui empêchait le rendu incrémental des **étapes officielles** dès qu’une suggestion existait ; (2) **cause principale** du rechargement des **photos orange** : à **chaque** appel de **`renderProcedures()`** (y compris après un blur sur une étape officielle), le bloc **`proc-suggestions-block`** était entièrement refait en **`innerHTML`**, ce qui **recréait** les vignettes suggestion. Désormais une **signature** (ids + champs affichés) évite de toucher au DOM des suggestions si leurs données n’ont pas changé.
- **Calendrier (`index.html`)** : onglet **Procédure** — rendu **incrémental** des étapes (coches **Fait** / notes **étoiles**) pour ne pas recréer les **`<img>`** à chaque sync Firebase, sur le même principe que l’admin.
- **`APP_VERSION` : 4.3.3** dans `index.html` et `admin.html`.

### v4.3.2 — Avril 2026
- **Calendrier (`index.html`)** : suggestion d’étape — interface d’envoi **bloquée pendant** compression / upload / RTDB (libellé **Envoi en cours…**, texte d’attente, pas de double clic, fond modal inactif) ; toast de succès court **« Suggestion envoyée. »** ; suppression du paragraphe d’aide sur la signification des **étoiles** dans l’onglet Procédure (gain de place).
- **Admin (`admin.html`)** : après **Copier** une étape vers un autre studio, le toast rappelle explicitement que la **photo n’est pas copiée**.
- **Nettoyage** : retrait de **`renderSettings`** et du stub **`toggleSettings`** dans `index.html` (jamais appelés ; champs `name-s1` / `name-s2` inexistants sur le calendrier).
- **`APP_VERSION` : 4.3.2** dans `index.html` et `admin.html`.

### v4.3.1 — Avril 2026
- **Suggestions — validation fiable avec photo** : alignement Storage calendrier / admin sur **`orgs/{orgId}/procedures/{studio}/{id}.jpg`** ; à la validation, création de l’étape avec **`id` = `suggestionId`** (**`set`** sur **`steps/{suggestionId}`**, plus de **`push`** pour ce cas) pour **ne pas déplacer** le JPEG ; **`photoUrl`** repris depuis RTDB ; plus de **`getBytes`** / ré-upload à la validation (cause fréquente d’échec total auparavant).
- **Refus suggestion** : suppression du fichier via **`procedureStoragePath(si, suggestionId)`** (même convention que les étapes).
- **Garde-fou** : toast si une étape existe déjà sous le même id (cas anormal).
- **Docs** : README — nouvelle sous-section **« Rétrospective — pourquoi la validation cassait »** ; `APP_VERSION` **4.3.1**.

### v4.3.0 — Avril 2026
- **Calendrier (`index.html`)** : onglet **Procédure** dans la modale ménage (intervenante assignée, auth activée) — coches **Fait**, notes **ratings**, sous-modale **+** : métadonnées **`procedureSuggestions/`** + envoi photo suggestion (chemins Storage affinés en **v4.3.1**).
- **Admin (`admin.html`)** : suggestions filtrées par studio (encadré orange), **Valider** / **Supprimer** (modale intégrée), moyenne des notes en demi-étoiles sous la corbeille, suppression d’étape étendue (nettoyage `stepFeedback` sur tous les rapports via `update` multi-chemin)
- **Données** : conservation de **`stepFeedback`** lors des changements d’assignation (`syncCleaningReportAfterAssignmentChange`, comme les heures)
- **Docs** : README (schéma, sécurité v4.3.0, comportement index/admin) ; commentaire règles en tête de `admin.html` ; `APP_VERSION` **4.3.0** à la sortie de cette release
- **Scripts non modifiés** : `sync-ical.js`, `notify-departs.js`, `migrate.js` — aucune référence aux suggestions

### v4.2.1 — Avril 2026
- **Admin — Procédures** : nouvelle étape **en tête** ; flèches **▲▼** ; zone photo unifiée ; **Copier** les **textes seulement** (pas de photo, phrase dans la modale) ; après copie, le menu **Studio** reste sur le studio en cours ; **rendu incrémental** de la liste pour ne pas recharger les images quand seules les descriptions changent ; suppression d’étape + fichier Storage `…/{studio}/{stepId}.jpg` ; modales intégrées **remplacer photo** / **supprimer** / **copier** ; code nettoyé (plus de logique copie / partage de photo ni `getBytes` pour les procédures)
- **Versions affichées** : `APP_VERSION` **4.2.1** dans `index.html` et `admin.html` (aligner avec ce README à chaque release)

### v4.2.0 — Avril 2026
- **Admin — Procédures & préparation studio** : étapes par studio (`/orgs/{orgId}/procedures/...`), photos JPEG dans Storage (`orgs/{orgId}/procedures/{studioIndex}/{stepId}.jpg`), compression côté navigateur (max 640 px, qualité ~0,48) ; enregistrement au blur / après upload
- **Admin — Navigation** : menu burger avec **cinq vues** — **Dashboard** (stats, exports, historique, déconnexion), **Procédure**, **Comptes** (réglages + journal d’activité), **Organisation** (noms des studios), **Légende** (aide + sync + version) ; ordre des entrées du haut vers le bas comme ci-dessus ; libellé court **Procédure** dans le menu ; topbar sans « Planning Ménage » ; hashes **`#dashboard`**, **`#procedures`**, **`#comptes`**, **`#organisation`**, **`#legend`** (et **`#general`** → dashboard) ; focus renvoyé sur le burger à la fermeture du tiroir
- **Index** : badge admin = lien `admin.html` ; compte non-admin = bouton ouvrant la modale « Mon compte »
- **Versions affichées** : `APP_VERSION` **4.2.0** dans `index.html` et `admin.html` (aligner avec ce README à chaque release)

### v4.1.0 — Avril 2026
- **Comptes rendus terrain** (`cleaningReports`) : durées par intervenante, commentaire et commande **communs** ; conservation des données lors de l’ajout d’une 2ᵉ intervenante ; purge si plus aucune assignation ou si la réservation disparaît
- **Calendrier** : contour sur le badge prénom lorsque des heures sont renseignées ; modale ménage (ordre des sections, croix fermeture, fermeture après enregistrement) ; correctif `onclick` + JSON pour **M’assigner** / sauvegarde
- **Admin** : historique avec date **jj/mm/aa**, studio **S1/S2**, colonne **Heures** (total ligne) ; export Excel détail réordonné et sans colonnes Arrivée / Note ; récap avec **Total heures** par intervenante
- **Version affichée** : `APP_VERSION` **4.1.0** dans `index.html` et `admin.html` (aligner avec ce README à chaque release)

### v4.0.0 — Avril 2026
- **Multi-organisations** : données sous `/orgs/{orgId}/` ; orgs `tesson` (défaut) et `nade`
- **localStorage** `menage_org_v1` ; écran organisation + liste org sur la connexion ; rechargement si changement d’org au login
- **Org sans comptes** : écran dédié + accès admin pour configuration ; attente **`adminConfig`** avant routage
- **Mode sans auth** : badge **Admin** (lien admin), bouton **Accueil** (retour choix d’organisation)
- **Changement d’org au login** : écran **Changement d’organisation** + calendrier masqué par défaut jusqu’à affichage
- **admin.html** : org obligatoire, topbar ; cases à cocher auth + Telegram, **`telegramEnabled`** ; légende 🧹/👑 dans **Légende & synchronisation**
- **sync-ical.js** / **notify-departs.js** : boucle par org ; org sans URL iCal = sync iCal ignorée pour cette org ; respect de **`telegramEnabled`**
- **migrate.js** : copie one-shot racine → `/orgs/tesson/` sans suppression racine
- **.gitignore** : ne pas versionner les JSON de compte de service dans `Firebase/`
- Comptes : champ optionnel **`sharedWith`** (non utilisé en UI, documenté)

### v3.2.0 — Avril 2026
- Accès admin via session + rôle 👑 ; lien admin sur le badge prénom

### v3.1.1 — Avril 2026
- Journal d’activité : rotation automatique (450 entrées max)

### v3.1.0 — Avril 2026
- Journal d’activité Firebase

### v3.0.0 — Avril 2026
- Authentification par rôle, admin.html, etc.

### v2.4.0 — Avril 2026
- Export Excel, sync iCal v3, notify départs

### v2.3.0 — Avril 2026
- sync-ical mode fusion 24 mois

### v2.2.0 — Avril 2026
- KPIs, filtres arrivées/départs

### v2.0.0 — Mars 2026
- Firebase + GitHub Actions

### v1.0.0 — Mars 2026
- Calendrier + localStorage + GitHub Pages

---

*Développé avec Claude (Anthropic) — Mars/Avril 2026*

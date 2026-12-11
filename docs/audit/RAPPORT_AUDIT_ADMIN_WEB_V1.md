# Audit du portail web d'administration CLEA — V1.0 « Essentials »

**Dépôt audité :** `admin-portal` — branche `main`, commit `2af64255b6439fc54c34920494ff42f4baffa963` (« feat: creation de la partie connexion... », 26/06/2026).
**Date de l'audit :** 3 décembre 2026.
**Périmètre :** portail web d'administration Vue.js, V1.0, avec vérification de la préparation V4/V5.
**Mode :** lecture seule. Aucun fichier du projet n'a été modifié, à l'exception de ce rapport. Aucune dépendance n'a été installée, aucun build n'a été lancé.

> **Convention de lecture.** Les faits observés sont cités avec leur chemin et, quand utile, leur numéro de ligne. Les recommandations sont introduites par « Recommandation ». Les points déduits du back-end voisin mais non exécutés sont signalés comme tels. Les statuts utilisés sont uniquement : ✅ Terminé, 🟡 Partiel, 🔴 Absent, ⚪ Non vérifié, ➕ Hors périmètre V1.

> **Avertissement de périmètre — deux états du dépôt.** Le dépôt contient une branche distante `origin/principal` (commit `0fa7aef`, 23/08/2026), plus récente que `main` et **non fusionnée**. L'audit principal porte sur l'état livré `main`. La branche `principal` est analysée séparément au §2.6 et au §13 ; elle corrige une partie des P0 mais introduit d'autres défauts. Si la version à livrer est `principal`, les conclusions sur l'authentification et l'avancement doivent être réévaluées.

---

## 1. Résumé exécutif

1. **Périmètre.** Audit de `admin-portal` @ `main` `2af6425` (03/12/2026), en lecture seule ; `origin/principal` (`0fa7aef`, non fusionnée) analysée à part.
2. **État global.** Coquille UI crédible (5 vues, 1 200 lignes), mais **aucun parcours métier de bout en bout** ; toutes les pages sauf le login sont alimentées par des données en dur.
3. **Avancement V1.** **22,5 %** (A 70 %, B 30 % ; A1 50 %, A2 0 %, B1/B2 50 %, B3–B6 0 %). Si `origin/principal` était la référence : **≈57,5 %**, mais la branche n'est pas fusionnée et plusieurs pages y sont cassées.
4. **Risque 1 — login impossible.** Appel `GET /sanctum/csrf-token` (route inexistante ; Sanctum expose `/sanctum/csrf-cookie`), puis lecture de `response.data.token` alors que l'API renvoie `access_token`.
5. **Risque 2 — session non maîtrisée.** Aucun en-tête `Authorization` n'est envoyé ; le jeton est stocké dans `localStorage`, loggé en console, sans expiration côté serveur ; la déconnexion n'existe pas.
6. **Risque 3 — rôle non vérifié.** La garde de routes ne teste qu'une valeur truthy dans `localStorage` ; le login accepte tout compte, y compris non administrateur. L'API admin est protégée, mais l'interface ne l'est pas.
7. **Risque 4 — build non reproductible.** `vue-router` est importé mais absent de `package.json` et de `package-lock.json` ; `node_modules` est absent ; `npm audit` remonte **8 alertes high**.
8. **Risque 5 — confidentialité.** L'API admin `UserResource` renvoie des champs dérivés du cycle (`luteal_phase_length`, `menstrual_cycles_count`, `last_period_prediction_viewed_at`), à retirer avant tout branchement du portail.
9. **Façade.** Dashboard, utilisatrices, contenus et coachs affichent des chiffres et des actions factices ; « Suspendre » affiche un `alert` de succès sans appel API ; 40 occurrences de `<button>`, seulement 4 `@click` (hors submit du formulaire de login).
10. **Verdict : loin d'être prêt** pour la V1. Les P0 sont détaillés au §14 (auth, build, rôle, déconnexion, confidentialité, suppression des fausses actions).

### 1.1 Méthode de pondération

| Niveau | Poids | Détail |
|---|---:|---|
| **A — exigences explicites** | **70 %** | RF-AUTH-03 = 35 %, RF-AUTH-05 = 35 % |
| **B — exploitation recommandée** | **30 %** | 6 fonctionnalités × 5 % (dashboard, utilisatrices, contenus, admins/rôles, audit, supervision) |

Barème : ✅ = 1 ; 🟡 = 0,5 ; 🔴 = 0 ; ➕ = exclu du calcul. Aucun crédit n'est accordé pour une page dont les données sont factices au-delà du crédit « partiel » explicité.

**Calcul sur `main` :** A1 🟡 = 17,5 % ; A2 🔴 = 0 % ; B1 🟡 = 2,5 % ; B2 🟡 = 2,5 % ; B3–B6 🔴 = 0 % → **22,5 %**. Score du seul niveau A : **25 %**.
La gestion des contenus est comptée 🔴 et non 🟡 : la page `ContentMgr.vue` est une liste statique, sans éditeur, sans formulaire de création, sans publication ni dépublication. Une page factice ne vaut pas une fonctionnalité partielle.
**Variante `origin/principal` :** A1 🟡 = 17,5 % ; A2 ✅ = 35 % ; B1 🔴 (bug d'exécution) = 0 % ; B2 🟡 = 2,5 % ; B4 🟡 = 2,5 % ; les autres B = 0 % → **57,5 %**. Cette variante n'est pas le code livré et n'est pas testée à l'exécution.

---

## 2. Informations techniques relevées

### 2.1 Dépôt, gestionnaire de paquets et applications voisines

| Élément | Constat | Preuve |
|---|---|---|
| Type de dépôt | Dépôt Git **dédié** au portail d'administration ; pas de monorepo dans l'arbre de travail | `git rev-parse --show-toplevel` = `admin-portal` ; `git ls-files` ne contient que ce portail |
| Remote | `git@github.com:CLEA-Dev/CleaWeb.git` | `git remote -v` |
| Gestionnaire de paquets | **npm**, lockfile `package-lock.json` v3 | `package.json`, `package-lock.json:1-20` |
| Workspaces | Aucun | `package.json` |
| Autres applications web | `../public-portal` : site public **Nuxt 4.5.2 / Vue 3.5.41 / TypeScript**, dépôt Git séparé ; contient une page `/connexion` non fonctionnelle (« L'authentification ne sera véritablement activée qu'au lancement. Rien n'est envoyé », `app/pages/connexion.vue:106-109`). Ce n'est **pas** le portail d'administration. | `../public-portal/package.json`, `../public-portal/nuxt.config.ts`, `../public-portal/app/pages/connexion.vue` |
| Back-end | `../backend` : Laravel 13.8, Sanctum 4, PostgreSQL, dépôt Git séparé | `../backend/composer.json`, `../backend/routes/api.php` |
| Application mobile | `../mobile-app` : Android Kotlin/Jetpack Compose, dépôt Git séparé ; ne fait pas partie du portail | `../mobile-app/README.md`, `../mobile-app/app/` |
| Branche distante non fusionnée | `origin/principal`, 3 commits après `main`, 10 fichiers modifiés | `git log origin/principal --oneline`, `git diff --stat main origin/principal` |

**Constat.** Le portail d'administration est bien une application web distincte de l'application mobile et du site public. Aucun espace coach fonctionnel n'a été trouvé dans `admin-portal` ; la page `CoachValid.vue` est une **maquette** de validation de coachs (niveau C, V4). L'architecture observée est bien à trois niveaux : client web/mobile → API REST Laravel → PostgreSQL ; le portail ne contient aucune logique d'accès direct à la base et doit passer par l'API.

### 2.2 Pile technique et versions

| Élément | Version observée | Preuve |
|---|---|---|
| Vue | **3.5.38** (déclarée `^3.5.34`) | `package-lock.json:1729-1732` |
| Vite | **8.0.16** (déclarée `^8.0.12`) | `package-lock.json:1652-1655` |
| Plugin Vue Vite | 6.0.6 | `package-lock.json` |
| Langage | **JavaScript** uniquement ; aucun TypeScript, aucun `tsconfig.json` | `find` sur le dépôt |
| CSS | Tailwind CSS 4.3.1 + DaisyUI 5.5.1-beta.2 | `package.json`, `src/style.css:1-2` |
| Icônes | `lucide-vue-next` 1.0.0 | `package-lock.json:1440-1443` |
| Client HTTP | **Axios** 1.18.1 | `package-lock.json:822-825` |
| Vue Router | **Importé mais non déclaré** : `import { createRouter, createWebHistory } from "vue-router"` | `src/router/index.js:1` ; absent de `package.json` et de `package-lock.json` |
| State management | **Aucun** (ni Pinia, ni Vuex) | `package.json`, `src/main.js` |
| Formulaires / validation | Aucune bibliothèque ; attributs HTML `required` uniquement | `src/views/login.vue:38-60` |
| Graphiques | Aucune bibliothèque ; zone vide « espace pour les graphique » | `src/views/Dashboard.vue:60` |
| Internationalisation | Aucune (`vue-i18n` absent) ; textes français/anglais en dur | `package.json`, vues |
| Tests | **Aucun** framework, aucun fichier de test, aucun script `test` | `package.json`, `find` |
| Lint / formatage | **Aucun** ESLint, Prettier ou équivalent | `package.json`, `find` |
| Node / npm de l'environnement d'audit | Node v26.14.0, npm 11.21.3 | `node -v`, `npm -v` |

**Point bloquant build.** `vue-router` est une dépendance directe du code (`src/main.js:4`, `src/router/index.js:1`, `src/views/login.vue:102`) mais n'est déclarée ni dans `package.json` ni dans `package-lock.json`. Un `npm ci` sur un environnement propre ne l'installera pas ; `vite build` échouera sur la résolution de `vue-router`. Le build n'est donc **pas reproductible** en l'état. La branche `principal` présente le même défaut.

### 2.3 Organisation du code et conventions

- Organisation **par type**, pas par domaine : `src/views` (5 vues), `src/components` (1 composant inutilisé), `src/services` (1 instance Axios), `src/router` (1 fichier), `src/assets`.
- Aucun composable, aucun store, aucun module d'API par domaine, aucun composant réutilisable de tableau, de formulaire, de modale ou de confirmation.
- Une seule instance Axios (`src/services/api.js`) ; le login est le seul appel API réel.
- Alias d'import : aucun ; chemins relatifs partout.
- Noms de fichiers incohérents : `login.vue` et `users.vue` en minuscules, `Dashboard.vue`, `ContentMgr.vue`, `CoachValid.vue` en camel/Pascal. Nom de route `ContetManagement` (faute de frappe) dans `src/router/index.js:27`.
- Code mort : `src/components/HelloWorld.vue` (composant Vite par défaut, non importé), `src/assets/hero.png`, `src/assets/vite.svg`, `src/assets/vue.svg` (importés uniquement par `HelloWorld.vue`), `public/favicon.svg` (logo Vite violet).
- Documentation : `README.md` est le modèle Vite par défaut, sans rapport avec CLEA. Aucun guide de contribution, aucune doc d'API, aucune maquette dans le dépôt. Aucun fichier SRS/SDD trouvé (recherche `*srs*`, `*sdd*`, `*.pdf`, `*.docx` : aucun résultat).

### 2.4 Configuration, build et déploiement

| Élément | Constat | Preuve |
|---|---|---|
| Variables d'environnement | **Aucune** dans le dépôt : pas de `.env.example`, aucun `import.meta.env` sur `main` | `find` ; `grep VITE_` |
| URL d'API | **Codée en dur** : `https://clea.hercialabs.com` | `src/services/api.js:4` |
| Proxy de développement | Aucun | `vite.config.js:1-8` |
| Sortie de build | `dist` ignoré par Git | `.gitignore:13` |
| Sourcemaps | Aucune option `build.sourcemap` ; valeur par défaut Vite = `false` | `vite.config.js` |
| Docker | Aucun `Dockerfile`, aucun `docker-compose` | `find` |
| Nginx / serveur web | Aucune configuration | `find` |
| CI/CD | Aucun `.github`, aucun workflow | `find` |
| `index.html` | `lang="en"`, titre `clea-admin`, favicon Vite | `index.html:2,7` ; `public/favicon.svg` |
| Licence | Aucune | `find LICENSE*` |

**Conséquence.** L'application ne peut pas être déployée de façon reproductible : pas d'URL d'API par environnement, pas de fallback SPA documenté pour `createWebHistory`, pas d'en-têtes de sécurité. `createWebHistory` exige que le serveur renvoie `index.html` pour toute route profonde ; sans configuration Nginx, un accès direct à `/users` peut renvoyer un 404 avant même le chargement de Vue.

### 2.5 Documentation et identité visuelle

- Aucun document SRS/SDD dans le dépôt ni dans les dépôts voisins. L'audit s'appuie donc sur le périmètre fourni dans la mission. **Non vérifié :** les exigences exactes du SRS/SDD au-delà de celles citées.
- Identité : vert émeraude, orange, gris ardoise. Le brun mentionné dans la mission n'apparaît pas. Le logo CLEA est utilisé sur le login (`src/assets/CLEA_logo.jpeg`, 36 Ko) dans un carré noir.
- Reliquats du template Vite : favicon violet, `HelloWorld.vue`, logos Vue/Vite, titre `clea-admin`. Cela nuit à la crédibilité et à la charte.
- Aucun mode sombre ; aucune charte typographique documentée.

### 2.6 Branche `origin/principal` — écart non fusionné

`origin/principal` contient 3 commits de plus que `main` : `73f98f4` (« Authentification, Profil et Dashboard dynamiques »), `9b9be25` (« gestion des utilisateurs »), `0fa7aef` (« build vérifié et variables d'environnement configurées »). Elle modifie 10 fichiers (+1 116 / −725 lignes) et ajoute `src/views/profil.vue`.

**Ce qu'elle apporte :**
- `src/services/api.js` : baseURL via `import.meta.env.VITE_API_URL`, intercepteur `Authorization: Bearer`, fonctions `seConnecter`, `seDeconnecter`, `getMonProfil`, `fetchUsers`, `createUser`, `updateUserStatus`, `deleteUser`, etc.
- `src/views/login.vue` : état `isLoading`, bouton désactivé, utilisation de `access_token`, message d'erreur.
- `src/App.vue` : bouton `Logout` avec `@click`, appel API, nettoyage `access_token`/`user`, redirection ; nom/e-mail issus du `localStorage`.
- `src/views/users.vue` : liste réelle via `/admin/users`, recherche, filtres rôle/statut, pagination, création, changement de statut, suppression avec `confirm`, export CSV.
- `src/views/profil.vue` : consultation/mise à jour du profil et du mot de passe.

**Défauts constatés sur cette branche (analyse statique) :**
- **Toujours aucun contrôle de rôle** : la garde de `src/router/index.js` teste `access_token` ou `token`, pas le rôle ; le login accepte tout compte.
- **Jeton toujours en `localStorage`**, avec `user` en clair ; `console.log('Connexion réussie :', data)` logge la réponse contenant le jeton.
- **Endpoints inexistants** : `fetchArticles()` appelle `/articles` au lieu de `/admin/content/articles` ; `fetchCategories()` appelle `/categories` au lieu de `/admin/content/categories` ; `deleteArticle()` appelle `/articles/{id}` ; `fetchCoachApplications()` appelle `/coaches/applications` (aucune route back-end) ; `fetchDashboardData()` (défini mais non utilisé) cible `/dashboard-summary`, absente.
- **Dashboard cassé à l'exécution** : `src/views/Dashboard.vue` fait `utilisatrices.value = res.data.users || res.data` ; l'API renvoie `{ data, links, meta }`, donc `utilisatrices` devient un objet et `utilisatrices.value.filter(...)` lève une `TypeError` (`totalCoaches`).
- **Mot de passe** : `updateMonMotDePasse()` utilise `PATCH /user/password` alors que la route back-end est `PUT /api/user/password` (`../backend/routes/api.php:34`) → 405.
- **Aucun `.env.example`** : `VITE_API_URL` est requis mais non documenté ; `.env` est ignoré (`.gitignore`), donc un clone neuf ne sait pas quelle URL utiliser.
- **Pas de build vérifiable** : `vue-router` reste absent de `package.json`/`package-lock.json` ; le commit « build vérifié » ne suffit pas à rendre le build reproductible.

**Conclusion.** La branche `principal` est une base de travail utile, mais elle ne peut pas être considérée comme « faite » : elle déplace le problème (login qui marche peut-être) sans régler le contrôle d'accès, la confidentialité, les endpoints de contenu et les tests. Elle doit être revue, corrigée, puis fusionnée ; elle ne change pas le verdict sur `main`.

---

## 3. Tableau de couverture des fonctionnalités V1 (niveaux A et B)

> Les preuves ci-dessous sont celles de `main`. Les éléments de `origin/principal` sont signalés par « (principal) ».

| Code | Fonctionnalité | Statut | Preuves | Écarts constatés | Effort | Priorité |
|---|---|---|---|---|---|---|
| **RF-AUTH-03** | Connexion sécurisée de l'administrateur, message d'erreur si identifiants incorrects, accès refusé | 🟡 Partiel | Formulaire : `src/views/login.vue:28-91` ; gestion d'erreur : `:109-133` ; client Axios : `src/services/api.js:3-10` ; API : `../backend/app/Http/Controllers/AuthController.php:13-35` | Appel CSRF vers une route inexistante (`/sanctum/csrf-token`) ; lecture de `response.data.token` au lieu de `access_token` ; aucun en-tête `Authorization` ; aucun contrôle de rôle ; pas d'état de chargement ; pas de limitation dédiée ; le libellé « Email ou Nom d'utilisateur » ne correspond pas à l'API (email uniquement) ; le `console.log` expose le jeton | M | **P0** |
| **RF-AUTH-05** | Déconnexion : destruction des jetons de session, redirection | 🔴 Absent | `src/App.vue:45-47` : `Logout` est un `<div>` sans `@click` ; l'endpoint existe côté back-end (`AuthController.php:37-44`) mais n'est jamais appelé | Aucun appel `POST /api/logout` ; aucun nettoyage de `localStorage` ; aucune redirection ; le jeton reste valide (et n'expire jamais, cf. §6.4) | S | **P0** |
| **B1** | Tableau de bord avec indicateurs (inscriptions, actives, rétention, synchronisation) | 🟡 Partiel | `src/views/Dashboard.vue:15-52` (4 KPI), `:60` (zone graphique vide), `:62-77` (activités), `:78-141` (dernières inscriptions) | 100 % de données en dur : 12 482 utilisatrices, 342 coachs, 1 894 articles, 42,5 k$ ; aucun appel API ; pas de MAU/DAU, rétention J7/J30, taux de synchronisation ; pas de sélecteur de période ; « Revenus » relève de la V5 ; incohérence avec `users.vue` (1 248) et `ContentMgr.vue` (128) | L | P1 |
| **B2** | Liste et recherche des comptes utilisatrices, actions de support (désactivation, aide à la récupération) | 🟡 Partiel | `src/views/users.vue:24-41` (stats), `:43-132` (tableau), `:176-232` (données mock) | 3 lignes en dur ; pas de champ de recherche ; filtres sans `v-model` ; pagination factice (1–10 sur 12 842) ; boutons voir/suspendre/désactiver sans handler ; export CSV et « Nouvelle utilisatrice » sans handler ; aucune confirmation ; aucun journal ; avatars Unsplash externes | L | P1 |
| **B3** | Gestion des contenus éducatifs (guides, astuces, planning familial) | 🔴 Absent | `src/views/ContentMgr.vue:6-59` (catégories/articles en dur) ; boutons sans handler `:77-84`, `:99-107`, `:199-209` | Aucun éditeur, aucun formulaire de création/édition, aucune prévisualisation, aucune publication/dépublication, aucun versionnement, aucune validation médicale, aucun upload d'image ; « Live Sync » est un badge décoratif ; les catégories ne correspondent pas aux catégories back-end ; aucune astuce quotidienne | L | P1 |
| **B4** | Gestion des comptes administrateurs et des rôles | 🔴 Absent | Aucune vue ni route ; back-end : `../backend/routes/api.php:127-138` et `UserPolicy.php` | Aucune page de gestion des admins, aucun changement de rôle, aucune matrice de permissions, aucun écran de désactivation d'un admin ; le back-end expose pourtant `POST/PUT/PATCH/DELETE /api/admin/users` | M | P1 |
| **B5** | Journal d'audit des actions administratives | 🔴 Absent | Aucun composant, aucun service, aucune route ; back-end : aucune table/journal d'audit (`grep audit/activity_log` : aucun résultat) | Ni « qui, quoi, quand » côté portail, ni persistance côté back-end ; les événements `UserCreated`, `UserUpdated`, `UserDeleted` sont dispatchés mais sans listener d'audit | L | P1 |
| **B6** | Supervision technique (API, files, notifications, erreurs) | 🔴 Absent | Aucune vue ni route ; l'endpoint `/up` existe (`../backend/bootstrap/app.php`) mais n'est pas appelé | Aucun indicateur de santé API/DB/queue, aucun suivi des notifications, aucun lien Sentry/Telescope, aucune page d'erreur de repli | M | P2 |
| **C** | Validation/modération des profils de coachs (V4) | ➕ Hors périmètre V1 | `src/views/CoachValid.vue` (maquette) ; back-end : aucune route `coach` | Page entièrement factice ; « Validation Groupée » sans handler ; aucun justificatif consultable ; aucun endpoint back-end. Sur `principal`, appelle `/coaches/applications` → 404 | XL (V4) | — |

**Lecture.** Le niveau A est le seul dont une partie existe réellement (le formulaire de login), mais il est cassé de bout en bout. Le niveau B n'est représenté que par des écrans de démonstration. Le niveau C est une maquette, non comptée.

---

## 4. Couverture des exigences non fonctionnelles

| Code | Exigence | Statut | Preuves | Écarts / recommandations | Effort | Priorité |
|---|---|---|---|---|---|---|
| **ENF-S1 / S2** | Confidentialité des données de santé ; aucune donnée de cycle ou de planification familiale affichée/exportée par le portail | 🟡 Partiel | Aucune vue n'affiche de données de cycle ; aucun `v-html` ; aucun export actif sur `main` (`users.vue:11-14` est inerte) ; `UserResource.php:23-25` renvoie pourtant `luteal_phase_length`, `last_period_prediction_viewed_at`, `menstrual_cycles_count` | Risque **contractuel** : dès que la liste utilisatrices est branchée (ce que fait `principal`), ces champs transitent dans le navigateur, même s'ils ne sont pas affichés. Recommandation : supprimer ces champs de la ressource admin, créer un DTO « support » non sensible, auditer les exports et les logs. Les avatars `ui-avatars.com` de `principal` envoient le nom à un tiers. | M | P0 |
| **ENF-S3** | HTTPS/TLS, aucune ressource en clair | 🟡 Partiel | `baseURL: "https://clea.hercialabs.com"` (`src/services/api.js:4`) ; aucune URL `http://` dans le code applicatif | Aucune configuration HSTS/CSP/redirection HTTPS dans le dépôt ; le domaine de production n'était pas joignable depuis l'environnement d'audit (`curl` → `000`) ; **non vérifié** côté serveur. | S/M | P0 |
| **Accès administrateur** | Accès réservé aux administrateurs, vérification du rôle côté serveur, expiration de session | 🟡 Partiel | Back-end : `auth:sanctum` + middleware `admin` (`routes/api.php:127`, `EnsureUserIsAdmin.php:14-18`) + `UserPolicy` ; front : `router/index.js:44-61` ne teste qu'un token `localStorage` | Le back-end protège les routes `/api/admin/*`, mais le login n'est pas réservé aux admins, `is_active` n'est pas vérifié, les jetons n'expirent jamais et ne sont pas révoqués à la désactivation ; le portail affiche l'interface à tout compte. | M | P0 |
| **ENF-P1** | Réactivité : API < 2 s, pagination, états de chargement, pas d'appels redondants | 🟡 Partiel | Routes lazy (`router/index.js:7-35`) ; pagination back-end disponible (`ListUsersRequest`) ; aucun vrai appel API hors login | Aucun état de chargement (sauf `principal`), aucune pagination réelle, aucun timeout, aucune annulation, aucun cache ; non mesurable sans build ni API. | M | P1 |
| **ENF-P3** | Disponibilité : gestion des erreurs réseau, messages clairs, pages de repli | 🟡 Partiel | Login : `try/catch` et bandeau d'erreur (`login.vue:109-133`) ; back-end : `/up` | Aucun intercepteur 401/403/422/429/5xx, aucun retry, aucune page 403/404/500, aucun error boundary, aucune stratégie hors ligne ; login affiche un message générique pour toute erreur. | S/M | P1 |
| **ENF-E1** | Interface claire, accessible, en français, navigation cohérente | 🟡 Partiel | Textes majoritairement français ; contrastes vert émeraude corrects | `index.html:2` déclare `lang="en"` ; nombreux textes anglais (`Settings`, `Logout`, `Search data...`, `Content Dashboard`, `Create New Article`, `LIVE SYNC`) ; `text-slate-400` sur blanc ≈ 2,56:1 (sous le seuil AA 4,5:1) ; labels non associés aux champs ; boutons icônes sans `aria-label` ; sidebar non responsive ; pas de 404 ; pas d'état actif de navigation. | M | P1 |
| **ENF-T2** | Économie de bande passante : bundle, lazy loading, images, cache | 🟡 Partiel | Toutes les routes sont lazy (`router/index.js`) ; imports d'icônes ciblés ; pas de bibliothèque de graphiques ; source 168 Ko | Bundle **non mesuré** (build impossible) ; logo JPEG 36 Ko ; images Unsplash distantes ; aucun `loading="lazy"`, aucune dimension sur les avatars ; aucun cache HTTP ; `daisyui` en beta. | S/M | P2 |

---

## 5. Inventaire des pages et du routage

### 5.1 Table de routage

| Route | Composant | Rôle requis | Source de données | Qualification (§6) | Statut |
|---|---|---|---|---|---|
| `/login` | `src/views/login.vue` | Public | API réelle, mais **contrat cassé** | **Cassée** : le `GET /sanctum/csrf-token` renvoie 404 ; le login n'aboutit pas | 🟡 |
| `/` | `src/views/Dashboard.vue` | `requiresAuth` seulement (aucun rôle) | 100 % mock | **Factice** | 🟡 |
| `/users` | `src/views/users.vue` | `requiresAuth` seulement | 100 % mock | **Factice** | 🟡 |
| `/ContentMgr` | `src/views/ContentMgr.vue` | `requiresAuth` seulement | 100 % mock | **Statique** ; la fonctionnalité B3 est 🔴 (aucun éditeur) | 🟡 |
| `/CoachValid` | `src/views/CoachValid.vue` | `requiresAuth` seulement | 100 % mock | **Factice**, niveau C (V4) | ➕ |
| `*` (inconnue) | Aucun composant | — | — | **Absente** : pas de route 404 ; le layout s'affiche avec une zone vide | 🔴 |

**Notes de lecture :**
- Aucune route ne déclare de rôle (`meta.roles` absent). Le seul méta utilisateur est `requiresAuth` ; `hideNavigation` sert à masquer le layout sur le login (`router/index.js:8,15,22,29,35`).
- Toutes les routes sont chargées paresseusement (`() => import(...)`), ce qui est un point positif pour le découpage.
- `createWebHistory` (`router/index.js:40`) exige un fallback serveur ; aucune configuration de déploiement n'est fournie.
- Le composant `src/components/HelloWorld.vue` n'est importé nulle part : **orphelin**. Les assets `hero.png`, `vite.svg`, `vue.svg` ne sont utilisés que par ce composant.
- Le lien « Voir toutes les utilisatrices » du dashboard est un `href="#"` (`Dashboard.vue:82`), pas un `RouterLink` : il ne navigue pas vers `/users`.
- `/profil` existe uniquement sur `origin/principal` (hors arbre `main`) : il n'est pas compté dans l'inventaire de `main`, mais il est signalé comme travail non fusionné.

### 5.2 Garde de navigation

`src/router/index.js:44-61` :

```js
const isAuthenticated = localStorage.getItem("token");
if (requiresAuth && !isAuthenticated) next("/login");
```

**Constats :**
- La garde ne vérifie ni la validité, ni l'expiration, ni le rôle du jeton.
- N'importe quelle valeur truthy dans `localStorage` (par exemple `"x"`, ou la chaîne `"undefined"`) suffit.
- Aucun appel à `/api/user` pour valider la session côté serveur.
- Aucune redirection vers la route demandée après login (`router.push('/')` en dur, `login.vue:121`).
- Aucune page 403 ; un utilisateur non admin voit l'interface, puis recevrait des 403 s'il appelait l'API admin.
- Aucune page 404 ; une URL inconnue rend le layout avec un `<RouterView />` vide.

### 5.3 Pages manquantes pour la V1

| Page manquante | Justification | Priorité |
|---|---|---|
| 403 — accès refusé | Aucun rôle vérifié, aucune page de refus | P0 |
| 404 — page introuvable | Aucune route catch-all | P1 |
| 500 / erreur de repli | Aucun error boundary | P1 |
| Comptes administrateurs et rôles | Niveau B4 | P1 |
| Journal d'audit | Niveau B5 | P1 |
| Éditeur / prévisualisation de contenu | Niveau B3 | P1 |
| Détail d'une utilisatrice et actions de support | Niveau B2 | P1 |
| Supervision technique | Niveau B6 | P2 |
| Mot de passe oublié / réinitialisation | Support administrateur | P1 |
| Profil administrateur | Existe seulement sur `principal` | P1 |

---

## 6. Couche réseau et état

### 6.1 Client HTTP

`src/services/api.js:3-10` :

```js
const api = axios.create({
  baseURL: "https://clea.hercialabs.com",
  withCredentials: true,
  headers: { "X-Requested-With": "XMLHttpRequest", Accept: "application/json" },
});
```

| Point | Constat | Conséquence |
|---|---|---|
| URL de base | Codée en dur, une seule valeur | Impossible de cibler un environnement de recette/local ; risque d'écrire dans la production depuis un poste de développement |
| `withCredentials` | `true` | Inutile pour une auth par Bearer ; peut provoquer des erreurs CORS si l'origine du portail diffère de l'API |
| En-tête `Authorization` | **Absent** | Même avec un jeton correctement stocké, les appels protégés seraient 401 |
| Intercepteurs | **Aucun** | Pas de gestion 401/403/422/429/5xx, pas de redirection sur expiration |
| Timeout | **Aucun** (valeur Axios par défaut = 0, pas de limite) | Une requête bloquée peut laisser l'écran figé indéfiniment |
| Annulation | **Aucune** | Pas d'`AbortController` ; requêtes obsolètes possibles lors de la saisie |
| Retry | **Aucun** | Réseau instable (contexte terrain) non géré |
| Content-Type | Non défini explicitement | Axios sérialise les objets en JSON, mais les uploads multipart (contenus) nécessiteront un traitement spécifique |

### 6.2 Stockage du jeton

| Point | Constat | Preuve |
|---|---|---|
| Clé stockée | `localStorage.setItem('token', response.data.token)` | `src/views/login.vue:120` |
| Champ réel renvoyé par l'API | `access_token` | `../backend/app/Http/Controllers/AuthController.php:21-26` |
| Valeur réellement stockée | `undefined` (converti en chaîne `"undefined"` par `localStorage`) | Déduction directe : `response.data.token` n'existe pas |
| Envoi du jeton | Aucun en-tête `Authorization` | `src/services/api.js` |
| Exposition XSS | `localStorage` accessible à tout script de la page | Risque élevé |
| Journalisation | `console.log('Connexion reussie!', response.data)` logge le jeton et l'utilisateur | `src/views/login.vue:119` |
| Expiration | Aucune côté client ; côté serveur `'expiration' => null` | `../backend/config/sanctum.php:53` |
| Révocation | Aucune à la désactivation ou au changement de rôle | `ToggleUserStatusAction.php`, `ChangeUserRoleAction.php` |

**Recommandation.** Deux options cohérentes :
1. **Sanctum SPA stateful** : cookie de session `HttpOnly`, `Secure`, `SameSite=Lax/Strict`, CSRF via `/sanctum/csrf-cookie`, `withCredentials` maîtrisé, CORS allowlist. C'est la solution la plus robuste contre le vol de jeton par XSS.
2. **Bearer token** : stockage en mémoire + rafraîchissement, expiration courte, révocation serveur, CSP stricte, suppression de `console.log`. Le `localStorage` doit être abandonné pour un jeton d'administration.

### 6.3 Stores et nettoyage

- **Aucun store** (Pinia/Vuex absent). L'état est local aux composants (`ref`) ; il n'y a donc rien à « vider » au sens d'un store.
- `main` ne stocke que `token` dans `localStorage` ; aucun profil utilisateur, aucun rôle.
- `App.vue` affiche `Admin User` / `Super Admin` en dur (`:70-71`) : l'identité réelle n'est jamais chargée.
- La déconnexion n'existant pas, le jeton reste dans `localStorage` après fermeture de l'onglet.
- Sur `principal`, `access_token` et `user` sont stockés ; `handleLogout` les supprime, mais aucun contrôle de rôle ni d'expiration n'est ajouté.

### 6.4 Contrat d'API attendu par le portail

#### Endpoints réellement appelés sur `main`

| Appel | Existe côté back-end ? | Écart |
|---|---|---|
| `GET https://clea.hercialabs.com/sanctum/csrf-token` | **Non** | Sanctum expose `GET /sanctum/csrf-cookie` (`../backend/vendor/laravel/sanctum/src/SanctumServiceProvider.php:74-76`). La route appelée renvoie 404 ; le login s'arrête dans le `catch`. |
| `POST https://clea.hercialabs.com/api/login` | **Oui** | Corps `{ email, password }` correct ; réponse `{ message, access_token, token_type, user }`. Le front lit `token` au lieu de `access_token`. |

#### Endpoints nécessaires aux fonctionnalités V1 (non appelés sur `main`)

| Fonctionnalité | Endpoint attendu | Statut back-end | Remarque |
|---|---|---|---|
| Profil connecté | `GET /api/user` | Existe (`routes/api.php:32`) | Renvoie `UserResource` ; contient des champs de santé (voir §8) |
| Déconnexion | `POST /api/logout` | Existe (`routes/api.php:29`) | Supprime le jeton courant |
| Liste utilisatrices | `GET /api/admin/users` | Existe (`routes/api.php:129`) | Pagination `data`/`meta` ; filtres `search`, `role`, `status`, `per_page`, `sort_by`, `sort_direction` |
| Détail utilisatrice | `GET /api/admin/users/{id}` | Existe (`:131`) | `UserResource` complet |
| Modification | `PUT /api/admin/users/{id}` | Existe (`:132`) | Champs `name`, `email`, `password`, `role`, `is_active`, `gender`, `birthdate`, `timezone`, `locale` |
| Suppression / restauration | `DELETE /api/admin/users/{id}` ; `POST /api/admin/users/{id}/restore` | Existent (`:133-134`) | Suppression logique |
| Changement de rôle | `PATCH /api/admin/users/{id}/role` | Existe (`:135`) | Corps `{ role }` ; rôles `user`, `admin`, `mentor` |
| Activation / désactivation | `PATCH /api/admin/users/{id}/status` | Existe (`:136`) | Corps `{ is_active }` |
| Catégories de contenu | `GET/POST/PUT/DELETE /api/admin/content/categories` | Existent (`:110-115`) | Champs `name`, `slug`, `description`, `icon`, `position`, `is_active` |
| Articles | `GET/POST/PUT/DELETE /api/admin/content/articles` | Existent (`:117-121`) | `body_markdown`, `cover_image` multipart, `status`, `publish`/`unpublish` |
| Publication / dépublication | `POST /api/admin/content/articles/{id}/publish` et `/unpublish` | Existent (`:122-123`) | Bascule rapide |
| Messages du tableau de bord | `GET/POST/PUT/DELETE /api/admin/dashboard/messages` | Existent (`:101-107`) | Messages de l'écran d'accueil, **pas** des statistiques |
| Santé API | `GET /up` | Existe (`bootstrap/app.php`) | Non utilisé par le portail |
| Statistiques admin | `GET /api/admin/stats` | **Absent** | À créer : inscriptions, MAU/DAU, rétention, synchronisation, usage des modules |
| Journal d'audit | `GET /api/admin/audit-logs` | **Absent** | À créer |
| Notifications admin | `GET /api/admin/notifications`, `POST /api/admin/notifications/broadcast` | **Absent** | À créer si l'envoi global est conservé |
| Supervision | `GET /api/admin/system/health` | **Absent** | À créer (API, DB, queue, failed jobs, livraisons) |
| Coachs (V4) | `GET /api/coaches/applications`, actions de validation | **Absent** | Aucun domaine coach dans le back-end |
| Mot de passe | `PUT /api/user/password` | Existe (`routes/api.php:34`) | `principal` appelle `PATCH` → 405 |
| Réinitialisation par admin | `POST /api/admin/users/{id}/reset-password` | **Absent** | À créer pour le support |

**Non vérifié :** les réponses réelles de l'API (formats exacts, codes d'erreur, CORS) n'ont pas pu être observées : l'environnement d'audit n'a pas accès au réseau (`curl` vers `https://clea.hercialabs.com` → `000`) et aucun serveur local n'était lancé.

### 6.5 Contrôle d'accès côté back-end (vérifié statiquement et par `route:list`)

| Contrôle | Constat | Preuve |
|---|---|---|
| Routes admin protégées | `auth:sanctum` + middleware `admin` | `php artisan route:list --path=api/admin/users -v` ; `routes/api.php:127` |
| Middleware admin | Refuse si `role !== admin` (403) | `EnsureUserIsAdmin.php:14-18` |
| Politique utilisateur | `viewAny`, `view`, `create`, `update`, `delete`, `restore` réservés à `admin` | `UserPolicy.php:10-38` |
| Login réservé aux admins | **Non** : tout utilisateur avec email/mot de passe valides reçoit un jeton | `AuthController.php:17-26` |
| Compte désactivé | **Non vérifié** : `is_active` n'est testé ni au login ni dans le middleware | `EnsureUserIsAdmin.php` ; `AuthController.php` |
| Limitation des tentatives | **Aucune** : la route n'a que le groupe `api`, et `bootstrap/app.php` n'appelle pas `throttleApi()` | `route:list -v` ; `bootstrap/app.php` |
| Expiration du jeton | **Aucune** : `'expiration' => null` | `config/sanctum.php:53` |
| Révocation | Seulement au logout ; pas à la désactivation/changement de rôle | `ToggleUserStatusAction.php`, `ChangeUserRoleAction.php` |

---

## 7. Audit détaillé

### 7.1 Authentification administrateur (RF-AUTH-03 / RF-AUTH-05)

**Formulaire.** `src/views/login.vue` contient un formulaire email/mot de passe, un bouton d'affichage du mot de passe (`:62-71`), un bandeau d'erreur (`:19-27`) et des attributs HTML `required` (`:43,59`). C'est un point de départ correct sur le plan visuel.

**Défauts bloquants :**
1. **Mauvais endpoint CSRF.** `await api.get('/sanctum/csrf-token')` (`:112`) appelle une route qui n'existe pas. La route Sanctum réelle est `/sanctum/csrf-cookie`. Comme l'appel est `await` et qu'il échoue, `POST /api/login` n'est jamais exécuté. Le login est donc **inutilisable**, même avec des identifiants valides.
2. **Mauvais champ de réponse.** `response.data.token` (`:120`) alors que l'API renvoie `access_token` (`AuthController.php:21-26`). Même si le login passait, `localStorage` stockerait la chaîne `"undefined"`.
3. **Aucun en-tête `Authorization`.** L'instance Axios (`api.js`) n'ajoute jamais `Bearer <token>`. Les appels protégés seraient 401.
4. **Aucun contrôle de rôle.** Le login accepte tout compte ; le front ne lit ni `response.data.user.role` ni `/api/user`. Un compte `user` ou `mentor` entre dans le portail.
5. **Aucun état de chargement.** Le bouton reste actif (`:82-90`) ; double soumission possible.
6. **Aucune limitation visible.** Pas de message de blocage après N tentatives ; le back-end n'a pas de throttle dédié.
7. **« Rester connecté »** (`:73-80`) n'a ni `v-model` ni effet.
8. **Libellé trompeur** : « Email ou Nom d'utilisateur » alors que l'API exige un email (`LoginRequest.php`).
9. **Accessibilité** : les `<label>` ne sont pas associés aux inputs (`for`/`id` absents), pas d'`aria-live` sur l'erreur, pas d'`autocomplete`.
10. **Fuite console** : `console.log('Connexion reussie!', response.data)` (`:119`) expose le jeton et l'utilisateur dans la console ; `console.error` (`:131`) logge la réponse d'erreur.

**Après connexion.** `router.push('/')` (`:121`) ; aucun chargement de profil, aucune vérification de rôle, aucune conservation de l'URL demandée. Le header affiche `Admin User` / `Super Admin` en dur (`App.vue:70-71`), même pour un compte non admin.

**Déconnexion.** `App.vue:45-47` affiche `Logout` dans un `<div>` avec `cursor-pointer` mais **aucun `@click`**. Aucun appel `POST /api/logout`, aucun `localStorage.removeItem`, aucune redirection. Le jeton reste valide indéfiniment (`config/sanctum.php:53`). C'est un échec direct de RF-AUTH-05.

**Accès direct par URL.** La garde (`router/index.js:44-61`) ne teste qu'une valeur `localStorage`. Un utilisateur peut ouvrir les DevTools, exécuter `localStorage.setItem('token','x')`, puis accéder à `/`, `/users`, `/ContentMgr` et `/CoachValid`. Les données affichées sont factices, donc l'impact immédiat est limité, mais la faiblesse deviendra critique dès le branchement des API.

**Back-end.** `AuthController::login` ne vérifie pas `is_active`, ne limite pas les tentatives et délivre un jeton à tout rôle. `AuthController::logout` supprime le jeton courant, mais n'est jamais appelé. `EnsureUserIsAdmin` protège les routes admin, ce qui limite l'impact des appels API, mais pas l'accès à l'interface.

### 7.2 Tableau de bord

`src/views/Dashboard.vue` affiche :
- 4 cartes : « Total Utilisatrices » 12 482 (+12 %), « Coachs Actifs » 342 (+5 %), « Articles publiés » 1 894 (« Constant- »), « Revenus (Mensuels) » 42,5 k$ (−2 %) (`:15-52`).
- Une zone graphique vide « espace pour les graphique » (`:60`).
- Des « Activités récentes » fictives (Sophie Martin, Coach Amélie) (`:62-77`).
- Un tableau « Dernières inscriptions » avec 2 utilisatrices mock (`:78-141`, données `:153-174`).
- Des actions « Modifier » / « Suspendre » qui affichent des `alert` (`:186-193`) ; « Suspendre » prétend que le compte a été suspendu sans aucun appel API.

**Écarts :**
- Aucun indicateur du plan produit : MAU/DAU, rétention J7/J30, taux de synchronisation, usage des modules, téléchargements.
- Aucune source API ; aucun état de chargement/erreur/vide.
- Aucun sélecteur de période ; « Derniers 7 jours » est statique.
- « Revenus » est une fonctionnalité V5, hors périmètre V1.
- Incohérences de chiffres entre Dashboard (12 482), `users.vue` (1 248) et `ContentMgr.vue` (128).
- Le libellé de debug « Menu actif actuel : {{ activeMenu }} » est visible dans l'interface (`:80`).
- « Voir toutes les utilisatrices » est un `href="#"` (`:82`), pas une navigation.

**Métriques bloquées côté back-end.** Le back-end ne fournit ni statistiques admin, ni `last_login_at`, ni événements de rétention, ni endpoint de synchronisation. `users.created_at` permet un comptage brut, mais pas des indicateurs par période. Les téléchargements ne sont pas exposés par l'API (à obtenir via le store ou un outil analytique). Le taux de synchronisation est impossible à calculer : aucune route de synchronisation n'existe (`routes/api.php`).

### 7.3 Gestion des comptes et support

`src/views/users.vue` :
- Cartes de stats mock : 1 248 total, 1 180 actives, 68 en attente/suspendus (`:176-198`).
- Tableau de 3 utilisatrices mock (`:201-232`), avec nom, email, statut, date d'inscription, dernière connexion, avatar Unsplash.
- Filtres « Toutes les catégories » / « Tous les statuts » sans `v-model` (`:52-58`), bouton « Filtres avancés » sans handler (`:60-63`).
- Aucun champ de recherche.
- Pagination factice : « Affichage de 1 - 10 sur 12 842 » (`:66-68`), boutons Précédent/1/2/3/…/128 sans handler (`:133-163`).
- Boutons « Exportateur CSV » et « Nouvelle utilisatrice » sans handler (`:11-19`).
- Boutons voir / suspendre / réactiver / désactiver sans handler (`:112-126`).
- Aucune confirmation, aucun détail, aucun journal.
- **Champs affichés :** nom, email, statut, date d'inscription, dernière connexion, avatar. **Aucune donnée de santé** dans le mock. C'est conforme à ENF-S1/S2 pour l'affichage, mais le contrat API sous-jacent ne l'est pas (voir §8).
- Les avatars pointent vers `images.unsplash.com` (`:210,220,230`) : requête tierce, dépendance réseau et fuite d'IP, sans lien avec les données de santé.

**Back-end disponible :** `GET /api/admin/users` avec pagination, recherche `search`, filtres `role`/`status`, tri ; `PATCH /status`, `PATCH /role`, `DELETE`, `POST /restore`. Le portail n'en utilise rien. La branche `principal` les utilise partiellement (liste, création, statut, suppression), mais sans audit ni contrôle de rôle.

### 7.4 Gestion des contenus

`src/views/ContentMgr.vue` :
- Catégories en dur : Menstrual Health, Leadership, Nutrition, Career (`:6-11`), qui ne correspondent pas aux catégories back-end (Santé menstruelle, Planning familial, Couple, Leadership, Spiritualité, Développement personnel — `../backend/database/seeders/ContentCategorySeeder.php`).
- 4 articles en dur (`:14-59`), statuts PUBLISHED/DRAFT, auteurs fictifs.
- « Content Health » : 128 publiés, 14 brouillons (`:111-128`) ; incohérent avec les 4 lignes affichées et avec le footer « 1 to 4 of 128 » (`:217-220`).
- « Live Sync » avec point animé (`:137-140`) : purement décoratif, aucun websocket/polling.
- Boutons « Send Global Notification », « Create New Article », « Manage All », « Add New », suppression de catégorie, voir/éditer/supprimer un article, pagination : **tous sans handler**.
- Aucun éditeur, aucune prévisualisation, aucun formulaire, aucune publication/dépublication, aucun versionnement, aucune validation médicale, aucun upload d'image.
- Aucun rendu Markdown/HTML ; donc aucun `v-html` aujourd'hui. Mais le back-end stocke `body_markdown` brut et sa documentation recommande explicitement `marked`/`markdown-it` + `DOMPurify` (`../backend/docs/CONTENT_LIBRARY.md:85-90`). L'éditeur futur devra sanitizer avant tout `v-html`, sinon XSS stocké.

**Back-end disponible :** CRUD articles/catégories, upload de couverture, publication/dépublication, recherche PostgreSQL. **Manquent :** astuces quotidiennes, guides structurés, versionnement, workflow de validation médicale, scheduling. Aucun guide dédié à la dysménorrhée ou à l'hygiène, aucune astuce quotidienne, aucune ressource de planification familiale éditable : le mock ne contient qu'un article générique « Comprendre le cycle hormonal ». Le back-end ne couvre donc que partiellement le niveau B3.

### 7.5 Administrateurs, rôles et journal d'audit

- Aucune vue, aucune route, aucun service pour gérer les comptes administrateurs (`src/` ne contient que 5 vues).
- Le back-end expose `POST/PUT/DELETE /api/admin/users`, `PATCH /role`, `PATCH /status`, avec `UserPolicy` réservé aux admins (`../backend/routes/api.php:127-138`). Les rôles sont `user`, `admin`, `mentor` (`../backend/app/UserRole.php`).
- Aucune permission fine (lecture/écriture/publication/validation) : le rôle `admin` est un super-rôle.
- Aucun journal d'audit : pas de table, pas de package (`spatie/activitylog` absent), pas de listener. Les événements `UserCreated`, `UserUpdated`, `UserDeleted`, `UserRestored` existent (`../backend/app/Domains/Admin/UserManagement/Events/`) mais ne sont pas persistés.
- Le back-end protège l'auto-désactivation et l'auto-suppression (`CannotDeactivateSelfException`, `CannotDeleteSelfException`), ce qui est un bon point ; mais rien n'est tracé.
- Sur `principal`, la page utilisateurs permet de créer un compte avec le rôle `admin` et de filtrer par rôle, mais pas de changer le rôle d'un compte existant ni de gérer les permissions.

### 7.6 Supervision technique

- Aucune page, aucun widget, aucun appel à `/up`.
- Aucun suivi des notifications : le back-end a `notification_deliveries`, `NotificationDeliveryRepository`, FCM (`../backend/app/Domains/Notifications/`), mais aucun endpoint admin pour les consulter.
- Aucun suivi des files : `QUEUE_CONNECTION=database` dans `.env.example`, aucun endpoint/console admin.
- Aucun outil d'erreur : pas de Sentry/Bugsnag/Telescope dans `composer.json` ; les logs Laravel ne sont pas exposés au portail.
- Le bouton « Send Global Notification » de `ContentMgr.vue` n'a pas d'endpoint back-end ; il ne peut pas fonctionner.
- L'endpoint `/up` existe (`bootstrap/app.php`) et pourrait alimenter un widget « API health ».

### 7.7 Niveau C — validation des coachs (V4)

`src/views/CoachValid.vue` est une maquette :
- 4 candidats en dur (`:5-57`), statuts PENDING/UNDER REVIEW/INFO REQUESTED/REJECTED.
- Filtre spécialité sans `v-model` (`:89-95`), boutons Standard/Prioritaire sans handler (`:101-103`).
- Colonne « Credentials » avec noms de fichiers factices, aucun lien de téléchargement (`:142-163`).
- « Voir le motif » est un simple `<span>` sans handler (`:171-173`).
- « Validation Groupée » sans handler (`:226-231`).
- Aucun endpoint back-end `coach` ; sur `principal`, `fetchCoachApplications()` appelle `/coaches/applications` → 404.
- Aucun stockage de justificatifs, aucun workflow d'approbation/rejet, aucune notification.

**Statut : ➕ Hors périmètre V1.** Ne compte pas dans l'avancement. C'est une avance de façade pour la V4, pas une implémentation.

### 7.8 Améliorations par rapport au socle attendu

Ces points sont des **faits positifs** à conserver ; ils ne compensent pas les manques ci-dessus.

- **Découpage par route** : toutes les vues sont chargées paresseusement (`src/router/index.js:7-35`), ce qui va dans le sens d'un bundle initial léger.
- **Architecture back-end par domaines** : `app/Domains/{Admin,Agenda,Content,Dashboard,Health,Notifications}` avec actions, DTOs, repositories, policies et resources. C'est une base plus structurée qu'un simple contrôleur monolithique.
- **API de contenu riche** : Markdown, upload de couverture, publication/dépublication, recherche PostgreSQL plein texte, catégories seedées (dont « Planning familial ») — au-delà du minimum V1.
- **API d'administration des utilisateurs** : pagination, recherche, filtres rôle/statut, soft delete/restore, protection contre l'auto-suppression et l'auto-désactivation (`UserPolicy`, `CannotDeleteSelfException`).
- **Sécurité back-end des routes admin** : `auth:sanctum` + middleware `admin` + policies, vérifiés par `route:list -v`.
- **Login** : bouton d'affichage du mot de passe, bandeau d'erreur, attributs HTML `required` ; la base visuelle est correcte.
- **Responsive partiel** : `users.vue`, `ContentMgr.vue` et `CoachValid.vue` utilisent des breakpoints Tailwind ; le dashboard et la sidebar restent à corriger.
- **Branche `principal`** : introduction d'un client API avec intercepteur Bearer, d'un logout réel, d'un profil et d'une liste utilisateurs connectée — travail utile à récupérer après revue.

---

## 8. Sécurité et confidentialité

### 8.1 Méthode et gravité

Les constats sont classés par impact réel sur la V1. Les constats back-end sont inclus lorsqu'ils conditionnent directement la sécurité du portail. Aucun secret n'est recopié.

### 8.2 Constats critiques

| # | Constat | Fichier / preuve | Risque | Correctif recommandé |
|---|---|---|---|---|
| C1 | **Aucun contrôle d'accès administrateur côté portail** : la garde ne teste qu'une valeur `localStorage`, pas le rôle ; le login accepte tout compte | `src/router/index.js:44-61` ; `src/views/login.vue:109-121` ; `AuthController.php:17-26` | Un compte `user`/`mentor` ou un utilisateur avec un faux token ouvre l'interface ; les API admin restent protégées (403), mais la façade et les futures données ne le sont pas | Valider la session via `GET /api/user`, exiger `role === 'admin'` et `is_active`, ajouter `meta.roles`, page 403, refuser le login non admin (ou rediriger). |
| C2 | **L'API admin expose des données dérivées du cycle** : `luteal_phase_length`, `last_period_prediction_viewed_at`, `menstrual_cycles_count` | `../backend/app/Domains/Admin/UserManagement/Http/Resources/UserResource.php:23-25` ; `UserRepository.php:16` | Violation d'ENF-S1/S2 : ces données transitent vers le navigateur dès que la liste est branchée (ce que fait `principal`), même si l'UI ne les affiche pas ; elles peuvent apparaître dans les exports, logs ou DevTools | Retirer ces champs de la ressource admin ; créer un DTO « support » limité à `id`, `name`, `email`, `role`, `is_active`, `created_at`, `last_login_at` ; ajouter un test qui échoue si un champ de santé est sérialisé. |
| C3 | **Comptes admin seedés avec un mot de passe par défaut codé en dur** | `../backend/database/seeders/AdminAccountsSeeder.php:20,28,36` ; appelé par `DatabaseSeeder.php:19` | Si `db:seed` est exécuté en production, les comptes admin ont un mot de passe connu du dépôt ; risque de compromission totale | Supprimer les mots de passe du seeder ; créer les admins par invitation/one-time token ; forcer le changement au premier login ; vérifier que la production n'a pas exécuté ce seeder. |

### 8.3 Constats élevés

| # | Constat | Fichier / preuve | Risque | Correctif recommandé |
|---|---|---|---|---|
| H1 | **Jeton en `localStorage`, loggé en console, sans expiration ni révocation** | `login.vue:119-120` ; `api.js` ; `config/sanctum.php:53` ; `AuthController.php:19` | Vol par XSS ; jeton valide indéfiniment ; un admin désactivé ou rétrogradé conserve son accès | Cookie `HttpOnly`/`Secure`/`SameSite` ou jeton court en mémoire ; suppression du `console.log` ; expiration et refresh ; révocation des tokens à la désactivation/changement de rôle. |
| H2 | **Déconnexion absente sur `main`** | `App.vue:45-47` | Le jeton reste dans le navigateur et côté serveur ; impossibilité de fermer proprement une session partagée | Implémenter `POST /api/logout`, vider `localStorage`/stores, rediriger vers `/login`, intercepter 401. |
| H3 | **Aucune limitation des tentatives de login, `is_active` non vérifié** | `routes/api.php:24` ; `AuthController.php:17-26` ; `EnsureUserIsAdmin.php` | Brute force ; un compte désactivé peut se connecter ; un compte non admin obtient un jeton | `throttle` dédié (ex. 5/min/IP + verrouillage progressif), vérifier `is_active`, message générique, journaliser les échecs. |
| H4 | **Login non réservé aux admins** | `AuthController.php:17-26` | Tout utilisateur de la plateforme peut obtenir un jeton et ouvrir le portail ; les routes admin le bloqueront, mais l'interface et les données non protégées fuient | Refuser le login si `role !== admin` pour ce portail, ou créer un guard/point d'entrée admin distinct. |
| H5 | **Aucun journal d'audit des actions admin** | Aucun fichier ; `../backend/app/Domains/Admin/UserManagement/Events/` sans listener | Impossible de savoir qui a suspendu, supprimé ou modifié un compte ; responsabilité non traçable | Table `audit_logs` (actor, action, target, payload, IP, user-agent, date), listener sur les événements, endpoint de consultation, rétention. |

### 8.4 Constats moyens

| # | Constat | Fichier / preuve | Risque | Correctif recommandé |
|---|---|---|---|---|
| M1 | **Aucune CSP ni en-têtes de sécurité dans le dépôt** | Aucun `Dockerfile`/Nginx ; `index.html` sans meta CSP | XSS facilité, clickjacking, fuite de referrer | Configurer Nginx : `Content-Security-Policy`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, HSTS, `X-Content-Type-Options: nosniff`. |
| M2 | **CORS et cookies non maîtrisés** | `api.js:5` `withCredentials: true` ; aucun `config/cors.php` dans `../backend/config/` | Si le portail est sur une autre origine, le préflight peut échouer ; `withCredentials` inutile avec Bearer | Choisir un modèle d'auth ; configurer une allowlist CORS stricte ; retirer `withCredentials` si Bearer. |
| M3 | **Avatars tiers** | `users.vue:210,220,230` (Unsplash) ; `principal` : `ui-avatars.com` avec le nom | Requêtes tierces, fuite d'IP ; sur `principal`, le nom de l'utilisatrice est envoyé à un service externe | Générer les initiales localement (déjà fait sur le dashboard) ; aucune image distante pour des données personnelles. |
| M4 | **Actions destructrices sans confirmation ni traçabilité** | `Dashboard.vue:191-193` (`alert` de succès) ; `users.vue:112-126` (boutons inertes) ; `ContentMgr.vue:206-208` | Un clic peut sembler suspendre/supprimer ; aucune confirmation ; aucune journalisation ; risque d'erreur humaine | `ConfirmDialog` obligatoire, double validation pour les actions critiques, appel API réel, audit, message de résultat. |
| M5 | **XSS futur via le contenu Markdown** | `../backend/docs/CONTENT_LIBRARY.md:85-90` ; `body_markdown` stocké brut | Si l'éditeur affiche du HTML avec `v-html` sans sanitizer, XSS stocké dans le portail admin | Rendre le Markdown avec un sanitizer (DOMPurify), interdire le HTML brut, CSP, tests XSS. |
| M6 | **`APP_DEBUG=true` dans le modèle d'environnement back-end** | `../backend/.env.example:4` | En production, pages d'erreur détaillées et fuite de configuration | Vérifier `APP_DEBUG=false` en production ; checklist de déploiement. |
| M7 | **Aucune page 403/404/500** | `router/index.js` | Erreurs silencieuses, mauvaise expérience, confusion | Ajouter des routes et un error boundary. |

### 8.5 Constats faibles

| # | Constat | Fichier / preuve | Risque | Correctif recommandé |
|---|---|---|---|---|
| L1 | **8 alertes `npm audit` high** | `npm audit --json` (lockfile) | Vulnérabilités dans Axios, Vite, `@vue/server-renderer`, `follow-redirects`, `nanoid`, `postcss`, `source-map-js` | Mettre à jour les dépendances ; prioriser Axios (direct) et Vite (dev) ; vérifier les avis adaptés au navigateur. |
| L2 | **DaisyUI en beta** | `package.json` (`^5.5.1-beta.2`) | Régression visuelle/API possible | Épingler une version stable avant la V1. |
| L3 | **Sourcemaps** | `vite.config.js` (aucune option) | Vite désactive les sourcemaps par défaut ; **non vérifié** sur le serveur de production | Ajouter `build.sourcemap: false` explicitement et vérifier le déploiement. |
| L4 | **Aucun secret dans le dépôt admin** | `git ls-files` ; `grep` ; pas de `.env` | — (point positif) | Maintenir `.env` hors Git ; ajouter un `.env.example` sans secret. |
| L5 | **Aucun `v-html`/`innerHTML` sur `main`** | `grep` | — (point positif) | Conserver cette règle ; sanitizer si Markdown un jour. |
| L6 | **Logs console en production** | `login.vue:119,131` | Fuite d'informations dans la console | Supprimer ou conditionner à `import.meta.env.DEV`. |

### 8.6 Points positifs de sécurité

- Le back-end protège toutes les routes `/api/admin/*` par `auth:sanctum` + `admin` + policies (`route:list -v`, `EnsureUserIsAdmin.php`, `UserPolicy.php`). C'est une base saine.
- Le back-end empêche l'auto-désactivation et l'auto-suppression (`CannotDeactivateSelfException`, `CannotDeleteSelfException`).
- Aucun `.env` n'est versionné dans `admin-portal` ni dans `backend` (vérifié par `git ls-files`).
- Aucun secret applicatif n'a été trouvé dans le code du portail ; aucune variable `VITE_*` n'est utilisée sur `main`.
- Aucune donnée de santé n'est affichée dans les vues du portail ; aucun export CSV n'est actif sur `main`.
- Les routes sont lazy-loadées, ce qui limite le bundle initial.
- Le back-end stocke le Markdown brut et ne le rend pas : la responsabilité XSS est côté front, ce qui est explicite dans sa documentation.

### 8.7 Constats back-end qui conditionnent la sécurité du portail

1. **Login non admin** : `AuthController.php:17-26` délivre un jeton à tout utilisateur ; aucun contrôle `is_active`.
2. **Token sans expiration** : `config/sanctum.php:53`.
3. **Pas de révocation** : `ToggleUserStatusAction.php` et `ChangeUserRoleAction.php` ne suppriment pas les tokens.
4. **Pas de throttle** : `bootstrap/app.php` n'appelle pas `throttleApi()` ; la route login n'a que le groupe `api`.
5. **Seeder admin** : mot de passe par défaut en clair (`AdminAccountsSeeder.php:20,28,36`), exécuté par `DatabaseSeeder.php:19`.
6. **Ressource admin trop riche** : `UserResource.php:23-25` expose des champs de santé.
7. **Pas d'audit** : aucun listener sur les événements admin.
8. **CORS absent du dépôt** : `../backend/config/` ne contient pas `cors.php` ; configuration peut-être gérée hors dépôt, **non vérifié**.

---

## 9. Performance et ergonomie

### 9.1 Bundle et performance

| Point | Constat | Preuve |
|---|---|---|
| Bundle | **Non mesuré** : `node_modules` absent, build impossible, `vue-router` manquant | `ls node_modules` ; `package-lock.json` |
| Taille du source | 168 Ko pour `src/`, 1 200 lignes | `du -sh src` ; `wc -l` |
| Découpage | Toutes les routes sont lazy (`() => import(...)`) | `router/index.js:7-35` |
| Bibliothèques lourdes | Aucune lib de graphiques, pas de moment/lodash ; Axios + Lucide + Tailwind | `package.json` |
| Images | Logo JPEG 36 Ko ; hero 13 Ko inutilisé ; avatars Unsplash distants ; aucune dimension sur les avatars | `src/assets/` ; `users.vue:88,210` |
| Pagination | Back-end prêt (`per_page` 1–100) ; front mock | `ListUsersRequest.php` ; `users.vue:133-163` |
| Cache | Aucun cache HTTP, aucun cache client | `vite.config.js`, `api.js` |
| Requêtes redondantes | Aucun vrai appel hors login ; sur `principal`, `Dashboard` et `Users` peuvent charger la même liste | `principal` `Dashboard.vue`, `users.vue` |
| Listes longues | Aucune virtualisation ; la pagination serveur existe côté back-end mais n'est pas branchée | `ListUsersRequest.php` ; `users.vue` |
| Timeout / annulation | Aucun | `api.js` |

**Recommandation.** Une fois le build réparé, mesurer avec `vite build` + `rollup-plugin-visualizer` ou `npm run build -- --mode production`. Le découpage par route est déjà en place ; le risque principal est l'absence de pagination réelle et les images distantes. Pour les connexions lentes, ajouter un timeout Axios (10–15 s), un retry limité sur les GET, des squelettes de chargement et un cache HTTP `Cache-Control` sur les assets hashés.

### 9.2 Accessibilité

| Point | Constat | Preuve |
|---|---|---|
| Langue | `lang="en"` alors que l'interface est majoritairement française | `index.html:2` |
| Contrastes | `text-slate-400` sur blanc ≈ **2,56:1** (calcul sur la valeur Tailwind de référence `#94a3b8` ; seuil AA 4,5:1) ; utilisé pour les métadonnées et les placeholders | `App.vue:12,57` ; `users.vue:91` ; etc. |
| Labels | `<label>` sans `for`, inputs sans `id` | `login.vue:30,38` ; `users.vue` |
| Boutons icônes | Pas d'`aria-label` ; certains ont un `title`, d'autres non | `App.vue:64-65` ; `users.vue:112-126` |
| Navigation clavier | Pas de styles de focus personnalisés ; pas de skip link ; sidebar non repliable | `App.vue:15-38` |
| Tableaux | Pas de `<caption>`, pas de `scope="col"` | `Dashboard.vue:84-93` ; `users.vue:73-82` |
| Responsive | Sidebar fixe `w-64` sans menu mobile ; dashboard `grid-cols-4` sans breakpoint | `App.vue:8` ; `Dashboard.vue:15` |
| 404 | Aucune page, aucun message | `router/index.js` |
| Messages d'erreur | Bandeau sans `role="alert"`/`aria-live` | `login.vue:19-27` |
| Chargement | Aucun squelette/spinner | Toutes les vues |

**Recommandation.** Corriger `lang="fr"`, associer les labels, ajouter `aria-label`/`aria-pressed` sur les boutons icônes, `role="alert"` sur les erreurs, des styles `focus-visible`, un menu mobile, des `scope` sur les tables, et remonter les contrastes (`text-slate-500` minimum). Faire un audit Lighthouse/axe après build.

### 9.3 Internationalisation et cohérence rédactionnelle

- Aucun `vue-i18n` ; les textes sont en dur.
- Mélange français/anglais : `Settings`, `Logout`, `Search data, users, or articles...`, `Content Management`, `Content Dashboard`, `Send Global Notification`, `Create New Article`, `LIVE SYNC`, `PUBLISHED`/`DRAFT`, `PENDING`/`UNDER REVIEW`.
- Dates au format français dans les mocks (`21 Juin 2026`) mais formats back-end ISO ; aucun formateur commun.
- Titre de page `clea-admin`, pas de `<meta name="description">`.
- Aucun format de nombre/devise localisé ; `42.5k $` mélange les conventions.

**Recommandation.** Introduire `vue-i18n` avec `fr` par défaut, externaliser les libellés, formater dates/nombres via `Intl`, et bannir les libellés anglais des écrans administratifs.

### 9.4 Identité visuelle et navigation

- Palette cohérente vert/Orange/gris, mais le brun de la charte n'est pas utilisé.
- Sidebar sans icônes, sans état actif, sans fil d'Ariane global ; seul `ContentMgr.vue` a un breadcrumb en anglais (`:65-69`).
- Header : recherche globale factice, cloche/aide factices, identité en dur.
- Login : logo dans un carré noir, deux barres vert/orange, plutôt soigné.
- Aucun mode sombre (non requis).

---

## 10. Tests et qualité

### 10.1 État actuel

| Élément | Constat |
|---|---|
| Tests unitaires | **0** fichier, aucun framework |
| Tests de composants | **0** |
| Tests E2E | **0** |
| Scripts `test`/`lint` | **Absents** de `package.json` (`dev`, `build`, `preview` seulement) |
| ESLint / Prettier | **Absents** |
| TypeScript | **Absent** ; aucun typage, aucun `any` à compter |
| CI | **Absente** |
| Couverture | **0 %** (aucun test) |
| Back-end | 168 occurrences de `it(`/`test(` dans `../backend/tests` (Pest), dont `AdminUserManagementTest.php` ; bon point mais ne couvre pas le front |

### 10.2 Qualité du code

- 5 vues, 1 033 lignes de vue + 167 lignes de support ; logique métier directement dans les vues (`Dashboard.vue`, `users.vue`, `ContentMgr.vue`).
- Données mock déclarées dans les composants (`users.vue:176-232`, `Dashboard.vue:153-174`, `ContentMgr.vue:6-59`, `CoachValid.vue:5-57`).
- Duplication de cartes KPI, de tableaux, de badges de statut, de boutons d'action ; aucun composant réutilisable.
- Aucune couche de services par domaine ; un seul fichier Axios.
- Imports inutilisés : `Search`, `Bell`, `HelpCircle` dans `CoachValid.vue:3` ; `Download` etc. selon les vues.
- Code mort : `HelloWorld.vue`, assets Vite, favicon Vite.
- Incohérences de nommage : `login.vue`, `users.vue`, `ContetManagement`, `CoachValid` vs « entraîneurs ».
- `alert`/`prompt` (principal) au lieu de composants de dialogue ; `console.log` en production.
- Pas de gestion des fuites d'écouteurs : peu d'écouteurs globaux ; aucun `onUnmounted` n'est visible pour le timer de debounce de `principal` (`users.vue`).
- Les listes utilisent `:key` (point positif).

### 10.3 Recommandations

1. **Tests unitaires** : Vitest + Vue Test Utils pour `login.vue` (succès, 401, 422, 429, réseau), `router` (guard, rôle, expiration), `api` (intercepteurs), `users` (recherche/pagination), `ContentMgr` (publication).
2. **Tests E2E** : Playwright pour les parcours « login admin », « login non admin refusé », « accès direct sans session », « déconnexion », « suspension avec confirmation », « création/publication d'un article ».
3. **Lint/format** : ESLint + Prettier + `eslint-plugin-vue`, script `npm run lint`.
4. **Typage** : TypeScript progressif, au minimum sur les DTO d'API et les rôles.
5. **CI** : `npm ci`, `npm run lint`, `npm run test`, `npm run build` sur chaque PR ; audit de dépendances.
6. **Definition of Done** : tout écran doit avoir un état chargement/vide/erreur, un test, et une vérification d'accès.

**Limite d'audit.** Aucun test n'a pu être exécuté : `node_modules` absent, scripts absents, build impossible. Les conclusions sur les tests sont donc statiques.

---

## 11. Réponses aux 12 points d'attention

| # | Question | Réponse | Preuve / nuance |
|---|---|---|---|
| 1 | Un compte non administrateur peut-il accéder au portail (connexion ou URL directe) ? | **Oui** | `AuthController.php:17-26` délivre un jeton à tout rôle ; `login.vue` ne vérifie pas `user.role` ; `router/index.js:49` accepte n'importe quelle valeur `localStorage`. Les API `/api/admin/*` renvoient 403, mais l'interface et les pages mock sont accessibles. |
| 2 | Le contrôle d'accès repose-t-il aussi sur le serveur, et pas seulement sur des gardes côté client ? | **Partiel** | Oui pour `/api/admin/*` : `auth:sanctum` + `admin` + `UserPolicy` (`routes/api.php:127`, `EnsureUserIsAdmin.php:14-18`). Non pour l'entrée dans le portail : login ouvert à tous, `is_active` non vérifié, aucune expiration/révocation. |
| 3 | Le jeton est-il stocké de manière à limiter le vol par XSS (cookie `HttpOnly` ou équivalent) ? | **Non** | `localStorage.setItem('token', ...)` (`login.vue:120`) ; aucun cookie `HttpOnly` ; jeton loggé en console (`:119`). |
| 4 | La déconnexion supprime-t-elle le jeton et vide-t-elle tous les stores ? | **Non sur `main`** | `App.vue:45-47` : `Logout` sans handler ; aucun appel `POST /api/logout`, aucun `removeItem`. **Sur `principal`** : appel API + suppression `access_token`/`user`, mais aucun store (il n'y en a pas) et aucune expiration. |
| 5 | Le portail affiche-t-il, ou permet-il d'exporter, des données de cycle menstruel ou de planification familiale ? | **Non dans les vues/export actifs**, mais **risque contractuel élevé** | Aucune vue n'affiche ces données ; aucun export CSV actif sur `main`. En revanche `UserResource.php:23-25` renvoie `luteal_phase_length`, `last_period_prediction_viewed_at`, `menstrual_cycles_count` ; `principal` les reçoit via `/admin/users`. |
| 6 | `v-html` ou `innerHTML` sont-ils utilisés avec du contenu non nettoyé ? | **Non** | `grep` : aucun `v-html`, aucun `innerHTML` dans `src/`. Risque futur : le back-end stocke du Markdown brut et recommande un sanitizer (`CONTENT_LIBRARY.md:85-90`). |
| 7 | Y a-t-il des secrets ou des clés dans le code, les fichiers versionnés ou les variables `VITE_*` ? | **Non dans le dépôt admin** | `git ls-files` : aucun `.env` ; aucun `VITE_*` sur `main` ; aucun secret trouvé. **Réserve back-end** : `AdminAccountsSeeder.php:20,28,36` contient un mot de passe par défaut en clair (non recopié ici). |
| 8 | Les pages affichent-elles des données réelles de l'API (et non des données factices) ? | **Non** | Seul le login appelle l'API ; Dashboard, Users, ContentMgr et CoachValid sont 100 % mock (`Dashboard.vue:153-174`, `users.vue:201-232`, `ContentMgr.vue:6-59`, `CoachValid.vue:5-57`). |
| 9 | Existe-t-il un moyen de gérer les contenus éducatifs sans republier l'application mobile ? | **Partiel** | Le back-end expose un CRUD articles/catégories + publication (`routes/api.php:110-124`) et l'app mobile lit `/api/content/articles` ; mais le portail n'a **aucun éditeur** et il manque les astuces quotidiennes, guides structurés, versionnement et validation médicale. |
| 10 | Les actions destructrices demandent-elles une confirmation et sont-elles journalisées ? | **Non** | `Dashboard.vue:191-193` affiche un `alert` de succès sans API ; `users.vue:112-126` boutons inertes ; `ContentMgr.vue:206-208` suppression inerte ; aucun `confirm`, aucun audit. |
| 11 | Les cartes sources (`sourcemap`) sont-elles désactivées ou protégées en production ? | **Oui par défaut, non vérifié en production** | `vite.config.js` ne définit pas `build.sourcemap` ; Vite désactive les sourcemaps par défaut. Aucune vérification du build réel (impossible sans `node_modules`) ni du serveur. |
| 12 | L'architecture est-elle prête pour la validation des coachs (V4) et l'arbitrage des litiges (V5) ? | **Non** | Portail : 5 vues plates, aucun composant réutilisable, aucun module coach/litige, aucun upload de justificatif, aucun audit, rôles `user/admin/mentor` sans permissions fines. Back-end : architecture par domaines (bon point) mais aucun domaine coach/marketplace/paiement/litige (`find app -type d`). |

---

## 12. Préparation des versions suivantes (V4/V5/V6)

### 12.1 Ce qui est réutilisable

| Élément | État | Commentaire |
|---|---|---|
| Architecture back-end par domaines | ✅ Bon | `app/Domains/{Admin,Agenda,Content,Dashboard,Health,Notifications}` ; policies, actions, DTOs, resources. Base saine pour ajouter `Coaching`, `Marketplace`, `Payments`. |
| API REST + Sanctum | ✅ Bon | Routes versionnées par préfixe, middleware admin, pagination, filtres. |
| CRUD contenu | ✅ Bon | Articles/catégories, Markdown, upload, publication ; réutilisable pour les guides V4/V6. |
| Gestion utilisateurs | 🟡 Partiel | CRUD, rôles, statut, soft delete ; pas d'audit, pas de permissions fines. |
| Tableaux/formulaires front | 🔴 Absent | Aucun composant réutilisable ; chaque vue réimplémente son tableau. |
| Couche API front | 🔴 Absent sur `main` | Un seul fichier Axios ; `principal` ajoute des fonctions mais pas de modules par domaine. |
| Upload de documents | 🔴 Absent | Aucun composant ; le back-end n'a pas de stockage de justificatifs coach. |
| Confirmations d'actions critiques | 🔴 Absent | Aucun dialogue ; `alert`/`prompt` au mieux. |
| Journal d'audit | 🔴 Absent | Aucune table, aucun listener. |
| Rôles/permissions extensibles | 🟡 Partiel | Enum `user/admin/mentor` ; pas de permissions granulaires, pas de rôle `coach`. |
| Internationalisation | 🔴 Absent | Textes en dur. |
| Tests front | 🔴 Absent | Aucun. |

### 12.2 V4 — validation des coachs

**Ce qui manque pour V4 :**
- Rôle `coach` (ou `mentor` enrichi) et permissions de validation.
- Endpoints `GET /api/coaches/applications`, `GET /api/coaches/{id}`, `POST /api/coaches/{id}/approve`, `POST /api/coaches/{id}/reject`, `POST /api/coaches/{id}/request-info`.
- Stockage sécurisé des justificatifs (diplômes, pièces d'identité), avec URLs signées et contrôle d'accès.
- Composant de visionneuse de documents, historique des décisions, notifications.
- Journal d'audit des décisions (qui, quoi, quand, motif).
- File d'attente avec filtres, urgence, SLA.

**État actuel :** la page `CoachValid.vue` est une maquette ; aucun endpoint back-end ; la branche `principal` appelle une route inexistante. **Rien n'est prêt pour la V4 au-delà de l'écran.**

### 12.3 V5 — arbitrage des litiges, remboursements, suivi financier

**Ce qui manque :**
- Domaines `Dispute`, `Payment`, `Escrow`, `Ledger` côté back-end ; aucun n'existe.
- Endpoints de consultation des journaux de connexion/arbitrage (RF-MARK-07), de traitement des litiges (RF-MARK-08), de remboursement Mobile Money.
- Interface d'arbitrage : dossier, preuves, historique, décision, remboursement, double validation.
- Réconciliation financière 80/20, exports, audit.
- Intégration Mobile Money (idempotence, webhooks, statuts).
- Rôles/permissions séparés (support, finance, arbitre).

**État actuel :** aucun code ; la carte « Revenus » du dashboard est un mock V5. **Aucune préparation réelle.**

### 12.4 V6 — offres premium

- Aucun modèle d'offre, aucun abonnement, aucun endpoint.
- Le portail n'a pas de page « offres ».
- Le back-end n'a pas de domaine `Subscription`/`Premium`.
- **Aucune préparation.**

### 12.5 Recommandations de modularité

1. **Front** : créer des modules par domaine (`src/features/users`, `content`, `coaches`, `audit`, `dashboard`) avec `api.ts`, `store.ts`, `components/`, `views/`.
2. **Design system** : `DataTable`, `FilterBar`, `FormField`, `ConfirmDialog`, `FileUpload`, `StatusBadge`, `EmptyState`, `ErrorState`, `PageHeader`.
3. **API** : client typé avec intercepteurs, DTO par domaine, gestion 401/403/422/429, timeout, retry GET.
4. **Autorisation** : `meta.roles` sur les routes, composant `Can`, store de session, vérification serveur (`/api/user`) à chaque démarrage.
5. **Audit** : service central, table `audit_logs`, listeners back-end, consultation filtrable.
6. **i18n** : `vue-i18n`, locale `fr`, formats `Intl`.
7. **Tests** : tests de contrat API (MSW), tests de composants, E2E Playwright.

---

## 13. Avance sur les versions suivantes (niveau C)

| Élément | Version visée | État | Preuve |
|---|---|---|---|
| Page « Validation des coachs » | V4 | ➕ Maquette statique, 0 endpoint | `src/views/CoachValid.vue` ; `routes/api.php` sans `coach` |
| Carte « Revenus » | V5 | ➕ Mock | `Dashboard.vue:44-52` |
| « Send Global Notification » | V2/V3 | ➕ Bouton inerte, aucun endpoint | `ContentMgr.vue:77-80` |
| Gestion des contenus | V1 (B) / V6 | 🟡 Back-end prêt, front absent | `routes/api.php:110-124` |
| Paiement / escrow / litiges | V5 | 🔴 Aucun code | `find app -type d` ; `route:list` |
| Offres premium | V6 | 🔴 Aucun code | idem |
| Rôle `coach` | V4 | 🔴 Absent (seulement `user/admin/mentor`) | `../backend/app/UserRole.php` |

**Conclusion.** L'avance niveau C se limite à **une maquette de page coach** et à une carte revenus factice. Aucun domaine back-end coach/marketplace/paiement/litige/premium n'existe. Ces éléments ne doivent pas être comptés dans la V1.

---

## 14. Travaux restants pour achever la V1

### 14.1 Backlog priorisé

> Effort : S ≤ 0,5 j ; M = 1–3 j ; L = 3–5 j ; XL > 1 semaine. Les dépendances back-end sont signalées.

#### P0 — bloquants pour la V1

| ID | Ticket | Description | Critères d'acceptation | Lien | Effort | Dépendances |
|---|---|---|---|---|---|---|
| **P0-01** | Rendre le build reproductible | Ajouter `vue-router` aux dépendances, régénérer le lockfile, ajouter `.env.example` (URL API), vérifier `npm ci && npm run build` sur un clone propre | Un clone neuf installe et build sans erreur ; `vue-router` est présent dans `package.json` et le lockfile ; le build produit `dist/` | ENF-T2, build | S | Aucune |
| **P0-02** | Réconcilier `main` et `origin/principal` | Revoir les 3 commits non fusionnés, corriger les endpoints inexistants, fusionner ou rejouer proprement | Aucun conflit ; `origin/principal` n'est plus une divergence ; les régressions sont identifiées ; le build passe | Toutes | M | P0-01 |
| **P0-03** | Réparer le contrat de login | Supprimer l'appel CSRF inutile (auth Bearer) ou utiliser `/sanctum/csrf-cookie` ; lire `access_token` ; ajouter l'en-tête `Authorization` ; gérer 401/403/422/429 ; état de chargement ; supprimer le `console.log` du jeton | Un admin valide se connecte ; un mauvais mot de passe affiche un message ; le jeton est envoyé sur les appels suivants ; aucun jeton dans la console ; double-clic impossible | RF-AUTH-03 | M | Back-end : confirmer le format `access_token` |
| **P0-04** | Verrouiller l'accès administrateur | Valider la session via `GET /api/user` au démarrage ; exiger `role === 'admin'` et `is_active` ; ajouter `meta.roles` ; page 403 ; refuser le login non admin | Un compte `user`/`mentor` est refusé ; un faux token ne donne pas accès ; un admin valide entre ; une page protégée sans session redirige vers `/login` | RF-AUTH-03, accès admin | M | Back-end : `/api/user` renvoie `role` et `is_active` |
| **P0-05** | Déconnexion et expiration de session | Appeler `POST /api/logout`, vider `localStorage`/stores, rediriger ; intercepteur 401 ; expiration serveur ; révocation à la désactivation/changement de rôle | Le logout détruit le token serveur et local ; un token expiré redirige vers `/login` ; un compte désactivé ne peut plus agir | RF-AUTH-05 | M | Back-end : expiration Sanctum + révocation |
| **P0-06** | Supprimer les fausses actions destructrices | Retirer ou désactiver « Suspendre »/« Supprimer » tant qu'ils ne sont pas branchés ; supprimer l'`alert` de succès ; ajouter des confirmations | Aucun message de succès sans appel API ; toute action destructive est confirmée et journalisée | B2, sécurité | S | Aucune |
| **P0-07** | Retirer les données de cycle de l'API admin | Supprimer `luteal_phase_length`, `last_period_prediction_viewed_at`, `menstrual_cycles_count` de `UserResource` admin ; créer un DTO support non sensible ; test de non-régression | La réponse `/api/admin/users` ne contient aucun champ de santé ; les exports ne contiennent que les champs autorisés | ENF-S1/S2 | S/M | Back-end |
| **P0-08** | Protéger le jeton côté navigateur | Supprimer `console.log` ; ajouter CSP ; choisir cookie `HttpOnly` ou jeton court en mémoire ; vérifier sourcemaps et en-têtes | Aucun jeton dans `localStorage` (cookie `HttpOnly` ou mémoire) ; CSP active ; pas de sourcemap publique ; pas de log de token | ENF-S1/S2, sécurité | M | Déploiement / back-end |
| **P0-09** | Durcir le login côté back-end | Ajouter `throttle` dédié, vérifier `is_active`, message générique, journaliser les échecs, révoquer les tokens à la désactivation | 5 tentatives/min max ; compte désactivé refusé ; token révoqué après désactivation ; échecs tracés | RF-AUTH-03, sécurité | S | Back-end |

#### P1 — importants pour une V1 exploitable

| ID | Ticket | Description | Critères d'acceptation | Lien | Effort | Dépendances |
|---|---|---|---|---|---|---|
| **P1-01** | Dashboard réel | Brancher un endpoint de statistiques ; afficher inscriptions, MAU/DAU, rétention J7/J30, synchronisation, usage des modules ; retirer « Revenus » | Les chiffres viennent de l'API ; période sélectionnable ; états chargement/erreur/vide ; téléchargements documentés comme non disponibles | B1, ENF-P1 | L | `GET /api/admin/stats` (à créer) + instrumentation |
| **P1-02** | Liste utilisatrices réelle | Brancher `GET /api/admin/users` ; recherche, filtres, pagination, détail, actions support ; confirmer et journaliser | La liste paginée vient de l'API ; recherche/filtres fonctionnent ; suspension confirmée ; aucune donnée de santé ; erreurs gérées | B2 | L | Back-end existant ; P0-07 |
| **P1-03** | Gestion de contenus | Éditeur Markdown, prévisualisation, création/édition, publication/dépublication, upload de couverture, sanitizer ; catégories back-end | Un article peut être créé, prévisualisé, publié, dépublié ; le HTML est sanitizé ; les catégories correspondent au back-end | B3 | L | Endpoints contenu existants ; `POST /review` si validation médicale |
| **P1-04** | Comptes admin et rôles | Liste des admins, création, changement de rôle, désactivation, permissions | Un admin peut créer/désactiver un admin ; le rôle est modifiable ; l'auto-désactivation est bloquée ; action auditée | B4 | M | Endpoints admin existants ; audit |
| **P1-05** | Journal d'audit | Table + listeners back-end + écran filtrable (acteur, action, cible, date) | Chaque action admin critique produit une entrée ; l'écran filtre et pagine ; rétention définie | B5 | M/L | Back-end |
| **P1-06** | Pages 403/404/500 + responsive + i18n | Ajouter les pages, le menu mobile, `lang="fr"`, les libellés i18n | Les routes inconnues affichent 404 ; un non-admin voit 403 ; le menu fonctionne sur mobile ; les textes sont en français | ENF-E1, P3 | M | Aucune |
| **P1-07** | Tests et CI | Vitest + Vue Test Utils + Playwright + ESLint/Prettier + workflow CI | `npm run lint`, `npm run test`, `npm run build` passent en CI ; parcours login/rôle/logout couverts | Qualité | M | P0-01 |
| **P1-08** | Accessibilité | Contrastes, labels, `aria`, focus, tableaux, clavier | Audit axe/Lighthouse sans erreur critique ; navigation clavier complète | ENF-E1 | M | P1-06 |
| **P1-09** | Support mot de passe | Écran de réinitialisation par admin ou lien sécurisé ; audit | Un admin peut déclencher une réinitialisation sans voir le mot de passe ; l'action est tracée | B2 | M | Endpoint à créer |

#### P2 — souhaitables

| ID | Ticket | Description | Lien | Effort |
|---|---|---|---|---|
| **P2-01** | Supervision technique | Widget API/DB/queue/notifications/erreurs ; lien Sentry/Telescope ; `/up` | B6 | M |
| **P2-02** | Recherche globale et notifications | Brancher la barre de recherche, la cloche et l'aide, ou les retirer | E1 | S/M |
| **P2-03** | Export CSV sûr | Export côté serveur, champs limités, audit, pas de données de santé | B2, ENF-S2 | S |
| **P2-04** | Nettoyage de marque | Favicon CLEA, titre, `lang="fr"`, suppression des assets Vite et de `HelloWorld.vue` | E1 | S |
| **P2-05** | Mode sombre | Thème DaisyUI, contraste vérifié | E1 | S/M |

### 14.2 Découpage en sprints de 2 semaines

Hypothèse : 1 développeur front-end + 1 développeur back-end à temps partiel, revue de code incluse. Si les P0 ne sont pas tous faits, la V1 ne doit pas sortir.

| Sprint | Objectif | Tickets | Livrable |
|---|---|---|---|
| **Sprint 1** | Rendre le socle fiable | P0-01, P0-02, P0-03, P0-04, P0-05 | Build reproductible ; login admin fonctionnel ; garde de rôle ; logout/expiration |
| **Sprint 2** | Sécuriser et nettoyer | P0-06, P0-07, P0-08, P0-09, P1-06, P1-07 (démarrage) | Plus de fausses actions ; API sans données de cycle ; CSP/jeton ; pages 403/404 ; premiers tests |
| **Sprint 3** | Rendre la V1 exploitable | P1-02, P1-01, P1-08 | Liste utilisatrices réelle ; dashboard réel ou retiré ; accessibilité de base |
| **Sprint 4** | Contenus et gouvernance | P1-03, P1-04, P1-05, P1-09 | Éditeur de contenus ; gestion admins ; audit ; support mot de passe |
| **Sprint 5 (si nécessaire)** | Supervision et finitions | P2-01, P2-02, P2-03, P2-04, P2-05, P1-07 (fin) | Supervision ; tests complets ; CI ; finitions |

**Jalon de sortie V1 :** P0 tous clos, P1-01/P1-02/P1-03/P1-06/P1-07 clos, tests E2E verts, audit de sécurité sans critique/élevé, build reproductible.

### 14.3 Endpoints à fournir par le back-end

| Endpoint | Usage | Priorité |
|---|---|---|
| `GET /api/admin/stats?period={7d,30d,90d}` | Dashboard : inscriptions, MAU/DAU, rétention, synchronisation, usage | P1 |
| `GET /api/admin/audit-logs?actor=&action=&from=&to=` | Journal d'audit | P1 |
| `GET /api/admin/system/health` | Supervision API/DB/queue/failed jobs | P2 |
| `GET /api/admin/notifications` + `POST /api/admin/notifications/broadcast` | Notifications globales (si conservé) | P2 |
| `POST /api/admin/users/{id}/reset-password` | Support mot de passe | P1 |
| `GET /api/admin/users` **sans champs de santé** | Liste support | P0 |
| `POST /api/admin/users/{id}/role` (ou PATCH existant) | Gestion des rôles | P1 |
| `PUT /api/user/password` | Corriger l'appel `principal` | P0 |
| `POST /api/logout` (existant) | Déconnexion | P0 |
| `GET /api/user` (existant, à exposer sans champs de santé) | Validation de session/rôle | P0 |
| `GET /api/coaches/applications` + actions | V4 | Hors V1 |
| `POST /api/admin/content/articles/{id}/review` | Validation médicale/versionnement | P1 |
| Configuration expiration/révocation Sanctum | Sécurité session | P0 |
| CORS + HSTS + CSP (Nginx) | Sécurité déploiement | P0 |

---

## 15. Questions ouvertes et hypothèses

1. **Quelle est la version de référence ?** `main` (auditée) ou `origin/principal` (plus récente, non fusionnée) ? Cette réponse change le pourcentage (22,5 % vs ≈57,5 %) et le backlog initial.
2. **Le niveau B est-il obligatoire pour la V1 ?** La mission le qualifie de « fortement recommandé ». Si seul le niveau A compte, le score est de 25 % sur `main` et 75 % sur `principal`. Si le dashboard et la gestion des contenus sont exigés, les P1-01/P1-03 deviennent bloquants.
3. **Quel modèle d'authentification retenir ?** Sanctum SPA avec cookie `HttpOnly` (recommandé) ou Bearer token ? Cela conditionne CSRF, CORS, stockage et expiration.
4. **Quelle politique d'accès aux données utilisatrices ?** Les admins doivent-ils voir l'email, la date de naissance, le genre, la dernière connexion ? Les champs dérivés du cycle doivent-ils être totalement supprimés de l'API admin, ou existe-t-il un cas d'usage médical justifié et encadré ?
5. **Où sont les SRS/SDD ?** Aucun fichier SRS/SDD n'a été trouvé dans le dépôt ni dans les dépôts voisins. Sans ces documents, certaines exigences (rôles, indicateurs, contenu médical) restent **non vérifiées**.
6. **Le périmètre contenu inclut-il les astuces quotidiennes, les guides et la planification familiale ?** Le back-end ne modélise que des articles/catégories ; les astuces et guides structurés sont absents.
7. **La page CoachValid doit-elle rester dans le portail V1 ?** Elle relève de la V4 et n'a aucun endpoint. La conserver en l'état donne une fausse impression de fonctionnalité.
8. **Les configurations de déploiement (Nginx, CORS, HSTS, CSP) sont-elles gérées hors dépôt ?** Non vérifiable ici.
9. **L'API de production est-elle accessible ?** L'environnement d'audit n'a pas pu joindre `https://clea.hercialabs.com` (`curl` → `000`). Les tests d'intégration réels restent à faire.
10. **Existe-t-il une source de données pour MAU/DAU, rétention et synchronisation ?** Aucun `last_login_at`, aucun événement de rétention, aucun endpoint de synchronisation dans le back-end.
11. **Quels rôles/permissions au-delà de `admin` ?** Le back-end a `user/admin/mentor` ; la V4/V5 nécessitera `coach`, `finance`, `arbitre`, `support` avec des permissions distinctes.
12. **Quelle charte graphique ?** La mission mentionne vert/orange/brun ; le code utilise vert/orange/gris, sans brun. Une charte officielle est nécessaire pour l'accessibilité et la cohérence.

**Hypothèses de travail :**
- Le commit `main` est l'état livré ; `origin/principal` est un travail en cours non validé.
- Le back-end `../backend` est la source de vérité du contrat d'API.
- Le niveau B est inclus dans le calcul, mais son caractère obligatoire reste à confirmer.
- Aucune donnée de santé ne doit être exposée au portail, même à un admin, sans base légale et consentement explicite (ENF-S1/S2).

---

## 16. Annexe — fichiers analysés et commandes exécutées

### 16.1 Fichiers du portail analysés

| Fichier | Lignes | Rôle |
|---|---:|---|
| `src/main.js` | 6 | Bootstrap Vue + router |
| `src/App.vue` | 86 | Layout, sidebar, header, logout (inerte) |
| `src/router/index.js` | 63 | Routes, garde `beforeEach` |
| `src/services/api.js` | 12 | Instance Axios |
| `src/style.css` | 2 | Tailwind + DaisyUI |
| `src/views/login.vue` | 133 | Formulaire de connexion |
| `src/views/Dashboard.vue` | 194 | Dashboard mock |
| `src/views/users.vue` | 232 | Liste utilisatrices mock |
| `src/views/ContentMgr.vue` | 239 | Gestion de contenus statique |
| `src/views/CoachValid.vue` | 235 | Validation coachs mock (V4) |
| `src/components/HelloWorld.vue` | 95 | Composant Vite orphelin |
| `src/assets/CLEA_logo.jpeg`, `hero.png`, `vite.svg`, `vue.svg` | — | Assets (certains inutilisés) |
| `package.json`, `package-lock.json` | — | Dépendances, lockfile |
| `vite.config.js`, `index.html`, `README.md`, `.gitignore`, `.vscode/extensions.json` | — | Configuration et documentation |
| `public/favicon.svg`, `public/icons.svg` | — | Assets publics |

### 16.2 Fichiers back-end consultés (lecture seule, hors dépôt du portail)

| Fichier | Objet |
|---|---|
| `../backend/routes/api.php` | Routes API, middlewares, endpoints admin |
| `../backend/bootstrap/app.php` | Alias `admin`, absence de `throttleApi()` |
| `../backend/app/Http/Controllers/AuthController.php` | Login/logout, format `access_token`, 419 |
| `../backend/app/Http/Requests/LoginRequest.php` | Validation email/mot de passe |
| `../backend/config/sanctum.php` | Expiration `null` |
| `../backend/app/Domains/Admin/UserManagement/Http/Middleware/EnsureUserIsAdmin.php` | Contrôle du rôle |
| `../backend/app/Domains/Admin/UserManagement/Policies/UserPolicy.php` | Autorisations admin |
| `../backend/app/Domains/Admin/UserManagement/Http/Resources/UserResource.php` | Champs exposés (dont santé) |
| `../backend/app/Domains/Admin/UserManagement/Http/Controllers/UserController.php` | CRUD utilisateurs |
| `../backend/app/Domains/Admin/UserManagement/Repositories/UserRepository.php` | Pagination, `withCount('menstrualCycles')` |
| `../backend/app/Domains/Admin/UserManagement/Actions/ToggleUserStatusAction.php` | Statut, absence de révocation |
| `../backend/app/Domains/Content/Http/Controllers/Admin/AdminArticleController.php` | CRUD articles |
| `../backend/app/Domains/Content/Http/Requests/StoreArticleRequest.php` | Validation Markdown/image |
| `../backend/app/Domains/Content/Http/Resources/ArticleSummaryResource.php` | Format article |
| `../backend/database/seeders/AdminAccountsSeeder.php` | Comptes admin, mot de passe par défaut (non recopié) |
| `../backend/database/seeders/ContentCategorySeeder.php` | Catégories seedées |
| `../backend/docs/AUTHENTICATION.md`, `USERS_ADMINISTRATION.md`, `CONTENT_LIBRARY.md`, `NOTIFICATIONS.md` | Contrat/documentation |
| `../backend/tests/Feature/AdminUserManagementTest.php` | Tests back-end existants |
| `../public-portal/package.json`, `nuxt.config.ts`, `app/pages/connexion.vue`, `README.md` | Autre application web |
| `../mobile-app/docs/audit/RAPPORT_AUDIT_MOBILE_V1.md` | Contexte (lecture partielle) |

### 16.3 Commandes exécutées

| Commande | Résultat |
|---|---|
| `git status`, `git log`, `git branch -a`, `git remote -v` | Arbre propre ; `main` @ `2af6425` ; `origin/principal` @ `0fa7aef` non fusionné |
| `git ls-files`, `find`, `grep`, `wc -l`, `du -sh` | Inventaire ; 15 fichiers source ; 1 200 lignes ; 168 Ko |
| `npm audit --json` | **8 vulnérabilités high**, 0 critical, 0 moderate/low (selon npm) |
| `php artisan route:list --path=sanctum` | Seule route : `GET sanctum/csrf-cookie` ; **pas** de `csrf-token` |
| `php artisan route:list --path=api/login -v` | `POST api/login`, middleware `api` uniquement (pas de throttle dédié) |
| `php artisan route:list --path=api/admin/users -v` | `auth:sanctum` + `EnsureUserIsAdmin` confirmés |
| `php artisan route:list` + `grep coach\|market\|payment\|premium\|audit\|stats` | Aucune route coach/market/payment/premium/audit/stats |
| `curl -s -o /dev/null -w '%{http_code}' https://clea.hercialabs.com/...` | `000` (réseau indisponible) ; production non vérifiée |
| `npm run build` | **Non exécuté** : `node_modules` absent ; de plus `vue-router` manquant |
| `npm run lint` / `npm run test` | **Non exécutés** : scripts absents de `package.json` |

### 16.4 Limites de l'audit

- **Pas de build** : `node_modules` absent, installation interdite par la mission ; `vue-router` manquant rend le build impossible de toute façon. La taille du bundle et les erreurs de compilation réelles ne sont pas mesurées.
- **Pas de test à l'exécution** : aucun navigateur lancé, aucun serveur local, aucun test unitaire/E2E.
- **Pas d'accès réseau** : le domaine de production n'a pas répondu (`000`) ; CORS, HSTS, CSP, sourcemaps et comportement réel de l'API ne sont pas vérifiés.
- **Pas de SRS/SDD** : les exigences sont celles fournies dans la mission ; certains points restent non vérifiés.
- **Back-end** : analyse statique des fichiers pertinents et `route:list` ; pas d'exécution de la suite Pest, pas de lecture des `.env` (interdite), pas de vérification de la base PostgreSQL. Les journaux back-end (`storage/logs`) n'ont pas été ouverts, par précaution vis-à-vis des données personnelles : l'absence de données de santé dans les logs n'est donc **pas vérifiée**.
- **Branche `principal`** : analyse statique uniquement ; non fusionnée, non testée.

### 16.5 Synthèse des points non vérifiés

| Point | Raison |
|---|---|
| Comportement réel du login en production | Réseau indisponible ; contrat statique cassé |
| CORS, HSTS, CSP, X-Frame-Options, Referrer-Policy | Aucune configuration dans le dépôt ; serveur non accessible |
| Sourcemaps en production | Build non exécuté ; configuration serveur inconnue |
| Efficacité réelle du contrôle admin back-end | Non exécuté ; `route:list` confirme les middlewares, pas le comportement |
| Taille du bundle | Build impossible |
| Couverture des tests | Aucun test front |
| Exigences SRS/SDD détaillées | Documents absents |
| État de la base de production / seeder exécuté | Non accessible ; risque signalé |
| Absence de données de santé dans les journaux back-end | Journaux non ouverts par précaution |

---

*Fin du rapport.*

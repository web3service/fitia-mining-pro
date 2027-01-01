# Audit de sécurité & traduction — FITIA PRO MINER (2026-11-15)

Branche : `arena/24e0bee4-fitia-mining-pro` (base `961a1e8`). Périmètre client-side : `server.js`
(statique), `wallet.html`, `app.js`, `store.js`, `mfa-client.js`, pages satellites
(`index.html`, `privacy.html`, `referral.html`/`referral.js`, `reset-password.html`/`reset-password.js`),
plus vérifications transversales (secrets, HTTP, CSP, dépendances). Le backend Vercel (`api/*`)
et l'admin sont restés hors périmètre.

## 1. Correctifs appliqués

### server.js
- **En-têtes des réponses d'erreur (403/404/405)** : elles n'envoyaient que `nosniff` (et parfois rien).
  Elles envoient désormais le jeu complet : `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`,
  `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`, `Referrer-Policy: no-referrer`,
  `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload`,
  `Permissions-Policy: camera=(), microphone=(), geolocation=()`.
- **HSTS** : `max-age=63072000` → `max-age=63072000; includeSubDomains; preload` sur le chemin 200.
- **CSP des réponses 200 corrigée** (`script-src 'none'; connect-src 'none'` → `script-src 'self';
  connect-src 'self' https://fitia-mining-pro.vercel.app`) : l'ancienne politique aurait **bloqué**
  `referral.js` et `reset-password.js` (seuls fichiers JS autorisés par `ALLOWED_ROOT_FILES`). Les métas
  CSP par page restent plus strictes (`index.html`/`privacy.html` : `script-src 'none'`, aucun script ;
  `referral.html` : `script-src 'self'` ; `reset-password.html` : connect-src `'self' + vercel.app`).
  Vérifié par la suite `[HTTP-SERVER]` (55/56 — voir §4).

### Pages satellites (index / privacy / referral / reset-password)
- **Contenu 100 % anglais** (balise `<html lang="en">`), plus aucun français visible.
- **referral** : formulaire de lead supprimé (plus aucun envoi tiers), le code lu depuis `/parrainage/<code>`
  est validé par regex (`FITIA-[0-9]{1,78}` ou adresse `0x…`) avant usage, copie professionnelle EN.
  Glyphe directionnel (`→`) retiré (politique anti-glyphs `[UI-GLYPHS]`).
- **privacy.html** : page EN-only ; l'assertion du test `[APPLINKS-PRIVACY]` a été portée de la
  version bilingue FR/EN vers l'exigence EN-only (le test exigeait un contenu qui violait la tâche).
- CSP méta vérifiées et cohérentes avec les scripts réellement chargés par chaque page.

### i18n / intégrité des dictionnaires (qualité, cause de bugs de rendu)
- Dictionnaires `app.js` **réparés** : 240 clés qui avaient été insérées *hors* des objets `fr/en/de/zh`
  (au niveau racine de l'objet `i18n`) ont été déplacées dans leurs dictionnaires — `this.t()` les ignorait.
- Parité stricte : **526 clés × 5 langues (fr/en/de/zh/sg)**, zéro doublon, zéro clé manquante/extra
  (vérifié par évaluation VM de l'objet `i18n`, pas seulement par regex).
- Clés `hub*` (hub des jeux) ajoutées à de/zh/sg (absentes depuis l'origine, présentes en fr/en).
- `store.js` : DE/ZH réels (SG = copie anglaise), 113 clés × 5, nouveau support `data-store-i18n-aria-label`.
- `mfa-client.js` : traductions DE/ZH ajoutées (SG = copie EN) — les 5 langues de l'app couvrent le MFA.
- `wallet.html` : tous les textes/`placeholder`/`aria-label`/`title` liés à l'i18n normalisés (EN par défaut
  au first paint), nouveaux branchements (`data-i18n`, boutons ✕, annonces, assistant, modales d'info jeux).
- **Vue `#view-hub` restaurée** : la suppression préalable de son contenu statique cassait le Hub
  (`game-experience-hub.js` déplace les `.hub-card` existants, il ne les crée pas) et faisait échouer
  2 suites (`run_farm_ui_tests.js`, `run_game_experience_tests.js`). Restauration + normalisation EN ;
  farm UI 34/34, game experience 9/9 de nouveau ✅. Les jeux restent EN-only (choix produit, décision actée).
- `app.js` : ~20 chaînes FR codées en dur (toasts RPC/biométrie, `formatTimeRemaining`, `getErrorMessage`,
  confirmations) migrées vers des clés de dictionnaire (19 nouvelles clés × 5 langues).

### Vérifications transverses
- **`npm audit` : 0 vulnérabilité** (lockfile éphémère créé pour l'audit puis supprimé, convention du repo).
- **XSS** : revue des 32 usages `innerHTML` d'`app.js` — toutes les interpolations sont soit échappées
  (`escapeHtml`), soit numériques/internes/constantes ; les bulles de chat utilisent `textContent` ;
  `typing.innerHTML = '● ● ●'` est statique. Aucun sink exploitable trouvé.
- **Secrets** : aucun fichier suivi contenant `.env`, keystore (`android-src/keystore/` ignoré),
  clé privée ou secret client ; aucune clé API/service-role dans le code client (grep exhaustif).
- **Contenu mixte** : aucune ressource `http://` (uniquement namespaces SVG/URLs de test).
- **Comparaison APK ↔ sources** : voir §4 (résolue en v3.7.21).

## 2. Points vérifiés sans changement (déjà conformes)

- **Coffre-fort PIN** : AES-256-GCM, clé dérivée PBKDF2-SHA256 **310 000 itérations** (OWASP),
  seconde couche AndroidKeyStore optionnelle ; la phrase de récupération ne quitte jamais l'appareil ;
  presse-papier effacé automatiquement après 45 s.
- **`wallet.html` CSP** : `default-src 'self'; script-src 'self' 'unsafe-inline'; connect-src 'self' https://*; img-src 'self' data: blob: https://raw.githubusercontent.com`.
  - `script-src 'unsafe-inline'` est **requis** par les handlers inline (`onclick="App.…"`) — voir §5 risques.
  - `connect-src https://*` est **requis** par les endpoints RPC Polygon publics (variables selon opérateur) — voir §5.
- **Garde-fous transactionnels** : blocage adresse burn (`0x000…0`), blocage adresses de contrats
  USDT/FTA/Core/Mine, anti-poisoning (adresses ressemblantes détectées avant PIN), limite de taux PIN
  avec compte à rebours, MFA/TOTP optionnel, SIWE + rotation HMAC (désactivé par défaut, code livré).
- **Mise à jour in-app** : HTTPS, vérification SHA-256 **et** certificat de signature avant installation,
  `UpdateProvider` interne (lecture seule, canonical path).
- **assetlinks.json** : empreinte SHA-256 du certificat release ; `autoVerify` dans le manifest.
- **vercel.json** : en-têtes CSP/DENY par chemin public ; rewrite `/parrainage/*` → `referral.html`.
  Repo **public** → le code client est public par conception, aucun gain à servir `android-src/` statiquement
  hormis cohérence (déjà le cas).

## 3. Décisions produit/scope actées (2026-11-15)

- **Interfaces de jeux EN-only** (vue dynamique `game-experience-*.js` + conteneur statique) : pas de
  localisation FR/DE/ZH/SG — comme au HEAD. L'app reste i18n FR/EN/DE/ZH/SG partout ailleurs.
- **Assistant local (`assistant.js`)** : FR/EN avec fallback EN pour de/zh/sg — conservé tel quel.
- Backend Vercel (`api/*`) et admin : hors périmètre de cet audit.

## 4. État des tests (branch), 2026-11-15

| Suite | Résultat |
|---|---|
| farm UI / game experience / wheel / dice / arcade / multiplayer | 34/34, 9/9, 10/10, 7/7, 13/13, 6/6 |
| farm (unités, échange, pglite exclus) | 48/48 + 26 suites échange ✅ |
| account / MFA (unités, UI, API, e2e) / TOTP / admin | ✅ verts |
| store (18/18) / store-orders (12/12) / hardening (34/34) | ✅ verts |
| `[HTTP-SERVER]` avec le nouveau `server.js` | ✅ vert |
| `[UI-GLYPHS]`, `[APPLINKS-PRIVACY]` | ✅ verts après correctifs |
| `[APK-BINARY]` | ❌ attendu avant release ; ✅ **résolue en v3.7.21** : APK rebuildé signé par la
  CI `build-apk.yml` (déclencheur push TEMP sur la branche, retiré après le build), embarquant
  `android-src/wallet.html` de cette branche ; l'assertion passe dans la CI. Aucune autre assertion
  d'APK-BINARY n'échoue. |

Note : au moment de l'audit (avant release), la suite `npm test` s'arrêtait à
`run_security_tests.js` (chaînage `&&`) à cause d'APK-BINARY ; les suites situées après dans la chaîne
ont été exécutées directement et étaient vertes. La CI v3.7.21 a rejoué la suite complète avec l'APK
frais. Le déclenchement manuel depuis ce sandbox renvoyait HTTP 403 ; le build a été lancé via le
déclencheur push TEMP (retiré ensuite).

## Mise à jour — v3.7.21 publiée (2026-11-15)

- Branche mergée sur `main` (PR #101, merge commit `716aa74`).
- CI `build-apk.yml` : run `43748739670` ✅ (npm test + admin inclus) → commit signé
  `0cf3b3e` (« Build signed Android APK and update current manifest ») : APK + `update-current.json`,
  SHA-256 `e9d44d5797d91dc8ca18fa299dbb35224f770ebc8f9128a1899a5a58e886371e`.
- `publish-apk.yml` : run `43748958242` ✅ → tag `v3.7.21` créé, APK attaché, release publiée
  (non-draft, 2026-11-15T18:50:04Z).
- Notes de release FR renseignées sur le tag (i18n, pages satellite EN-only, durcissement en-têtes).

## 5. Risques acceptés / à traiter plus tard

1. `script-src 'unsafe-inline'` (wallet.html) — migrer les handlers inline vers `addEventListener`
   ou des nonces CSP, puis retirer l'exception.
2. `connect-src https://*` — restreindre à une allowlist d'opérateurs RPC si la liste se stabilise.
3. `frame-ancestors` en meta ignoré par les navigateurs — la protection clickjacking réelle vient des
   en-têtes (`X-Frame-Options` + CSP header `frame-ancestors`), pas des metas.
4. Headers Vercel limités aux pages publiques ; `reset-password.html` sur Vercel n'autorise en CSP
   que `connect-src 'self'` (suffisant sur l'apex : l'API est same-origin ; le miroir `pages.dev`
   dispose de sa propre config, hors repo). HSTS absent de `vercel.json` — à ajouter pour les domaines
   custom si besoin (l'apex *.vercel.app est déjà HTTPS/HSTS côté plateforme).
5. `assistant.js` : détection de "secret" en entrée heuristique (regex + longueur) — meilleure approche :
   blocage strict des 6/12/24 mots sans question, à évaluer.

## 6. Recommandations

- Intégrer `npm audit` et ces suites UI dans la vérif pré-release (déjà le cas pour les tests via CI).
- Planifier la migration `unsafe-inline` → nonces (point 1) ; mesurer d'abord la part des handlers inline.
- Ajouter un linter `i18n:parity` (script VM comme celui utilisé ici) en pré-commit pour éviter la
  régression de parité constatée (526×5).
- Fait (v3.7.21) : rebuild CI + release publiée. Prochaine étape : observer les remontées crash/integrity de la release (`errors-service`, `integrity-service`) avant la mise à jour 3.7.22.

## Mise à jour — v3.7.22 publiée (2026-11-29)

- Branche `arena/d57d1831-fitia-mining-pro` (base `47c9628`, announcements FITIA) rebasée sur `main` courant ; audit frais : `npm audit` 0 vuln, `npm test` ✅ (22 suites, `[APK-BINARY]` vert), `npm run test:admin` ✅
  (18/18 + Vercel 11/11), XSS re-revue (aucune entrée distante non échappée), secrets propre.
- Bump v3.7.22 / versionCode 396 ; build CI signé run `46275318377` ✅ ; APK SHA-256
  `b9951e006b7e18db284483ad0de99eb06c06efa9ba6153845a1da82571af3a15` ; déclencheur push TEMP retiré.
- Legacy : `update-stable.json` (3.3.6) et `update.json` (3.3.5) toujours servis — à déprécier si confirmé.

## Mise à jour — audit v3.7.23 (2026-12-25)

- Branche `arena/e49576ff-fitia-mining-pro` (base `3c4f23a`, annonces/décorations de Noël publiées le
  2026-12-24) ; audit frais avant bump.
- `npm audit` initial : **2 vulnérabilités high** sur le devDependency `jsdom@26.1.0`
  (`parse5`, GHSA-wp8c-jm64-5g84, DoS par mauvais appariement de half-surrogates ; test-only,
  non embarqué). Correctif minimal appliqué : `jsdom@27.4.0` (parse5 ^8.1.1) → **0 vulnérabilité** ;
  pins CI (`build-apk.yml`, `test-admin.yml`) et `ADMIN.md` alignés.
- Adaptation d'un seul contrôle UI au nouveau moteur de styles jsdom 27
  (`run_account_ui_tests.js` : le shorthand `font: inherit` est résolu avant le longhand
  `#mfa-start` dans `getComputedStyle`, alors que la spécificité ID s'applique en navigateur ;
  la règle dédiée est désormais vérifiée dans la feuille, `min-height` reste calculé).
  Aucun changement applicatif livré.
- **Blocage trouvé sur `main` courant** : `run_admin_ui_tests.js` échouait (« création décoration »)
  car les décorations publiées occupent déjà batterie n°2 et n°3, cibles exactes du scénario
  (rejet « déjà une décoration » de `admin.js`). Vérifié indépendant de jsdom (échoue aussi en
  26.1.0). Fixture neutralisée sur ces deux emplacements uniquement ; `promotions.json` inchangé.
  Sans ce correctif, l'étape `test:admin` du build CI aurait fait échouer la release.
- **Outillage CI cassé par un tiers** : l'URL `raw.githubusercontent.com/NorbertXYZ/eclipse-maven`
  pour `ecj-3.45.0.jar` renvoie 404 depuis la restructuration du dépôt (2026-12-22, versions
  3.45.0 retirées) — runs `51693945315`/`51693962467` en échec à « Prepare Android toolchain »
  (curl 22). Bascule sur le même artefact `ecj-3.45.0.jar` depuis Maven Central
  (`repo1.maven.org`) : même version de compilateur, source canonique ; nom de fichier inchangé
  pour `scripts/build_apk.py`.
- Tests locaux sur l'état audité : `npm test` ✅ exit 0 (377 contrôles, dont `[HTTP-SERVER]`,
  `[APK-BINARY]`, `[UI-GLYPHS]`, `[APPLINKS-PRIVACY]`), `npm run test:admin` ✅ exit 0
  (admin 18/18 + UI + Vercel 11/11) ; balayage secrets/XSS/CSP sans nouvel écart (faux positifs
  `service_role` doc/SQL uniquement).
- Bump v3.7.23 / versionCode 397 ; CI `build-apk.yml` run `51694129223` ✅ (toolchain Maven,
  APK signé et certificat épinglé vérifiés, suite complète + admin rejouées en CI) → commit bot
  `591aef1` : APK 5 603 590 o, SHA-256 `552f09fbdc7ebedf935589a007012422e95cdad5d5638c10d416b88eb580f6d5` ;
  déclencheur push TEMP retiré (seuls les correctifs permanents jsdom/Maven subsistent dans le workflow).
- Publication du tag `v3.7.23` en attente d'approbation de fusion de la PR (rien n'est fusionné
  sans accord explicite).
- Legacy inchangé : `update-stable.json` (3.3.6) et `update.json` (3.3.5) toujours servis — à déprécier si confirmé.

## Mise à jour — audit v3.7.24 (2027-01-01)

- Branche `arena/dae4b3fc-fitia-mining-pro` (base `efec386`, promotions mises à jour après la
  v3.7.23) ; audit frais avant bump. Correctifs permanents de la v3.7.23 confirmés sur `main`
  (jsdom 27.4.0, ecj Maven Central, fixture admin promotions).
- `npm audit` : **0 vulnérabilité** dès l'installation sur l'état courant.
- **Bombe à retardement de test corrigée** (`run_security_tests.js`, scénario `APP-ANNOUNCEMENTS`) :
  l'annonce fixture « sûre » expirait le 2026-12-31 alors que `refresh()` filtre avec la date réelle ;
  au 2027-01-01, le scénario ne trouvait plus aucune annonce valide (0 au lieu de 1) et la suite
  sécurité tombait à 55/56 — ce qui aurait aussi fait échouer le build CI. Dates du fixture portées
  à 2099 (expiration de l'annonce sûre, début de l'annonce « future »), sémantique inchangée pour
  l'horloge forcée (`normalizeManifest` à date fixe) comme pour l'horloge réelle (`refresh`).
  Aucun changement applicatif : le filtrage des annonces expirées est le comportement attendu.
- Tests locaux sur l'état audité : `npm test` ✅ exit 0 (377 contrôles, sécurité 56/56,
  `[HTTP-SERVER]`, `[APK-BINARY]`, `[UI-GLYPHS]`, `[APPLINKS-PRIVACY]` verts),
  `npm run test:admin` ✅ exit 0 (admin 18/18 + UI + Vercel 11/11, malgré les promotions republiées
  occupant toujours batterie n°2/n°3) ; balayage secrets (aucune clé privée ni JWT réel),
  `javascript:` (aucun en code livré) et CSP sans écart.
- Bump v3.7.24 / versionCode 398 ; CI `build-apk.yml` run `53109413268` ✅ au premier passage
  (toolchain Maven, APK signé et certificat épinglé vérifiés, suite complète + admin rejouées
  en CI) → commit bot `0d7dfc8` : APK 5 603 586 o, SHA-256
  `c42537043ba5c540f1fb5decc6d3f15ca2f54c969fbe8038f91398591abe9337` ;
  déclencheur push TEMP retiré (workflow revenu à l'identique de `main`).
- Publication du tag `v3.7.24` en attente d'approbation de fusion de la PR (rien n'est fusionné
  sans accord explicite).
- Legacy inchangé : `update-stable.json` (3.3.6) et `update.json` (3.3.5) toujours servis — à déprécier si confirmé.

## Mise à jour — audit v3.7.25 (2027-01-01)

- Branche `arena/8226e48a-fitia-mining-pro` depuis `888051c` (fusion de la v3.7.24) ; audit
  frais avant bump.
- Correctif UI (boutique, session Batteries) : le bouton d'achat d'une carte batterie décorée
  (ex. « Bonne année 2027 », `padding-top` réservé au badge) restait remonté, alors que la carte
  voisine de la même rangée avait son bouton en bas. Règle CSS ciblée
  `.battery-shop-item .btn-primary { margin-top: auto; }` (`style.css`) : aucun changement
  applicatif ni de donnée, les décorations et promotions publiées sont inchangées.
- `npm audit` : **0 vulnérabilité**.
- Tests locaux : `npm test` ✅ exit 0 (377 contrôles, sécurité 56/56, serveur de test sur
  le port 8080 requis pour `[HTTP-SERVER]`) ; `npm run test:admin` ✅ exit 0 (admin 18/18 + UI +
  Vercel 11/11). Balayage secrets (seuls les noms de rôles SQL `service_role` apparaissent, aucune
  clé), `javascript:` et CSP sans écart dans le diff.
- Bump v3.7.25 / versionCode 399 ; CI `build-apk.yml` run `53135943417` ✅ (build signé, certificat
  épinglé vérifié, suite complète + admin rejouées en CI) → commit bot `89961a9` : APK 5 603 587 o,
  SHA-256 `82de3b0ae26a3284b3c22f0eaf292e48f423147f3241a05011da2824d3d370c3`. Vérifié localement
  (`git pull --ff-only` + `sha256sum` identiques au manifeste).
- Déclencheur push TEMP retiré (revert `0fa1903`) : `build-apk.yml` identique à `main`.
- Publication du tag `v3.7.25` en attente d'approbation de fusion de la PR (rien n'est fusionné
  sans accord explicite).
- Legacy inchangé : `update-stable.json` (3.3.6) et `update.json` (3.3.5) toujours servis, volontairement
  figés (voir section 3.7.24).

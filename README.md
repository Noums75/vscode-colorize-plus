<p align="center">
  <img src="assets/icon.png" alt="Colorize Plus" width="128">
</p>

<h1 align="center">Colorize Plus</h1>

<p align="center">
  <strong>Visualisez les couleurs directement dans votre code, du Web à Kotlin Compose, en passant par Lua et FiveM.</strong>
</p>

<p align="center">
  <a href="https://github.com/Noums75/vscode-colorize-plus/releases/latest"><img alt="Dernière version" src="https://img.shields.io/github/v/release/Noums75/vscode-colorize-plus"></a>
  <a href="https://github.com/Noums75/vscode-colorize-plus/actions/workflows/build-and-release.yml"><img alt="Tests et VSIX" src="https://github.com/Noums75/vscode-colorize-plus/actions/workflows/build-and-release.yml/badge.svg"></a>
  <img alt="VS Code 1.85+" src="https://img.shields.io/badge/VS%20Code-1.85%2B-007ACC">
  <a href="https://github.com/Noums75/vscode-colorize-plus/blob/main/LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
</p>

<p align="center">
  <a href="https://github.com/Noums75/vscode-colorize-plus/releases/latest"><strong>Télécharger la dernière version</strong></a> ·
  <a href="https://github.com/Noums75/vscode-colorize-plus/blob/main/CHANGELOG.md">Changelog</a> ·
  <a href="https://github.com/Noums75/vscode-colorize-plus/tree/main/src">Code source</a> ·
  <a href="#english-quick-start">English quick start</a>
</p>

Colorize Plus affiche un aperçu des couleurs dans l’éditeur de VS Code, sans ouvrir de sélecteur externe. Initialement pensé pour Lua et FiveM, le projet couvre désormais les formats modernes du Web et Jetpack Compose, tout en restant compatible avec les réglages historiques de Colorize.

**Auteur :** [Noums](https://github.com/Noums75) · **Identifiant :** `Noums.vscode-colorize`

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Installer ou mettre à jour](#installer-ou-mettre-à-jour)
- [Démarrage rapide](#démarrage-rapide)
- [Configuration](#configuration)
- [Commandes](#commandes)
- [Sécurité et limites](#sécurité-et-limites)
- [Développement](#développement)
- [Support et licence](#support-et-licence)
- [English quick start](#english-quick-start)

## Fonctionnalités

| Fonctionnalité | Description |
| --- | --- |
| Développement Web | Couleurs nommées CSS, HEX (`#`, `0x`), RGB/RGBA, HSL/HSLA, ARGB, OKLAB et OKLCH. |
| Langages Web | CSS, Sass, SCSS, Less, Stylus, JavaScript, TypeScript, JSX, TSX, HTML, Vue, Svelte, XML et SVG, ainsi que PostCSS. |
| Variables | Références aux variables CSS, Sass, Less et Stylus ; recherche dans l’espace de travail en option. |
| Kotlin Compose | Littéraux ARGB et constantes nommées dans les fichiers `.kt` et `.kts`. |
| Lua | Entiers hexadécimaux, tables RGB/RGBA positionnelles ou nommées et palettes. |
| FiveM | Codes de formatage de texte et du HUD dans les chaînes Lua. |
| Aperçu personnalisable | Fond, soulignement, contour, point ou carré ; repères dans la barre de défilement. |
| Travail à distance | Décorations dans les documents ouverts via Remote SSH, WSL ou des conteneurs. |

## Installer ou mettre à jour

**Prérequis :** VS Code 1.85 ou plus récent, sous Windows, macOS ou Linux.

### Installation manuelle (VSIX)

1. Téléchargez `vscode-colorize-X.Y.Z.vsix` depuis la [dernière release GitHub](https://github.com/Noums75/vscode-colorize-plus/releases/latest).
2. Dans VS Code, ouvrez **Extensions → … → Installer à partir d’un VSIX…**.
3. Sélectionnez le fichier et rechargez VS Code si nécessaire.

> [!IMPORTANT]
> Depuis la version 2.3.1, l’identifiant est `Noums.vscode-colorize` (auparavant `colorize-fivem.vscode-colorize`). VS Code considère cette version comme une nouvelle extension. Désactivez l’ancienne, installez le nouveau VSIX et vérifiez son fonctionnement avant de supprimer l’ancienne extension. Les réglages `colorize.*` sont conservés. Ne gardez pas les deux extensions actives en même temps.

### Installation rapide (terminal)

Téléchargez [`install-colorize.cjs`](https://github.com/Noums75/vscode-colorize-plus/releases/latest/download/install-colorize.cjs) depuis la dernière release. Installez Node.js 22 ou plus récent et assurez-vous que la commande `code` est disponible dans le PATH (sur macOS : **Shell Command: Install 'code' command in PATH**).

Depuis le dossier contenant le script :

```sh
node install-colorize.cjs
```

L’installateur autonome télécharge le dernier VSIX stable, le vérifie avec `SHA256SUMS`, l’installe via la commande `code` puis nettoie ses fichiers temporaires. Relancez-le pour une mise à jour manuelle. Aucun clone de dépôt ni paquet npm n’est nécessaire ; pour un autre éditeur ou profil, installez le VSIX manuellement.

### Mises à jour automatiques

Les mises à jour GitHub sont activées par défaut. Colorize Plus recherche la dernière version stable environ trois secondes après chaque démarrage, puis toutes les heures. Si une version plus récente est disponible, il télécharge le VSIX, vérifie sa somme SHA-256 et l’installe. Une notification propose de recharger VS Code au moment de votre choix ; aucun rechargement n’est imposé.

- **Vérifier maintenant :** exécutez `Colorize Plus: Check for updates` dans la palette de commandes. La progression et les erreurs sont affichées.
- **Être averti sans installer :** désactivez `colorize.updates.autoUpdate`. Les vérifications continuent et une action **Install update** est proposée une fois par version. La commande manuelle peut toujours installer une mise à jour.
- **Modifier la fréquence :** réglez `colorize.updates.checkIntervalHours` sur 0, 1, 3, 6, 12 ou 24 heures ; 0 désactive les vérifications périodiques.
- **Désactiver toutes les vérifications automatiques :** mettez `colorize.updates.checkOnStartup` à `false` et l’intervalle à 0. La vérification manuelle reste disponible.
- **Diagnostiquer :** exécutez `Colorize Plus: Show update log` pour consulter les versions, erreurs et tentatives planifiées, sans exposer de secrets.

Les versions antérieures à 2.1.5 peuvent nécessiter une installation manuelle du VSIX sur les versions récentes de VS Code. Sur les dépôts privés, le service de mise à jour prend en charge les sessions GitHub de VS Code (voir [Sécurité et limites](#sécurité-et-limites)).

## Démarrage rapide

1. Ouvrez un fichier pris en charge (par exemple `.css`, `.tsx`, `.kt` ou `.lua`).
2. Saisissez une couleur : l’aperçu apparaît automatiquement dans l’éditeur.
3. Personnalisez le rendu avec `colorize.decoration_type` dans les paramètres de VS Code.
4. Si nécessaire, cliquez sur **Colorize Plus** dans la barre d’état ou exécutez **Colorize Plus: Reload decorations**. Les modifications du document et des paramètres sont prises en compte automatiquement.

### Exemples

**Web**

```css
:root {
  --primary: #00aaff;
  --accent: oklch(70% 0.15 250);
}

.button {
  color: var(--primary);
  background: rgba(255, 136, 0, 0.8);
}
```

**Kotlin / Jetpack Compose**

```kotlin
val primary = Color(0xFF203F32)
val accent = Color(0x8000AAFF)
val text = Color.White
```

Le premier octet définit l’opacité des littéraux Compose. `HEXA` ou `ARGB` active ces littéraux, et `BROWSERS_COLORS` ou `NAMES` les constantes nommées.

**Lua / FiveM**

```lua
local color = { 255, 136, 0, 200 }
local accent = { r = 0, g = 170, b = 255, a = 150 }

local CategoryColors = {
    Staff = { 125, 0, 125 },
    ["Météo"] = { 56, 189, 248 }
}

local chatMessage = "^2Connected ^7!"
local hudMessage = "~r~Warning~w~"
```

Les tables nommées acceptent les canaux dans n’importe quel ordre, sur plusieurs lignes, avec séparateurs finaux et clés entre crochets (`["r"]`). L’alpha accepte une valeur de 0 à 1 ou une valeur en octet supérieure à 1 jusqu’à 255. Les palettes sont reconnues lorsqu’elles sont imbriquées dans une table dont le nom contient `color`, `colour` ou `palette`.

## Configuration

Ouvrez **Paramètres** (`Ctrl+,` / `⌘,`) et recherchez `colorize`, ou personnalisez votre fichier `settings.json`.

### Aperçu et détection

| Paramètre | Valeur par défaut | Rôle |
| --- | --- | --- |
| `colorize.decoration_type` | `background` | Style : `background`, `underline`, `outline`, `dot`, `square-dot`. |
| `colorize.ruler_decoration` | `true` | Affiche les couleurs dans la barre de défilement. |
| `colorize.hide_current_line_decorations` | `false` | Masque les aperçus sur les lignes de sélection actives. |
| `colorize.languages` | CSS, Sass, SCSS, Less, PostCSS, SSS, Stylus, XML, SVG, Lua, Kotlin | Identifiants des langages pris en charge. |
| `colorize.include` | Globs CSS, SCSS, Sass, Less, Stylus | Fichiers et dossiers à inclure. |
| `colorize.exclude` | Dossiers Git, dépendances, build, tests… | Globs à exclure de la détection et des recherches. |
| `colorize.files` | Globs JS, JSX, TS, TSX, HTML, Vue, Svelte, Lua | Globs supplémentaires compatibles avec Colorize. |
| `colorize.files_extensions` | Extensions Web, Lua et Kotlin | Extensions supplémentaires prises en charge. |
| `colorize.colorized_colors` | `BROWSERS_COLORS`, `HEXA`, `RGB`, `HSL`, `OKLAB`, `OKLCH`, `LUA`, `FIVEM` | Formats à afficher ; `ARGB` et `NAMES` sont également disponibles. |
| `colorize.colorized_variables` | `CSS`, `SASS`, `LESS` | Familles de variables ; `STYLUS` peut aussi être activé. |
| `colorize.enable_search_variables` | `false` | Recherche les déclarations de couleurs dans les autres fichiers. |
| `colorize.lua.enableTables` | `true` | Détecte les tables RGB/RGBA Lua. |
| `colorize.lua.enableFiveM` | `true` | Détecte les codes FiveM dans les chaînes Lua. |

### Mises à jour (paramètres utilisateur)

| Paramètre | Valeur par défaut | Rôle |
| --- | --- | --- |
| `colorize.updates.checkOnStartup` | `true` | Vérifie à chaque démarrage. |
| `colorize.updates.checkIntervalHours` | `1` | Intervalle entre vérifications (0 pour désactiver). |
| `colorize.updates.autoUpdate` | `true` | Installe automatiquement les versions vérifiées. |

### Exemple de configuration

```jsonc
{
  "colorize.decoration_type": "square-dot",
  "colorize.ruler_decoration": true,
  "colorize.hide_current_line_decorations": false,
  "colorize.colorized_variables": ["CSS", "SASS", "LESS", "STYLUS"],
  "colorize.enable_search_variables": false,
  "colorize.lua.enableTables": true,
  "colorize.lua.enableFiveM": true,
  "colorize.updates.checkOnStartup": true,
  "colorize.updates.checkIntervalHours": 1,
  "colorize.updates.autoUpdate": true
}
```

Les couleurs hexadécimales Web utilisent RGBA par défaut. Pour interpréter une valeur comme `#80FF8800` en ARGB, ajoutez `ARGB` **avant** `HEXA` dans `colorize.colorized_colors`. La recherche de variables dans l’espace de travail est désactivée par défaut pour éviter un scan au démarrage.

## Commandes

Ouvrez la palette de commandes (`Ctrl+Shift+P` / `⌘⇧P`).

| Commande | Identifiant | Action |
| --- | --- | --- |
| **Colorize Plus: Reload decorations** | `colorize.reload` | Actualiser les aperçus. |
| **Colorize Plus: Check for updates** | `colorize.checkForUpdates` | Vérifier et installer une nouvelle version. |
| **Colorize Plus: Show update log** | `colorize.showUpdateLog` | Consulter le journal des mises à jour. |

## Sécurité et limites

### Détection intelligente

- Les valeurs ressemblant à des IDs, par exemple `#add`, ne sont pas colorées dans les sélecteurs DOM, les helpers `all`, `$`, `$$` ou les sélecteurs jQuery. Une vraie couleur CSS ou une affectation comme `element.style.color = '#add'` reste reconnue.
- En Lua, `#` est l’opérateur de longueur hors chaînes et commentaires. Les expressions `#definition.Sections`, `#def` et `#dead` ne sont pas colorées ; les couleurs hexadécimales entre guillemets le sont.
- Les tables ordinaires, telles que `coords = { 255, 64, 0 }`, ne sont pas interprétées comme des couleurs.
- Les codes FiveM (`^1` à `^9`, `~r~`, `~g~`, `~b~`, `~y~`, `~w~`) ne sont reconnus dans Lua que dans les chaînes entre guillemets ou entre crochets longs. Les commentaires et les expressions comme `(p.x - destination.X)^2` sont ignorés.

### Confidentialité et fiabilité des mises à jour

- Les releases publiques ne nécessitent ni compte Marketplace ni jeton GitHub. Si le dépôt est privé, connectez-vous dans VS Code avec un compte qui y a accès. Colorize Plus réutilise les sessions GitHub et peut demander la portée `repo` pour un dépôt privé.
- Les tâches de fond n’ouvrent pas de fenêtre de connexion interactive : une notification **Sign in** ou la commande manuelle permet de se connecter ou de renouveler une session.
- Les jetons restent gérés par VS Code et ne sont envoyés qu’à `api.github.com`, jamais écrits dans les réglages ou les journaux.
- En cas d’échec, la version installée continue de fonctionner. Les vérifications automatiques réessaient après 1, 5 et 15 minutes, puis toutes les heures. Les limites de débit GitHub prévalent, même après redémarrage.
- Les requêtes sont annulées à l’arrêt de l’extension et les fenêtres utilisent des dossiers de téléchargement temporaires distincts.
- Un accès HTTPS à GitHub, à son API et à ses hôtes de téléchargement est nécessaire. En cas de proxy restrictif, installez le VSIX manuellement.

L’installateur terminal prend également en charge les dépôts privés via [GitHub CLI](https://cli.github.com/) : exécutez `gh auth login` avec un compte autorisé avant de lancer le script. Celui-ci n’extrait pas le jeton de GitHub CLI.

## Développement

Le code JavaScript se trouve dans [`src/`](src/). Node.js 22+ et npm sont nécessaires pour développer et produire le VSIX.

```sh
npm ci
npm run check
npm test
npm run build
```

Ouvrez le dépôt dans VS Code puis appuyez sur **F5** pour lancer l’hôte de développement. Les tests couvrent notamment les formats de couleurs, les sélecteurs, l’extension et le service de mise à jour.

### Publier une version

Le [workflow GitHub Actions](.github/workflows/build-and-release.yml) teste les push et pull requests sur Linux, Windows et macOS. Le job Linux fabrique l’artefact `vscode-colorize-vsix`.

1. Mettez à jour le [changelog](CHANGELOG.md) et lancez `npm version patch --no-git-tag-version` (ou `minor`, `major`) pour modifier le manifeste et le verrou npm.
2. Validez les changements et poussez-les sur `main`.
3. Après validation, GitHub Actions crée le tag `vX.Y.Z` et la release avec le VSIX, `install-colorize.cjs` et `SHA256SUMS`. Une version déjà publiée reste intacte.

Le workflow peut aussi être relancé manuellement depuis **Actions → Build and release → Run workflow** sur `main`. Il ne publie rien sur le Marketplace.

## Support et licence

- **Signaler un problème ou proposer une amélioration :** [GitHub Issues](https://github.com/Noums75/vscode-colorize-plus/issues).
- **Historique des versions :** [CHANGELOG.md](CHANGELOG.md) et [GitHub Releases](https://github.com/Noums75/vscode-colorize-plus/releases).

Colorize Plus est distribué sous [licence MIT](LICENSE).

Découvrez aussi [nSFTP](https://github.com/Noums75/vscode-nSFTP), une extension du même auteur pour éditer vos fichiers distants via SFTP dans VS Code.

## English quick start

Colorize Plus previews web colors, Kotlin Compose literals, Lua RGB/RGBA tables and FiveM formatting codes directly in your VS Code editor.

1. Download the latest VSIX from [GitHub Releases](https://github.com/Noums75/vscode-colorize-plus/releases/latest) and select **Extensions → … → Install from VSIX…**.
2. Open a supported file and type a color value. Previews appear automatically.
3. Customize `colorize.decoration_type`, `colorize.colorized_colors` or `colorize.enable_search_variables` in Settings.
4. Run **Colorize Plus: Reload decorations** to refresh decorations if needed.

Stable GitHub updates are checked at every startup and hourly by default, verified with SHA-256 and installed automatically. Run **Colorize Plus: Check for updates** or **Show update log** from the Command Palette. Set `colorize.updates.autoUpdate` to `false` for notification-only checks; switch off startup checks and set the interval to 0 to disable all background checks.

Since 2.3.1, the extension ID is `Noums.vscode-colorize`; disable the legacy extension before installing the new VSIX. VS Code 1.85+ is required. The optional standalone installer requires Node.js 22+ and the `code` command on PATH.

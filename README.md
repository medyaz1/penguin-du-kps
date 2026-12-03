# Escape the Form — KPS (Nuit de l'Info)

Mini-jeu de plateforme HTML/CSS/JS pur sans framework ni build step : double-cliquez sur `index.html` pour jouer.

## Concept

**Pingu**, la mascotte de KPS (Kernel Panic Systems, ESIEA Paris), a été aspiré dans un formulaire d'inscription ESIEA particulièrement tatillon.  
Chaque élément du formulaire est détourné comme élément de gameplay en temps réel via `getBoundingClientRect()` : il faut activer des cases à cocher, déplier un menu déroulant, emprunter un slider mobile, éviter les erreurs de validation et collecter ses identifiants pour débloquer le bouton **Submit**.

## Lancer le jeu

1. Ouvrir `index.html` dans n'importe quel navigateur moderne (double-clic direct, aucun serveur requis).
2. Pour utiliser la mascotte officielle KPS : remplacer l'attribut `src` de `<img id="pingu-img">` dans `index.html` (une seule ligne).

## Contrôles

| Action | Touches |
| --- | --- |
| Déplacer Pingu | `←` `→` / `A` `D` / `Q` `D` |
| Sauter (maintenir = saut plus haut) | `Espace` / `↑` / `W` / `Z` |
| Recommencer | `Échap` ou bouton **Restart (Échap)** |

## Élément HTML → Rôle dans le jeu

| Élément HTML | Rôle dans le gameplay |
| --- | --- |
| `<form id="world">` | Arène de jeu + moteur de validation HTML5 natif (`checkValidity()`) |
| `<nav class="site-bar">` | Habillage portail étudiant KPS / ESIEA |
| `<fieldset>`, `<label>`, `<div class="field-card">` | Plateformes et sols solides (`[data-solid]`) |
| `<label data-switch>` + `<input type="checkbox" class="cb-step">` | Interrupteur + pont de pierres : les checkboxes ne deviennent solides qu'une fois cochées (`:checked`) |
| `<details>` + `<summary>` + `<ul><li>` | Escalier déroulant : toucher `<summary>` déplie le menu (`open = true`) et rend les `<li>` solides |
| `<input type="range">` + `<output id="slider-plat">` | Plateforme mobile synchronisée sur la valeur du curseur, qui transporte Pingu horizontalement |
| `<span class="token">` | Badges de données à ramasser (`pingu@kps.fr`, `P1ngu!42`) |
| `<input type="email" required>` & `<input type="text" required minlength="6">` | Objectifs de validation : passent au vert (`:valid`) dès que Pingu collecte les badges |
| `<div id="pw-gate">` | Mur verrouillé qui bloque la sortie tant que les champs `required` sont invalides |
| `<small class="error" data-hazard>` | Pièges de validation (retirent 1 cœur sur 3, recul + secousse d'écran) |
| `<button type="submit" id="exit-btn">` | Sortie gagnante : reste `disabled` jusqu'à validation complète du formulaire |
| `<span>` (`#snow-layer`, `.particle`) | Flocons de neige animés et particules d'impact/collecte |

## Fichiers

* `index.html` — Structure sémantique du formulaire-niveau et mascotte `<img>`
* `style.css` — Palette cartoon (variables CSS), ombres 2.5D, états de Pingu (`idle`, `run`, `jump`, `hit`) et animations
* `game.js` — Boucle `requestAnimationFrame` (delta time), physique fluide (accélération, friction, coyote time, jump buffer, hauteur variable, squash & stretch), collisions AABB DOM et synthétiseur Web Audio

* `addons.css` — Styles des éléments ajoutés, Mode Sombre, zone 404, Kernel Panic, Easter Egg et responsive
* `addons.js` — Logique additive des mécaniques DOM, Mode Sombre, Game Feel, console KPS, Easter Egg et robustesse

## Pitch 30 secondes (Jury Nuit de l'Info)

> *« Vous avez déjà pesté contre un formulaire d'inscription qui refuse votre mot de passe ? Dans **Escape the Form**, Pingu s'est fait aspirer à l'intérieur d'un vrai formulaire HTML ESIEA — sans Canvas, sans framework, 100 % DOM ! Chaque balise devient du gameplay en temps réel via `getBoundingClientRect()` : les `<input type="checkbox">` forment un pont, `<details>` déplie un escalier, `<input type="range">` porte Pingu, `<p>` glisse comme du verglas, `<a>` téléporte et `<div data-crumble>` s'effondre sous ses pattes. Le twist ? Appuyez sur `T` pour basculer en **Mode Sombre CSS** et révéler des plateformes cachées… ou tentez le Konami Code pour pirater le kernel en Root ! »*

## Ajouts & Contrôles supplémentaires

| Touche / Élément | Effet |
| --- | --- |
| `T` ou **🌙 Dark (T)** | Bascule le **Mode Sombre CSS** : révèle les plateformes secrètes `[data-dark-only]` et cache `[data-light-only]` |
| `M` ou **🔊 / 🔇** | Coupe ou réactive les bruitages Web Audio |
| `↑ ↑ ↓ ↓ ← → ← → B A` ou `π` | **Easter Egg SUDO ROOT** : gravité réduite + fin secrète `UID=0` |

### Liste des ajouts effectués
* **Page comme jeu :** `<button data-spring>` (ressort), `<p data-ice>` (verglas CSS glissant), `<a data-tp>` (téléporteur HTML), `<input data-push>` (bloc poussable), et `<div data-crumble>` (cookie fragile qui se fissure, tombe et réapparaît).
* **Mécanique signature :** Toggle CSS **Mode Sombre (`T`)** qui modifie physiquement les plateformes existantes dans le DOM.
* **Game Feel :** Bouton/touche Mute (`M`), particules au saut et à la mort, clignement des yeux de Pingu, et réaction de panique (`😱` / `🐧!`) en chute libre.
* **Humour KPS :** Écran de mort **KERNEL PANIC** avec stack trace, terminal Linux en direct (`#kps-console`), messages aléatoires de victoire/défaite et zone glitch **`/404`** avec sortie **`301 Redirect (+1 ❤️)`**.
* **Easter Egg :** Konami code et `π` caché dans la barre de navigation ouvrant le mode **SUDO ROOT** et une fin alternative.
* **Robustesse :** Barre de contrôles permanente (`#controls-bar`), perte de focus automatique des boutons, adaptation aux petits écrans (`max-height: 760px` / `max-width: 780px`) et recadrage au redimensionnement.

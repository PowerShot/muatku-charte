---
version: alpha
name: Muatku
description: "Le comportement d'iOS, la peau de Muatku. Tosca, sable de la piste, encres brunes, Plus Jakarta Sans, dessins du métier (benne, Muat / Bongkar, comète de vitesse)."
colors:
  primary: "#007879"
  primary-pressed: "#004f51"
  primary-deep: "#003b3d"
  primary-soft: "#2aa69e"
  tint: "#d6f2ef"
  tint-strong: "#b9e8e2"
  on-primary: "#ffffff"
  on-tint: "#004f51"
  canvas: "#f6f3ef"
  surface: "#ffffff"
  fill: "#f3efea"
  band: "#ebe3d8"
  line: "#e8e3dd"
  border: "#c9bfb2"
  ink: "#211b16"
  ink-2: "#57504a"
  ink-3: "#6b625a"
  money-in: "#1f7a3d"
  money-in-bg: "#e5f4ea"
  money-out: "#8a3f14"
  margin: "#211b16"
  todo: "#8f520c"
  todo-bg: "#fbf0db"
  empty-run: "#85461b"
  empty-run-bg: "#f7ebdf"
  danger: "#b3261e"
  speed-slow: "#d7263d"
  speed-mid: "#f29e0c"
  speed-fast: "#1a9e4b"
  state-driving: "#1a9e4b"
  state-idle: "#776b9c"
  state-off: "#7a7068"
  state-driving-bg: "#e3f3e8"
  state-driving-ink: "#14693a"
typography:
  screen-title:
    fontFamily: Plus Jakarta Sans
    fontSize: 23px
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  screen-title-desk:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  sheet-title:
    fontFamily: Plus Jakarta Sans
    fontSize: 17px
    fontWeight: 800
    lineHeight: 1.2
  key-figure:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: 800
    lineHeight: 1.1
    fontFeature: "tnum"
  body:
    fontFamily: Plus Jakarta Sans
    fontSize: 14.5px
    fontWeight: 500
    lineHeight: 1.45
  label:
    fontFamily: Plus Jakarta Sans
    fontSize: 12.5px
    fontWeight: 600
    lineHeight: 1.3
  city-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 11.5px
    fontWeight: 700
    letterSpacing: "0.08em"
  button:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: 700
    lineHeight: 1
  input:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: 500
rounded:
  chip: 8px
  row: 12px
  button: 14px
  card: 16px
  sheet: 22px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  page-phone: 16px
  page-desk: 24px
  target: 44px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    height: 44px
  button-primary-pressed:
    backgroundColor: "{colors.primary-pressed}"
    textColor: "{colors.on-primary}"
  button-secondary:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.on-tint}"
    typography: "{typography.button}"
    rounded: "{rounded.button}"
    height: 44px
  button-quiet:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    height: 44px
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
    rounded: "{rounded.button}"
    height: 44px
  segmented-track:
    backgroundColor: "{colors.band}"
    textColor: "{colors.ink-2}"
    rounded: 11px
    padding: 3px
  segmented-thumb:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: 9px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
  card-band:
    backgroundColor: "{colors.band}"
    textColor: "{colors.ink-2}"
    typography: "{typography.label}"
  page:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
  row-secondary:
    backgroundColor: "{colors.fill}"
    textColor: "{colors.ink-3}"
  tab-active:
    backgroundColor: "{colors.tint}"
    textColor: "{colors.on-tint}"
    rounded: "{rounded.full}"
  chip-todo:
    backgroundColor: "{colors.todo-bg}"
    textColor: "{colors.todo}"
    rounded: "{rounded.full}"
  chip-settled:
    backgroundColor: "{colors.money-in-bg}"
    textColor: "{colors.money-in}"
    rounded: "{rounded.full}"
  chip-empty-run:
    backgroundColor: "{colors.empty-run-bg}"
    textColor: "{colors.empty-run}"
    rounded: "{rounded.full}"
  amount-out:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.money-out}"
    typography: "{typography.key-figure}"
  amount-margin:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.margin}"
    typography: "{typography.key-figure}"
  hero:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
  map-button-follow:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    size: 44px
  speed-badge-fast:
    backgroundColor: "{colors.speed-fast}"
    textColor: "{colors.on-primary}"
  speed-badge-mid:
    backgroundColor: "{colors.speed-mid}"
    textColor: "{colors.ink}"
  speed-badge-slow:
    backgroundColor: "{colors.speed-slow}"
    textColor: "{colors.on-primary}"
  state-idle:
    backgroundColor: "{colors.state-idle}"
    textColor: "{colors.on-primary}"
  state-off:
    backgroundColor: "{colors.state-off}"
    textColor: "{colors.on-primary}"
  state-driving:
    backgroundColor: "{colors.state-driving-bg}"
    textColor: "{colors.state-driving-ink}"
  state-driving-dot:
    backgroundColor: "{colors.state-driving}"
    textColor: "{colors.ink}"
  hint-soft:
    backgroundColor: "{colors.tint-strong}"
    textColor: "{colors.primary-deep}"
  accent-soft:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.ink}"
  divider:
    backgroundColor: "{colors.line}"
    textColor: "{colors.ink}"
  outline:
    backgroundColor: "{colors.border}"
    textColor: "{colors.ink}"
---

## Overview

Muatku suit un camion-benne et tient la comptabilité du transport, autour de Pekanbaru (Riau). L'app emprunte à iOS
ses GESTES (feuilles à crans, contrôle segmenté dont la pastille suit le doigt, barre d'onglets en capsule, appui long,
vibrations) mais pas son apparence. Tout ce que l'œil voit est à Muatku : tosca, sable, encres brunes, Plus Jakarta Sans,
dessins du métier. App pro, dense, lisible d'un coup d'œil, utilisable au pouce.

## Colors

- **Tosca (#007879)** : la seule couleur d'action. Bouton principal (un seul par écran), onglet actif, liens,
  interrupteurs allumés, suivi du camion. Remplace le bleu iOS #0058c0 partout.
- **Sable (#F6F3EF) et blanc** : fond de page et surfaces. Aucun contenu posé à même le sable, sauf les titres de page.
- **Encres brunes (#211B16, #57504A, #5C5650)** : texte. Remplacent #1C1C1E et rgb(60 60 67) ; #8E8E93 devient le gris chaud #7A7068.
- **Une couleur par type d'info** : argent qui entre #1F7A3D, argent qui sort #8A3F14 (jamais rouge), marge en encre gras sur bloc sombre (le tosca reste pour l'action),
  à faire #8F520C sur #FBF0DB, trajet à vide #85461B, suppression #B3261E (seul rouge de l'interface).
- **Carte** : vitesse rouge #D7263D / orange #F29E0C / vert #1A9E4B, uniquement traînée et bulle de vitesse.
  États du camion : En route = vert route #1A9E4B, Idle #776B9C, moteur coupé gris chaud #7A7068.
- Proportion visée : 70 % sable et blanc, 20 % encres, 10 % tosca.

## Typography

Plus Jakarta Sans (Tokotype, 2020, licence OFL), seule police, y compris dans les feuilles et menus. Jamais la police
système d'Apple. Chiffres tabulaires. Une durée s'écrit « 15h 40m » avec unités petites et grises ; une heure
d'horloge suit « since » et porte « WIB ». Tailles plafonnées : titre 23 (28 ordinateur), corps 14-15, libellé
12,5-13, chiffre clé 20, bouton 15, champ de saisie 16.

## Layout

Grille de 4. Marge de page 16 au téléphone, 24 à l'ordinateur. Cibles ≥ 44 px. Téléphone : carte plein écran, barre
d'onglets en bas, feuilles qui montent du bas. ≥ 640 px : onglets en haut, fiche en panneau à droite.

## Elevation & Depth

Ombres teintées brun (rgb 33 27 22), jamais noires. Verre clair (blanc 0,94 + filet blanc) seulement pour ce qui
flotte sur la carte ; jamais de verre sur du verre, jamais de verre sombre.

## Shapes

Rayons : 8 pastilles, 12 lignes et champs, 14 boutons, 16 cartes, 22 feuilles et capsules ; onglet actif = rayon plein. Coins concentriques.
Cartes blanches à bord #C9BFB2 1,5 px et bande d'en-tête #EBE3D8. Pictogrammes trait 1,5 px, bouts arrondis,
sans fond teinté. Pictos Muat / Bongkar = seul dessin, jamais simplifié. Arrêt = octogone gris chaud.

## Components

Voir les jetons `components`. Bouton principal tosca plein ; secondaire tosca pâle ; discret blanc à bord ; danger
blanc à texte rouge. Contrôle segmenté : rail sable #EBE3D8, pastille blanche, choix en encre gras. Barre d'onglets :
capsule de verre, pastille active tosca pâle, icône et mot tosca foncé. Feuille : titre à gauche 17/800, rond ✕
sable, groupes à bande sable, bouton principal tosca en bas. Poignée en encre 0,30.

## Do's and Don'ts

- Do : garder les gestes et l'ergonomie d'iOS (crans, glisser, vibrations, menus contextuels).
- Do : tosca pour toute action, encres brunes pour tout texte.
- Don't : bleu système, gris système, fond #F2F2F7, police système Apple, titres centrés façon Réglages.
- Don't : recolorer l'imagerie satellite ; rouge ou « ! » sur un arrêt ; emoji ; prénom en dur.
- Don't : pastille décorative sans information ; cartes identiques empilées.

Note contraste : la bulle de vitesse rapide (blanc sur #1A9E4B, 3,5:1) est tolérée car son chiffre est gras ≥ 18 px
(seuil AA « grand texte » 3:1) ; tout texte plus petit sur vert passe en #14693A sur #E3F3E8.

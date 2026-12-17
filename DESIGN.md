---
version: alpha
name: Muatku
description: "v3 (11/12, décisions du 10/12) : iOS pour le comportement et le placement, Muatku pour l'apparence. Tosca pour l'action et le choix, fond Brume tosca, cartes blanches sans bord, champs Encadré avec icône, formulaires courts et groupés (New DO « Trajet »), autocomplétion partout, aucun pré-remplissage de montant, police système (SF Pro), dessins du métier."
colors:
  primary: "#007879"
  primary-pressed: "#004f51"
  primary-deep: "#003b3d"
  primary-soft: "#2aa69e"
  tint: "#d6f2ef"
  tint-strong: "#b9e8e2"
  on-primary: "#ffffff"
  on-tint: "#004f51"
  pale: "#e3f2f0"
  canvas: "#eef5f4"
  surface: "#ffffff"
  fill: "#e4eded"
  line: "#e3eaea"
  row-line: "#edf1f1"
  field-border: "#c5d3d2"
  field-disabled: "#f3f6f6"
  field-in-card: "#f4f8f8"
  price-dock: "#123534"
  price-dock-label: "#a9cfcc"
  price-dock-muted: "#cfe3e1"
  route-empty: "#c9d6d5"
  placeholder: "#8a9494"
  ink: "#1d2424"
  ink-2: "#4b5656"
  ink-3: "#5f6a6a"
  money-in: "#1f7a3d"
  money-in-bg: "#e5f4ea"
  money-out: "#8a3f14"
  margin: "#1d2424"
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
    fontFamily: system-ui
    fontSize: 23px
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  screen-title-desk:
    fontFamily: system-ui
    fontSize: 28px
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.025em"
  sheet-title:
    fontFamily: system-ui
    fontSize: 17px
    fontWeight: 800
    lineHeight: 1.2
  key-figure:
    fontFamily: system-ui
    fontSize: 20px
    fontWeight: 800
    lineHeight: 1.1
    fontFeature: "tnum"
  body:
    fontFamily: system-ui
    fontSize: 14.5px
    fontWeight: 500
    lineHeight: 1.45
  label:
    fontFamily: system-ui
    fontSize: 12.5px
    fontWeight: 600
    lineHeight: 1.3
  city-caps:
    fontFamily: system-ui
    fontSize: 11.5px
    fontWeight: 700
    letterSpacing: "0.08em"
  button:
    fontFamily: system-ui
    fontSize: 15.5px
    fontWeight: 800
    lineHeight: 1
  field-label:
    fontFamily: system-ui
    fontSize: 13px
    fontWeight: 800
    lineHeight: 1.3
  section-caps:
    fontFamily: system-ui
    fontSize: 11.5px
    fontWeight: 800
    letterSpacing: "0.08em"
  tip-title:
    fontFamily: system-ui
    fontSize: 15.5px
    fontWeight: 800
    lineHeight: 1.3
  combobox-row:
    fontFamily: system-ui
    fontSize: 15.5px
    fontWeight: 600
    lineHeight: 1.2
  input:
    fontFamily: system-ui
    fontSize: 16px
    fontWeight: 600
rounded:
  chip: 8px
  row: 12px
  field: 13px
  menu: 14px
  button: 9999px
  card: 18px
  tip: 16px
  sheet: 30px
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
  field-height: 48px
  combobox-row: 38px
  sheet-margin: 8px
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
    backgroundColor: "{colors.fill}"
    textColor: "{colors.ink}"
    rounded: "{rounded.button}"
    height: 44px
  button-danger:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.danger}"
    rounded: "{rounded.button}"
    height: 44px
  segmented-track:
    backgroundColor: "{colors.fill}"
    textColor: "{colors.ink-2}"
    rounded: 11px
    padding: 3px
  segmented-thumb:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: 10px
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
  card-section-title:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    typography: "{typography.section-caps}"
  sheet:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.sheet-title}"
    rounded: "{rounded.sheet}"
  sheet-close:
    backgroundColor: "{colors.fill}"
    textColor: "{colors.ink-2}"
    rounded: "{rounded.full}"
    size: 32px
  field:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.input}"
    rounded: "{rounded.field}"
    height: 48px
    padding: 0 14px
  field-label:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.field-label}"
  field-border:
    backgroundColor: "{colors.field-border}"
    textColor: "{colors.ink}"
  field-focus:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
    rounded: "{rounded.field}"
  field-unit:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-3}"
  field-disabled:
    backgroundColor: "{colors.field-disabled}"
    textColor: "{colors.ink-3}"
  field-in-card:
    backgroundColor: "{colors.field-in-card}"
    textColor: "{colors.ink}"
    typography: "{typography.input}"
    rounded: "{rounded.field}"
    height: 48px
  field-in-card-focus:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.field}"
  price-dock:
    backgroundColor: "{colors.price-dock}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.card}"
    padding: 10px 12px
  price-dock-title:
    backgroundColor: "{colors.price-dock}"
    textColor: "{colors.price-dock-label}"
    typography: "{typography.section-caps}"
  price-dock-hint:
    backgroundColor: "{colors.price-dock}"
    textColor: "{colors.price-dock-muted}"
  route-dot-empty:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-3}"
    rounded: "{rounded.full}"
    size: 32px
  route-dot-filled:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
    size: 32px
  route-rail-empty:
    backgroundColor: "{colors.route-empty}"
    textColor: "{colors.ink}"
  combobox-menu:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.menu}"
  combobox-row:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.combobox-row}"
    height: 38px
  combobox-row-active:
    backgroundColor: "{colors.pale}"
    textColor: "{colors.ink}"
  combobox-check:
    backgroundColor: "{colors.pale}"
    textColor: "{colors.primary}"
  combobox-add:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  tip:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.tip-title}"
    rounded: "{rounded.tip}"
    padding: 14px 16px
  tip-icon:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary}"
  tip-text:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-3}"
  map-bubble-action:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.full}"
  page:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
  row-secondary:
    backgroundColor: "{colors.fill}"
    textColor: "{colors.ink-2}"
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
  divider-row:
    backgroundColor: "{colors.row-line}"
    textColor: "{colors.ink}"
---

## Overview

Muatku suit un camion-benne et tient la comptabilité du transport, autour de Pekanbaru (Riau). Règle d'or (Mario,
10/12) : **iOS donne le COMPORTEMENT et le PLACEMENT, Muatku donne la PEAU.** Placement iOS (Plans) : carte plein
écran, feuilles de verre clair flottantes qui montent du bas, titre centré, ✕ rond à droite, action principale en bas
à portée de pouce, menus posés par-dessus le contenu. Peau Muatku : tosca, fond Brume tosca, police système (SF Pro sur iPhone),
champs Encadré, dessins du métier. App pro, dense, lisible d'un coup d'œil, utilisable au pouce. L'app parle anglais
et indonésien, jamais français.

## Colors

- **Tosca (#007879)** : action ET choix. Bouton principal (un seul par écran), choix sélectionné (segment, coche ✓),
  liens d'action (Change, + Add), « Save this place », suivi du camion, focus. Remplace le bleu iOS #0058c0 partout.
- **Brume tosca (#EEF5F4)** : fond de la fiche DO et du New DO SEULEMENT ; les autres feuilles et écrans gardent leur fond actuel (Mario 11/12 : « t'as forcé la couleur, le fond actuel est ok »). Contenu dans des cartes blanches SANS bord à ombre
  douce (0 1px 2px rgb(0 40 40/.06), 0 8px 20px -10px rgb(0 40 40/.22)) ; titres de bloc en petites capitales tosca.
- **Retirés** : sable #EBE3D8 et #F6F3EF (refusés : « ne fit pas du tout »), fond iOS #F2F2F7, gris iOS, encres
  brunes de la v1, tout verre sombre ou fumé.
- **Seule surface foncée admise** : le bloc Prix du DO, tosca très foncé #123534 (titre #A9CFCC, aide #CFE3E1),
  collé juste au-dessus de « Save DO ».
- **Case dans une carte blanche** : fond #F4F8F8, bord #C5D3D2, blanche au focus.
- **Encres** : #1D2424 (titres, chiffres, noms de champ), #4B5656, gris #5F6A6A (sous-titres, unités).
- **Une couleur par type d'info** : argent qui entre #1F7A3D, argent qui sort #8A3F14 (jamais rouge), à faire
  #8F520C sur #FBF0DB, trajet à vide #85461B, suppression #B3261E (seul rouge).
- **Carte** : vitesse #D7263D / #F29E0C / #1A9E4B (traînée et bulle de vitesse seulement). Idle #776B9C, moteur
  coupé #7A7068. Satellite jamais recoloré.
- Proportion visée : 70 % Brume et blanc, 20 % encres, 10 % tosca.

## Typography

Police système (SF Pro sur iPhone, `-apple-system, system-ui`), seule police, y compris feuilles et menus ; Plus Jakarta Sans retirée le 17/12 (Mario « je n'aime pas l'ancienne police »). Pas de chiffres tabulaires dans les pastilles de compteur (« 1 » à pied). Titre de
feuille 17/800 centré, sous-titre 13/600 gris, nom de champ 13/800, champ 16 minimum, bouton 15,5/800, titre de
bloc 11,5/800 capitales tosca. Durée « 15h 40m » (unités petites et grises), heure « since 06:12 WIB ».

## Layout

Grille de 4, cibles ≥ 44 px. Téléphone : carte plein écran ; consigne et bouton de fond en capsules de verre clair en
haut ; feuille flottante qui monte du bas (marges 8 px, coins arrondis partout, poignée, crans + vibration) ; titre
centré + sous-titre court + ✕ rond à droite ; action principale en bas. Ordinateur : formulaire en panneau à gauche,
carte à droite. Pas de bouton de langue dans les écrans (langue = menu du profil). Jamais de barre « Cancel · titre ·
Save » en haut.

Feuilles : là où il s'applique (fiche DO, New DO), le fond Brume est porté par la feuille arrondie elle-même (jamais un rectangle posé dedans) ; le pied
d'actions a un fond plein jusqu'au bord arrondi ; pas de bouton Cancel quand le ✕ du haut suffit.

Formulaires (10/12) : un formulaire s'ouvre COURT et s'enregistre avec presque rien ; champs secondaires derrière un
lien « + » ; regroupés par logique métier (chargement / déchargement / prix), une carte blanche par groupe ; deux
champs courts côte à côte (Cargo | DO date). Le New DO vide tient sur un écran d'iPhone (390 × 844) sans défiler.

New DO / Edit DO = maquette C « Trajet » (champs/newdo-groupes.html) : en-tête Cargo | DO date puis Client ; route
Loading → Unloading avec ronds Muat / Bongkar reliés (gris vide, tosca rempli) ; « + Loaded volume », « + Theoretical
load », « + Final unloaded volume », « + Note, proof » ; perte « Loss 0.71 t · 2.11 % » sur le trait ; bloc Prix
#123534 (unité t / m³, prix par unité, total) collé au-dessus de « Save DO ». DO number généré DO-AAAAMMJJ-NN, en
lecture seule sous le titre, jamais saisi.

## Elevation & Depth

Ombres teintées tosca très sombre (rgb 0 40 40), jamais noires. Verre CLAIR (voile blanc ≥ 0,86, flou) pour ce qui
flotte sur la carte ; jamais verre sur verre, jamais verre sombre, aucune capsule noire.

## Shapes

Rayons : 8 pastilles, 12 lignes, 13 champs, 14 menus, 16 encarts, 18 cartes, 30 feuilles ; boutons et capsules en
rayon plein. Coins concentriques. Bulle de carte : pointe = petit triangle aux coins arrondis de la couleur de la
bulle, sans bord ni ombre (jamais un losange carré). Pictos trait 1,5 px ; Muat / Bongkar jamais simplifiés ; arrêt =
octogone gris.

## Components

- **Champ Encadré** : nom AU-DESSUS précédé d'une petite icône (15 px, gris #5F6A6A) ; nom 13 px, 800, #1D2424,
  sans majuscules forcées, « · optional » en gris ; le placeholder ne sert qu'à un exemple (« E.g. mine / client »),
  jamais à répéter le nom. Sur la Brume d'une feuille : case blanche #FFF, bord 1,5 px #C5D3D2, rayon 13, ~48 px,
  texte à gauche, 16 px min. Dans une carte blanche (fiche DO : DO payments, retenue, notes ; cartes du New DO) :
  case #F4F8F8, même bord, blanche au focus. Focus = bord #007879 + halo 0 0 0 4px rgb(0 120 121/.16) ; unité
  (t, Rp, m³) grise #5F6A6A dans la case. JAMAIS une case blanche dans une carte blanche. Code : src/ui/formsEncadre.css.
- **Autocomplétion (combobox) PARTOUT** pour les listes : Cargo, Client, catégorie de dépense, lieux, Kind of place.
  Au toucher la liste entière avec « + New … » en dernière ligne sans rien taper ; en tapant, la liste se filtre
  (lettres tapées en gras) et la dernière ligne devient « + Add "x" as new … » (sauf liste fermée, ex. les 6 types de
  lieu) ; lignes de 38 px ; choix surligné #E3F2F0 avec ✓ tosca ; noms seuls, sans prix ni étiquette « last DO ».
  Code : CargoCombo (src/ui/CargoPicker.tsx), KindCombo (src/screens/ZoneLinkScreen.tsx).
- **Listes et menus** : posés PAR-DESSUS le formulaire (portail, position fixe), ne poussent jamais les champs
  suivants, jamais sous un bouton ni coupés par Save ; ouverts vers le haut s'il n'y a pas la place (clavier compris).
- **Encart d'info (tip)** : blanc sur Brume, icône ⓘ tosca, titre clair, conseil court gris, une ligne par élément
  (nom à gauche, détail gris à droite) ; nombre et unité jamais séparés (espace insécable). Ex. « There is already a
  zone here » / « Make sure it is not the same place. » / « Pool Panam — 8 m from the pin ».
- Bouton principal tosca plein en bas ; segmenté : rail #E4EDED, segment choisi blanc, texte tosca, glissé au doigt.

## Do's and Don'ts

- Do : gestes et placement d'iOS (crans, segmenté glissé, vibrations, feuilles du bas, menus par-dessus).
- Do : tosca pour toute action et tout choix ; fond Brume ; cartes blanches sans bord.
- Don't : bleu système, gris système, fond #F2F2F7, police Apple, sable, verre sombre, capsule noire.
- Do : formulaires courts, groupés par métier, enregistrables avec presque rien ; nom + icône au-dessus de chaque champ.
- Don't : montant ou prix pré-rempli (« Prefilled from the last entry », montants rapides, prix repris du DO
  précédent) : le prix change d'un DO à l'autre, il est vide à l'ouverture ; prix ou « last DO » à côté d'une
  marchandise ; DO number à saisir ; nom du champ dans le placeholder ; Cancel en double du ✕ ; champ inventé absent
  de l'app ; vraie plaque ou vrai prénom dans une capture publique ; emoji.

Note contraste : la bulle de vitesse rapide (blanc sur #1A9E4B, 3,5:1) est tolérée car son chiffre est gras ≥ 18 px
(seuil AA « grand texte » 3:1) ; tout texte plus petit sur vert passe en #14693A sur #E3F3E8.

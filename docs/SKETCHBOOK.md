# Sketchbook — dessin, schémas et diagrammes

Un carnet de croquis sur toile infinie, en une seule page, sans serveur. On y mélange dessin à main levée, formes, texte, images et connecteurs pour faire des schémas. Tout reste sur l'appareil.

## Mes croquis

La page d'accueil est une galerie de vignettes. Chaque croquis s'enregistre tout seul (IndexedDB) pendant que tu travailles.
- **Nouveau croquis** : la carte en pointillés.
- Menu ⋮ de chaque carte : renommer, dupliquer, exporter (JSON), supprimer.
- ⤒ en haut : importer un fichier JSON (voir plus bas).
- Le titre se change directement en haut de l'éditeur.

## Outils

| Outil | Touche | Détail |
|-------|:------:|--------|
| Sélection | `V` | clic, cadre (de gauche à droite : tout ce qui est contenu ; de droite à gauche : tout ce qui touche), Maj pour ajouter |
| Main | `H` | déplacer la vue (aussi : Espace maintenu, bouton du milieu, ou un doigt si un stylet a été détecté) |
| Crayon / Surligneur | `P` / `M` | trait lissé, 3 épaisseurs, 8 couleurs ; le surligneur est translucide |
| Gomme | `E` | par défaut coupe les traits (crayon, surligneur) à l'endroit touché ; « Objet entier » efface le trait entier. 3 tailles. Les autres objets sont toujours effacés en entier |
| Formes | `R` `O` `D` | rectangle, ellipse, losange, triangle, étoile, cylindre, nuage, note autocollante (jaune par défaut). Glisser ; un simple clic crée une forme par défaut. Angles arrondis pour le rectangle |
| Ligne, Flèche | `L` `A` | glisser ; Maj = angles de 15° |
| Texte | `T` | clic pour écrire ; double-clic (ou Entrée) sur une forme ou un connecteur pour lui mettre du texte |
| Image | `I` | choisir un fichier, glisser-déposer ou coller (Ctrl+V) |

Après une forme, une ligne ou un texte, l'outil revient sur la sélection ; le crayon, le surligneur et la gomme restent actifs.

## Diagrammes

- **Connecteurs accrochés** : en tirant une ligne ou une flèche près du milieu d'un côté d'une forme (points qui apparaissent), elle s'y accroche et suit la forme quand on la déplace, la redimensionne ou la tourne. Les poignées rondes aux extrémités permettent de la raccrocher ailleurs.
- **Connecteur coudé** (angles droits, qui contourne les formes) ou droit ; pointe au début, à la fin ou aux deux ; trait plein, tirets ou pointillés ; texte au milieu.
- **Aimantation** : à la grille (20 px) et aux bords/centres des autres objets, avec des guides pointillés. Alt la désactive ; le réglage global est dans le menu ⋮.
- **Groupes** (Ctrl+G, Ctrl+Maj+G pour dégrouper), **alignement** (gauche, centre, droite, haut, milieu, bas), premier plan / arrière-plan, duplication (Ctrl+D), copier-coller (Ctrl+C / X / V, y compris d'un croquis à l'autre).
- Redimensionnement (8 poignées, coins avec Maj pour garder les proportions), rotation par 15°, mise à l'échelle d'une sélection multiple.

## Vue

Molette ou pincement pour zoomer, Espace + glisser pour déplacer. `0` = 100 %, `1` = tout voir, `2` = voir la sélection, `+` / `-`. Fond uni, grille ou points (menu ⋮). Chaque croquis retient sa vue.

## Style

Le panneau de style s'adapte à la sélection ou à l'outil :
- **Couleurs** : 8 couleurs rapides, et le bouton arc-en-ciel ouvre une palette de 8 teintes en 4 tons, les 8 couleurs récentes et un sélecteur libre. Le noir « encre » suit le thème clair / sombre.
- **Remplissage** : aucun, uni ou **dégradé** (deux couleurs, vertical, horizontal, diagonal ou radial), avec une opacité de 22, 50, 80 ou 100 %.
- Épaisseur, trait plein / tirets / pointillés.
- **Texte** : 4 tailles, 4 polices (standard, manuscrite, machine, serif), gras, italique. Les polices manuscrite et serif dépendent de celles installées sur l'appareil.
- **Connecteurs** : droit ou coudé, pointe au début et/ou à la fin, en forme ouverte, pleine, ronde ou losange.

## Mise en page selon l'écran

- **Téléphone** : barres flottantes en bas (outils, puis style).
- **Tablette et ordinateur** (écran d'au moins 760 × 480 px) : les outils sont dans une barre verticale à gauche (sur deux colonnes) et le style dans un panneau à droite, avec des titres de sections.
- **Écran tactile** : les boutons sont plus grands.

## Annuler / rétablir

Ctrl+Z / Ctrl+Y (ou les boutons en haut) : 100 étapes. Les images ne comptent pas dans l'historique.

## Export / import

Bouton ↓ :
- **PNG** (×1, ×2, ×3) fond blanc ou transparent, tout le croquis ou la sélection ; bouton « Copier l'image » pour le presse-papiers.
- **SVG** vectoriel (texte et formes restent éditables dans un autre logiciel).
- **JSON** : le croquis complet (images incluses) à réimporter plus tard ou sur un autre appareil.

L'import accepte ces JSON ainsi que les dessins du module de croquis du Notebook (traits repris en crayon / surligneur).

## Raccourcis

`Suppr` supprimer · flèches déplacer (Maj : 20 px) · `Échap` désélectionner / fermer · `Entrée` éditer le texte · `Ctrl+A` tout sélectionner.

## Limites

- Les images sont réduites à 1 600 px maximum pour garder des croquis légers ; un GIF devient une image fixe.
- La gomme supprime l'objet entier, pas un morceau de trait.
- Le texte utilise la police du système (pas de polices personnalisées).

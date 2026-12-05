# Calculatrice — basique, scientifique, finance, graphique

Une page unique, sans serveur, avec quatre modes commutables (pastilles en haut). Le dernier mode utilisé est mémorisé.

## Basique

- Les quatre opérations, parenthèses (touche `( )` intelligente : ouvre ou ferme selon le contexte), virgule ou point décimal.
- **Pourcentages à la manière d'une vraie calculatrice** : `200 + 10 %` donne 220, `200 − 10 %` donne 180, `50 × 10 %` donne 5, `50 %` seul vaut 0,5.
- **Mémoire** : MC, MR, M+, M− (un repère « M » s'affiche quand elle n'est pas vide).
- **Aperçu en direct** : le résultat s'affiche pendant la frappe ; `=` le valide et l'ajoute à l'historique.
- **Historique** (bouton en haut de l'écran) : les 40 derniers calculs, un toucher rappelle le résultat. Gardé sur l'appareil.
- **Clavier** : chiffres, `+ - * / ^ ( ) % !`, `,` ou `.`, Entrée ou `=`, Retour arrière, Échap (tout effacer).
- Parenthèses manquantes fermées automatiquement ; multiplication implicite (`2π`, `2(3+4)`).

## Scientifique

Tout le mode basique, plus : `sin cos tan` et leurs inverses, `sinh cosh`, `ln`, `log`, `eˣ`, `10ˣ`, `x²`, `xʸ`, `√`, `∛`, `1/x`, `|x|`, `n!`, `π`, `e`, `Ans` (dernier résultat), et le choix **degrés / radians** (touche DEG / RAD, mémorisé). Sur écran large, les touches scientifiques se placent à gauche du pavé numérique.

Les cas indéfinis donnent un message clair (division par zéro, racine d'un négatif, `tan 90°`, factorielle d'un non-entier…). Les résultats parasites des flottants sont nettoyés : `0,1 + 0,2` donne bien 0,3 et `sin 180°` donne 0.

## Finance

Cinq outils (pastilles) ; les résultats se mettent à jour pendant la saisie, et **toucher un résultat le copie**.

| Outil | Ce qu'il fait |
|-------|---------------|
| **Prêt** | Mensualité à partir du capital, ou capital empruntable à partir d'une mensualité. Taux annuel, durée en ans ou en mois, assurance facultative (% annuel du capital initial). Coût des intérêts, de l'assurance, total remboursé, **tableau d'amortissement** (par mois ou par an). |
| **TVA** | HT → TTC ou TTC → HT, avec les taux proposés en pastilles ou un autre taux. Affiche HT, TVA et TTC. |
| **Remise** | Prix après remise, ou prix initial à partir du prix soldé ; une 2ᵉ remise facultative (cumulée, pas additionnée) et la remise totale équivalente. |
| **Intérêts composés** | Capital de départ, versement mensuel, taux, durée ; taux effectif annuel ou nominal capitalisé chaque mois. Capital final, total versé, intérêts, évolution année par année. |
| **Pourcentages** | X % de Y ; X est quel % de Y ; variation de A à B ; augmenter ou diminuer une valeur de X %. |

### Réglages

Dans « Réglages » (bas de la page Finance) :

- **Taux de TVA proposés** : liste séparée par des points-virgules. Par défaut les taux français : 20 % (normal), 10 % (intermédiaire), 5,5 % (réduit), 2,1 % (super-réduit).
- **Symbole de la devise** : `€` par défaut.
- Un bouton rétablit les taux français et l'euro.

### Limites

Les calculs de prêt et d'intérêts sont des estimations : taux fixe, mensualités constantes, assurance sur le capital initial, versements en fin de mois, ni impôts ni frais. Ce n'est pas un TAEG et rien ne remplace l'offre d'une banque.

## Graphique

Deux vues (pastilles) : **Courbes f(x)** et **Surface 3D f(x,y)**. Les formules s'écrivent comme dans le mode scientifique, avec la variable `x` (et `y` en 3D) ; multiplication implicite (`2x`, `xsin(x)`, `2πx`), préfixes `y =`, `z =` ou `f(x) =` acceptés. **Angles toujours en radians.** Une barre de touches (x, y, ^, ², π, √, sin, cos…) écrit dans le dernier champ utilisé, pratique sur mobile.

### Courbes f(x)

- Jusqu'à **4 fonctions**, chacune avec sa couleur ; la pastille de couleur les affiche ou les masque, × les supprime.
- **Déplacer** en faisant glisser, **zoomer** à la molette, en pinçant ou avec + / − ; ⟲ revient à la vue de départ.
- Graduations adaptées au zoom.
- **Lecture des valeurs** : survoler (souris) ou toucher le graphique affiche x et la valeur de chaque fonction, avec un point sur chaque courbe.
- Les zones où une fonction n'existe pas (`ln(x)` pour x ≤ 0, `√(x)` pour x < 0) restent vides, et les asymptotes (`tan(x)`, `1/x`) ne sont pas reliées par de faux traits verticaux.

### Surface 3D f(x,y)

- Surface dessinée à la main sur un canvas (pas de bibliothèque), colorée selon la hauteur (dégradé violet → jaune) avec un éclairage doux.
- **Tourner** en faisant glisser, **zoomer** en pinçant, à la molette ou avec + / −.
- Plages de x et de y réglables (on peut écrire `2π`), rendu **surface pleine** ou **fil de fer**, précision 24, 40 ou 60 mailles par côté.
- Exemples en un toucher : vagues, selle, ondes, bosses, pyramide.
- L'échelle des z s'affiche sous le graphique ; si quelques pics extrêmes écraseraient le reste (`1/(xy)`), ils sont rognés et c'est signalé.

## Données

Rien n'est envoyé : mode, historique (40 calculs), mémoire, angle, réglages Finance et formules / vues du mode Graphique sont gardés dans `localStorage` (clés `webapps.calc.*`). Les montants saisis dans les formulaires Finance ne sont pas mémorisés.

## Pour développer

Le calcul est séparé de l'interface dans la page, entre les repères `ENGINE:START` et `ENGINE:END` du script : fonctions pures (`evaluate`, `compileFn` pour le mode Graphique, `loanCalc`, `compoundCalc`, `tvaCalc`, `discountCalc`…) sans accès au DOM, que l'on peut extraire et tester avec Node. L'analyseur d'expressions est écrit à la main (pas d'`eval`).

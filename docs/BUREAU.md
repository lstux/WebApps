# Mode bureau

Sur la page d'accueil (la version avec index, pas `--standalone`), le bouton **🖥** de l'en-tête bascule en mode bureau. Le choix est mémorisé sur l'appareil ; « Quitter le mode bureau » (dans le menu Démarrer) revient à la grille.

## Ce qu'on y trouve

- **Barre des tâches** : bouton **Démarrer**, une pastille par fenêtre ouverte, bouton thème et heure.
- **Menu Démarrer** : tous les outils, **dans l'ordre choisi sur la grille** (bouton ⇅), avec une recherche (Entrée ouvre le premier résultat).
- **Icônes sur le bureau** : un toucher ouvre l'outil.
- **Fenêtres** : chaque outil s'ouvre dans sa propre fenêtre, avec dans la barre de titre `◧ ◨` (moitié de l'écran), `–` (réduire), `□` (agrandir) et `✕` (fermer). Le menu propre à l'outil (réglages, `⋯`, `≡`) reste dans la fenêtre.
- Déplacer par la barre de titre, redimensionner par le coin en bas à droite, double-clic sur la barre pour agrandir.
- Cliquer une pastille de la barre des tâches : restaure, met au premier plan, ou réduit si la fenêtre est déjà devant.
- **Côte à côte** : le bouton `◧◨` de la barre des tâches range les deux dernières fenêtres en deux moitiés.

## Selon l'écran

| Écran | Comportement |
|-------|--------------|
| Ordinateur, tablette en paysage | Fenêtres flottantes, moitiés **gauche / droite**, côte à côte |
| Tablette en portrait | Même chose, mais les moitiés sont **haut / bas** |
| Téléphone (moins de 700 px de large) | Une fenêtre à la fois en plein écran ; la barre des tâches sert à passer de l'une à l'autre |

## À savoir

- Un outil n'a **qu'une seule fenêtre** : le rouvrir remet la fenêtre existante devant (deux copies du même outil se partageraient les mêmes données).
- Le lien « accueil » en haut d'un outil est désactivé dans une fenêtre.
- Les fenêtres ouvertes ne sont pas conservées au rechargement de la page (le mode, lui, l'est).
- Les pages sont chargées dans des iframes de la même origine : le mode bureau demande la version publiée (ou un serveur local), pas des fichiers ouverts en `file://` (le lien « accueil » ne serait alors pas neutralisé).
- Le clavier virtuel d'un téléphone réduit la hauteur utile ; ce cas n'a pas été testé sur un vrai appareil.

# Jour 1
## Je voulais apprendre mais...
Au début je voulais faire un projet qu'avec l'IA pour découvrir, toutefois le projet s'est transformé en corvé que je faisait sans rien comprendre.

A la fin, je me suis aperçut que ça fonctionnais mais pas comme je voulais, et je n'avais pas la moindre envie de reprendre le projet.

## Donc je me motive !
Alors je vais m'aider de l'IA en tant que vrai éducateur cette fois ci pour comprendre les démarche à suivre pour être Data Scientist ! 

Je vouals normalement utilisé ce projet pour en parler à ma grand mère qui jardine et pour m'aider à moi même choisir les bonnes plantes à mettre ensemble (car pour l'instant mon bacs ressemble plus à une jungle). Alors c'est parti pour préserver cette envie et de me servir de ce projet comme une vrai expérience !

## Pour aujourd'huis, ce que je prévois 

Le temps de réfléchir et avec l'heure tardive que j'ai commencé, je ne compte pas faire beaucoup de choses aujourd'huis, mais vu que je vais faire beaucoup de réflexion, ça sera : 
 - Bien cadré le sujet

## Bon, j'ai réelement fais quoi alors ?

### - Le cardre du projet

Cadrer le projet, et mieux qu'a mes débuts 

L'objectif sera donc de maximiser la production selon le potentiel de chaque plantes --> selon le potentiel de chaque plante car c'est plus facile pour un pied de tomate de faire 1Kg de tomate que d'avoir 1Kg de salade.

En entrée on aura : 
- un bac (dimension et contenu donné par l'utilisateur)
- potentiellement des plantes imposées

En sortie on aura plusieurs solution de combinaison de plantes

Je pars sur l'hypotèse que plus la plantes est en bonne santé, mieux elle produira -> donc la santé sera un facteur 

Au niveau des contraintes qui pourront déselectionner certaines plantes : 
- la température 
- la taille des racines
- si le bac contient de l'eau ou de la terre 
- la lumiosité 
- l'espace dans le bac


Je ferais un tableau plus beau, mais voici à quoi ressemble le cadre du projet 

### - La sortie ne sera pas que des combinaisons

Mon chère tuteur Claude (que je vais peut être appeler Cloclo) m'a dit d'immaginer ce que j'aurais en sortie, et c'est vrai qu'avoir que des combinsaisons est un peu léger pour un utilisateurs

Je suis donc parti sur plusieurs colonne : 
- Le nombre de plantes
- Le nombre de variétés
- Le score
- Les potentiels récolte (sur 1 mois ou une saison, je ne sais pas encore)
- Un indicateur de santé (si ça marche, why not)
- les forces et faiblesse (si réalisable, mais why not to)
- L'espace utile / vide dans le bac (accompagné d'un graphique d'un espace rempli de carré) 

Accompagné bien sur de la combinsaison de plantes avec un graphique en bar horizontal 

Avec ça, j'espère avoir assez bien cadré 



---------------------

# Jour 2 - 3 - 4

On parle maintenant de l'exploration des données

Et bien pas grand chose à dire, il y a 2 colonnes comportant des objets qui sont enfaite des listes

Si, j'ai revus comment faire un filtre `filtre = plante["saison"].map(lambda x: "ete" in x)` et `plante[filtre]["saison"]`
maintenant je fais un jolis excel pour voir chaque colonne 

Note pour ma part le taux de croissance mélange à la fois la vitesse de croissance et le comportement avec invasive

ce que j'ai appris : 
- à applatir un json avec json_normalized
- a filtrer des donné avec un bon .map(lambda) que j'espère encore utilisé avant que j'oubli
- compter des valeur avec explode et values_counts


voici aussi un petit récapitulatif des informations dans le json
# Structure de la base de données des plantes

| Colonne | Type | Unité | Sens | Doute éventuel |
|---|---|---|---|---|
| `id` | `str` | Aucun | Identifiant unique de la plante | Aucun |
| `nom` | `str` | Aucun | Nom de la plante | Aucun |
| `famille` | `str` | Aucun | Famille botanique de la plante | Aucun |
| `hauteur_cm` | `int64` | cm | Taille de la plante | Taille maximale ou moyenne ? |
| `profondeur_racines_cm` | `int64` | cm | Profondeur des racines dans le sol | Valeur maximale ou moyenne ? |
| `taux_croissance` | `str` | Choix | Vitesse de développement de la plante, de lente à rapide, voire invasive | Aucun |
| `espacement_min_cm` | `int64` | cm | Espacement minimal nécessaire entre cette plante et les autres | Aucun |
| `exposition` | `str` | Aucun | Besoin en luminosité de la plante | Une plante peut-elle avoir plusieurs préférences ? Faut-il traiter l'exposition comme une contrainte stricte ? |
| `besoin_eau` | `str` | Choix | Besoin en eau de la plante | Aucun |
| `enracinement_eau` | `bool` | `true` ou `false` | Indique si la plante peut pousser avec ses racines immergées dans l'eau | Aucun |
| `substrats_compatibles` | `object` | Aucun | Types de substrats adaptés à la plante | Existe-t-il également des substrats incompatibles à renseigner ? |
| `saison` | `object` | Aucun | Saison(s) associée(s) au développement de la plante | S'agit-il de la période de germination, de croissance ou de plantation ? |
| `temperature_c.min_survie` | `int64` | °C | Température minimale supportée pour la survie | Aucun |
| `temperature_c.optimal_min` | `int64` | °C | Limite basse de la plage de température optimale | Aucun |
| `temperature_c.optimal_max` | `int64` | °C | Limite haute de la plage de température optimale | Aucun |
| `temperature_c.max_survie` | `int64` | °C | Température maximale supportée pour la survie | Aucun |
| `besoins_nutriments.N` | `str` | Choix | Besoin en azote | Aucun |
| `besoins_nutriments.P` | `str` | Choix | Besoin en phosphore | Aucun |
| `besoins_nutriments.K` | `str` | Choix | Besoin en potassium | Aucun |
| `rendement.valeur` | `float64` | kg/m² | Quantité de ressources comestibles produites par mètre carré | Le rendement est-il calculé sur l'ensemble de la période de production ? |
| `rendement.unite` | `str` | Aucun | Unité utilisée pour exprimer le rendement | Aucun |
| `rendement.duree_jours` | `int64` | jours | Durée de production de la plante | Cette durée inclut-elle également la phase de croissance ? |
| `rendement.source` | `str` | Aucun | Source des données relatives au rendement | Aucun |
| `rendement.niveau_confiance` | `str` | Choix | Niveau de confiance associé à la donnée de rendement | Aucun |

maintenant je vais m'intéressé à la qualité des données, et j'ai déjà commencé en voyant que dans rendement.source il y avait plusieurs lignes vides, mais en vrai je peut mettre ça de coté vu que les données ont été regroupé par l'IA

Avec describe, on peut voir que les colonne n'étant aps des object ou str sont bien pleine avec un count de 50 

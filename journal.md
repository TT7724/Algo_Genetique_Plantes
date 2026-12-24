# Jour 1

## Je voulais apprendre mais...

Au début, je voulais faire un projet qu'avec l'IA pour découvrir. Toutefois, le projet s'est transformé en corvée que je faisais sans rien comprendre

À la fin, je me suis aperçu que ça fonctionnait, mais pas comme je voulais, et je n'avais pas la moindre envie de reprendre le projet

## Donc je me motive !

Alors, je vais m'aider de l'IA en tant que vrai éducateur cette fois-ci pour comprendre les démarches à suivre pour être Data Scientist !

Je voulais normalement utiliser ce projet pour en parler à ma grand-mère qui jardine et pour m'aider à moi-même choisir les bonnes plantes à mettre ensemble (car pour l'instant, mon bac ressemble plus à une jungle). Alors, c'est parti pour préserver cette envie et me servir de ce projet comme une vraie expérience !

## Pour aujourd'hui, ce que je prévois

Le temps de réfléchir et avec l'heure tardive à laquelle j'ai commencé, je ne compte pas faire beaucoup de choses aujourd'hui, mais vu que je vais faire beaucoup de réflexion, ça sera :

- Bien cadrer le sujet

## Bon, j'ai réellement fait quoi alors ?

### - Le cadre du projet

Cadrer le projet, et mieux qu'à mes débuts

L'objectif sera donc de maximiser la production selon le potentiel de chaque plante --> selon le potentiel de chaque plante, car c'est plus facile pour un pied de tomate de faire 1 kg de tomates que d'avoir 1 kg de salade

En entrée, on aura :
- Un bac (dimensions et contenu donnés par l'utilisateur)
- Potentiellement des plantes imposées

En sortie, on aura plusieurs solutions de combinaisons de plantes

Je pars sur l'hypothèse que plus la plante est en bonne santé, mieux elle produira -> donc la santé sera un facteur

Au niveau des contraintes qui pourront désélectionner certaines plantes :
- La température
- La taille des racines
- Si le bac contient de l'eau ou de la terre
- La luminosité
- L'espace dans le bac

Je ferai un tableau plus beau, mais voici à quoi ressemble le cadre du projet

### - La sortie ne sera pas que des combinaisons

Mon cher tuteur Claude (que je vais peut-être appeler Cloclo) m'a dit d'imaginer ce que j'aurais en sortie, et c'est vrai qu'avoir que des combinaisons est un peu léger pour un utilisateur

Je suis donc parti sur plusieurs colonnes :
- Le nombre de plantes
- Le nombre de variétés
- Le score
- Les récoltes potentielles (sur 1 mois ou une saison, je ne sais pas encore)
- Un indicateur de santé (si ça marche, why not)
- Les forces et faiblesses (si réalisable, mais why not)
- L'espace utile / vide dans le bac (accompagné d'un graphique d'un espace rempli de carrés)

Accompagné, bien sûr, de la combinaison de plantes avec un graphique en barres horizontales

Avec ça, j'espère avoir assez bien cadré



---------------------

# Jour 2 - 3 - 4

On parle maintenant de l'exploration des données

Eh bien, pas grand-chose à dire, il y a 2 colonnes comportant des objets qui sont en fait des listes

Si, j'ai revu comment faire un filtre : `filtre = plante["saison"].map(lambda x: "ete" in x)` et `plante[filtre]["saison"]`

Maintenant, je fais un joli Excel pour voir chaque colonne

Note pour ma part : le taux de croissance mélange à la fois la vitesse de croissance et le comportement invasif

Ce que j'ai appris :
- À aplatir un JSON avec `json_normalize`
- À filtrer des données avec un bon `.map(lambda)` que j'espère encore utiliser avant que je l'oublie
- À compter des valeurs avec `explode` et `value_counts`

Voici aussi un petit récapitulatif des informations dans le JSON
## Structure de la base de données des plantes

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

Maintenant, je vais m'intéresser à la qualité des données, et j'ai déjà commencé en voyant que dans `rendement.source`, il y avait plusieurs lignes vides, mais en vrai, je peux mettre ça de côté vu que les données ont été regroupées par l'IA

Avec `describe`, on peut voir que les colonnes n'étant pas des `object` ou `str` sont bien remplies, avec un `count` de 50 et un `min` supérieur à 0

---------
# Jour 5
Mon but est pour l'instant de trouver un moyen de vérifier que l'ensemble des colonnes ne sont pas vides

Ma première méthode est un peu simple et pas efficace : c'est de faire `plante["taux_croissance"].value_counts().sum()` et ainsi avoir un résultat de 50 ou pas

`.info()` est une méthode pandas super pour à la fois voir les `dtype` et le nombre de valeurs non-Null par colonne

Ça aide bien, on voit qu'il y a juste `rendement.source` qui a des manques, mais pour le moment (même si c'est important en temps normal), je ne vais pas m'en soucier car les informations sont de base rassemblées par IA. Qu'elles soient vraies ou fausses, je préfère continuer mon projet et faire une vérification des données après (même si normalement, j'aurais dû le faire avant)

Maintenant, on s'attaque à la qualité -> la logique des données

Comme je n'ai pas d'expertise, les seules données que je peux juger comme pas normales sont la température optimale et de survie -> la survie min/max doit toujours se situer entre l'opti min/max

En utilisant (comme précédemment) une liste remplie de True/False après un test, j'ai pu faire un détecteur automatique qui montre la ligne problématique si jamais une erreur intervient

Ce que j'ai appris :
- Repérer des valeurs manquantes (via `info` ou `isna`)
- Écrire des règles et les tester (les températures)

Donc, le nettoyage des données est fait

Je passe maintenant à l'exploration des données via des graphiques


---------
# Jour 6

pour la partie graphique, j'ai de base envie de faire une multitude de graphique, néanmoins, je sais que ça ne sert pas. Cloclo m'a orienté en me disant qu'un graphique doit répondre à une question et quel partie du projet éclair t-il
## Liste des questions
Donc je vais me faire une petite liste : 
| Question | donnée utilisé | type de graphique possible |
|---|---|---|
| Combien de plante je vais voir apparaitre selon la saison ?  | Saison | camembert |
| Combien de plante je vais voir apparaitre si je fait de la culture dans l'eau ?| enracinement_eau| camembert|
| Combien de plante je vais voir apparaitre selon le substrat ?| substract| camembert|
| Quel plante je vais voir apparaitre selon la profondeur du bac ?| taille des racine (ordre croissant)| lineplot|
| Pareil avec la hauteur du bac ?| taille des plante (ordre croissant)| lineplot|
| pour une température donnée, combien de plantes survivent ? Et lesquelles sont dans leur zone optimale ?| température (min, max, survie, optimal) | boxplot|
| (Quand les données seront mieux travaillé) Quel est la fiabilité global des données?| rendement.niveau_confiance| camembert |
| Est ce que le taux de croissance influe sur le rendement ?| rendement.valeur et taux_croissance| matrice de correlation |


il y a eu quelque modification 
## Les saisons : Combien de plante je vais voir apparaitre selon la saison ?
Pour la première question sur les saison, je voulais de base mettre un camambert, mais vu que la colonne des saison contenait une liste, il y avais à la fin plus de saison que de ligne (82 pour 50 plantes)

Je suis donc parti sur un graphique en bar

J'ai pu refaire une petite fonction pour compter le nombre de plante dans chaque saison `return plante["saison"].map(lambda x: saison in x).sum()`

Mais si jamais l'orthographe change, je vais devoir recommencé mon code vu que j'ai mis les saison en dur 

J'ai donc réaliser mon premier graphique du projet accompagné d'un tableau regroupant les noms des plantes par saison

## La température : Pour une température donnée, combien de plantes survivent ? Et lesquelles sont dans leur zone optimale ?

Maintenant je cherche à trouver un moyen de voir facilement vers quel température il y a le plus de plantes

J'ai d'abord pensé à un graphique avec sur l'axe des abscisses, la température et sur l'axe des ordonnés, toute les plantes

Quand une plante parcourras ça température via un heatmap, les valeurs passeront de blanc à jaune puis vert pour indiqué que la plante est dans une bonne situation ou pas

Pour ça j'ai revus comment obtenir une valeur depuis un DataFrame `plante.loc[plante["nom"] == nom_pla, "temperature_c.optimal_max"].values[0]`. Grâce à ça, je vais pouvoir renvoyer des nombres quans la température se situe dans la survie, ou l'optimal

J'ai aussi prévu un code qui cherche l'id si les noms ne sont pas unique, mais je le garde de coté car pour le moment je n'en n'ai pas besoin

Je vais m'arrêter sur la création du tableau à 2 dimensions, demain je continue et termine le graphique

-----
# Jour 7
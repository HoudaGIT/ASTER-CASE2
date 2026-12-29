Analyse FAIR



F — Findable (Facile à trouver)

Les fichiers du dossier sont organisés dans des emplacements distincts, notamment le dossier images/, et portent des noms descriptifs comme IHC\_NEG\_01.tif, IHC\_POS\_01.tif et VIAB\_AFTER.tif. Le fichier measurements\_raw.csv contient également des colonnes permettant d'identifier les données (lab, image, condition, metric, value). Cependant, le dossier initial ne contient pas de README présentant clairement le jeu de données ni d'identifiant persistant. Cela peut rendre la recherche et la compréhension des données plus difficiles pour une personne extérieure. L'ajout d'une description détaillée et d'un identifiant persistant améliorerait leur facilité de découverte.


A — Accessible (Accessible)

Le projet est actuellement hébergé dans un dépôt GitHub privé, accessible uniquement aux personnes autorisées. Les fichiers sont disponibles dans des formats courants et ouverts, notamment CSV, TIFF et Markdown. Cependant, l'accès public n'est pas encore activé, ce qui limite pour le moment leur consultation par des personnes extérieures au groupe. À la fin du projet, le dépôt devra être rendu public afin de permettre à tous les utilisateurs intéressés d'accéder aux fichiers et de les télécharger. Le fichier confidentiel INTERNAL\_NOTE.txt reste exclu du dépôt grâce au fichier .gitignore.


I — Interopérable

Les données sont fournies dans des formats courants et ouverts, notamment CSV et TIFF, ce qui facilite leur utilisation avec différents logiciels. Le fichier measurements\_raw.csv utilise des colonnes clairement nommées (lab, image, condition, metric, value). Cependant, certaines métriques ne sont pas définies de manière uniforme : Northbridge utilise la composante DAB pour l'IHC, tandis que Westhaven utilise l'hématoxyline. Les deux laboratoires utilisent également des canaux différents pour l'immunofluorescence. Ces différences rendent la comparaison directe difficile. Il faudrait harmoniser les définitions des métriques, les unités et les méthodes de mesure.


R — Réutilisable

Les deux rapports décrivent plusieurs paramètres expérimentaux et les méthodes d'analyse utilisées. Le notebook Python fournit une base pour reproduire le traitement et la comparaison des données. Cependant, le SSfichier measurements\_raw.csv contient des valeurs manquantes et au moins une valeur suspecte (140 pour une métrique exprimée en pourcentage). Les versions des logiciels et la licence de réutilisation ne sont pas clairement documentées. Il faudrait compléter les paramètres d'analyse, vérifier les données, ajouter les versions des logiciels et choisir une licence adaptée afin de faciliter la reproduction et la réutilisation du travail.





IMMUNOFLUORESCENCE (Membre C)

Images : IF\_NEG\_01, IF\_POS\_01, IF\_TRT\_01 (Fiji, ImageJ 1.54p).

Les canaux ont ete separes (Split Channels). L'intensite moyenne (0-255) a ete mesuree sur l'image entiere, sans seuil.

Rouge (EpCAM) : negatif 1.5784 ; positif 64.0450 ; traite 28.8132.

Bleu (noyaux) : 25.9858 pour les trois images.

Le rouge est plus faible sur l'image traitee que sur la positive. Le bleu ne change pas : il ne peut pas servir a mesurer EpCAM.

Sans seuil, le resultat ne depend pas d'un choix arbitraire.



COMPTAGE VIVANT/MORT

Vert = cellules vivantes, rouge = cellules mortes.

Seuil 80-255 ; taille 200-Infinity pixels carres ; circularite 0.00-1.00 ; bords exclus ; sans Watershed. Memes parametres pour les 4 comptages.

Avant : 52 vivantes, 5 mortes, viabilite apparente 91.23 %.

Apres : 28 vivantes, 27 mortes, viabilite apparente 50.91 %.

Calcul : vivantes / (vivantes + mortes) x 100.



CHOIX DES PARAMETRES (essais sur BEFORE, canal vert)

Taille 0 : 123 objets ; taille 50 : 57 ; taille 200 : 52 ; taille 200 avec Watershed : 88 (essai indicatif).

La taille 200 retire les petits points et fragments.

Watershed a ete ecarte car il decoupait des cellules uniques. Les cellules collees sont donc parfois comptees comme une seule.

Dans les premiers essais, la borne haute du seuil etait un peu sous 255 ; les comptages sans Watershed sont identiques a 80-255.



COMPARAISON

Northbridge : 91.23 % puis 50.91 %, comme nous.

Westhaven : 92.48 % puis 64.29 %, sans taille minimale.



LIMITES

Un seul champ simule par condition, sans repetition biologique. On ne peut pas conclure a l'efficacite reelle du traitement.


# Partie D : analyse Python

## Qualité des données
Le fichier brut contient 34 lignes. Nous avons retiré 2 doublons exacts (ca devient 32 lignes), 1 valeur vide (alors 31 lignes) et 1 pourcentage impossible de 140 % (et a la fin 30 lignes).
Northbridge a mesuré le canal bleu sous le nom `mean_red`. Westhaven a mesuré l'hématoxyline sous le nom `dab_area_pct`.



## Décision du groupe
Les mesures « mean_red » de Northbridge et « dab_area_pct » de Westhaven sont conservées, sans être renommées, et signalées. D'après les rapports, elles correspondent au canal bleu et à l'hématoxyline. Elles restent visibles pour la traçabilité, mais ne sont pas utilisées pour conclure sur EpCAM.

## Immunohistochimie
La variation négative signifie une baisse du marquage entre positif et traité : Independent −35,7 %, Northbridge −44,7 %, Westhaven −23,8 %.
Independent (nous) et Northbridge observent la même tendance, avec des contrôles négatifs proches de 0 % (c'est ca le role de controle negative et le faible signial c'est le bruit de fond). La différence d'ampleur peut s'expliquer en partie par le seuil (0–175 pour nous, 0–150 pour Northbridge).
Westhaven obtient des résultats très différents, notamment 35,6 % sur le contrôle négatif (un signial negative fort signifie que la methode ne dectete pas seulement le EpCAM mais ici le signial negative est plus fort que le signial positive ca c'est un signial d'alarme), car son rapport indique une mesure de l'hématoxyline (noyaux) et non du DAB. Ces valeurs ne permettent pas de conclure sur EpCAM car non valide (ne mesure pas ce qu'il faut mesuerer).
Pour Westhaven, nous trouvons une baisse de 23,8 %, alors que son rapport annonce une petite hausse. Nous deja avons retiré la valeur impossible de 140 % : notre moyenne « traité » repose sur 2 images au lieu de 3.

## Immunofluorescence
Notre groupe et Westhaven detecte le canal rouge (EpCAM), on observe une différence entre les conditions : négatif 1,58, positif 64,05 et traité 28,81. Le signal rouge est donc plus faible sur l'image traitée que sur l'image positive (peut etre l'effect du traitement car differents conditions = different resultats etre traité et non traité). Northbridge obtient la même valeur (25,99) dans les trois conditions (negative, positive et traité), car il a mesuré le canal bleu (correspond aux noyaux). Sa mesure n'est donc pas pertinente pour EpCAM (non valide car ne mesure pas ce qu'il faut mesurer), et avec une seule image par condition, nous ne pouvons pas conclure à un effet réel du traitement (une limite).

## Viabilité apparente
Viabilité apparente (%) = cellules vivantes / (cellules vivantes + cellules mortes) × 100. Elle est applee « apparente » car elle repose sur le comptage d'objets colorés dans une image (cellule detectee par comptage et pas une vrais proportion de cellule vivante) : ca veut dire des cellules collées ou des fragments peuvent fausser le nombre.
Avant / après: La viabilité passe de 91,23 % à 50,91 % pour notre groupe et pour Northbridge, et de 92,48 % à 64,29 % pour Westhaven. Une baisse pour les trois.
Westhaven n'a pas fixé de taille minimale (0 px²), mais 200 px² pour Northbridge et nous. Il compte donc aussi de petits stuctures et fragments : sur l'image « avant », notre manipulation sur Fiji sur le canal vert donne 123 objets sans taille minimale, contre 52 avec 200 px²(ca signifie que la taille minimale change reelement les resultats de comptage).
Limites : La presence de seulement d'une image simulée avant et d'une après, sans répétition. On ne peut pas conclure à l'efficacité réelle du traitement.


## Utilisation de l'IA
Claude : fusion des fichiers Fiji, code et exécution du notebook, aide à quelque reformulation de pharse (25/12/2026).



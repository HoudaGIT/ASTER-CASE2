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




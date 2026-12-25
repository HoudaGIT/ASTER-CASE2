Analyse FAIR



F — Findable (Facile à trouver)



Les fichiers du dossier sont organisés dans des emplacements distincts, notamment le dossier images/, et portent des noms descriptifs comme IHC\_NEG\_01.tif, IHC\_POS\_01.tif et VIAB\_AFTER.tif. Le fichier measurements\_raw.csv contient également des colonnes permettant d'identifier les données (lab, image, condition, metric, value). Cependant, le dossier initial ne contient pas de README présentant clairement le jeu de données ni d'identifiant persistant. Cela peut rendre la recherche et la compréhension des données plus difficiles pour une personne extérieure. L'ajout d'une description détaillée et d'un identifiant persistant améliorerait leur facilité de découverte.







A — Accessible (Accessible)



Le projet est actuellement hébergé dans un dépôt GitHub privé, accessible uniquement aux personnes autorisées. Les fichiers sont disponibles dans des formats courants et ouverts, notamment CSV, TIFF et Markdown. Cependant, l'accès public n'est pas encore activé, ce qui limite pour le moment leur consultation par des personnes extérieures au groupe. À la fin du projet, le dépôt devra être rendu public afin de permettre à tous les utilisateurs intéressés d'accéder aux fichiers et de les télécharger. Le fichier confidentiel INTERNAL\_NOTE.txt reste exclu du dépôt grâce au fichier .gitignore.





I — Interopérable



Les données sont fournies dans des formats courants et ouverts, notamment CSV et TIFF, ce qui facilite leur utilisation avec différents logiciels. Le fichier measurements\_raw.csv utilise des colonnes clairement nommées (lab, image, condition, metric, value). Cependant, certaines métriques ne sont pas définies de manière uniforme : Northbridge utilise la composante DAB pour l'IHC, tandis que Westhaven utilise l'hématoxyline. Les deux laboratoires utilisent également des canaux différents pour l'immunofluorescence. Ces différences rendent la comparaison directe difficile. Il faudrait harmoniser les définitions des métriques, les unités et les méthodes de mesure.



R — Réutilisable



Les deux rapports décrivent plusieurs paramètres expérimentaux et les méthodes d'analyse utilisées. Le notebook Python fournit une base pour reproduire le traitement et la comparaison des données. Cependant, le SSfichier measurements\_raw.csv contient des valeurs manquantes et au moins une valeur suspecte (140 pour une métrique exprimée en pourcentage). Les versions des logiciels et la licence de réutilisation ne sont pas clairement documentées. Il faudrait compléter les paramètres d'analyse, vérifier les données, ajouter les versions des logiciels et choisir une licence adaptée afin de faciliter la reproduction et la réutilisation du travail.




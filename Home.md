#Avertissement


Ce document est un document de travail pour le groupe « GT DDU du CNIG » mais concerne également le « GT Métadonnées INSPIRE ».


Ce document présente une première proposition (à valider) de l'application des consignes de saisie des métadonnées pour les documents d'urbanisme de type POS, PLU, PLUi, CC et PSMV à l'écriture d'un modèle XML.


La première partie de ce travail a consisté à élaborer un modèle XML avec les principes suivants :

* expurger les spécificités liées à des profils existants comme dans certains catalogues de métadonnées (GéoBretagne, CIGAL, …) ;
* suivre les recommandations du document mis en ligne sur le site du CNIG intitulé «140707_consignes_saisie_metadonnees_documents_urbanisme.pdf» ;
* suivre les recommandations du document mis en ligne sur le site du CNIG intitulé «Guide-de-saisie-des-éléments-de-métadonnées-INSPIRE-v1.1.1e.pdf» ;
* être conforme au guide «INSPIRE Metadata Implementing Rules: Technical Guidelines based on EN ISO 19115 and EN ISO 19119 » version révisée le 2013-10-29.


La seconde partie de ce travail s'est attachée à tester la conformité du modèle constitué en le soumettant à deux validateurs :

* validateur du « Geocatalogue.fr  : http://www.geocatalogue.fr/#!ServicesValidationMD » ;
* validateur INSPIRE « validator2 : http://inspire-geoportal.ec.europa.eu/validator2/ ».

Le modèle XML passe le test de conformité INSPIRE sur le site du Geocatalogue. 
Mais il ne passe pas le test de conformité du validateur sur le site INSPIRE :  deux éléments ne sont pas conformes et sont liés, un à la référence du système de projection et deux à la dénomination du test de conformité INSPIRE. Concernant la projection, INSPIRE ne reconnaît que les projections décrites dans son guide. Enfin, la référence à la seule spécification CNIG v2014 n'est pas admise.

A la suite des investigations menées, il serait urgent d'amender et/ou compléter le guide «140707_consignes_saisie_metadonnees_documents_urbanisme.pdf» par rapport aux champs à saisir relevant de la section « point de contact pour la métadonnées » et « organisme responsable de la ressource » (champs supplémentaires : individualName, deliveryPoint, city, postalcode ). 


En conclusion, il conviendrait d'accompagner le modèle XML,  de recommandations sur les outils disponibles pour effectuer la saisie de ces métadonnées, notamment pour des prestataires de services (n'ayant pas accès à des catalogues intégrés dans de nombreuses géoplateformes du fait de leur statut privé). 
Trois solutions ont été testées :

* le fichier XLS du Geocatalogue.fr disponible à l'adresse http://www.geocatalogue.fr/www/formulaire_saisie_metadonnees_v2.2.xls  ;
* le « plugin » Qsphere 2.6.4 disponible à l'adresse http://plugins.qgis.org/plugins/qsphere/ ;
* l'éditeur sur le site INSPIRE disponible à l'adresse http://inspire-geoportal.ec.europa.eu/editor/ .


Les trois solutions comportent des différences avec le modèle XML proposé (seul les éléments <h4>en gras</h4> pourraient éventuellement poser problème) :


###Le fichier XML généré par le fichier XLS du Géocatalogue.fr :

Les éléments différents sont  :

 - la section « Partie responsable  comporte des champs supplémentaires comme l'adresse le code postal, le pays la ville. Si on ne les renseigne pas, le champ « country » apparaît dans le code XML et est fixé à « France » ; 
 - la section « hierarchyLevelName » est ajoutée et fixée à « Série de données » en plus de la section « hierarchyLevel » ;
 - la section « referenceSystemInfo » indique le bon système de projection mais ne rajoute pas le code EPSG associé : « RGF 93 / CC48 » à la place de « RGF 93 / CC48 EPSG(3948) ». Cet élément est fixé dans le fichier XLS ;
 - la section « referenceSystemInfo » relatif au système de référence temporel est ajoutée ;
 - la section « point de contact » pour les données fixe le rôle à « propriétaire » (seul choix autorisé « diffuseur » donc pas de possibilités pour le fixer à « point de contact » ;
 - la section relative aux mots clés libres ne permet pas d'associer des thésaurus ;
 - la catégorie thématique correspondant à « Cadastre / Aménagement » est étiquetée « utilisation des sols »mais est bien traduite dans le fichier XML d'export ;
 - la section « distributionFormat » ne suit pas le guide de recommandation des métadonnées INSPIRE qui indique pour le format d'ESRI « SHP » et pas « ESRI Shapefile » ;
 - la section « CI_OnlineRessource » corporte des champs supplémentaires d'information comme « le protocole, une description, ... » ;
 - > <h4>la section « specification » ne comporte pas le contenu de la cellule saisie dans le fichier XLS.</h4>




###Le fichier XML généré par le plugin Qsphère

Les éléments différents sont :

 - la section « Partie responsable  comporte des champs supplémentaires comme l'adresse le code postal, le pays la ville. Si on ne les renseigne pas, les  champs  apparaissent dans le code XML et sont fixés à une chaine vide sauf le code postal (« 00000 ») et le pays (« France ») ;
 - la section « referenceSystemInfo » ne suit pas la recommandation nationale pour son identification ;
 - > <h4>la section « date » ne permet pas de saisir une seule date, en l'occurence la date de révision. Le « plugin » oblige de saisir plusieurs dates (création, publication, révision) ; </h4>
 - la section « MD_SecurityConstraints » n'est pas ajoutée comme dans le guide inspire ;
 - la section « distributionFormat » ne suit pas le guide de recommandation des métadonnées INSPIRE qui indique pour le format d'ESRI « SHP » et pas « ESRI Shapefile » ;
 - > <h4>la section « CI_OnlineRessource » corporte un champ supplémentaire d'information comme «la description. Un problème apparaît lié à l'encodage du caractère « : » dans le fichier XML « http%3A//... » </h4>
 



###L'éditeur INSPIRE 

Les éléments de différence sont  :

 - > <h4>la section « referenceSystemInfo » n'est pas décrite dans le fichier XML car il n'existe pas de moyen de le saisir dans l'interface web ;</h4>
 - dans la section « date », la date de création est rajoutée à la date de révision et est fixée par défaut à la date de saisie de la fiche ;
 - > <h4>dans la section « distributionFormat », il n'existe pas de possibilité de saisir le nom du format et sa version ;<h4>
 - la section « MD_SecurityConstraints » n'est pas ajoutée  comme dans le guide inspire.



<h2>Au final, les deux outils « XLS du Géocatalogue » et le plugin « QSphere » seraient opérationnels sous réserve de quelques modifications « mineures ».</h2>
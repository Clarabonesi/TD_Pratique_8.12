# TD_Pratique_8.12
Dépôt créé le 7 décembre pour le cours de **M2 Antiquités Numériques**  

Ce fichier README a été généré le 2026-12-8 par CLARA BONESI.

Dernière mise-à-jour le : [YYYY-MM-DD].

# INFORMATIONS GENERALES

## Titre du jeu de données : TD_Pratique_8.12
 
## Adresse de contact : clara.bonesi@univ-lyon2.fr

# INFORMATIONS METHODOLOGIQUES

## Conditions environnementales / expérimentales :   
Travail autonome en classe et à la maison

## Description des sources et méthodes utilisées pour collecter et générer les données :  
Les sources utilisées pour collecter les données sont issues de ma base de données Access, construite sur le modèle de la base de données AGEA de l'IFAO et complétée par un travail de compilation d'anthroponymes à partir du *Personennamen* d'Herman Ranke (1936, 1952, 1975).     
Ces données ont ensuite été exploitées à l'aide de l'IA Mistral.

## Méthodes de traitement des données :
La base de données a été versée dans Mistral avec un paragraphe expliquant sa structure, son but et mes attentes (cf. Prompt1.md). Les données ont ensuite été traitées par des prompts adressés à Mistral.  

## Procédures d’assurance-qualité appliquées sur les données :    
Les données ont été revérifiées pour chaque output et corrigées si nécessaire.  

# APERCU DES DONNEES ET FICHIERS

## Convention de nommage des fichiers :

Les fichiers ont été nommés selon le format suivant :   
la date sous la forme année-mois-jour relié par un tiret au nom du fichier .md
(ex. 2026-12-8-Prompt1.md)

# INFORMATIONS SPECIFIQUES AUX DONNEES POUR : 
## Le dossier Prompts :  
Ce dossier contient les fichiers des prompts adressés à Mistral. Chacun de ces fichiers s'organise de la manière suivante : 
- la date au format année-mois-jour
- un en-tête de métadonnées contenant la date sous ce même format, le modèle d'IA utilisé et les skills mobilisés
- le prompt au format Markdown, exactement comme il a été formulé dans le chat IA.

## Le dossier DATA :  
Ce dossier contient les output des prompts déposés dans Mistral. Chacun de ces fichiers s'organisent de la manière suivante :
- la date au format année-mois-jour
- l'output au format markdown, tel que l'IA l'a fournit  
Certaines des données n'ont pas pu être extraite, notamment les graphiques, et on alors été fournit sous la forme d'un tableau markdown.

## Le dossier Journal : 
Ce dossier contient, jour par jour, un texte récapitulant les diverses réalisations (prompts, output, remarques, questions) en lien avec le projet. Ces fichiers prennent la forme d'un journal de bord organisé de la manière suivante : 
- la date au format année-mois-jour
- le fichier ou la réalisation concernées (ex. Prompt1 ; Résultat-Prompt1)
- le texte contenant les explications du travail réalisé depuis mon point de vue, avec mes remarques personnelles, des questionnements, etc... En soit, tout ce qui permet de documenter la réalisation du projet.

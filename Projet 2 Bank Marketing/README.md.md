Projet de nettoyage de données bancaire





Par Fabian Romain

Projet guidé inspiré d’un exercice DataCamp, adapté avec mes propres étapes de nettoyage, transformations et structuration des données.





* Description : 



Ce projet consiste à nettoyer, transformer et structurer un fichier brut nommé bank\_marketing.csv, contenant les données d’une campagne marketing menée par une banque pour promouvoir des prêts personnels.

L’objectif principal était de préparer ces données pour une future intégration dans une base PostgreSQL.







* Mandat : 



1. Nettoyer et formater les colonnes selon les spécifications



Voici quelques exemples de transformations réalisées :

\- Conversion des colonnes booléennes (credit\_default, mortgage, campaign\_outcome, previous\_outcome) en valeurs 0/1.

\- Nettoyage des colonnes textuelles (job, education) en remplaçant les points par des underscores.

\- Remplacement de "unknown" dans education par NaN.

\- Création d’une colonne year = 2022.

\- Conversion des mois textuels (may, nov, etc.) en valeurs numériques.

\- Construction d’une nouvelle colonne last\_contact\_date au format YYYY-MM-DD.





2\. Diviser le dataset en trois DataFrames structurés



**client.csv**

Contient les informations personnelles du client :

client\_id, age, job, marital, education, credit\_default, mortgage.



**campaign.csv**

Contient les informations liées aux interactions marketing :

client\_id, number\_contacts, contact\_duration, previous\_campaign\_contacts,

previous\_outcome, campaign\_outcome, last\_contact\_date.



**economics.csv**

Contient les indicateurs économiques associés :

client\_id, cons\_price\_idx, euribor\_three\_months.





3\. Exporter les trois DataFrames en CSV sans index



Les fichiers finaux générés :

\- client.csv

\- campaign.csv

\- economics.csv





* Technologies utilisées :

Python 

Pandas

NumPy

Jupyter Notebook / DataLab









* Commentaires personnels :



Ce projet m'a permis de travailler sur un dataset complet de nettoyage de données tout en renforçant ma compréhension des bonnes pratiques de préparation de données pour une base SQL, notamment en respectant des schémas stricts et reproductibles. Ce projet m'a également permis de travailler avec un fichier csv et de créer des dataframes à partir d'un dataframe. 












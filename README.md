# Projet BDA : TP ETL et TP OLAP

Ce dossier contient les deux TP :

- TP ETL : construction d'un entrepôt de données (modèle en étoile) sur les ventes de prestations, avec Apache Hop ;
- TP OLAP : définition d'un cube sur cet entrepôt et requêtes MDX, exécutées avec Pentaho Mondrian en ligne de commande.

## Membres du groupe 
- Nguyễn Mộng Thanh Nhi
- Hugues Porchet

## Contenu

```
tpETL_OLAP/
├── README.md
├── run.sh                      lance Mondrian (fourni)
├── lib/                        bibliothèques Java de Mondrian (fourni)
├── datawarehouses/
│   ├── datawarehouse.db        entrepôt produit par le TP ETL (utilisé par le cube) => Il faut décompresser le zip
│   ├── datawarehouse.db.zip    le même entrepôt, compressé
│   ├── operational_data.db     base source : tables Ventes et Clients
│   ├── prestations .csv        source : liste des prestations
│   ├── DIM_PRESTATIONS.hpl     pipeline Hop : dimension prestations
│   ├── DIM_CLIENTS.hpl         pipeline Hop : dimension clients (historisée)
│   ├── FAITS_VENTES.hpl        pipeline Hop : table des faits
│   ├── ETL_explain.rtf         notes de travail de l'ETL
│   ├── pipelines_hop.png       capture des trois pipelines Hop exécutés avec succès
│   └── Modelisation_explain.pdf explication de la modélisation en étoile
└── tp/
    ├── schema.xml              schéma du cube "Ventes"
    ├── tp.properties           configuration : schéma + base utilisée
    ├── requete_02.mdx à requete_11.mdx   une requête par exercice, avec les observations en commentaire
    ├── lancer_tout.sh          exécute toutes les requêtes
    └── resultats/              résultats texte des requêtes
```

## Partie ETL

### L'entrepôt

L'entrepôt `datawarehouses/datawarehouse.db` (SQLite) suit un modèle en étoile :

| Table | Rôle | Clé |
|---|---|---|
| `FAITS_VENTES` | une ligne par vente (15 000 ventes, 2019 à 2021) | `id_fait` |
| `Dates` | dimension temps, à la minute (fournie) | `utc` |
| `Geography` | communes, départements, régions (fournie) | `id` |
| `DIM_CLIENTS` | clients, avec historique (dates de validité, version) | `sk_client` (clé de substitution, 0 = client inconnu) |
| `DIM_PRESTATIONS` | prestations et leur catégorie (Dépannage / Installation) | `code_prestation` |

Mesures de la table des faits : `prix`, `duree_minutes` (fin moins début), `nb_prestations`.
La table des faits référence la date de début et la date de fin (`fk_date_debut`, `fk_date_fin`), le client (`sk_client`),
la prestation (`code_prestation`) et le lieu d'intervention (`fk_geo_intervention`).

### Les pipelines Hop

Ils s'exécutent dans cet ordre (dimensions d'abord, faits ensuite) :

1. `DIM_PRESTATIONS.hpl` : lit `prestations .csv` et remplit `DIM_PRESTATIONS` ;
2. `DIM_CLIENTS.hpl` : lit `Clients` dans `operational_data.db`, nettoie le nom de ville (espaces en trop), cherche le département et la région
   dans `Geography`, puis charge `DIM_CLIENTS` en gardant l'historique des changements (dimension à évolution lente) ;
3. `FAITS_VENTES.hpl` : lit `Ventes`, convertit les dates, calcule la durée, retrouve les clés des dimensions
   (`Dates`, `Geography`, `DIM_CLIENTS`) et remplit `FAITS_VENTES`.

Pour les relancer dans Hop, il faut créer deux connexions SQLite :

- `SRC_OPERATIONAL` vers `datawarehouses/operational_data.db` ;
- `DWH_TARGET` vers `datawarehouses/datawarehouse.db`.

Il faut aussi changer, dans `DIM_PRESTATIONS.hpl`, le chemin du fichier CSV (étape *prestations*), qui pointe vers l'ordinateur où le pipeline a été créé.

Il n'est pas nécessaire de relancer l'ETL pour la partie OLAP : l'entrepôt déjà rempli est fourni.

## Partie OLAP

### Le cube "Ventes" (`tp/schema.xml`)

Table des faits : `FAITS_VENTES`.

| Dimension | Table | Hiérarchie (du plus grossier au plus fin) |
|---|---|---|
| Date (date de début) | `Dates` | `Standard` : Année > Trimestre > Mois > Jour |
| | | `Heure` : heure de la journée (exercice 6) |
| | | `Jour du mois` : numéro du jour dans le mois (exercice 7) |
| Lieu intervention | `Geography` | Région > Département > Ville |
| Client | `DIM_CLIENTS` | Région client > Département client > Ville client |
| Prestation | `DIM_PRESTATIONS` | Catégorie > Prestation |

Mesures : `Chiffre d'affaires` (somme des prix), `Nombre de ventes`, `Prix moyen`, `Durée moyenne (min)`.

Les mois sont affichés en toutes lettres et triés dans l'ordre du calendrier (`ordinalColumn="month_number"`).
Dans les requêtes, une hiérarchie secondaire s'écrit `[Date.Heure]`, `[Date.Jour du mois]` ou `[Date.Standard]`.

### Lancer les requêtes

En premier lieu être sur d'avoir décompressé datawarehouse.db.zip 

Toutes les commandes se lancent depuis le dossier `tpETL_OLAP`.

Une requête, avec affichage graphique du résultat :

```
sh run.sh -p tp/tp.properties -f tp/requete_02.mdx | java -jar lib/mondrian_view.jar
```

La même requête, résultat en texte dans le terminal :

```
sh run.sh -p tp/tp.properties -f tp/requete_02.mdx
```

Il faudra remplacer le texte `requete_02` par `requete_03` … `requete_11` pour les autres exercices.
Les deux lignes `log4j:WARN` qui s'affichent au début sont normales.

Toutes les requêtes d'un coup :

```
sh tp/lancer_tout.sh
```

Le script affiche `OK` ou `ERREUR` pour chaque requête et enregistre les résultats dans `tp/resultats/`, sur les machines de l'école tout passe en `OK`.

### Vérifier les résultats

| Exercice | Requête | Valeurs attendues |
|---|---|---|
| 2 | CA total | 2 041 169,00 |
| 3 | CA de janvier 2020, février 2020, janvier 2021 | 55 964 ; 58 623 ; 60 601 |
| 4 | CA mensuel Normandie / Bretagne | 36 mois ; janvier 2019 : 2 971 / 3 189 ; avril 2020 vide |
| 5 | CA mensuel Normandie + Bretagne | janvier 2019 : 6 160 (somme des deux colonnes de l'exercice 4) |
| 6 | CA et ventes par heure | rien de 0 h à 7 h ni à 22-23 h ; environ 1 800 ventes par heure de 11 h à 17 h |
| 7 | CA et ventes par jour du mois | environ 1 080 ventes pour les jours 1 à 9, environ 250 ensuite, 127 le 31 |
| 8 | ventes région client × région d'intervention | 18 × 18 cases, diagonale dominante |
| 9 | ventes et prix moyen par département | 101 départements ; Paris : 467 ventes, 201,02 € |
| 10 | Normandie / Bretagne par trimestre 2020 | T1 : 68 ventes à 123,78 € / 65 ventes à 136,12 € |
| 11 | durée moyenne par catégorie, région, trimestre | 24 colonnes ; dépannage environ 180 min, installation environ 75 min |

Les observations demandées par le sujet sont écrites en commentaire à la fin de chaque fichier `.mdx`.

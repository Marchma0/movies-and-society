# Projet DALAS : Movie and society - Data Science
*Quel impact a la société sur le cinéma, et inversement ?*  

**Sorbonne Université — Master MIND**  
**Mai 2025**

---

## Description  
Le cinéma n’est pas seulement un art du divertissement, il est aussi un **reflet des préoccupations sociales** et un **levier de transformation culturelle**.  
Ce projet analyse la **relation réciproque entre société et cinéma** :  
- Comment les évolutions sociales, politiques et culturelles influencent-elles les récits cinématographiques ?  
- En retour, dans quelle mesure le cinéma transforme-t-il les mentalités et les comportements collectifs ?  

Notre étude combine **données quantitatives** (scraping, analyses statistiques, NLP) et **approches qualitatives** (analyse critique, corrélations socio-historiques).

---

## Implémentation technique  

### Scraping et collecte de données  
- **Films (1990–2024)** depuis Wikipédia.  
- **Bandes originales** via l’API Spotify (Spotipy).  
- **Tendances économiques** via Google Trends.  

### Méthodes analytiques  
- **NLP** : analyse de synopsis, word clouds, détection de thèmes.  
- **Clustering** (KMeans, hiérarchique).  
- **Réduction de dimension** (PCA, t-SNE).  
- **Analyse de sentiments**.  
- **Systèmes de recommandation** (KMeans + SVD).

---

## Résultats principaux  

###  1. Impact de la société sur le cinéma  
- **Évolution des genres (1990–2025)** : montée du drame, essor de la SF et recul de la comédie.  
- **Thématiques sociétales** : féminisme, écologie, immigration, IA, terrorisme, guerres contemporaines.  
- **Analyse sociologique** : représentations des femmes, migrants, LGBTQIA+, forces armées, etc.  
- **Réception critique et populaire** : différences significatives selon les thèmes et groupes représentés.  

### 2️. Impact du cinéma sur la société  
- **Économie** : influence des films sur la consommation (ex. *Barbie* 2023 et les ventes de poupées).  
- **Musique** : rôle des films dans la popularité musicale (*Guardians of the Galaxy*, *A Star is Born*, *Interstellar*).  

---

## Structure du projet

```text
datasets/                       données scrapées et construites (voir « Données »)
notebooks/eda.ipynb             exploration générale du jeu de films
notebooks/scraping/             collecte des films depuis Wikipédia
notebooks/societe_vers_cinema/  axes temporel, sociologique et réception critique/populaire
notebooks/cinema_vers_societe/  axes économique (Barbie) et musique (Spotify)
docs/DALAS_rapport.pdf          rapport complet du projet
requirements.txt                bibliothèques utilisées
```

Rapport complet : [docs/DALAS_rapport.pdf](docs/DALAS_rapport.pdf).

---

## Données

| Fichier | Contenu | Origine |
|---|---|---|
| `datasets/films_data_cleaned.csv` | Films américains 1990–2024 : équipe, genre, durée, synopsis | Scraping de Wikipédia (`notebooks/scraping/`) |
| `datasets/films_complet_enrichi.csv` | Même base, enrichie avec les notes, budgets et recettes | TMDB et MovieLens |
| `datasets/barbie_sells.csv` | Indice mensuel « Sales » lié à Barbie (2008 →, échelle 0–100) | Export manuel (Google Trends) |
| `datasets/barbieMap.csv` | Même indice par pays | Export manuel (Google Trends) |

Non inclus dans le dépôt : `ratings.csv` (notes des utilisateurs, MovieLens) et `df_final.csv` (table intermédiaire), utilisés par `axe_reception`.

---

## Utilisation

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Sous macOS ou Linux, activez avec `source .venv/bin/activate`.

| Notebook | Contenu |
|---|---|
| `eda` | Exploration : genres, années, nuages de mots, thèmes (LDA) |
| `scraping/scraping_films` | Récupération des pages Wikipédia des films et nettoyage |
| `societe_vers_cinema/axe_temporel` | Évolution des genres et des thèmes, lien avec les événements historiques |
| `societe_vers_cinema/axe_sociologique` | Représentation des groupes sociaux, analyse de sentiment |
| `societe_vers_cinema/axe_reception` | Réception critique et populaire, système de recommandation (KMeans + SVD) |
| `cinema_vers_societe/axe_economique` | Effet du film *Barbie* (2023) sur l'intérêt pour les poupées |
| `cinema_vers_societe/axe_musique` | Popularité des bandes originales (API Spotify) |

`axe_musique` demande des identifiants Spotify : renseignez `client_id` et `client_secret` (application créée sur developer.spotify.com). Ne les commitez pas.

---

## Exemples de visualisations  

- Nuages de mots sur les synopsis  
- Corrélations entre événements historiques et thèmes cinématographiques  
- Distribution des notes par thématique  
- Clustering des préférences spectateurs  

---

## Conclusion  

Le projet met en évidence une **dialectique forte entre cinéma et société** :  

- La société influence directement les genres, récits et représentations cinématographiques.  
- Le cinéma agit comme un **catalyseur culturel**, capable de transformer les imaginaires collectifs et d’influencer les comportements économiques ou musicaux.  

---

## Limites et améliorations possibles

- **Chemins Google Drive :** les trois notebooks `societe_vers_cinema` ont été exécutés sur Colab et lisent `/content/drive/MyDrive/...`. Pour un lancement local, remplacer par `../../datasets/...`.
- **Données manquantes :** `ratings.csv` et `df_final.csv` ne sont pas dans le dépôt ; `axe_reception` ne peut pas être relancé tel quel.
- **Scraping fragile :** il dépend de la structure actuelle des pages Wikipédia et écrit ses fichiers dans le dossier courant ; ils ont ensuite été déplacés à la main dans `datasets/`.
- **Analyse de sentiment simple :** comptage de mots positifs et négatifs, sensible au vocabulaire choisi.
- **Causalité :** les axes économique et musique montrent des corrélations dans le temps (pic après la sortie d'un film), pas un lien de cause démontré.
- **Taille du dépôt :** les deux CSV de films pèsent environ 66 Mo ; Git LFS ou un lien de téléchargement serait plus adapté.

## Corrections (2026)

- `axe_economique` : le fichier était lu sous le nom `BarbieMap.csv` alors qu'il s'appelle `barbieMap.csv`, ce qui plantait sous Linux et sur Colab.
- Suppression d'un fichier `.cache` contenant un jeton Spotify (expiré).

---

## Licence  

Projet académique — **Sorbonne Université (Master MIND, 2025)**  
Usage libre à des fins **éducatives et de recherche**.

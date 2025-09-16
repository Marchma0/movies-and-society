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

##  Structure du projet  

📁 data/ → Données scrappées (films, musiques, tendances)  
📁 notebooks/ → Analyses Jupyter Notebook  
📁 src/ → Scripts Python (scraping, NLP, clustering, reco)  
📄 DALAS_rapport.pdf → Rapport complet du projet  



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

## Licence  

Projet académique — **Sorbonne Université (Master MIND, 2025)**  
Usage libre à des fins **éducatives et de recherche**.  






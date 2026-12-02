# 🔍 CSV Profiler

[Français] | [English](README.md)

CSV Profiler profile un dataset CSV avant toute autre manipulation. Il infère un type logique par colonne, calcule les statistiques descriptives, détecte les motifs de contenu dominants (emails, téléphones, UUID, codes postaux, dates ISO), attribue un score de qualité par colonne et par dataset, mesure les corrélations inter-colonnes et oriente l’utilisateur vers le bon outil de la suite (csv-cleaner, privacy-risk-lens, data-contract-studio). Le profil généré est une aide à la décision et ne certifie ni l’exactitude ni l’adéquation à un usage en production.

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat&logo=python&logoColor=white)
![Streamlit 1.44+](https://img.shields.io/badge/Streamlit-1.44%2B-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![pandas 2.2+](https://img.shields.io/badge/pandas-2.2%2B-150458?style=flat&logo=pandas&logoColor=white)
![NumPy 1.26+](https://img.shields.io/badge/NumPy-1.26%2B-013243?style=flat&logo=numpy&logoColor=white)
![charset-normalizer 3.3.2+](https://img.shields.io/badge/charset--normalizer-3.3.2%2B-4B8BBE?style=flat)
![pytest 8.0+](https://img.shields.io/badge/pytest-8.0%2B-0A9EDC?style=flat&logo=pytest&logoColor=white)

![aperçu](assets/screenshots/aperçu.png)

## Fonctionnalités

- Import de fichiers CSV avec détection automatique de l’encodage et du séparateur.
- Profilage de chaque colonne : type logique inféré (entier, flottant, booléen, date, catégoriel, chaîne), taux de nuls, nombre de valeurs distinctes, ratio de cardinalité, statistiques numériques (min, max, moyenne, écart-type, quartiles), longueurs et valeurs les plus fréquentes.
- Détection des motifs de contenu dominants par heuristiques regex (emails, numéros de téléphone, UUID, codes postaux français, dates ISO, URL).
- Score de qualité 0-100 par colonne et par dataset : taux de nuls, types mixtes, dates non parsables, colonnes constantes, espaces parasites, doublons de casse.
- Mesure des associations inter-colonnes : Pearson r (paires numériques), V de Cramér (paires catégorielles), ratio de corrélation eta (catégoriel x numérique).
- Recommandations orientées vers les autres outils de la Data Suite : quoi nettoyer (csv-cleaner), quoi évaluer (privacy-risk-lens), quand contractualiser (data-contract-studio).
- Export du profil complet et des recommandations en JSON, Markdown, HTML ou CSV de colonnes.
- Interface commutable entre français et anglais.

## Démo en ligne

Tester l'application en ligne :

<p align="left">
  <a href="https://csv-profiler.streamlit.app/" target="_blank">
    <img src="https://img.shields.io/badge/Ouvrir_Streamlit_Cloud-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Ouvrir Streamlit Cloud" />
  </a>
</p>

## Exécution en local

```bash
git clone https://github.com/maxin-dac/csv-profiler.git
cd csv-profiler
python -m venv .venv
source .venv/bin/activate  # Windows : .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

L’application s’ouvre sur http://localhost:8501.

## Docker

```bash
docker build -t csv-profiler .
docker run -p 8501:8501 csv-profiler
```

## Utilisation

1. **Import** — téléverser un CSV ; encodage et séparateur détectés automatiquement.
2. **Aperçu** — indicateurs globaux : score de qualité, doublons, cellules nulles, mémoire, colonnes les plus faibles, synthèse des problèmes.
3. **Colonnes** — exploration détaillée : statistiques, motif détecté, valeurs fréquentes, problèmes.
4. **Corrélations** — associations significatives entre colonnes, triées par force.
5. **Recommandations** — prochaines étapes orientées vers le bon outil de la suite.
6. **Export** — téléchargement du profil (JSON, Markdown, HTML, CSV).

## Fonctionnement

- L’inférence de type teste les valeurs non nulles contre les formes entier, flottant, booléen et date ; les colonnes majoritairement numériques sont marquées `mixed_types`, les colonnes majoritairement des dates qui ne se parsent pas sont marquées `date_parse_fail`.
- Le score de qualité part de 100 et retranche des points par problème (taux de nuls jusqu’à -60, constante -25, types mixtes -15, dates non parsables -15, espaces -10, doublons de casse -5). Le score dataset est la moyenne pondérée des scores de colonnes (poids = lignes non nulles).
- Les corrélations utilisent Pearson r pour les paires numériques, le V de Cramér (chi-deux, sans correction de biais) pour les paires catégorielles et le ratio de corrélation eta pour catégoriel x numérique ; seules les associations d’intensité >= 0,6 sont retenues.

## Données et limites

- Les fichiers sont lus entièrement en mémoire (dans la limite de lignes configurée) ; rien n’est envoyé nulle part.
- Le V de Cramér est calculé sans correction de biais ; sur de très petites tables il surestime l’association.
- La détection de motifs est heuristique (regex) ; une colonne marquée `email` n’est pas une preuve de données personnelles — utilisez privacy-risk-lens pour une évaluation de confidentialité.
- Le profileur ne modifie jamais votre fichier.

## Structure du projet

```
app.py                  # point d'entrée + ROUTES
core/
  profiler.py           # profilage colonnes & dataset, scores de qualité
  correlations.py       # Pearson / V de Cramér / eta
  recommendations.py    # recommandations orientées suite
  io.py                 # lecture CSV (détection encodage/séparateur)
report/exporters.py     # exports JSON / Markdown / HTML
ui/                     # thème, navigation, composants
i18n/                   # catalogues FR/EN
tests/                  # tests unitaires
```

## Licence

MIT - voir [LICENSE](LICENSE).

## Auteur

Maxime NDACLEU - Data Analyst & BI

![GitHub](https://img.shields.io/badge/GitHub-maxin--dac-181717?style=flat&logo=github&logoColor=white)
![LinkedIn](https://img.shields.io/badge/LinkedIn-maximendacleu-0A66C2?style=flat&logo=linkedin&logoColor=white)

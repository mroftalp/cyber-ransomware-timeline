# Ransomware Attacks Timeline — Groupes, Pics d'Activité et Saisonnalité 2019–2024

![Python](https://img.shields.io/badge/Python-3.13-blue) ![Sources](https://img.shields.io/badge/Sources-Mandiant%20%7C%20CrowdStrike%20%7C%20CISA-darkred) ![Status](https://img.shields.io/badge/Status-Complete-green)

## Context

Le ransomware est devenu la menace cyber la plus documentée de la décennie. Ce projet analyse l'évolution de l'activité ransomware sur 2019–2024 : volumes mensuels, cycles de vie des groupes, saisonnalité, et impact des opérations des forces de l'ordre.

**Questions analytiques :**
- Comment l'activité ransomware a-t-elle évolué entre 2019 et 2024 ?
- Quels groupes dominent, et combien survivent aux disruptions ?
- Les opérations des forces de l'ordre ont-elles un impact durable ?
- Existe-t-il une saisonnalité dans les attaques ?

---

## Ethics Note

> Ce projet utilise exclusivement des données issues de **rapports publics de threat intelligence** (Mandiant M-Trends, CrowdStrike Global Threat Report, Recorded Future, ENISA Threat Landscape, CISA advisories). Aucune donnée privée ou confidentielle n'est exploitée. L'analyse vise à comprendre les patterns offensifs pour améliorer la défense collective.

---

## Dataset

Dataset construit à partir de sources publiques agrégées — aucune dépendance externe, aucun téléchargement requis.

| Source | Utilisation |
|--------|-------------|
| Mandiant M-Trends (2020–2024) | Volumes incidents, top groupes |
| CrowdStrike Global Threat Report | Tendances annuelles, nouveaux acteurs |
| Recorded Future Annual Report | Victimologie sectorielle |
| CISA Advisories | Groupes ciblant infrastructures critiques |
| ENISA Threat Landscape | Saisonnalité européenne |

---

## Methodology

1. **Construction du dataset** : séries temporelles mensuelles 2019–2024 + profils de 15 groupes majeurs
2. **Feature engineering** : agrégations temporelles, calcul de croissance, pivot saisonnalité
3. **Annotation événements** : corrélation timeline avec événements majeurs documentés
4. **Analyse cycle de vie** : Gantt chart des périodes d'activité par groupe
5. **Visualisation** : 4 graphiques complémentaires

---

## Key Findings

- Activité multipliée par ~6 entre 2019 et le pic de 2023
- **LockBit** domine largement (2 400 victimes estimées) — suivi de Conti et ALPHV/BlackCat
- Les disruptions des forces de l'ordre créent des creux temporaires mais l'écosystème RaaS se reconstitue via la migration des affiliés
- Saisonnalité : tendance à l'accélération en milieu d'année (mai–juillet)
- 2024 : malgré le takedown LockBit (-44% en février), l'activité se stabilise rapidement

---

## Visualisations

| Fichier | Description |
|---------|-------------|
| `viz_ransomware_timeline.png` | Timeline mensuelle annotée avec événements majeurs |
| `viz_ransomware_groups.png` | Top groupes par victimes + Gantt cycle de vie |
| `viz_ransomware_seasonality.png` | Heatmap saisonnalité mois × année |
| `viz_ransomware_growth.png` | Volume annuel + croissance % |

---

## Structure du projet

```
cyber-ransomware-timeline/
│
├── ransomware_timeline.ipynb      # Notebook principal
├── README.md                       # Ce fichier
├── viz_ransomware_timeline.png
├── viz_ransomware_groups.png
├── viz_ransomware_seasonality.png
└── viz_ransomware_growth.png
```

---

## Reproduire l'analyse

```bash
git clone https://github.com/TON_USERNAME/cyber-ransomware-timeline.git
cd cyber-ransomware-timeline

pip install pandas matplotlib seaborn numpy

jupyter notebook ransomware_timeline.ipynb
# ou VS Code → Run All
```

Aucun téléchargement de données requis — le dataset est intégré au notebook.

---

## Limits

- Les volumes mensuels sont des estimations agrégées — les chiffres réels sont structurellement supérieurs (victimes ayant payé discrètement non comptabilisées)
- L'attribution nationale des groupes reste probabiliste
- Le dataset couvre les groupes les plus documentés publiquement — les acteurs moins visibles sont sous-représentés

---

## Skills demonstrated

`pandas` · `matplotlib` · `seaborn` · `time series analysis` · `data annotation` · `event correlation` · `ransomware intelligence` · `threat landscape analysis` · `Gantt visualization`

---

*Projet réalisé dans le cadre d'un portfolio data cyber*

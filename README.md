# ParaBank — Automatisation des tests logiciels

Projet de qualification logicielle de l'application bancaire de démonstration ParaBank, réalisé dans le cadre d'une formation de testeur logiciel. Il met en pratique une approche **BDD (Behavior-Driven Development)** avec Python, Behave et Selenium WebDriver.

## Objectifs

- Vérifier les parcours fonctionnels et les règles métier bancaires.
- Automatiser les scénarios de non-régression.
- Structurer les tests en Gherkin avec des étapes Python réutilisables.
- Consolider les résultats dans des rapports JSON et HTML.
- Intégrer l'exécution des tests dans une démarche CI/CD.

## Périmètre du dépôt

| Fichier Gherkin | Périmètre | Scénarios présents |
| --- | --- | ---: |
| `features/login.feature` | Connexion | 1 |
| `features/open_account.feature` | Ouverture de comptes | 2 |
| `features/bill_pay.feature` | Paiement de factures | 1 |
| `features/cas_de_test_avances.feature` | Règles métier, cas limites et erreurs | 5 |
| **Total** | | **9** |

Ce chiffre correspond aux scénarios effectivement présents dans ce dépôt, et non à l'ensemble des cas de test du projet fil rouge.

## Technologies

**Python · Behave · Gherkin · Selenium WebDriver · Firefox · GitHub Actions · JSON · HTML**

## Organisation

- `features/` : scénarios fonctionnels.
- `features/steps/` : implémentation Python des étapes.
- `features/environment.py` : configuration de Firefox, cycle de vie du navigateur et URL de l'environnement de test.
- `run_pipeline_PARABANK.py` : orchestration des suites et génération des rapports.
- `fusionner_PARABANK.py` : consolidation des résultats JSON.
- `generer_rapport_PARABANK.py` : génération du rapport HTML.
- `.github/workflows/` : configurations d'intégration continue.
- [`rapport.html`](rapport.html) : exemple de rapport présent dans le dépôt.

## Installation et exécution

Prérequis : Python, Firefox et une instance ParaBank locale dédiée aux tests, accessible à l'adresse `http://localhost:8080/parabank/index.htm`. WebDriver Manager gère GeckoDriver.

```bash
python -m venv .venv
```

Activer l'environnement virtuel, puis :

```bash
python -m pip install -r requirements.txt
python -m behave features/login.feature
```

Pour exécuter l'ensemble des suites et produire les rapports sur l'environnement local :

```bash
python run_pipeline_PARABANK.py
```

Pour produire les rapports consolidés à partir des résultats JSON :

```bash
python fusionner_PARABANK.py
python generer_rapport_PARABANK.py
```

Utiliser uniquement des comptes fictifs et un environnement de test autorisé. Les rapports versionnés ne garantissent pas le résultat d'une nouvelle exécution ; la disponibilité de l'environnement et l'état des données de test influencent les résultats.

## Portfolio et livrables QA

Le [portfolio QA ParaBank](https://abdoubadev.github.io/portfolio-QA/) complète le code avec la stratégie de tests, les cas manuels, la traçabilité Jira/Xray et la documentation des anomalies.

## Auteur

**Abdou BA** — Test logiciel, automatisation QA, développement et cybersécurité.

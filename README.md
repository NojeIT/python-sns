# Inventaire Stormshield SNS

Ce dépôt contient des scripts Python pour interroger plusieurs pare-feu
Stormshield SNS via l'API SSL et SSH, puis produire un inventaire.

## Contenu du dépôt

| Fichier | Utilisation |
|---|---|
| `STORM2MASS` | Script interactif recommandé : saisie des pare-feu, interrogation parallèle et rapport Excel |
| `SNS_2client.py` | Script avec une liste Python de pare-feu et traitement parallèle |
| `README.md` | Présentation du projet |
| `.gitignore` | Fichiers et dossiers exclus du dépôt |
| `.env` | Fichier d'environnement local éventuel |

## Fonctionnalités

- Interrogation de plusieurs pare-feu en parallèle.
- Récupération via l'API SNS :
  - modèle ;
  - version du firmware ;
  - numéro de série ;
  - état de la haute disponibilité.
- Récupération via SSH :
  - nom du pare-feu ;
  - informations de licence.
- Génération d'un rapport Excel horodaté.

## Prérequis

- Python 3.
- Accès réseau aux pare-feu.
- Accès à l'API SNS.
- Accès SSH avec un compte autorisé à lire la configuration.
- Dépendances Python :

```text
pandas
openpyxl
paramiko
requests
urllib3
stormshield-sns
```

## Installation

Depuis la racine du dépôt :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas openpyxl paramiko requests urllib3 stormshield-sns
```

> Selon l'environnement Python, le nom du paquet SDK Stormshield peut varier.

## Utilisation interactive

Lancez `STORM2MASS` depuis la racine du dépôt :

```powershell
python STORM2MASS
```

Pour chaque pare-feu, saisissez :

| Information | Valeur par défaut |
|---|---|
| Adresse IP | obligatoire |
| Port API | `443` |
| Port SSH | `22` |
| Utilisateur | obligatoire |
| Mot de passe | saisie masquée |

Appuyez sur Entrée après la saisie d'un pare-feu pour continuer.
Tapez `ok` à la question « Ajouter un autre FW ? » pour lancer l'audit.

## Rapport Excel

`STORM2MASS` crée automatiquement un dossier `reports` et un fichier :

```text
reports/inventaire_stormshield_<AAAAMMJJ_HHMMSS>.xlsx
```

Le fichier contient :

- `Synthese` : date, total, succès, échecs partiels et échecs ;
- `Inventaire_FW` : hôte, ports, statut, nom, modèle, version,
  numéro de série, état HA, licence et détails d'erreur.

## Utilisation de `SNS_2client.py`

Ce script utilise une liste statique de pare-feu définie dans
`liste_firewalls`. Avant de l'exécuter, modifiez notamment :

- `ip` ;
- `port` ;
- `user` ;
- `password` ;
- `port_ssh`.

Puis lancez :

```powershell
python SNS_2client.py
```

Le script interroge jusqu'à cinq pare-feu simultanément et affiche les
résultats dans la console.

## Statuts

| Statut | Signification |
|---|---|
| `OK` | L'API et SSH ont toutes deux répondu |
| `PARTIEL (SSH KO)` | l'API a répondu, mais une commande SSH a échoué |
| `ERREUR` | une erreur globale empêche la récupération des données |

## Configuration

Les principales constantes de `STORM2MASS` sont :

```python
REPORT_DIR = Path("reports")
CONNECT_TIMEOUT = 10
DEFAULT_API_PORT = 443
DEFAULT_SSH_PORT = 22
MAX_WORKERS = 10
```

`MAX_WORKERS` limite le nombre de pare-feu interrogés simultanément.

## Sécurité

- Les scripts désactivent la vérification des certificats TLS
  (`sslverifyhost=False`) et les avertissements SSL.
- Cette configuration facilite l'accès aux pare-feu utilisant des
  certificats internes ou auto-signés, mais doit être utilisée avec précaution.
- Ne placez pas de mots de passe en clair dans les scripts.
- Utilisez un compte SNS limité aux opérations nécessaires à l'inventaire.
- Protégez `.env` et les autres fichiers locaux contenant des secrets.
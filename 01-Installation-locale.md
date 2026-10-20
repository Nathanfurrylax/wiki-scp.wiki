# 1. Installation locale

## Prérequis
- **Python 3.11 ou plus récent** (`python --version`).
- **Git** (pour la suite) : <https://git-scm.com>.
- Un éditeur de texte (VS Code, Bloc-notes…).

## Étapes (Windows PowerShell)

```powershell
cd "C:\chemin\vers\scp_public"
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
copy .env.example .env
```

Si PowerShell refuse d'activer l'environnement (« l'exécution de scripts est désactivée ») :
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

## macOS / Linux
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

## Remplir `.env`
Voir [Configuration](02-Configuration.md). Minimum pour tester : `FLASK_SECRET_KEY`, `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DISCORD_REDIRECT_URI`, `ADMIN_DISCORD_IDS`.

## Lancer
```powershell
python app.py
```
Ouvre **http://127.0.0.1:5000** (utilise exactement cette adresse, pas `localhost`, pour que la connexion Discord fonctionne).

## Ce qui se passe au premier lancement
- Sans `DATABASE_URL`, le site crée une base **SQLite** locale `scp_site.db` dans le dossier du projet.
- Les tables sont créées automatiquement et **3 articles de démonstration** sont ajoutés si la base est vide.
- Les médias envoyés sont stockés dans `uploads/`.

## Pièges fréquents sous Windows
| Problème | Solution |
|---|---|
| Le fichier s'appelle `.env.txt` | Active « Extensions de noms de fichiers » dans l'Explorateur et renomme en `.env` |
| `.env` modifié mais sans effet | Arrête le serveur (Ctrl+C) et relance |
| Variable Windows qui écrase `.env` | `Remove-Item Env:DISCORD_CLIENT_ID, Env:DISCORD_CLIENT_SECRET -ErrorAction SilentlyContinue` |
| `pip` introuvable | Utilise `python -m pip ...` |

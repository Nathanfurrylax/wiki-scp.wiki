# 4. GitHub

GitHub **stocke le code** ; il n'héberge pas le site (GitHub Pages ne gère que le statique). C'est Render qui exécute le site à partir de ton dépôt.

## Avant le premier envoi
- Vérifie que `.gitignore` contient `.env`, `.venv/`, `uploads/*`, `scp_site.db*`.
- Ne mets **jamais** de secret dans le code.

## Créer le dépôt
github.com → **New repository** → nom `scp-foundation`, **Private** recommandé, **sans** README ni .gitignore initiaux.

## Premier envoi
```powershell
cd "C:\chemin\vers\scp_public"
git init
git add .
git status          # .env et .venv NE DOIVENT PAS apparaître
git commit -m "Version publique"
git branch -M main
git remote add origin https://github.com/TON-PSEUDO/scp-foundation.git
git push -u origin main
```
Au premier `push`, une fenêtre d'authentification GitHub s'ouvre. En cas de refus, crée un **Personal Access Token** (Settings → Developer settings) et utilise-le comme mot de passe.

## Mettre à jour le site
```powershell
git add .
git commit -m "Description du changement"
git push
```
Si Render est en déploiement automatique, chaque `push` sur `main` redéploie le site.

## Si un secret a été publié par erreur
1. **Reset** immédiat du secret concerné (Discord, mot de passe Supabase, clés R2).
2. Retire-le de l'historique si possible (`git filter-repo`) ou recrée le dépôt.
3. Un secret poussé est **compromis**, même dans un dépôt privé.

## Bonnes pratiques
- Messages de commit clairs, un changement logique par commit.
- Branche `dev` pour les essais, fusion dans `main` quand c'est stable.
- Ne versionne ni les médias ni la base.

## Utiliser GitHub comme wiki gratuit
- **Option 1 (recommandée)** : garder le dossier `docs/` dans le dépôt (liens relatifs `.md` prêts).
- **Option 2** : onglet **Wiki** du dépôt → copier chaque page ; dans le wiki, retirer l'extension `.md` des liens (`[Texte](03-Discord-OAuth)`).

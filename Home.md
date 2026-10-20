# Wiki — SCP Foundation (version publique)

Bienvenue ! Cette documentation couvre l'installation, la configuration, l'hébergement gratuit et l'usage quotidien du site.

## Parcours conseillé

1. **Tester en local** : [Installation](01-Installation-locale.md) → [Configuration](02-Configuration.md) → [Discord](03-Discord-OAuth.md)
2. **Mettre en ligne** : [GitHub](04-GitHub.md) → [Base de données](06-Base-de-donnees.md) → [Render](05-Render.md)
3. **Publier** : [Rédiger un article](08-Rediger.md) → [Médias](07-Medias.md)
4. **Faire durer** : [Sécurité](10-Securite.md) → [Maintenance](14-Maintenance.md)

## Vue d'ensemble de l'architecture

```
Visiteur ──► Render (Flask + Gunicorn) ──► Supabase (PostgreSQL : textes, métadonnées)
                 │
                 └──► Médias : disque Render  OU  Cloudflare R2 / S3
Éditeur  ──► Discord OAuth2 (identification) ──► liste blanche ADMIN_DISCORD_IDS
```

## Coûts (à vérifier sur les sites officiels, ils évoluent)

| Brique | Option gratuite | Limites habituelles |
|---|---|---|
| Code | GitHub (dépôt privé ou public) | — |
| Hébergement | Render « Free » | mise en veille après inactivité, démarrage lent, pas de disque |
| Base | Supabase « Free » | projet pouvant être mis en pause après inactivité, stockage limité |
| Médias | Cloudflare R2 (offre gratuite) | quota gratuit limité |
| Identification | Discord OAuth2 | gratuit |

Besoin d'aide ? Va directement à [Dépannage / FAQ](13-Depannage.md).

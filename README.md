# Coffee Cat — Site Privacy / Support

Ce dossier contient les pages publiques pour la fiche App Store de Coffee Cat (politique de confidentialité, support).

## Déploiement (5 min)

### Option 1 — Repo dédié `coffee-cat-privacy`

```bash
# Créer un nouveau repo public sur GitHub.com (web UI)
# Nom suggéré : coffee-cat-privacy

# Sur ton Mac :
cd /Users/mouloudi/Developer/CoffeeCat/docs
git init
git add .
git commit -m "Initial: privacy + support pages"
git branch -M main
git remote add origin https://github.com/makiawf968/coffee-cat-privacy.git
git push -u origin main

# Sur GitHub.com → Settings → Pages :
# - Source: Deploy from branch
# - Branch: main / root
# Sauvegarder. URL générée : https://makiawf968.github.io/coffee-cat-privacy/
```

### Option 2 — Sous-dossier `docs/` du repo Coffee Cat

Si tu mets le projet Coffee Cat sur un repo public séparé :

```bash
# Sur GitHub.com → Settings → Pages :
# - Source: Deploy from branch
# - Branch: main / docs
# URL : https://makiawf968.github.io/coffee-cat/
```

## URLs à mettre dans App Store Connect

Une fois GitHub Pages activé (~1 min de propagation après le push) :

| Champ ASC | URL |
|---|---|
| **Confidentialité de l'app → URL Politique de confidentialité** | `https://makiawf968.github.io/coffee-cat-privacy/privacy.html` |
| **Version 1.0 → URL de l'assistance** | `https://makiawf968.github.io/coffee-cat-privacy/support.html` |
| **Version 1.0 → URL marketing** (optionnel) | `https://makiawf968.github.io/coffee-cat-privacy/` |

## Fichiers

- `index.html` — Landing page avec liens vers privacy/support/App Store
- `privacy.html` — Politique de confidentialité (FR + EN)
- `support.html` — FAQ + contact email
- `README.md` — ce fichier

## Personnalisation

- **Couleurs** : palette café (`#2d1b14`, `#4a2c1f`, `#f5e6d3`). Tu peux changer dans le `<style>` de chaque fichier.
- **Email contact** : actuellement `akm06@hotmail.fr`. Modifie dans `privacy.html` et `support.html` si tu veux un email dédié `support@coffeecat.app` plus tard.
- **App Store URL** : `https://apps.apple.com/app/id6764439506` (déjà avec ton vrai App ID).

## Vérification post-déploiement

1. Visite `https://makiawf968.github.io/coffee-cat-privacy/` → doit afficher la landing
2. Click "Politique de confidentialité" → doit afficher privacy.html
3. Click "Support" → doit afficher support.html
4. Tester sur mobile : ouvre l'URL sur ton iPhone, vérifie que c'est responsive

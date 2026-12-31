# Explorateur d’archives — étude de cas GEDCOM

**🌐 Déploiement Vercel :** _en attente d’une URL de production vérifiée_.

**📂 GitHub :** https://github.com/lina-techno/genealogy-study-case-file-explorer

![Documentation française](https://img.shields.io/badge/Documentation-Fran%C3%A7ais-275f90) ![Stack](https://img.shields.io/badge/Stack-Web-444) ![Vercel](https://img.shields.io/badge/Vercel-%C3%A0%20configurer-lightgrey)

---

## À propos du projet

Explorateur d’archives familiales et inspecteur de fichiers GEDCOM permettant de naviguer dans une arborescence, de consulter les relations et de comparer des documents historiques.

## Fonctionnalités

- Navigation dans les dossiers de l’archive
- Inspection des structures GEDCOM 5.5.1
- Recherche et comparaison de fichiers
- Visionneuse de médias avec zoom

## Stack technique

HTML5 · CSS3 · JavaScript ES6+ · GEDCOM 5.5.1 · index de données local

## Architecture

`index.html · archive_explorer_data.js · dossiers d’archives`

## Démarrer localement

```bash
python -m http.server 8000
```

Puis ouvrir http://localhost:8000. Pour installer la PWA, utiliser localhost ou HTTPS.

## Déploiement Vercel

1. Ajouter le **code source de l’archive** à la racine de ce dépôt.
2. Installer l’intégration GitHub dans l’équipe Vercel **lina** ; sans cette liaison, Vercel refuse l’import automatique de ce dépôt.
3. Importer le dépôt sur Vercel, avec la branche de production `main` et la racine `./`.
4. Sélectionner « Other » sans commande de build et conserver `vercel.json` pour les en-têtes HTTP.
5. Valider les fonctionnalités et remplacer l’indication en tête de ce README par **l’URL Vercel réellement déployée**.

## Qualité et sécurité

- Versionner les sources, mais jamais les secrets ou les dépendances installées.
- Utiliser les fichiers `.gitignore`, `.editorconfig` et les vérifications de syntaxe.
- Conserver les licences et attributions des ressources tierces.
- ⚠️ Avant publication, vérifier droits sur les photographies et les éventuelles données personnelles de personnes vivantes. L’index JavaScript lui-même embarque des données généalogiques.

## Statut de livraison

La documentation et la configuration Git sont préparées. **La copie intégrale des fichiers de l’archive et son déploiement ne sont pas encore confirmés sur ce dépôt.**

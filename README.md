# Explorateur d’archives et inspecteur GEDCOM

**🌐 Démonstration Vercel :** [https://genealogy-study-case-file-explorer-lina-a760.vercel.app](https://genealogy-study-case-file-explorer-lina-a760.vercel.app)

**📂 Code source GitHub :** https://github.com/lina-techno/genealogy-study-case-file-explorer

![Documentation](https://img.shields.io/badge/documentation-fran%C3%A7ais-26507c) ![Déploiement](https://img.shields.io/badge/Vercel-production-brightgreen)

---

## Démonstration publique

Cette version utilise exclusivement des exemples GEDCOM fictifs. Les fichiers et images d’archives réels ont été retirés avant publication.

## Présentation

Interface de consultation d’un lot d’archives familiales : navigation dans les dossiers, lecture et comparaison de fichiers GEDCOM, exploration des métadonnées et visionneuse d’images. L’outil exploite des données préindexées et fonctionne sans serveur applicatif.

## Fonctionnalités

- Navigation dans une arborescence d’archives.
- Recherche dans les noms de fichiers et les documents préindexés.
- Inspecteur de fichiers GEDCOM 5.5.1 et de leurs relations.
- Comparaison d’archives avant/après transformation.
- Visionneuse d’images avec zoom et navigation.
- Données embarquées dans `archive_explorer_data.js`.

## Stack technique

**HTML5 · CSS3 · JavaScript ES6+ · GEDCOM 5.5.1 · JSON embarqué**

Le projet conserve une architecture légère et indépendante ; aucune migration de framework n’a été introduite inutilement.

## Structure du projet

```text
explorateur-archives/
├── index.html                   # Explorateur et visionneuse
├── archive_explorer_data.js     # Index et contenu des archives
├── كيفاش كانو/                  # Archives sources
├── كيفاش رديتهم/                # Archives transformées
├── vercel.json                  # En-têtes de sécurité
└── README.md
```

## Installation locale

```bash
python -m http.server 8000
```

Ouvrir **http://localhost:8000** dans un navigateur moderne. Le mode PWA nécessite HTTPS en production ou localhost en développement.

## Déploiement sur Vercel

1. Publier les fichiers à la racine du dépôt GitHub correspondant, sans les fichiers ignorés.
2. Dans Vercel, installer **l’intégration GitHub** pour le compte ou l’organisation qui détient le dépôt. Cette intégration n’était pas encore installée dans l’équipe vérifiée.
3. Importer le dépôt, sélectionner la branche `main` et conserver le répertoire racine `./`.
4. Pour le projet statique, utiliser le préréglage « Other » (aucune commande de build, aucun répertoire de sortie).
5. Déployer puis **remplacer la ligne « Démonstration Vercel » tout en haut** par l’URL de production réellement retournée par Vercel. Ne pas présenter une adresse théorique comme une application active.
6. Vérifier la page d’accueil, les principaux parcours, les ressources statiques et les journaux de déploiement.

Une fois la liaison GitHub ↔ Vercel établie, les changements poussés sur `main` peuvent déclencher automatiquement un nouveau déploiement.

## Qualité et maintenance

- Éditer la configuration locale dans des variables d’environnement non versionnées ; ne jamais publier de clés, jetons ni mots de passe.
- `.gitignore` exclut les secrets, dépendances, caches et sorties de build, tout en conservant les sources et les ressources essentielles.
- `.editorconfig` et `.gitattributes` harmonisent les fins de ligne et l’indentation.
- Les vérifications JavaScript disponibles utilisent `node --check` ; les projets Node peuvent être testés avec `npm test`.
- Les fichiers de licence et les crédits liés aux ressources tierces doivent être conservés.

## Confidentialité et droits sur les archives

**Attention :** ce projet contient des noms, données généalogiques, détails biographiques et médias d’archives. Avant de rendre le dépôt ou le déploiement publics, vérifier la base légale de publication, les personnes éventuellement vivantes, les sources photographiques et les droits de diffusion. Le fichier `archive_explorer_data.js` intègre lui-même du contenu documentaire : exclure simplement les dossiers GEDCOM ne suffit pas à anonymiser l’application. Une version publique doit être préparée à partir de données autorisées ou anonymisées.

## Licence et contributions

Consultez le fichier `LICENSE` lorsqu’il est présent. Les images, typographies, données historiques et bibliothèques externes peuvent disposer de droits distincts. Les contributions doivent préserver les fonctionnalités existantes et accompagner toute correction d’une vérification reproductible.

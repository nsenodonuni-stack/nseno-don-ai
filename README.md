# Don Uni — Intégration IA & automatisation des systèmes

Portfolio professionnel trilingue français, anglais et russe.

**Site principal :** https://nsenodonuni-stack.github.io/nseno-don-ai/

## Architecture indépendante

- Source de référence : `main/index.html` dans ce dépôt.
- HTML, CSS et JavaScript autonomes, sans dépendance de construction ni API d'IA.
- GitHub Pages publie automatiquement les changements de `main`.
- La version ChatGPT Sites est une copie secondaire, non nécessaire au fonctionnement du portfolio.
- Le contact prépare un message dans le logiciel de messagerie du visiteur ; le site ne transmet ni ne stocke le formulaire dans une base de données.

## Modifier et vérifier

1. Cloner le dépôt ou télécharger son ZIP depuis GitHub.
2. Ouvrir `index.html` avec VS Code. Modifier les textes en français et les traductions correspondantes dans les trois dictionnaires.
3. Ouvrir le fichier dans un navigateur local (ou `python -m http.server 8000` puis `http://localhost:8000`).
4. Tester FR / EN / RU, la navigation mobile et le formulaire sans envoyer de message de test.
5. Commiter et pousser vers `main` ; vérifier le résultat de **Pages build and deployment** dans Actions.

## Restauration ou migration

- Conserver une copie ZIP locale datée, idéalement aussi sur un stockage indépendant.
- Pour revenir à un état connu, identifier le commit fonctionnel dans l'historique Git, restaurer le fichier et publier un nouveau commit (ne pas écraser l'historique).
- Pour changer d'hébergeur, publier le même `index.html` sur un hébergement de fichiers statiques. Aucun compte ChatGPT ou abonnement Codex n'est nécessaire pour faire fonctionner le HTML.
- Si un domaine personnel est acquis ultérieurement, le relier à l'hébergeur, activer HTTPS et actualiser les URL canoniques. Ne pas acheter de domaine avant d'avoir vérifié les frais de renouvellement.

## Sécurité

Ne jamais intégrer de clé API, mot de passe, données de pharmacie ou de patient au dépôt public. Protéger les comptes GitHub et du registraire par authentification à deux facteurs. ISP est un projet distinct ; une future application avec données privées, comptes clients ou transactions nécessite une infrastructure dédiée adaptée, hors du portfolio statique.

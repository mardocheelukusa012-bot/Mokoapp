MOKOAPP — PROJET ANDROID

Ce projet est une première version Android (WebView) qui ouvre le site MokoApp :
https://splendid-lokum-c38d75.netlify.app/

IMPORTANT :
- Ce projet n'intègre pas encore AdMob.
- Il ne contient pas encore de comptes utilisateurs ni de serveur/base de données.
- Le fichier APK de débogage généré par GitHub Actions sert aux essais. Il n'est pas prêt pour une publication Google Play.
- Pour publier sur Google Play, il faudra préparer une version AAB signée, remplir la fiche Play Console et respecter les règles applicables aux développeurs.

COMPILATION SANS ORDINATEUR (avec un téléphone) :
1. Crée ou connecte-toi à un compte GitHub dans le navigateur du téléphone.
2. Crée un nouveau dépôt (repository) nommé MokoApp.
3. Décompresse ce ZIP sur le téléphone puis téléverse TOUS les fichiers et dossiers du projet dans le dépôt, en conservant les chemins.
4. Dans le dépôt GitHub, ouvre l'onglet Actions.
5. Sélectionne « Build MokoApp Android », puis « Run workflow ».
6. Attends que le travail se termine avec une coche verte.
7. Ouvre l'exécution terminée, descends à Artifacts et télécharge « MokoApp-debug-APK ».
8. Décompresse l'archive téléchargée pour obtenir app-debug.apk. Android peut demander d'autoriser l'installation depuis le navigateur ou le gestionnaire de fichiers.

Le workflow utilise GitHub Actions pour compiler dans le cloud : aucun ordinateur ni Android Studio n'est nécessaire.

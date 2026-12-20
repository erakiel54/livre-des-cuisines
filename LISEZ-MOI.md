# Livre des cuisines — application Android

93 repas, 27 recettes détaillées, menu de la semaine, liste de courses regroupée, photos de plats, synchronisation Google Drive pour 3 personnes.

## Option A (recommandée) : installer comme application depuis Chrome
1. Créez un dépôt GitHub (privé ou public), envoyez-y tout ce dossier, branche `main`.
2. Dépôt > Settings > Pages > Source : **GitHub Actions**. Attendez ~1 min : une adresse https://… apparaît.
3. Sur chaque téléphone Android, ouvrez cette adresse dans Chrome > menu ⋮ > **Installer l'application**. Chrome fabrique une vraie app (icône, plein écran, hors-ligne).

## Option B : fichier APK
Dépôt GitHub > onglet Actions > **Construire l'APK** > Run workflow. Récupérez `app-debug.apk` dans les artefacts, puis installez-le (autoriser les sources inconnues).
⚠️ Google bloque la connexion à Drive dans une WebView d'APK : pour la synchronisation, utilisez l'option A.

## Activer la synchronisation Google Drive (une seule fois)
1. https://console.cloud.google.com > nouveau projet > « API et services » > activer **Google Drive API**.
2. « Écran de consentement OAuth » : type Externe, mode **Test**, ajoutez les 3 adresses Gmail du foyer comme utilisateurs test.
3. « Identifiants » > Créer > **ID client OAuth** > Application Web. Origines JavaScript autorisées : l'adresse https de l'option A (sans chemin final).
4. Dans l'app : ☁️ > collez l'ID client > Synchroniser.
5. La 1re personne crée le fichier `livre-des-cuisines.json` dans son Drive ; elle le partage (éditeur) avec les 2 autres, qui font les étapes 4 puis Synchroniser.

La dernière modification gagne. Reconnexion Google demandée environ toutes les heures (bouton ☁️).
Photos : cherchées automatiquement sur Wikipédia ; pour une photo précise, collez un lien dans « Modifier ».

<p align="center">
  <b>Français</b> &nbsp;|&nbsp; <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="images/banniere.png" alt="Spotlite, un client Spotify léger pour Windows">
</p>

<p align="center">
  <a href="https://github.com/Themodeur10/Spotlite-releases/releases/latest/download/Spotlite-Setup.exe"><b>Télécharger pour Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#connecter-son-compte">Connecter son compte</a>
  &nbsp;·&nbsp;
  <a href="#en-cas-de-problème">En cas de problème</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Themodeur10/Spotlite-releases/releases">Toutes les versions</a>
</p>

Spotlite est une application Spotify légère pour Windows, avec votre bibliothèque, vos playlists, la recherche, les artistes et les podcasts.

- **Lecture dans l'application** ou sur un autre appareil Spotify Connect
- **Touches multimédia** du clavier et du casque, même quand la fenêtre est réduite
- **Aléatoire intelligent**, qui glisse des découvertes dans vos playlists
- **Paroles synchronisées** et accès aux clips
- **Six langues** : français, anglais, espagnol, allemand, italien et portugais
- **Mises à jour automatiques**

| Accueil | Page d'artiste |
|---|---|
| ![Accueil avec les écoutes récentes](images/accueil.png) | ![Page d'un artiste avec ses titres populaires](images/artiste.png) |
| **Recherche** | **Paroles** |
| ![Résultats de recherche](images/recherche.png) | ![Paroles qui défilent avec la musique](images/paroles.png) |

<sub>Captures réalisées avec des artistes et des titres fictifs.</sub>

## Connecter son compte

> [!IMPORTANT]
> Spotlite utilise un accès développeur Spotify, réservé aux comptes que son propriétaire a ajoutés. Il faut aussi un PC Windows et un compte **Spotify Premium**.

### 1. Faire ajouter son compte

Donnez à la personne qui vous a proposé Spotlite, en message privé, votre nom et l'adresse e-mail de votre compte Spotify. Vous trouverez cette adresse sur [la page de votre compte](https://www.spotify.com/account/).

L'adresse doit être **exactement** la même. Sinon, la connexion semble réussir, mais Spotify refuse ensuite les demandes.

### 2. Installer Spotlite

[Téléchargez l'installateur](https://github.com/Themodeur10/Spotlite-releases/releases/latest/download/Spotlite-Setup.exe), puis lancez `Spotlite-Setup.exe`.

### 3. Se connecter

<img src="images/connexion.png" alt="Écran de connexion avec le bouton Continuer avec Spotify" width="480">

1. Ouvrez Spotlite et cliquez sur **Continuer avec Spotify**.
2. Dans le navigateur, connectez-vous à Spotify et acceptez l'accès.
3. Quand la page affiche « C'est bon, vous pouvez revenir dans Spotlite », c'est terminé.

Spotlite retient ensuite votre connexion.

<details>
<summary><b>Pour le propriétaire : ajouter un compte dans l'accès développeur</b></summary>

<br>

1. Ouvrez le [tableau de bord Spotify](https://developer.spotify.com/dashboard) et choisissez l'application.
2. Ouvrez l'onglet **User Management**.
3. Entrez le nom complet de la personne et l'adresse e-mail de son compte Spotify.
4. Cliquez sur **Add user**.

Spotify permet d'ajouter [cinq personnes](https://developer.spotify.com/personal/documentation/web-api/concepts/user-management) en plus du propriétaire. Retirer quelqu'un libère une place.

</details>

## En cas de problème

| Message ou symptôme | Solution |
|---|---|
| « Refusé par Spotify (Premium, utilisateur non autorisé…) » | Vérifiez que votre compte a été ajouté avec la bonne adresse e-mail et que votre abonnement Premium est actif. |
| « Port 8898 occupé. » | Une autre connexion est peut-être en cours. Fermez Spotlite, rouvrez-le et réessayez. |
| « Délai de connexion dépassé. » | La connexion doit être terminée en trois minutes. Recommencez. |
| « Autorisation manquante… » | Déconnectez-vous depuis le menu de votre profil, puis reconnectez-vous. |
| « Spotify limite les requêtes… » | Attendez le délai indiqué. Cette limite est partagée entre tous les utilisateurs de Spotlite. |
| Pas de lecture dans Spotlite | Vérifiez que [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) est installé. |
| Windows bloque l'ouverture | Spotlite n'est pas signé. SmartScreen ou le Contrôle intelligent des applications peut donc le bloquer. |

## Raccourcis

| Touche | Action |
|---|---|
| Touches multimédia | Lecture, pause, titre suivant ou précédent |
| <kbd>Espace</kbd> | Lecture ou pause |
| <kbd>Ctrl</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | Titre précédent ou suivant |
| <kbd>Ctrl</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | Volume |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Aléatoire, puis aléatoire intelligent |
| <kbd>Ctrl</kbd> + <kbd>R</kbd> | Répétition |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> ou <kbd>L</kbd> | Rechercher |
| <kbd>Alt</kbd> + <kbd>←</kbd> / <kbd>→</kbd> ou boutons latéraux de la souris | Page précédente ou suivante |
| <kbd>F11</kbd> | Plein écran |

## Langue

Spotlite suit la langue de Windows, ou l'anglais si elle n'est pas proposée. Pour en choisir une autre, ouvrez **… > Paramètres > Langue**, ou cliquez sur la langue affichée sous l'écran de connexion.

## Mises à jour

Spotlite cherche une nouvelle version à l'ouverture, puis toutes les quatre heures. Il la télécharge et l'installe à la fermeture. Vous pouvez désactiver ces mises à jour dans **… > Paramètres**.

## Vie privée

- Vous entrez votre mot de passe sur le site de Spotify. Spotlite ne le voit jamais et garde votre session dans le gestionnaire d'identification de Windows.
- Les paroles viennent de [LRCLIB](https://lrclib.net). Le titre, l'artiste, l'album et la durée lui sont envoyés seulement quand la page des paroles est ouverte.

---

<sub>Spotlite est un projet personnel, sans lien avec Spotify AB. Police Figtree (licence OFL) et icônes Phosphor (licence MIT).</sub>

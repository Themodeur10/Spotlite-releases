<p align="center">
  <a href="README.md">Français</a> &nbsp;|&nbsp; <b>English</b>
</p>

<p align="center">
  <img src="images/banner-en.png" alt="Spotlite, a lightweight Spotify client for Windows">
</p>

<p align="center">
  <a href="https://github.com/Themodeur10/Spotlite-releases/releases/latest/download/Spotlite-Setup.exe"><b>Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#connect-your-account">Connect your account</a>
  &nbsp;·&nbsp;
  <a href="#troubleshooting">Troubleshooting</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Themodeur10/Spotlite-releases/releases">All versions</a>
</p>

Spotlite is a lightweight Spotify app for Windows, with your library, playlists, search, artists and podcasts.

- **Playback in the app** or on another Spotify Connect device
- **Media keys** on your keyboard and headset, even when the window is minimized
- **Smart shuffle**, which slips new finds into your playlists
- **Synced lyrics** and access to music videos
- **Automatic updates**

> [!NOTE]
> Spotlite's interface is in French only. This guide gives the French labels you will see, with their translation.

| Home | Artist page |
|---|---|
| ![Home page with recently played music](images/accueil.png) | ![Artist page with popular tracks](images/artiste.png) |
| **Search** | **Lyrics** |
| ![Search results](images/recherche.png) | ![Lyrics that follow the music](images/paroles.png) |

<sub>Screenshots made with fictional artists and tracks.</sub>

## Connect your account

> [!IMPORTANT]
> Spotlite uses a Spotify developer access that only works for accounts its owner has added. You also need a Windows PC and a **Spotify Premium** account.

### 1. Have your account added

Send the person who told you about Spotlite, in a private message, your name and the email address of your Spotify account. You can find this address on [your account page](https://www.spotify.com/account/).

The address must match **exactly**. Otherwise, signing in seems to work, but Spotify then refuses the requests.

### 2. Install Spotlite

[Download the installer](https://github.com/Themodeur10/Spotlite-releases/releases/latest/download/Spotlite-Setup.exe), then run `Spotlite-Setup.exe`.

### 3. Sign in

<img src="images/connexion.png" alt="Sign-in screen with the Continuer avec Spotify button" width="480">

1. Open Spotlite and click **Continuer avec Spotify** (Continue with Spotify).
2. In your browser, sign in to Spotify and accept the access request.
3. When the page says "C'est bon, vous pouvez revenir dans Spotlite" (All good, you can go back to Spotlite), you're done.

Spotlite then remembers your sign-in.

<details>
<summary><b>For the owner: add an account to the developer access</b></summary>

<br>

1. Open the [Spotify dashboard](https://developer.spotify.com/dashboard) and choose the app.
2. Open the **User Management** tab.
3. Enter the person's full name and the email address of their Spotify account.
4. Click **Add user**.

Spotify lets you add [five people](https://developer.spotify.com/personal/documentation/web-api/concepts/user-management) besides the owner. Removing someone frees up a place.

</details>

## Troubleshooting

| Message or symptom | Solution |
|---|---|
| "Refusé par Spotify (Premium, utilisateur non autorisé…)"<br>Refused by Spotify | Check that your account was added with the right email address and that your Premium subscription is active. |
| "Port 8898 occupé."<br>Port 8898 is in use | Another sign-in may be in progress. Close Spotlite, open it again and retry. |
| "Délai de connexion dépassé."<br>Sign-in timed out | You have three minutes to finish signing in. Start again. |
| "Autorisation manquante…"<br>Missing permission | Sign out from your profile menu with **Se déconnecter**, then sign in again. |
| "Spotify limite les requêtes…"<br>Spotify is limiting requests | Wait for the time shown. This limit is shared by everyone who uses Spotlite. |
| No playback in Spotlite | Check that [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) is installed. |
| Windows blocks the app | Spotlite is not signed, so SmartScreen or Smart App Control may block it. |

## Shortcuts

| Key | Action |
|---|---|
| Media keys | Play, pause, next or previous track |
| <kbd>Space</kbd> | Play or pause |
| <kbd>Ctrl</kbd> + <kbd>←</kbd> / <kbd>→</kbd> | Previous or next track |
| <kbd>Ctrl</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> | Volume |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Shuffle, then smart shuffle |
| <kbd>Ctrl</kbd> + <kbd>R</kbd> | Repeat |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> or <kbd>L</kbd> | Search |
| <kbd>Alt</kbd> + <kbd>←</kbd> / <kbd>→</kbd> or the mouse side buttons | Previous or next page |
| <kbd>F11</kbd> | Full screen |

## Updates

Spotlite looks for a new version when it opens, then every four hours. It downloads the update and installs it when you close the app. You can turn these updates off in **… > Paramètres** (Settings).

## Privacy

- You enter your password on Spotify's website. Spotlite never sees it and keeps your session in Windows Credential Manager.
- Lyrics come from [LRCLIB](https://lrclib.net). The track, artist, album and length are sent to it only when the lyrics page is open.

---

<sub>Spotlite is a personal project, not affiliated with Spotify AB. Figtree font (OFL license) and Phosphor icons (MIT license).</sub>

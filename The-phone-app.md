| Movies | A movie | A series |
|---|---|---|
| ![Movies on the phone](images/phone-movies.png) | ![A movie on the phone](images/phone-movie.png) | ![A series on the phone](images/phone-series.png) |

## Find your way

The tab bar has Movies, Series, Anime, Books and Activity. The menu button at the top
left of each tab opens all places of the app, also Discover, Requests and Settings. A
dot on it means that requests wait for you.

<img src="images/phone-menu.png" alt="The menu" width="300">

## Install

1. Open the [latest release](https://github.com/stokbaek/quartermaster-app/releases/latest) on the phone and download the APK.
2. Open the file. Android asks to allow installs from the browser: allow it.
3. A later version installs over the old one and keeps your sign-in.

## Sign in

Type the address of your Quartermaster server and tap **Next**. Then sign in with your
user and password, or with **Sign in with Plex**. The Plex button shows when the admin
turned on the Plex sign-in (**Settings → Requests**).

## Instant notifications

After the first sign-in, the app asks to show notifications. The app keeps a connection
to your server open, so a notification comes at once: a download is ready, a request is
approved, a new issue. No Firebase, no account, no extra service.

**Settings → My notifications** chooses what you get.

<img src="images/phone-notifications.png" alt="My notifications" width="300">

- Android shows a quiet "Waiting for notifications" notification while the app
  listens. Hide it: long-press it and turn off the channel "Connection to the server".
- Some phones stop apps in the background to save battery. When a notification is
  late, allow Quartermaster to run in the background (the app shows the setting).

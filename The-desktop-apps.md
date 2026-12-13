Quartermaster has an app for Windows and an app for Linux. They look and work the same
as the web app, but open in their own window and keep you signed in. You can also use
the web app in a browser: it needs no install.

## Windows

1. Download `quartermaster-<version>-windows-x64.zip` from the
   [latest release](https://github.com/stokbaek/quartermaster-app/releases/latest).
2. Extract the zip, for example to `C:\Program Files\Quartermaster` or your Documents
   folder.
3. Open `quartermaster.exe` in the folder. Right-click it and choose **Pin to Start**
   or **Send to → Desktop** for a shortcut.

The app is not signed with a code signing certificate. The first time, Windows
SmartScreen can say "Windows protected your PC": click **More info**, then **Run
anyway**.

## Linux

1. Download `quartermaster-<version>-linux-x64.tar.gz` from the
   [latest release](https://github.com/stokbaek/quartermaster-app/releases/latest).
2. Extract it:

   ```sh
   tar -xzf quartermaster-*-linux-x64.tar.gz -C ~/.local/share
   ```

3. Start `~/.local/share/quartermaster-<version>/quartermaster`.

When the app starts, it adds itself to the app menu of your desktop (the file
`~/.local/share/applications/org.stokbaek.quartermaster.desktop`). This also gives the
window its icon on Wayland desktops such as KDE Plasma and GNOME. After that, start it
from the app menu. If you move the folder, start the app once from the new folder and
the menu entry follows.

The app needs GTK 3 and libsecret. Most desktops have them. On Debian or Ubuntu:

```sh
sudo apt install libgtk-3-0 libsecret-1-0
```

The app keeps your sign-in in the keyring of your desktop (GNOME Keyring or KWallet).
Without a keyring, you sign in again each time.

## Sign in

Type the address of your Quartermaster server and tap **Next**. Then sign in with your
user and password, or with **Sign in with Plex**. The Plex button shows when the admin
turned on the Plex sign-in (**Settings → Requests**).

## A new version

Download the new version and replace the old folder. Your sign-in stays. On Linux, start
the new version once so that the menu entry points at it.
**Settings → Feedback** shows the version of your app.

## Notifications

Instant notifications are in the [phone app](The-phone-app) only. On a computer, the
**Needs you** page shows what waits for you.

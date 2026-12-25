<!-- Pictures: run `./scripts/quickstart_apple_shots.sh` (iPhone and iPad) and
     `./scripts/test.sh --quickstart` (the web page) in the main repository.
     See docs/DEVELOPING.md, "Remaking the Quick Start pictures in the wiki". -->
# Quick Start: iPhone and iPad

The iPhone and iPad app plays your recordings and live TV, and shows the
guide. Set up the server first:
[[Quick Start: the server|Quick-Start-the-server]].

1. Install [CouchElephant from the App Store](https://apps.apple.com/app/id6835290009).
    See [[The apps]].

2. Open the app. When it asks to find devices on your local network, tap
    **Allow**.

3. The app lists every CouchElephant on your home network. Tap yours.

    ![The server is listed by name](images/qs-iphone-01-found.png)

4. If sign-in is off, go to step 6.

    If sign-in is on, the app shows a six-letter code.

    ![The phone shows a code](images/qs-iphone-02-code.png)

5. On a computer, open CouchElephant in a browser. Go to **Settings,
    Devices and remote access, Devices**. Type the code and press **Approve**.

    ![The code typed on the web page](images/qs-apps-approve-01-code.png)

6. The first time, tap **Start your 30-day free trial**. Home opens.

    ![Home on the iPhone](images/qs-iphone-03-home.png)

On an iPad the steps are the same.

![The server listed on an iPad](images/qs-ipad-01-found.png)

## Scan the QR code instead

Open CouchElephant in a browser on a computer. Go to **Settings, Devices
and remote access, Devices**. Point the iPhone or iPad camera at the QR code and tap the
link. The app opens and connects.

## The list is empty

After a few seconds the app asks you to type the address. Type the address
from the server's setup page, or from **Settings, Devices and remote access, Devices**,
for example `192.168.1.20:8710`. Then tap **Connect**. You can also scan the
QR code on that page.

![Nothing found, with help to type the address](images/qs-iphone-04-nothing-found.png)

See [[Can't find the server?|Cant-find-the-server]] for why a server can stay
hidden.

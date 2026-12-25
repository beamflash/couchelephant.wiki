<!-- Pictures: run `./scripts/quickstart_apple_shots.sh` (Apple TV) and
     `./scripts/test.sh --quickstart` (the web page) in the main repository.
     See docs/DEVELOPING.md, "Remaking the Quick Start pictures in the wiki". -->
# Quick Start: Apple TV

The Apple TV app plays your recordings and live TV, and shows the guide. Set
up the server first: [[Quick Start: the server|Quick-Start-the-server]].

1. Install [CouchElephant from the App Store](https://apps.apple.com/app/id6835290009) on the Apple TV.
    See [[The apps]].

2. Open the app. It lists every CouchElephant on your home network. Pick
    yours and press the center of the remote.

    ![The server is listed by name](images/qs-tv-01-found.png)

3. If sign-in is off, go to step 5.

    If sign-in is on, the television shows a six-letter code.

    ![The television shows a code](images/qs-tv-02-code.png)

4. On a computer or phone, open CouchElephant in a browser. Go to
    **Settings, Devices and remote access, Devices**. Type the code and press **Approve**.

    ![The code typed on the web page](images/qs-apps-approve-01-code.png)

5. The first time, press **Start your 30-day free trial**. Home opens on the
    television.

    ![Home on the Apple TV](images/qs-tv-03-home.png)

## The list is empty

After a few seconds the app asks you to type the address. Type the address
from the server's setup page, or from **Settings, Devices and remote access, Devices**,
for example `192.168.1.20:8710`. Then press **Connect**.

![Nothing found, with help to type the address](images/qs-tv-04-nothing-found.png)

See [[Can't find the server?|Cant-find-the-server]] for why a server can stay
hidden.

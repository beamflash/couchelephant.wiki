# Backups and sync

Most of what CouchElephant holds is a copy. The guide and the channels come
from your guide sources and tuners (and, in a Plex house, from Plex). They
rebuild by themselves.

What you decided cannot be rebuilt:

- Passes: teams, programs, smart filters, source limits, keep rules, and
  Plex settings in a Plex house.
- The recordings you booked, and which pass booked each one.
- Channel artwork that you added.
- Settings, accounts, and notifications.

The export and the database copy do not hold your guide sources, playlists or
channel links. A scheduled backup does, when **Include the database files as well as
the export** is on (it is on at first). After a move with only an export, add
your guides and playlists again.

Open **Settings, Backup & restore**. It has three tools. Each one protects you
from a different mistake.

| Tool | It protects you when... |
| --- | --- |
| **Export and import** | You move to another computer, or want a copy by hand. |
| **Scheduled backups** | You change something and regret it. |
| **Database copy** | You lose the computer. |

A live copy is not a way to undo a mistake. It copies the mistake too. Scheduled backups
are for that.

## Export and import

Press **Download export**. Your browser downloads one zip file. Inside, the data is plain
JSON that you can read.

- **Passwords and keys are left out** unless you ask. The Plex token, the Cloudflare AUD,
  database passwords, and the keys of your notifications are credentials.
  An export may end up in an email. Tick **Include passwords and keys** to include them when you move to
  a new computer.
- A notification without its password or key still travels with its name and events. Paste
  the secret back in after you import.

To import, choose the file. CouchElephant says what is in it before it writes
anything. You have two choices:

- **Merge** (the default) writes everything in the file. It leaves everything
  else alone.
- **Replace everything (do not merge)** also removes what the file does not contain.

## Scheduled backups

Press **Add a backup job**. A job says what to keep, where to put it, how often,
and how many to keep. Each run writes one zip file. It can hold the database
files too.

- A job removes only its own old files. Two jobs can share one folder.
- **Encryption is off at first.** Type a passphrase and the zip uses AES-256. 7-Zip,
  Keka and WinRAR open it. Type `off` to remove the passphrase.
- Before it restores, CouchElephant saves a copy of what it has now, in a
  `before-restore` folder.

## Database copy (PostgreSQL, MySQL or SQLite)

Point CouchElephant at another database. It keeps that database and its own
database in step, in both directions.

| Database | What you need |
| --- | --- |
| **SQLite file** | A path the container can reach, for example a NAS share. |
| **PostgreSQL** | Host, database, user and password. |
| **MySQL or MariaDB** | Host, database, user and password. |

The local database stays the working one. The other database is a copy that is
updated when you ask, or on a timer.

If one place edits something and the other deletes it, the edit wins. Losing an
edit loses work. Losing a deletion costs one more click. If both places edit
the same thing, the later edit wins.

### Restore from the copy

Use **Restore from the copy** on a new, empty computer. This copies the data
back. It never deletes the copy you restore from. After that, normal syncing
works as usual.

## What is not backed up

- The guide. It rebuilds from its sources.
- Your recordings. They are files in the CouchElephant library folder, or in
  your Plex library in a Plex house. Back up that folder yourself.

## Move CouchElephant to a new computer

Moving the data folder intact keeps your passes, scheduled recordings, settings,
guide sources, accounts, channel logos, and server TLS key (`tls/`). Because the
install ID and TLS key move with it, **paired Apple TV, iPhone, and iPad apps
keep working without re-pairing** (unless the app connected to a typed IP
address that changed).

Where the data folder lives:

- **Docker and Unraid:** the `/data` volume (for example
  `/opt/couchelephant/data` or `/mnt/user/appdata/couchelephant`).
- **Linux package:** `/var/lib/couchelephant` (or
  `~/.local/share/couchelephant` if run manually from a tarball).
- **macOS:** `~/Library/Application Support/CouchElephant`.
- **Windows:** `C:\ProgramData\CouchElephant`.

Steps to migrate:

1. **Stop the old server** completely so SQLite (`couchelephant.db` and
   `auth.db`) flushes cleanly and nothing writes mid-copy.
2. **Copy the data folder** to the new computer, including `couchelephant.db`,
   `auth.db`, `logos/`, and `tls/`.
3. **Copy your recordings folder** (`/recordings`, or the CouchElephant
   `library/` folder) if you keep finished recordings locally in CouchElephant.
4. **Install and start CouchElephant** on the new computer pointed at the
   copied data and recordings folders. Keep the old server stopped so two
   servers do not record the same passes.
5. **Check paths and sources** in the web UI:
   - If the computer's OS or folder paths changed (for example Windows to
     Linux/Docker), verify your library folder and any Plex library folders under
     **Settings, Recording, Storage** and **Settings, Recording, Plex**.
   - Open **Settings, Channel sources, Tuners** to confirm your HDHomeRun tuners and M3U
     playlists are reachable.
   - If you use **Allow access from outside your home network**, update your router port forwards
     (`8710` and `443`) or reverse proxy to point to the new computer.

If you set up a fresh server from an **Export** zip instead of copying the data
folder, re-add your guide sources and playlists (if you did not restore a full
scheduled backup with the database), and forget the server in each Apple app and pair
again at home so the app learns the new server key.

## The guide sync

Each guide source refreshes on its own schedule. An XMLTV guide refreshes
every 12 hours by default, and a playlist every 24. In a Plex house, the Plex guide refreshes every 60
minutes by default; change the time in **Settings, Guide** (**Update the guide every**, from 5 to 1440 minutes). The sync icon in the
header runs one now. Its tooltip shows the last result.

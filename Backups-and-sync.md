# Backups and sync

Most of what CouchElephant holds is a copy. The guide and the channels come
from your guide sources and tuners (and, in a Plex house, from Plex). They
rebuild by themselves.

What you decided cannot be rebuilt:

- Passes: teams, programmes, smart filters, source limits, keep rules, and
  Plex settings in a Plex house.
- The recordings you booked, and which pass booked each one.
- Channel artwork that you added.
- Settings, accounts, and alert destinations.

The export and the database copy do not hold your guide sources, playlists or
channel links. A snapshot does, when **Include the database files as well as
the export** is on (it is on at first). After a move with only an export, add
your guides and playlists again.

Open **Settings, Backup & restore**. It has three tools. Each one protects you
from a different mistake.

| Tool | It protects you when... |
| --- | --- |
| **Export and import** | You move to another computer, or want a copy by hand. |
| **Snapshots** | You change something and regret it. |
| **Database** (backing store) | You lose the computer. |

A live copy is not a way to undo a mistake. It copies the mistake too. Snapshots
are for that.

## Export and import

Press **Download export**. Your browser downloads one zip file. Inside, the data is plain
JSON that you can read.

- **Secrets are left out** unless you ask. The Plex token, the Cloudflare AUD,
  database passwords, and the keys of your alert destinations are credentials.
  An export may end up in an email. Tick the box to include them when you move to
  a new computer.
- A destination without its secret still travels with its name and events. Paste
  the secret back in after you import.

To import, choose the file. CouchElephant says what is in it before it writes
anything. You have two choices:

- **Merge** (the default) writes everything in the file. It leaves everything
  else alone.
- **Replace** also removes what the file does not contain.

## Snapshots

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

Use **Restore from the store** on a new, empty computer. This copies the data
back. It never deletes the copy you restore from. After that, normal syncing
works as usual.

## What is not backed up

- The guide. It rebuilds from its sources.
- Your recordings. They are files in the CouchElephant library folder, or in
  your Plex library in a Plex house. Back up that folder yourself.

## The guide sync

Each guide source refreshes on its own schedule. An XMLTV guide refreshes
every 12 hours by default, and a playlist every 24. In a Plex house, the Plex guide refreshes every 60
minutes by default; change the time in **Settings, Plex, Guide** (**Sync interval**, from 5 to 1440 minutes). The sync icon in the
header runs one now. Its tooltip shows the last result.

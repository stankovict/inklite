# Inkipite

[![Testovi](https://github.com/stankovict/inkipite/actions/workflows/testovi.yml/badge.svg)](https://github.com/stankovict/inkipite/actions/workflows/testovi.yml)

**A private, offline worldbuilding codex styled like an illuminated manuscript.**

> Inkipite was called **InkLite** up to version 1.2. On its first start it moves your books from `~/inklite` to `~/inkipite` by itself, and books exported from InkLite can still be imported.

Inkipite keeps the worlds you write about (characters, places, peoples, lore, maps and history) in books that live on your own computer. There are no accounts, no cloud and no telemetry. It runs as a small local server and opens in a window of its own.

> The interface is available in **Serbian** and **English** (switch at the bottom of the main menu). Only the app's own words are translated; what you write stays exactly as you wrote it.

![Opening a book, following a link in the text and searching it](docs/demo.gif)

## Features

- **Several books, one world each.** Each book has a leather cover, or your own cover image, and opens with a short animation, like a real book. The library opens on the book you were last in.
- **Entries in chapters:** characters, peoples and species, places, orders and kingdoms, lore and objects. Each entry has a subtitle, free-form facts and a long text that opens with an illuminated initial. An entry can change its kind later and moves to the matching chapter.
- **Finding your way in a chapter:** filter by name, sort by name or by last change (remembered per chapter), and in mixed chapters show one kind only.
- **Links in the text.** Write `[[Kael]]` or `[[Kael|the card thief]]` in a text and it becomes a link to that entry. After `[[` the names of the book's entries are suggested as you type, so a link is never misspelt. A name two entries share is told apart by its kind, `[[Frostvale (place)]]`, and a name with no entry yet is marked, so it is easy to spot. Links work in entries, in the book's introduction and in the chronicle's events. Resting the pointer on a link (or reaching it with Tab) shows a slip with the entry's portrait, subtitle and first lines, so you can recall who someone is without leaving the page.
- **Mentioned in.** Each entry lists the other entries, the events and the introduction that link to it, each with the words around the link, so the links can be followed backwards.
- **Portraits** for characters and **image galleries** with captions for every entry. A portrait is fitted into its arch by moving and zooming; the whole picture it was cut from is kept, so it can be fitted again later, even wider. Large pictures are made smaller before they are saved, so a book does not grow by megabytes for each photo.
- **Relationships** between entries, with a separate wording for each direction (parent / child), or shown in one direction only.
- **Web of characters.** The characters and their ties drawn on a loose sheet, opened from the top of any page in a book: around one character, or the whole book. Click a character to bring it to the middle and double-click to open its page. In the whole-book view, drag characters where you want them; those places are kept in the book, so backups and exported books carry them too.
- **World map.** Upload a map you drew. It blends into the page, and you can pin markers on it that link to places. Click it to open it large and clear, and zoom in with the wheel.
- **Chronicle.** A list of eras and events, including eras that count backwards, with links to everyone and everything involved.
- **Timeline.** The chronicle as one strip: the eras as soft bands, the events as small red medallions in order. Open it from the chronicle; click an event to find it there.
- **Margin notes** on every entry and on the book's first page, and all of them gathered in one chapter, **Beleške sa margina** (margin notes), listed the way the book is read.
- **Nedoumice** (loose threads). A chapter that reads the whole book and lists what does not add up or still waits for a decision: names in `[[ ]]` with no entry, events before a character's birth or after their death, entries connected to nothing, places missing from the map and events without an era. Nothing is changed by itself; the contents show how many there are.
- **Nothing typed is lost.** Text in an entry, the introduction or an event is kept as you type; if the window or the computer goes down, it comes back the next time, and leaving a page with unsaved text asks first.
- **A book all the way through.** Questions, open lists and hover notes appear on the app's own parchment, not in the browser's grey boxes, and the pointer is a quill, with the margin hand on what can be clicked.
- **Search** across a whole book (the magnifier at the top, or Ctrl+K). It covers names, texts, facts and events and ignores diacritics (`djordje` finds "Đorđe").
- **PDF export.** The whole book is laid out on A4 pages, with cover, contents, map, entries and chronicle, and ends with a colophon, like a manuscript.
- **Optional password.** Set one under **lozinka** (password) in the main menu and no book, picture or copy opens without it; after half an hour without use the books lock again, and whatever was open waits under the lock screen. Without a password everything works as before.
- **Backups.** One zip with the database and all images, made on demand or automatically once a day, and **restored from the main menu**: pick a saved copy or load one from disk. The current state is copied first, so a restore can be undone.
- **Export and import of one book.** A single file with everything in the book, to share a world or move it to another library: texts and facts, portraits with the whole pictures they were cut from, galleries, links, map and its marks, chronicle, margin notes with the day they were written, and the layout of the web of characters. An import always becomes a new book.

| | |
|---|---|
| ![Library with the closed book](docs/screenshots/library.jpg) | ![A character's page](docs/screenshots/entry.jpg) |
| ![A chapter with its filter and order](docs/screenshots/chapter.jpg) | ![The chronicle](docs/screenshots/chronicle.jpg) |
| ![The open book: introduction, contents and the world map](docs/screenshots/book.jpg) | ![PDF export preview](docs/screenshots/pdf.jpg) |
| ![The web of characters in the whole book](docs/screenshots/web.jpg) | ![The timeline of the chronicle](docs/screenshots/timeline.jpg) |

## Getting started

### Requirements for building from source

- **JDK 21 or newer** (for example [Eclipse Temurin](https://adoptium.net)); the exact version is `java.version` in `backend/pom.xml`
- **Node.js** (current LTS)
- **Git**
- Chromium or Google Chrome to see Inkipite in its own window while developing (Firefox works too, in a tab)

### Installers (to use Inkipite)

The easiest way. Java comes inside, so nothing else is needed. Take the file for your system from [Releases](https://github.com/stankovict/inkipite/releases):

- **Windows:** `Inkipite-<version>.msi`. Double-click it; no administrator is needed. Inkipite appears in the Start menu and on the desktop, with **Ugasi Inkipite** (stop Inkipite) in the Start menu.
- **Fedora:** `inkipite-<version>-1.x86_64.rpm`, installed with `sudo dnf install ./inkipite-*.rpm`.
- **Ubuntu 24.04+ / Debian 13+:** `inkipite_<version>_amd64.deb`, installed with `sudo apt install ./inkipite_*.deb`.

Inkipite opens in a window of its own, through Edge or Chrome on Windows and Chromium, Chrome, Brave or Edge on Linux when one is installed (otherwise in an ordinary browser tab). Closing the window stops Inkipite. On Linux, right-clicking the icon also offers **Ugasi Inkipite**.

To update, stop Inkipite and install the newer file the same way. Your books stay where they are; removing Inkipite does not remove them either.

The installers are not signed, so Windows may say *Windows protected your PC*: choose *More info*, then *Run anyway*.

### Ready-made packages without Java (zip and tar.gz)

For computers that already have Java. You need **Java 21 or newer** ([Eclipse Temurin](https://adoptium.net), or `openjdk` 21+ from your Linux package manager). Nothing is built on your computer.

- **Windows:** unzip `Inkipite-windows-<version>.zip` and double-click **Instaliraj Inkipite.cmd** (install Inkipite). It adds **Inkipite** to the desktop and the Start menu, together with **Ugasi Inkipite** (stop Inkipite).
- **Linux:** unpack `Inkipite-linux-<version>.tar.gz` and run `./install-app.sh` in that folder. It adds **Inkipite** to your application menu; right-clicking the icon also offers **Ugasi Inkipite**.

To update, install the newer package the same way. Your books stay where they are.

### Building from source (to develop Inkipite)

This needs the full requirements above.

**Linux:**

```bash
git clone https://github.com/stankovict/inkipite.git
cd inkipite
(cd frontend && npm install)
./scripts/install.sh
```

The installer builds a single jar, copies it to `~/inkipite/app` and adds **Inkipite** to your application menu. Run `install.sh` again to update after pulling changes.

The launcher opens Inkipite in a window of its own (no tabs, no address bar) through Chromium, Google Chrome, Brave or Edge, with a separate browser profile in `~/inkipite/window`, so it never mixes with your everyday browser. Closing that window stops Inkipite too. Without any of them, it opens a Firefox tab, or the default browser. To pick another browser, set `INKIPITE_BROWSER`, for example `INKIPITE_BROWSER=firefox ~/inkipite/app/inkipite.sh`. On Windows the window opens through Edge, or Chrome when Edge is missing.

**Windows:** clone the repository and double-click `scripts\windows\install.cmd`. It builds the app and installs it the same way as the package.

**Making the packages:** after `./scripts/install.sh`, run `./scripts/package.sh`. It puts the zip and tar.gz packages in `dist/`, made from the jar that install built.

**Making the installers:** `./packaging/build-installer.sh rpm` (or `deb`, or `app-image` for a folder to try without installing) makes one for the system it runs on, with a small Java made by `jlink` inside. On Fedora it needs `sudo dnf install java-21-openjdk-jmods rpm-build`. Before packing, it starts the app once with that Java on port 18765, in a temporary folder, so a missing Java module shows up there and not on someone's computer.

**Releases:** pushing a tag (`git tag v1.0.1 && git push origin v1.0.1`) starts `.github/workflows/release.yml`. It builds the jar, the zip and tar.gz packages, the rpm (on Fedora), the deb and the msi (on Windows), and attaches them all to a draft release for that tag, to check and publish. The same workflow can be started by hand from the Actions tab to try everything without publishing; the files then stay under that run.

## Using Inkipite

### Where your data lives

Everything is kept in an `inkipite` folder in your home directory (`~/inkipite` on Linux, `C:\Users\<you>\inkipite` on Windows):

| Folder | Contents |
|---|---|
| `data/` | the database (H2, one file) |
| `media/` | covers, portraits, gallery images and maps |
| `backups/` | backup zips: the 10 newest, plus the newest of each of the last 8 weeks |
| `logs/` | server log (set aside and zipped at 5 MB, old pieces removed after 7 days) |
| `app/` | the application installed from a zip or tar.gz package (the installers put it in `/opt/inkipite` or `%LOCALAPPDATA%\Inkipite` instead) |
| `window/` | the browser profile of the Inkipite window |

Each computer has its own library. To move your books to another computer, make a backup on one and restore it on the other.

### Privacy

The server listens only on `127.0.0.1:8765`. Other devices on your network cannot reach it, and Inkipite never connects to the internet.

The optional password keeps the books closed to anyone who opens Inkipite on your computer. It does not encrypt the files in `~/inkipite`; for that, use the disk encryption of your system (offered when installing Fedora, BitLocker on Windows). Only a hash of the password is kept, in the file `~/inkipite/lozinka`. If you forget the password, close Inkipite, delete that file and start it again.

### PDF export

Inside a book, click the page icon at the top (**izvoz u PDF**, export to PDF), then **sačuvaj kao PDF** (save as PDF) and pick *Save to PDF* (*Save as PDF* in Chrome and Edge) in the print dialog. If the page colour is missing or the pages have white edges, open the print dialog's extra settings, set margins to *None* and enable *Print backgrounds* (*Background graphics* in Chrome and Edge).

### Backups and restoring

A backup is made from **kopije** (copies) at the bottom of the main menu, and automatically at start-up when the last one is older than a day. Each backup is a zip containing `database.zip`, `database.sql` and a `media/` folder. `database.zip` is the quickest way back. `database.sql` holds the same data as plain SQL, for the case where a newer version of Inkipite can no longer open an older database file (see below).

To restore, open **kopije** (copies) at the bottom of the main menu, choose **Vrati iz kopije** (restore from a copy) and pick a saved copy, or load one from disk. Inkipite first makes a copy of the current state, so the restore itself can be undone. It reads `database.sql`, so a copy made by an older version works too. If a restore fails, the state from before is put back; if it stops half way, Inkipite says which copy holds the state from before and chooses it, ready to restore. Restore only copies you made yourself: a copy is checked before it runs (see *How it's built*), and anything Inkipite would not have written into one is refused.

The manual steps below are only for the case where Inkipite itself no longer starts. To restore by hand on Linux (with the rpm or deb installer, stop Inkipite with `/opt/inkipite/bin/Inkipite --stop` instead, and its jar is `/opt/inkipite/lib/app/inkipite.jar`):

```bash
~/inkipite/app/inkipite-stop.sh
mkdir -p /tmp/inkipite-restore && cd /tmp/inkipite-restore
unzip ~/inkipite/backups/<backup>.zip
mv ~/inkipite/data ~/inkipite/data.old && mkdir ~/inkipite/data
unzip database.zip -d ~/inkipite/data
mv ~/inkipite/media ~/inkipite/media.old && cp -r media ~/inkipite/media
```

On Windows, stop Inkipite from the Start menu and do the same with File Explorer: unzip the backup, put the contents of `database.zip` into `inkipite\data` and the `media` folder into `inkipite\media`. Delete the `.old` folders once everything looks right.

#### Restoring from `database.sql`

If Inkipite does not start after a restore or an update and `~/inkipite/logs/inkipite.log` mentions an unsupported database file version, rebuild the database from the SQL copy instead. The steps use the H2 version that is inside your installed Inkipite:

```bash
~/inkipite/app/inkipite-stop.sh
cd /tmp/inkipite-restore                       # the unzipped backup, as above
unzip -o -j ~/inkipite/app/inkipite.jar 'BOOT-INF/lib/h2-*.jar' -d .
mv ~/inkipite/data ~/inkipite/data.old && mkdir ~/inkipite/data
java -cp h2-*.jar org.h2.tools.RunScript -url "jdbc:h2:$HOME/inkipite/data/inkipite" -user sa -script database.sql
```

Do this only with a copy you made yourself: unlike a restore from the app, it runs the file without checking it. Then copy the `media` folder back as above and start Inkipite.

## How it's built

```mermaid
flowchart LR
  subgraph PC["Your computer (nothing leaves it)"]
    L["Launcher<br/>(InkipiteLauncher.java)"] -->|starts| S["Spring Boot server<br/>127.0.0.1:8765"]
    L -->|opens| W["Browser window<br/>Chromium · Chrome · Brave · Edge<br/>--app mode, own profile"]
    W -->|"REST /api/v1"| S
    S --> DB[("H2 file database<br/>~/inkipite/data")]
    S --> M["Pictures<br/>~/inkipite/media"]
    S --> B["Daily backups<br/>~/inkipite/backups"]
  end
```

The Angular app is built into the jar and served by Spring Boot; the launcher starts the server and opens it in a window of its own. A few decisions behind it:

- **Offline and local only.** A worldbuilding notebook holds unpublished writing, so it never needs an account or the network. The server listens on `127.0.0.1` only, and `LocalOnlyFilter` refuses requests addressed to any other `Host` and changes sent from another site (by their `Origin`), so another web page in the browser cannot reach or change your books.
- **H2 in a file, schema by Flyway.** One embedded database needs no installation and lives next to the pictures in `~/inkipite`. Every change to the schema is a numbered Flyway migration and Hibernate only validates it, so an old database is always brought forward the same way. Backups are taken with H2's own `BACKUP` (consistent while running) and also written as plain SQL, which any later H2 version can read; restoring loads that SQL and lets Flyway bring an older copy up to date.
- **Closing the window stops the server.** A browser in app mode gives no exit code to wait for (Edge hands the window to another process at once), so the launcher watches the window profile's lock instead (`SingletonLock` on Linux, `lockfile` on Windows) and, when it is gone, asks the server to shut down cleanly over `POST /api/v1/shutdown`.
- **A copy is checked before it is restored.** H2 can do more than tables (write files, run Java), so before a restore `SafeScript` reads the copy's SQL token by token and lets through only what H2's own `SCRIPT` writes: tables, indexes, constraints, rows and a few harmless settings, with no function calls and no expressions after `DEFAULT`. H2 may also load only its own classes (`h2.allowedClasses`), a second wall should the check ever miss something.
- **The password** is never stored, only a PBKDF2 hash; the unlocked state is an HttpOnly, SameSite=Strict cookie. The lock decides on the same path Spring routes by, and odd spellings of an address (encoded letters, `;`, `..`) are refused first; a test sends such requests over real HTTP.
- **Export and import of a book live in the frontend.** They use the same REST API as the pages, so no second code path in the backend has to follow every new kind of data; the zip is made with fflate, loaded only when needed. An import builds a new book step by step and removes it again if anything fails.
- **A small, fast start.** Pages inside a book are lazy routes, preloaded after start, which keeps the initial bundle within its 500 kB budget; Angular runs zoneless, on signals. The interface texts are written in Serbian and looked up in an English dictionary; `scripts/check-i18n.mjs` lists any text that has no translation.
- **Installers with Java inside.** `jlink` makes a small runtime and `jpackage` turns it into an msi, rpm and deb; a tag runs one GitHub Actions workflow that builds all of them on Windows, Fedora and Ubuntu and attaches them to a draft release.

## Development

| Part | Stack | Folder |
|---|---|---|
| Backend | Spring Boot, Spring Data JPA, H2 (file mode), Flyway | `backend/` |
| Frontend | Angular (standalone components, signals) | `frontend/` |
| Scripts | install, start and stop for Linux and Windows | `scripts/` |
| Installers | the launcher of the installed app, jlink and jpackage | `packaging/` |

Run the two parts separately while developing:

```bash
cd backend && ./mvnw spring-boot:run      # API on http://localhost:8765
cd frontend && npx ng serve               # app on http://localhost:4200, proxies /api to 8765
```

The installed app and the development server use the same port, so stop one before starting the other.

- **Database changes** go into new Flyway migrations in `backend/src/main/resources/db/migration/` (the next one is `V10__…`). Existing migrations are never edited. Hibernate only validates the schema.
- **Production build:** `install.sh` / `install.ps1` copy the Angular build into `backend/src/main/resources/static` (ignored by Git) and package everything into one executable jar.
- **API:** REST under `/api/v1`. Errors are returned as RFC 9457 problem details.

## Pictures in the screenshots

The sample book in the screenshots and the animation, *Slana obala*, uses these pictures from Wikimedia Commons:

- Map: [Voccalis](https://commons.wikimedia.org/wiki/File:Voccalis.png), ElementiaC, CC BY-SA 4.0
- Ilka Vranić: [Portrait of a young woman](https://commons.wikimedia.org/wiki/File:Portrait_of_a_young_woman_-_Titian.jpg), Titian, CC BY-SA 4.0
- Bogdan Crni: [A man. Oil painting](https://commons.wikimedia.org/wiki/File:A_man._Oil_painting._Wellcome_V0017900.jpg), Wellcome Collection, CC BY 4.0
- Mara od Kiše: [Old Woman with a Candle](https://commons.wikimedia.org/wiki/File:Matthias_Stom_-_Old_Woman_with_a_Candle.jpg), Matthias Stom, public domain
- Teodor Sivi: [Study Head of an Old Man](https://commons.wikimedia.org/wiki/File:Study_Head_of_an_Old_Man_MET_DP143183.jpg), style of Rembrandt, The Metropolitan Museum of Art, CC0
- Solnik: [View of a Seaside Town, Rottingdean](https://commons.wikimedia.org/wiki/File:British_(English)_School_-_View_of_a_Seaside_Town,_Rottingdean,_East_Sussex_-_FAPM090002_-_Brighton_Museum_%5E_Art_Gallery.jpg), British School, Brighton Museum & Art Gallery, public domain

The pictures were cropped. The screenshots and the animation that show the map or Ilka's portrait are shared under CC BY-SA 4.0, as those pictures are; the license of Inkipite itself (below) covers the code.

## License

Copyright © 2026 Teodora Stankovic

Inkipite is free software, released under the [GNU General Public License, version 3 or later](https://www.gnu.org/licenses/gpl-3.0.html) (GPL-3.0-or-later). See [LICENSE](LICENSE).

- **You may** use Inkipite for anything, including writing books you publish and sell.
- **You may** change it and share it, changed or not, as long as you keep the same license, keep the author's credit and make the source code of your version available to everyone you give it to.
- **You may not** turn it, or a changed version of it, into a closed program.

What you write with Inkipite is yours. The license covers the application, not your worlds.

Versions published before this change were released under CC BY-ND 4.0.

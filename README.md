# KKK58 – Vereinsdatenbank (Anschreibliste)

Gemeinsame, mehrbenutzerfähige Anschreibliste:

- **Login pro Mitglied** (Passwörter als scrypt-Hash, signiertes Session-Cookie)
- **Eine gemeinsame Liste**, die jedes Mitglied bearbeiten kann
- **Live-Sync**: Änderungen erscheinen sofort bei allen (Server-Sent Events)
- **Spielerstamm**: eine Personendatenbank, aus der beim Anschreiben gewählt wird (Basis für die Statistik)
- **Archiv**: Spiele speichern und später als Snapshot wieder abrufen
- **Statistik**: Auswertung über alle gespeicherten Spiele (Ø-Punkte, Siege, Silber-/Pumpenkegel, Kasse …)
- **Keine externen Abhängigkeiten** – nur Node-Bordmittel, kein `npm install`, keine nativen Module
- **Speicher**: eine JSON-Datei (`data/db.json`, atomar geschrieben)

Erreichbar am Ziel unter: `https://nas.9w33icj4tty8y27z.myfritz.net/kkk58`

---

## 1. Installation im LXC

Voraussetzung: Node.js ≥ 18 (getestet mit v22). Debian/Ubuntu-LXC:

```bash
# Node prüfen/installieren
node --version || sudo apt update && sudo apt install -y nodejs
# Falls die Distro-Version < 18 ist, NodeSource verwenden:
#   curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash - && sudo apt install -y nodejs

# Dienstbenutzer + Zielverzeichnis
useradd --system --home /opt/kkk58 --shell /usr/sbin/nologin kkk58
 mkdir -p /opt/kkk58

# Projektdateien nach /opt/kkk58 kopieren (server.js, public/, package.json)
# z.B. per scp das entpackte Verzeichnis, dann:
cp -r server.js public package.json /opt/kkk58/
mkdir -p /opt/kkk58/data
chown -R kkk58:kkk58 /opt/kkk58
chmod 750 /opt/kkk58/data
```

### Als systemd-Dienst starten

Die Unit `kkk58.service` trägt die Umgebungsvariablen **nicht mehr fest ein**,
sondern lädt sie über `EnvironmentFile=-/opt/kkk58/kkk58.env`. Vor dem ersten Start die
Vorlage kopieren und anpassen (Werte siehe Abschnitt 2):

```bash
cp /opt/kkk58/kkk58.env.example /opt/kkk58/kkk58.env
chown kkk58:kkk58 /opt/kkk58/kkk58.env
chmod 640 /opt/kkk58/kkk58.env
$EDITOR /opt/kkk58/kkk58.env
```

> Das führende `-` in `EnvironmentFile=-/opt/kkk58/kkk58.env` macht die Datei optional:
> fehlt sie, startet der Dienst trotzdem und die App nutzt ihre eingebauten
> Defaults. In der Env-Datei nur `KEY=WERT` je Zeile verwenden – **keine
> Inline-Kommentare** (`KEY=wert # …`), da systemd diese nicht zuverlässig
> entfernt; Kommentare gehören in eigene Zeilen.

Danach den Dienst einrichten:

```bash
ln -s /opt/kkk58/kkk58.service /etc/systemd/system/ 
systemctl daemon-reload
systemctl enable --now kkk58

# Log ansehen – hier steht beim ERSTEN Start das Admin-Passwort:
journalctl -u kkk58 -n 30 --no-pager
cat /opt/kkk58/data/INITIAL-ADMIN.txt
```

> **Erst-Admin:** Ohne die Variablen `KKK_ADMIN_USER`/`KKK_ADMIN_PASS` erzeugt der
> Server beim ersten Start automatisch den Benutzer `admin` mit Zufallspasswort
> (im Log und in `data/INITIAL-ADMIN.txt`). Danach über die Weboberfläche
> (Panel „Mitglieder verwalten") das Passwort ändern und Mitglieder anlegen.

---

## 2. Konfiguration (Umgebungsvariablen)

| Variable         | Default        | Bedeutung |
|------------------|----------------|-----------|
| `PORT`           | `3000`         | HTTP-Port der App |
| `BIND`           | `127.0.0.1`    | Lausch-Adresse. Siehe Hinweis unten. |
| `BASE_PATH`      | `/kkk58`       | Unterpfad, unter dem alles läuft |
| `DATA_DIR`       | `./data`       | Speicherort für DB/Secret |
| `COOKIE_SECURE`  | `true`         | Session-Cookie nur über HTTPS (hinter NPM korrekt) |
| `SESSION_SECRET` | *(auto)*       | Wird sonst automatisch erzeugt & in `data/.session_secret` gespeichert |
| `KKK_ADMIN_USER` / `KKK_ADMIN_PASS` | – | Nur beim allerersten Start relevant |
| `KKK_PUBLIC_URL` | *(aus Request)* | Öffentliche Basis-URL für absolute **Matrix-Login-Links** (z. B. `https://nas.example.net/kkk58`). Ohne die Variable aus `X-Forwarded-*` abgeleitet. |
| `KKK_OUTBOX_DIR` | `<DATA_DIR>/matrix-outbox` | Spool für Matrix-Login-Nachrichten (Codes/Login-Links); muss mit dem Sidecar übereinstimmen. |
| `KKK_INBOX_DIR` | `<DATA_DIR>/matrix-inbox` | Eingangs-Spool: der Sidecar legt hier Nachrichten mit **Verknüpfungscode** aus privaten Bot-Chats ab; muss mit dem Sidecar übereinstimmen. |
| `KKK_MATRIX_ENV_FILE` | `/opt/kkk58/matrix-backup/kkk58-matrix.env` | Env-Datei des Matrix-Sidecars (daraus auch `KKK_MATRIX_USER` = Bot-MXID für die Anzeige), aus der die Node-App die Raum-Adresse für die Unterseite **Matrix-Raum** ausliest (Schlüssel `KKK_MATRIX_ROOM`). So muss der Raum nur beim Sidecar gepflegt werden. |
| `KKK_MATRIX_ROOM` | *(sonst aus `KKK_MATRIX_ENV_FILE`, dann `KKK_CLUB_ROOM`)* | Adresse des Matrix-Vereinsraums (`#alias:server` oder `!id:server`), die auf der Unterseite **Matrix-Raum** samt Beitritts-Link und QR-Code angezeigt wird. Explizit gesetzt hat sie Vorrang vor der Env-Datei. Ohne gültigen Wert weist die Seite auf die fehlende Konfiguration hin. |
| `KKK_FEED_FILE` | `<DATA_DIR>/matrix-feed.jsonl` | Vom Matrix-Sidecar geschriebener Nachrichten-Feed (JSONL), den die Node-App **nur liest**, um auf der Unterseite **Matrix-Raum** den Nachrichtenverlauf anzuzeigen. Muss mit dem `KKK_FEED_FILE` des Sidecars übereinstimmen. |

Diese Variablen werden in `/opt/kkk58/kkk58.env` gesetzt (Vorlage: `kkk58.env.example`),
die von `kkk58.service` per `EnvironmentFile` geladen wird. Nach Änderungen an der
Datei den Dienst neu starten: `sudo systemctl restart kkk58`.

**Wichtig – `BIND` (dieses Setup: NPMplus in separatem LXC):**
- Die App-LXC und der NPM-LXC sind getrennt → `BIND=0.0.0.0` (Default in der
  mitgelieferten `kkk58.service`), oder die konkrete IP dieser App-LXC.
  Mit `127.0.0.1` wäre die App vom NPM-LXC aus **nicht** erreichbar.
- Da Port 3000 damit im LAN offen ist, den Zugriff per Firewall auf den
  NPM-LXC beschränken – z. B. mit nftables/ufw auf der App-LXC:
  ```bash
  sudo ufw allow from NPM_LXC_IP to any port 3000 proto tcp
  sudo ufw deny 3000/tcp
  ```
  (`NPM_LXC_IP` = IP des NPMplus-LXC.)

---

## 3. NPMplus: Unterpfad `/kkk58` einrichten

Die App bedient bewusst den **kompletten** Pfad inkl. `/kkk58` (kein Strippen des
Präfix nötig). Wichtig ist, dass der Proxy die **SSE-Verbindung nicht puffert**,
sonst kommt der Live-Sync nicht durch.

> Hinweis: Die genauen Feldbezeichnungen in der NPMplus-Oberfläche kenne ich nicht
> mit Sicherheit und sie können je nach Version abweichen. Verlässlich ist die
> resultierende nginx-Konfiguration unten – deshalb ist der **direkte nginx-Weg**
> (Reiter „Advanced" des Proxy-Hosts) die empfohlene, eindeutige Methode.

### Empfohlen: „Advanced"-Snippet am bestehenden Proxy-Host

Beim Proxy-Host für `nas.9w33icj4tty8y27z.myfritz.net` in den Reiter
**Advanced / Custom Nginx Configuration** eintragen (IP der App-LXC einsetzen):

```nginx
# --- KKK58 Vereinsdatenbank unter /kkk58 ---
location /kkk58 {
    proxy_pass http://APP_LXC_IP:3000;

    proxy_http_version 1.1;
    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    # Wichtig für Server-Sent Events (Live-Sync):
    proxy_set_header Connection        "";
    proxy_buffering    off;
    proxy_cache        off;
    proxy_read_timeout 3600s;
    chunked_transfer_encoding off;
}
```

- `APP_LXC_IP` = IP der LXC, in der **diese App** (nicht NPMplus) läuft.
- `proxy_pass` ohne Trailing-Slash und ohne Pfad → nginx hängt den Original-URI
  (inkl. `/kkk58`) an. Genau das erwartet die App.

### Alternative: „Custom Location" in der NPMplus-UI

Falls du die UI-Felder nutzen willst: eine Custom Location mit
**Location = `/kkk58`**, **Scheme = http**, **Forward Hostname = APP_LXC_IP**,
**Forward Port = 3000** anlegen und in deren Advanced-Feld die o. g.
SSE-Zeilen (`proxy_http_version 1.1;` … `proxy_read_timeout 3600s;`) eintragen.
Ergebnis muss der nginx-Block oben sein.

Das TLS-Zertifikat (Let's Encrypt) übernimmt wie gewohnt NPMplus für den Host.

---

## 4. Bedienung

- Aufruf: `https://nas.9w33icj4tty8y27z.myfritz.net/kkk58`
- Anmelden mit Mitglieds-Zugang.
- Jede Änderung (Namen, Zähler 9/⑧/Pump, Bahn-Ergebnisse, Preise, Notizen)
  wird sofort gespeichert und bei allen anderen live aktualisiert.
- **Silberkegel Ⓢ** = meiste Punkte, **Pumpenkegel Ⓟ** = meiste Pumpen
  (bei Gleichstand: wenigste Punkte). Beides wird automatisch ermittelt.
- **Kasse:** 9en/Kränze zahlen jeweils die *anderen* Mitspieler,
  Pumpen zahlt jede/r selbst. Preise unten einstellbar.
- **Verwaltungsrechte** (Panel „Login-Konten verwalten": Konten anlegen/löschen,
  Berechtigung ändern, Passwort/Einladungslink, Spielerstamm verwalten, „Liste zurücksetzen",
  Archiv-Spiele löschen) haben die Gruppen **Admin, Kassenwart, Mitglied**.
- Drucken/PDF und JSON-Snapshot (Backup) oben rechts.

### Berechtigungsgruppen

Es gibt vier Gruppen. **Admin, Kassenwart und Mitglied** besitzen derzeit **identische,
volle Verwaltungsrechte**; **beschränkt** darf nur die gemeinsame Liste und den Spielerstamm
bearbeiten, aber keine Konten/Reset/Archiv-Löschungen.

| Gruppe | Liste bearbeiten | Verwaltung (Konten, Reset, Stamm-Löschung, Archiv) |
| --- | --- | --- |
| Admin | ✓ | ✓ |
| Kassenwart | ✓ | ✓ |
| Mitglied | ✓ | ✓ |
| beschränkt | ✓ | — |

> Die drei verwaltenden Gruppen sind heute rechtlich gleichgestellt – die Trennung ist
> vorbereitet, um später einzelne Rechte je Gruppe zu differenzieren (z. B. Kassenwart nur
> Kasse). Intern heißen die Rollen `admin`, `kassenwart`, `mitglied`, `beschraenkt`.
> Bestehende Konten der alten Rolle `member` werden beim Update automatisch zu **beschränkt**
> (die effektiven Rechte bleiben dadurch unverändert). Es bleibt stets **mindestens ein
> verwaltungsberechtigtes Konto** erhalten (Löschen/Herabstufen des letzten wird verweigert).
> Die Berechtigung bestehender Konten lässt sich im Panel per Auswahl ändern
> (`POST /api/users/:id/role`).

### Neue Konten per Einladungslink (QR)

Beim Anlegen eines Kontos wird **kein Passwort** mehr vergeben. Stattdessen erzeugt
der Server einen **einmaligen Login-Link**, der als **QR-Code** und als kopierbarer
Link angezeigt wird. Der Link ist **bis zum Ende des heutigen Tages** und **genau
einmal** gültig. Die eingeladene Person scannt den QR (oder öffnet den Link), bestätigt
die Anmeldung und wird dann **zwingend aufgefordert, ein eigenes Passwort zu setzen**,
bevor die App nutzbar ist. Für bestehende Konten (z. B. Passwort vergessen) lässt sich
über „Link" jederzeit ein neuer Einmal-Link erzeugen.

Der QR-Code wird **serverseitig ohne externe Bibliothek** erzeugt (`qr.js`, Byte-Modus,
Fehlerkorrektur-Level M) und als SVG ausgeliefert – passend zur strikten CSP der App.
Der vollständige Link wird im Browser aus der aktuell aufgerufenen Adresse gebildet und
funktioniert daher auch hinter dem NPMplus-Proxy.

## 5. Backup / Wiederherstellung

- Alle Daten liegen in `DATA_DIR` (`db.json`, `.session_secret`).
- Backup: `data/`-Verzeichnis sichern (z. B. per CheckMK-Host-Backupjob).
- Wiederherstellen: Dienst stoppen, `db.json` zurückspielen, Dienst starten.

## 6. Update

Updates laufen über `kkk58/update.sh`. Es hält einen git-Checkout in `/opt/kkk58-src`
(legt ihn beim ersten Lauf an) und überträgt daraus den Ordner `kkk58/` nach `/opt/kkk58`.
`data/`, `*.env`, `backup/` und `matrix-store/` werden dabei **nie** überschrieben.

Voraussetzung: `apt install git curl`. Einmalig einrichten (als root):

```bash
curl -fsSL https://raw.githubusercontent.com/Simon0Harms/KKK58-Kegel-Vereinsdatenbank/main/kkk58/update.sh \
  -o /usr/local/bin/kkk58-update && chmod 755 /usr/local/bin/kkk58-update
kkk58-update
```

Danach genügt:

```bash
kkk58-update                # neuester Stand von main
kkk58-update <tag|commit>   # bestimmter Stand (auch zum Zurückgehen)
kkk58-update --no-os        # ohne Betriebssystem-Update (oder KKK_OS_UPDATE=0)
```

Ablauf:

0. **Betriebssystem-Update** des Containers: `apt-get update`, `upgrade` und `autoremove`
   (nicht interaktiv, geänderte Konfigurationsdateien bleiben erhalten; wartet bis 2 min auf
   eine apt-Sperre). Ein Fehler hier bricht das App-Update nicht ab. Ist die App schon aktuell,
   wurden aber Pakete erneuert (z. B. `nodejs`), startet das Skript `kkk58` (und ggf. den
   Matrix-Sidecar) neu und prüft die Erreichbarkeit. Steht ein Neustart des Containers an
   (`/var/run/reboot-required`), gibt es einen Hinweis.
1. Sicherung von Code, `data/` und Env-Dateien nach `/opt/kkk58/backup/kkk58-<zeit>.tar.gz`
   (die letzten 10 bleiben erhalten).
2. Neuen Stand übertragen; im Repo gelöschte Dateien werden auch im Ziel entfernt.
3. Geänderte systemd-Units übernehmen (Symlink laut Abschnitt 1 oder Kopie in `/etc/systemd/system`),
   `kkk58` neu starten und prüfen, ob `http://127.0.0.1:<PORT><BASE_PATH>/` antwortet.
4. Erfolg: Matrix-Sidecar neu starten, falls `matrix-backup/` geändert wurde und er läuft;
   Hinweis, wenn sich `*.env.example` geändert hat. Das Skript aktualisiert sich selbst
   nach `/usr/local/bin/kkk58-update`.
5. Fehlschlag: Code **und** `data/` aus der Sicherung zurückspielen (eine evtl. schon
   migrierte `db.json` wird so rückgängig gemacht) und die alte Version starten.

Pfade lassen sich über `KKK_DIR`, `KKK_SRC` und `KKK_REPO` überschreiben.
Der Neustart trennt kurz die Live-Verbindungen; die Clients verbinden sich neu.
Beim Rollback gehen Änderungen verloren, die zwischen Sicherung und Rollback
geschrieben wurden (Zeitfenster: wenige Sekunden).

---

## Sicherheitshinweise / Grenzen (ehrlich)

- Passwörter: scrypt mit Salt, konstantzeitiger Vergleich. Session-Cookie
  HMAC-signiert, `HttpOnly`, `SameSite=Lax`, `Secure` (hinter HTTPS).
- CSRF: zustandsändernde Aufrufe verlangen den Header `X-Requested-With: fetch`
  (per Fetch gesetzt, Cross-Site ohne CORS nicht setzbar). Kein Token-Verfahren.
- Konfliktbehandlung: Zähler werden als **Deltas** übertragen (addierend, keine
  verlorenen Klicks); Text-/Punktfelder sind **last-write-wins** pro Feld.
  Bei paralleler Bearbeitung *desselben* Feldes gewinnt der letzte Stand.
- Kein HA/Clustering, eine Instanz, eine JSON-Datei – für einen Verein
  ausreichend, aber nicht für hohe Last ausgelegt.

---

## Spielerstamm, Archiv & Statistik

### Spielerstamm (Personen ≠ Login-Konten)
Der **Spielerstamm** ist eine Liste von *Personen* (Kegler, auch Gäste ohne Login).
Er ist bewusst **getrennt von den Login-Konten**: Logins regeln, *wer die Liste bearbeiten darf*;
der Stamm regelt, *wer angeschrieben wird*. So braucht nicht jeder Kegler ein eigenes Konto.

- Zur Liste können **nur Spieler hinzugefügt werden, die im Stamm gelistet sind**.
  Man wählt sie über das Namensfeld (Vorschlagsliste aus dem Stamm).
- Tippt man einen **Namen, der noch nicht im Stamm steht**, erscheint eine Rückfrage
  „… zum Stamm hinzufügen und anschreiben?". Erst bei Bestätigung wird die Person angelegt
  und aufgenommen – ohne Bestätigung passiert nichts (kein stilles Anlegen mehr).
- **Neue Spieler anlegen** (über diese Rückfrage oder das Stamm-Panel) darf **jedes Mitglied**.
- **Umbenennen, Deaktivieren und Löschen** im Stamm nur mit **Verwaltungsrecht** (Admin, Kassenwart, Mitglied; Panel „Spielerstamm").
- **Inaktive Spieler**: Wird eine als inaktiv markierte Person angeschrieben (sie erscheint in der
  Vorschlagsliste mit dem Zusatz „(inaktiv)"), erscheint eine **Warnung** und sie wird erst nach
  Bestätigung aufgenommen.
- **Austrittsdatum**: Beim Deaktivieren kann ein Datum „ausgeschieden am" angegeben werden
  (nachträglich änderbar über „Austrittsdatum"); beim Reaktivieren wird es wieder entfernt.
  Gespeichert als `roster[].leftAt` (`YYYY-MM-DD` | null).
- Die Statistik gruppiert über die feste Spieler-ID. Umbenennen oder Löschen im Stamm
  zerstört daher **keine** früheren Auswertungen (archivierte Spiele speichern den Namen mit).

### Reihenfolge des Eintreffens
Die Reihenfolge, in der Spieler zur Liste hinzugefügt werden, ist die **Ankunftsreihenfolge**
(sie spiegelt das Eintreffen der Mitglieder wider). Sie wird **nicht** verändert und mit jedem
Spiel ins Archiv übernommen.

- In der aktiven Liste schaltet der **Umschalter „Reihenfolge: Eintreffen | Punkte"** die
  Anzeige zwischen Ankunftsreihenfolge und absteigenden Punkten um. Das ist eine reine
  **Anzeige-Einstellung pro Person** – sie ändert weder die gespeicherte Reihenfolge noch die
  Ansicht der anderen. (Die frühere feste Umsortierung „nach Platz" entfällt dadurch.)
- In der Punkte-Ansicht wird beim Umschalten sortiert; während des Eintippens springen die
  Zeilen nicht. Erneutes Antippen von „Punkte" sortiert neu.
- Im Archiv-Detail zeigt die Spalte **„Ank."** die gespeicherte Ankunftsposition.

### Bahnen wählen: Anzahl & Disziplin je Bahn
Über dem Anschreib-Feld wird die **Bahn-Konstellation** festgelegt:

- **Anzahl:** **1 Bahn** oder **2 Bahnen**.
- **Disziplin je Bahn:** Bei **einer** Bahn wählt man deren Disziplin (**Bohle** oder **Schere**);
  bei **zwei** Bahnen ordnet man **Bahn 1** und **Bahn 2** je **unabhängig** eine Disziplin zu.
  Beide Bahnen dürfen **dieselbe** Disziplin haben – also z. B. **zwei Scherenbahnen** oder
  **zwei Bohlenbahnen** (nicht nur die klassische Kombination Bohle + Schere).
- Die **Spaltenreihenfolge** der Tabelle folgt der gewählten physischen Bahn-Reihenfolge
  (z. B. „B1 Sc … | B2 Bo …"), im Archiv-Detail und im HTML-Export ebenso.

**Vorschlag je Kegelort:** Beim **Auswählen eines Orts** wird – solange noch **keine Punkte**
eingetragen sind – automatisch die **zuletzt an diesem Ort gespielte Konstellation** übernommen
(ein Hinweis erscheint kurz). Hat der Ort noch keine Historie, dient als **Rückfall** die zuletzt
insgesamt gespielte Konstellation. Der Vorschlag ist **nicht-destruktiv**: Sobald Werte in der Liste
stehen, wird nichts mehr automatisch umgestellt (manuelles Umschalten bleibt jederzeit möglich).

Technisch: `sheet.bahnen` (geordnetes Disziplin-Array, Index 0 = Bahn 1; **Duplikate erlaubt**) ist
die Quelle der Wahrheit. Die **Punkte werden je physischer Bahn** gespeichert (`l1a/l1b` = Bahn 1,
`l2a/l2b` = Bahn 2) – dadurch sind auch zwei gleiche Bahnen möglich. `sheet.lanes {bohle,schere}`
bleibt als abgeleiteter Cache (welche Disziplinen vorkommen) für Statistik/Kasse erhalten; die
disziplin-basierten Kennzahlen (Beste Bo/Sc) werden aus den Bahn-Werten aggregiert. Op
**`setBahnen`** setzt die Konstellation live-synchronisiert. Gemerkt wird sie je Ort in
`places[].lastBahnen` und global in `lastBahnen` (beim Archivieren). Alt-Datenbanken werden
automatisch migriert: `bahnen` aus `lanes` (Bohle vor Schere), Spieler-/Archiv-Punkte vom alten
Disziplin-Format (`b1/b2/s1/s2`) ins Bahn-Format.

### Ein Spiel speichern (Archiv)
- Button **„💾 Spiel speichern"** legt die aktuelle Liste als **Snapshot** ins Archiv
  (mit Datum, Anlass, allen Werten, Ankunftsreihenfolge, Kasse und Auswertung). Das darf **jedes Mitglied**.
- Die **Live-Liste bleibt nach dem Speichern stehen**. Es folgt die Abfrage
  „Neues Spiel beginnen?" – bestätigt man, wird die Liste geleert (Op `newGame`),
  bricht man ab, kann weitergespielt werden.
- Im Tab **„Archiv"** werden alle gespeicherten Spiele (neueste zuerst) als Karten gezeigt;
  ein Klick öffnet die schreibgeschützte Detailansicht. **Löschen aus dem Archiv** nur **Admin**.
- Der Button **„⬇ Alle Spiele als HTML exportieren"** (oben im Archiv-Tab) lädt eine
  **eigenständige HTML-Datei** herunter (`KKK58-Archiv-JJJJ-MM-TT.html`, CSS eingebettet,
  offline nutzbar und druckbar). Sie enthält eine Kopf-Zusammenfassung, die Gesamtstatistik
  und alle Spiele chronologisch mit voller Detailtabelle (inkl. Ankunft und Kasse).
  Der Export wird **serverseitig** aus denselben Daten erzeugt (`GET /api/export`).
- Der Button **„⬇ Datenbank herunterladen (JSON)"** (ebenfalls oben im Archiv-Tab) lädt die
  komplette Vereinsdatenbank als JSON herunter (`KKK58-Datenbank-JJJJ-MM-TT.json`). Er ist für
  **alle angemeldeten Rollen** verfügbar. Diese Fassung ist **bereinigt**: Passwort-Hashes und
  -Salts der Konten sowie die Einladungs-Tokens (Einmal-Login) sind **entfernt** – Konten
  erscheinen nur mit `id`, `username`, `role`, `createdAt`, `rosterId`, `mustChangePassword`.
  Endpunkt `GET /api/db` (angemeldet).
- Für **Admins** erscheint zusätzlich **„⬇ Voll-Sicherung (mit Zugangsdaten)"**
  (`KKK58-Datenbank-JJJJ-MM-TT-voll.json`, Endpunkt `GET /api/db?full=1`). Diese Sicherung
  enthält **Passwort-Hashes/Salts und Einladungs-Tokens** und ist damit restaurierbar, aber
  sensibel – bitte nur geschützt aufbewahren. Nicht-Admins erhalten auf `full=1` **403**.
  Beiden Downloads wird ein Feld `_export` (Zeitpunkt, Ersteller, `full`, `version`) angehängt.

### Statistik
Tab **„Statistik"** wertet **alle** archivierten Spiele je Spieler aus:

| Spalte | Bedeutung |
|---|---|
| Sp. | Anzahl gespielter Spiele |
| Ø Pkt | Durchschnittspunkte je Spiel |
| Best | bestes Gesamtergebnis in einem Spiel |
| Beste Bo / Beste Sc | bester Einzelwurf je Bahn (aus Spielen mit dieser Bahn; „–" = nie gespielt) |
| 9 / ⑧ / Pump | Summe Neuner / Kränze / Pumpen |
| Ⓢ / Ⓟ | Anzahl Silberkegel- / Pumpenkegel-Siege |
| Siege | Anzahl 1. Plätze |
| Ø Ank. | durchschnittliche Ankunftsposition (1 = kam immer zuerst) |
| 1. da | wie oft als Erster eingetroffen |
| Kasse | insgesamt gezahlter Kassenbetrag |

Über der Tabelle schaltet **„Rangliste: Ø Punkte | Beste"** die Sortierung um – nach
Durchschnittspunkten oder nach dem jemals besten Gesamtergebnis; die Spalte **#** zeigt den
zugehörigen Rang (bei Gleichstand geteilt). Der Umschalter wirkt lokal und ohne Server-Abruf.

Oben eine Zusammenfassung (Anzahl Spiele, Zeitraum, Gesamtkasse, Spieleranzahl).
Alle Berechnungen laufen **serverseitig** (eine Quelle der Wahrheit); der Browser zeigt nur an.
Hinweis: **Ø Ank.** hängt von der Teilnehmerzahl je Abend ab (bei mehr Spielern sind höhere
Positionen möglich).

### Datenmodell (Ergänzung in `data/db.json`)
- `roster: [{id, name, active}]` – Spielerstamm, `seqRoster`
- `sheet.players[].rosterId` – Verweis vom Listenspieler auf den Stamm
- `archive: [{id, savedAt, savedBy, event, date, bahnen, lanes, priceNK, pricePump, pumpen, note,
  players:[{rosterId, name, c9, cK, cP, l1a, l1b, l2a, l2b}]}]` – gespeicherte Spiele, `seqArchive`
  (ältere Snapshots tragen noch `b1/b2/s1/s2`; beide Formate werden gelesen)

Neue Operationen (alle live-synchronisiert): `addRoster`, `renameRoster` (Admin),
`setRosterActive` (Admin), `removeRoster` (Admin), `saveGame`, `deleteGame` (Admin), `newGame`.
Neue Lese-Endpunkte: `GET /api/roster`, `/api/archive`, `/api/archive/:id`, `/api/stats`.

---

## Login-Konten mit Personen verknüpfen & Änderungsverlauf

### Optionale Zuordnung Konto ↔ Stamm-Person
Ein Login-Konto kann **optional** einer Person aus dem Spielerstamm zugeordnet werden.
Die Zuordnung ist freiwillig: Gäste ohne Login und Konten ohne zugeordnete Person bleiben möglich.

- Im Admin-Panel „Login-Konten" gibt es je Konto eine Auswahl **Person (Stamm)**;
  auch beim Anlegen eines Kontos lässt sich direkt eine Person wählen.
- Die Zuordnung ist **eindeutig** (1:1): eine Person kann höchstens einem Konto zugeordnet sein
  (Versuch einer Doppelzuordnung → Fehlermeldung).
- Wird eine Person aus dem Stamm gelöscht, wird eine bestehende Konto-Zuordnung automatisch gelöst.
- Technisch: `users[].rosterId` (Number | null). Endpunkt `POST /api/users/:id/link`
  mit `{ "rosterId": <id|null> }`.

### Änderungsverlauf
Der Server protokolliert **jede Änderung an der Liste** (wer, wann, was) in `data/db.json`
unter `log` (Ringpuffer, max. 400 Einträge). Angezeigt wird der Verlauf im aufklappbaren
Panel **„Änderungsverlauf"** – **für alle angemeldeten Mitglieder** sichtbar (nicht Admin-only).

- Pro Eintrag: Zeitpunkt, handelnde **Person** (Login in Klammern; nur Login, falls keine Person
  zugeordnet) und eine kurze Beschreibung (z. B. „Anna Meier: B1 = 150", „Spiel gespeichert").
- Live: neue Einträge erscheinen sofort bei allen (über denselben SSE-Kanal wie die Listen-Updates).
- Wirkungslose Aktionen (z. B. ein Zähler-Minus, der bei 0 nichts ändert) werden nicht protokolliert.
- Endpunkt `GET /api/log` (neueste zuerst, letzte 200).

### Einladungslinks, QR & Erstanmeldung (Technik)

- `POST /api/users` legt ein Konto **ohne Passwort** an (Server vergibt intern ein
  Zufallspasswort, Flag `mustChangePassword=true`) und liefert `{ user, invite:{ token, expires } }`.
- `POST /api/users/:id/invite` erzeugt für ein **bestehendes** Konto einen neuen Einmal-Link.
- Einladungen liegen in `data/db.json` unter `invites` (`{ token, userId, expires, used }`);
  abgelaufene/verbrauchte werden beim Laden verworfen. `token` = 16 Zufalls-Bytes (base64url),
  `expires` = heute 23:59:59 lokaler Zeit, Einlösung ist **einmalig**.
- `GET /api/invite/check?token=…` (ohne Login) liefert den Benutzernamen für den Bestätigungs-Screen,
  **ohne** die Einladung zu verbrauchen. `POST /api/invite/redeem { token }` löst ein, meldet an
  und setzt `mustChangePassword`. Zum Schutz gegen Link-Vorschau wird erst nach bewusstem Klick eingelöst.
- `POST /api/me/password { newPassword, currentPassword? }`: Bei erzwungener Erständerung ist kein
  aktuelles Passwort nötig; sonst wird es geprüft. Danach ist das Flag gelöscht.
- `GET /api/qr?data=…` (angemeldet) rendert beliebigen Text als QR-SVG über `qr.js`.
- Der QR-Encoder `qr.js` ist eigenständig (keine Abhängigkeit) und wurde Zelle für Zelle gegen
  eine Referenzbibliothek (Versionen 1–10, alle Masken) sowie per Decoder-Roundtrip verifiziert.

## Kasse / Kassenbuch

Den Reiter **„Kasse"** können **alle angemeldeten Konten sehen** (auch „Mitglied" und
„beschränkt") – die Ansicht ist reines Lesen. **Buchen und Einstellungen sind ausschließlich
Admin und Kassenwart** vorbehalten (`canCash`); für Nur-Lese-Rollen sind sämtliche Aktionen
(Zahlung, Anfangsbestand, Korrektur, Abwesenheit buchen, Storno, Einstellungen) ausgeblendet
und werden serverseitig mit 403 abgewiesen. Die **offenen Abwesenheiten** sind dagegen auch
für Nur-Lese-Rollen sichtbar (nur ohne den „buchen"-Button). Der **automatische Beitragslauf** läuft nur bei
einem Zugriff mit Schreibrecht mit – ein Nur-Lese-Aufruf verändert die Daten nie. Alle Beträge
werden intern in **Cent (ganzzahlig)** gespeichert, um Rundungsfehler zu vermeiden.

### Zwei Kennzahlen
- **Kassenbestand (Bargeld):** Anfangsbestand der Kasse **+ eingegangene Zahlungen**.
  Das ist das real vorhandene Geld – offene Forderungen zählen hier **nicht** mit.
- **Offene Forderungen:** Summe aller positiven Personen-Salden (was Mitglieder noch schulden).

### Personen-Saldo
Pro Stamm-Person ein laufender Saldo = Anfangsbestand + Monatsbeiträge + Abwesenheits-Strafen
+ Spielabrechnungen − Zahlungen. Positiv = die Person schuldet dem Verein; negativ = Guthaben.

### Beitragspflicht (`duesLiable`)
Jede Stamm-Person hat im Stamm-Panel ein Flag **„Beitrag ein/aus"** (Vorgabe: ein).
Nur **aktive, beitragspflichtige** Personen erhalten Monatsbeiträge und Abwesenheits-Vorschläge –
so bleiben Gäste außen vor.

### Automatischer Monatsbeitrag
Beim Öffnen der Kasse (und bei Server-Start) werden für jede aktive, beitragspflichtige Person
alle noch **offenen Monate ab dem Startmonat** mit dem Beitrag (Vorgabe 20 €) gebucht
(Buchungsart `fee`, `meta.month` als Doppelbuchungsschutz). Ist kein Startmonat gesetzt, wird
er beim ersten Lauf auf den **aktuellen** Monat gesetzt (kein rückwirkendes Nachbuchen).
Für ausgetretene Personen endet die Buchung im Austrittsmonat.
Automatische Beiträge lassen sich **nicht einzeln stornieren** (sie würden neu gebucht) –
stattdessen eine **Korrektur** buchen oder die Beitragspflicht deaktivieren.

### Abwesenheits-Strafe (vorschlagen → bestätigen)
Ein **Kegeltermin** = ein Datum mit mindestens einem archivierten Spiel. Anwesend ist, wer an
diesem Datum in einem Spiel stand. Die Kasse schlägt je Termin die **abwesenden** aktiven,
beitragspflichtigen Mitglieder vor; per Klick bucht der Kassenwart die Strafe (Vorgabe 1 €,
Buchungsart `absence`, `meta.date`, Doppelbuchungsschutz). Bereits nach Austritt liegende
Termine werden ausgenommen. Storniert man eine Strafe, taucht der Termin wieder als Vorschlag auf.

### Spielabrechnung (automatisch)
Beim **Speichern eines Spiels** wird die Spielkasse jeder teilnehmenden Person (9er/Kränze der
anderen + eigene Pumpen) automatisch ihrem Konto belastet (Buchungsart `game`, `meta.archiveId`).
Wird das Spiel im Archiv **gelöscht**, werden diese Buchungen automatisch **storniert**.
Einzeln (außerhalb des Archivs) sind `game`-Buchungen nicht löschbar.

### Anfangsbestände
- **Pro Person:** „Anfang" im Mitglieder-Bereich – positiver Betrag = Startschuld,
  negativer = Startguthaben (Buchungsart `opening`, pro Person genau einer, erneutes Setzen ersetzt).
- **Gesamtkasse:** in den Einstellungen „Anfangsbestand Kasse setzen" (Buchungsart `openingCash`,
  `rosterId=null`, genau einer).
- Der eingegebene Betrag ist der **Bestand zum Zeitpunkt der Eintragung**, nicht ein Zuschlag:
  Hat jemand bereits 60 € und man trägt 1000 € ein, ist der Saldo danach 1000 € (nicht 1060 €).
  Der Zielwert steht in `meta.target`; der gebuchte Betrag wird bei jeder Auswertung neu als
  Differenz zu allen **davor liegenden** Buchungen berechnet (früheres Datum bzw. gleicher Tag und
  früher erfasst). Stornos oder Nachträge vor dem Stichtag ändern den Saldo daher nicht; Buchungen
  danach wirken normal darauf. Ein Anfangsbestand von 0 € bleibt als Stichtag erhalten.

### Zahlungen & Korrekturen
- **Zahlung** (`payment`): Betrag > 0, mit Datum und optionaler Notiz. Reduziert den Saldo der
  Person und **erhöht den Kassenbestand**.
- **Korrektur** (`adjust`): frei vorzeichenbehaftete Buchung auf ein Personenkonto (z. B. Kulanz).

### Endpunkte (`GET /api/cash` = alle Angemeldeten lesend; Schreibzugriffe nur `canCash` = Admin/Kassenwart, same-origin)
- `GET  /api/cash` – Übersicht (löst den Beitragslauf aus): `settings`, `cashOnHand`, `openClaims`,
  `persons[]`, `entries[]` (letzte 80), `absence[]` (offene Vorschläge).
- `POST /api/cash/payment { rosterId, euro, date?, note? }`
- `POST /api/cash/opening { rosterId|null, euro, note? }`
- `POST /api/cash/adjust  { rosterId, euro, note }`
- `POST /api/cash/absence { date, rosterIds? }` – bucht offene Abwesende des Termins (optional Teilmenge)
- `POST /api/cash/settings { duesEuro?, absenceEuro?, duesStartMonth? }`
- `DELETE /api/cash/entry/:id` – Storno (lehnt `fee` und `game` mit 422 ab)

### Datenmodell (Ergänzung in `data/db.json`)
- `ledger[]`: `{ id, ts, date, rosterId, kind, amount(Cent), note, by, meta? }`
  mit `kind ∈ {opening, openingCash, fee, absence, game, payment, adjust}`.
  `amount` = Wirkung auf den Personen-Saldo (Zahlung negativ).
- `seqLedger`, `cashSettings { duesCent, absenceCent, duesStartMonth }`.
- Stamm-Einträge zusätzlich: `duesLiable` (Vorgabe `true`).

## Fokus-Modus (nur die Liste – für Smartphone/Tablet)

Im Reiter **„Anschreiben"** gibt es den Button **„⛶ Nur Liste"**. Er blendet Kopfzeile,
Menü, Bahn-/Preis-Einstellungen, Spielkasse und alle Panels aus, sodass nur noch die
**Anschreib-Tabelle**, die Silber-/Pumpenkegel-Leiste und die Zeile zum Hinzufügen von
Spielern sichtbar sind – ideal zum Eintragen auf dem Tablet.

Oben erscheint eine schmale, mitscrollende Leiste mit Anlass/Datum sowie den Buttons
**„💾 Speichern"** und **„✕ Menü"** (Fokus verlassen). Der Modus wird pro Gerät im Browser
gemerkt (`localStorage`), sodass ein Tablet nach dem Neuladen direkt wieder im Eintrag-Modus
startet. Ein Wechsel in einen anderen Reiter beendet den Fokus-Modus automatisch.

## Ausflugsberichte

Jeder Eintrag im Reiter **„Ausflüge"** kann einen **Bericht** tragen (Spalte „Bericht"):

- **Organisation** (Freitext), **Teilnehmer** aus dem Spielerstamm (Mehrfachauswahl, auf Wunsch
  auch ehemalige) plus **Gäste** ohne Stamm-Eintrag (ein Name pro Zeile; ein Name, der exakt einer
  Stamm-Person entspricht, wird dieser zugeordnet). Stamm-Namen werden beim Speichern als Snapshot
  übernommen.
- **Berichtstext** (max. 30 000 Zeichen): eine Zeile `## Freitag, 07.12.2018` wird zur
  Zwischenüberschrift, eine Leerzeile beginnt einen neuen Absatz. Kein HTML, alles wird escaped.
- **Original als Anhang**: je Ausflug eine Datei (PDF, JPG oder PNG, max. 25 MB; Typ wird am
  Dateiinhalt geprüft), z. B. der eingescannte Papierbericht. Gespeichert unter
  `data/trip-files/` (änderbar mit `KKK_TRIP_FILE_DIR`), in `db.json` stehen nur die Metadaten.
  Ausgeliefert über `GET /api/trips/:id/file` mit `Content-Security-Policy: sandbox`;
  Hochladen per `POST`, Entfernen per `DELETE` auf denselben Pfad. Ersetzen oder Löschen des
  Ausflugs entfernt die alte Datei.

Lesen dürfen alle angemeldeten Konten, Bearbeiten/Hochladen nur mit **Verwaltungsrecht**.
Änderungen erscheinen live bei allen und stehen im Änderungsverlauf (Op `setTripReport`,
Ereignis `setTripFile`).

> **Hinweis:** Das Matrix-Backup sichert nur `db.json` – die Anhänge in `data/trip-files/`
> separat sichern. Hinter einem Reverse-Proxy ggf. das Upload-Limit anheben (nginx:
> `client_max_body_size 30m;`), sonst scheitern größere Scans mit HTTP 413.

## Chronik / Mitgliederentwicklung

Der Reiter **„Chronik"** führt die **Mitgliederentwicklung des Kegelklubs „Konus 58"** als
chronologische Ereignisliste mit den Spalten **Datum · Beschreibung · akt. Mitgl.** Die Liste
ist für **alle angemeldeten Konten sichtbar**; **Anlegen, Bearbeiten und Löschen** nur mit
**Verwaltungsrecht** (Admin, Kassenwart, Mitglied) – wie bei Preisen und Ausflügen.

- **Datum** ist ein Freitextfeld, damit gemischte Angaben aus der Vorlage möglich bleiben
  (`01.01.1960`, `Sept 1994`, `2017`, oder auch leer). Sortiert wird trotzdem **chronologisch**:
  aus dem Text werden Jahr, Monat und Tag abgeleitet (Einträge ohne erkennbares Jahr wandern ans
  Ende). Mit der Umschaltung **„Neueste zuerst"** lässt sich die Richtung drehen.
- **akt. Mitgl.** ist optional (0–9999) und wird – wie in der Papiervorlage – **manuell** je
  Eintrag gepflegt; leere Felder bleiben leer (keine automatische Berechnung).
- **CSV-Export** (`⬇ CSV`) liefert die aktuell sortierte Liste mit UTF-8-BOM für Excel.

Beim ersten Start bzw. bei der Migration einer bestehenden Datenbank ohne Chronik wird die Liste
**automatisch** mit der überlieferten Mitgliederentwicklung (Stand 01.01.2019) vorbefüllt und ist
danach frei editierbar. Speicherung als `develop`/`seqDevelop` in `data/db.json`; Änderungen
laufen über die Live-Sync-Operationen `addDevelop` / `updateDevelop` / `removeDevelop` und
erscheinen sofort bei allen angemeldeten Mitgliedern.

## Abstimmungen (Ja/Nein oder Auswahl)

Der Reiter **„Abstimmungen"** bietet zwei Arten:

- **Ja/Nein** – z. B. „Wer kommt mit zur Kegelfahrt?".
- **Auswahl aus mehreren Möglichkeiten** – 2–31 Antwortmöglichkeiten (eine pro Zeile, je max.
  80 Zeichen), wahlweise **Mehrfachauswahl** (alles Passende ankreuzen; auch „nichts passt" ist
  eine gültige Stimme) oder **Einfachauswahl** (genau eine). Die Option mit den meisten Stimmen
  ist mit ★ markiert – passend zur Terminfindung.

**Wochenenden einfügen:** Im Erstellen-Dialog fügt „Wochenenden einfügen" alle Wochenenden des
gewählten Monats als Antwortmöglichkeiten ein, wahlweise **Fr–So** oder **Sa–So**. Ein Wochenende
zählt zu dem Monat, in dem sein Samstag liegt; die Zeilen lassen sich danach frei bearbeiten.
Beispiel September 2027 (Fr–So): `Fr 03.09. – So 05.09.2027`, `Fr 10.09. – So 12.09.2027`,
`Fr 17.09. – So 19.09.2027`, `Fr 24.09. – So 26.09.2027`.

- **Erstellen:** Jedes angemeldete Konto kann eine Abstimmung starten und dabei die **Laufzeit**
  festlegen (1–4 Wochen als Vorgabe oder ein frei gewähltes **Enddatum**). Nach Ablauf sind keine
  Stimmen mehr möglich.
- **Abstimmen:** Jedes Konto hat **eine Stimme**, bis zum Ende **änderbar** (bei Auswahl:
  ankreuzen, dann „Stimme speichern"). Stimmberechtigt sind **alle Login-Konten**; die
  Einzelstimmen sind **offen sichtbar** (man sieht namentlich, wer was oder noch gar nicht
  gestimmt hat) – bewusst so, damit man bei der Kegelfahrt-Abfrage weiß, wer wann kann.
- **Beenden/Löschen:** Frühzeitig beenden oder löschen darf **der Ersteller** oder ein Konto mit
  **Verwaltungsrecht** (Admin/Kassenwart/Mitglied).

### Gast-Link (Teilnahme ohne Konto)

- Beim Erstellen (Haken „Gast-Link") oder später per **„Gast-Link erzeugen"** bekommt eine
  Abstimmung einen öffentlichen Link `…/kkk58/?poll=<token>` (144 Bit Zufall). Alle angemeldeten
  Mitglieder sehen ihn in der Karte und können ihn kopieren und weitergeben; die
  Matrix-Ankündigung enthält ihn ebenfalls (sofern `KKK_PUBLIC_URL` gesetzt ist).
- Wer den Link **ohne Login** öffnet, sieht nur diese eine Abstimmung, trägt seinen **Namen** ein
  und stimmt ab. Gaststimmen erscheinen überall mit „(Gast)" und laufen live zu den Mitgliedern.
- **Ändern:** Beim ersten Abstimmen bekommt der Browser ein Geheimnis (localStorage); damit kann
  derselbe Browser seine Stimme bis zum Ende ändern. Gespeichert wird nur ein HMAC davon. Ein
  Gastname ist je Abstimmung eindeutig (Groß/Klein egal) – sonst kommt ein Hinweis.
- **Moderation:** Ersteller und Konten mit Verwaltungsrecht können Gaststimmen entfernen (×
  hinter dem Namen unter „Gaststimmen"), z. B. Spaß-Einträge oder doppelte Stimmen von Personen,
  die inzwischen ein Konto haben.
- **Abschalten:** „Gast-Link deaktivieren" macht den Link sofort ungültig (abgegebene
  Gaststimmen bleiben). Erneutes Erzeugen liefert einen **neuen** Link.
- **Was Gäste sehen:** Frage, Optionen, Zählstand und die Namen aller, die **schon abgestimmt**
  haben (wie bei Doodle) – Konten mit zugeordneter Stamm-Person mit deren Namen, Konten ohne
  Person nur als „Mitglied". Benutzernamen, Konto-IDs und wer noch nicht abgestimmt hat, bleiben
  intern.
- **Missbrauchsschutz:** max. 100 Gaststimmen je Abstimmung; je IP höchstens 10 Gaststimmen in
  30 s (mehrere Gäste im selben WLAN funktionieren); Namen 2–40 Zeichen ohne Steuer-/Bidi-Zeichen;
  zustandsändernde Aufrufe verlangen wie überall `X-Requested-With: fetch`.
- Angemeldete Mitglieder, die den Gast-Link öffnen, landen direkt bei der Abstimmung in der App
  (auch nach „Anmelden" auf der Gast-Seite).

### Werbung für ein eigenes Konto & Zugangsanfragen

Unter der Gast-Abstimmung wirbt ein Kasten für ein eigenes Konto (Vorteile, Ablauf per
Einladungslink) mit zwei Knöpfen:

- **„Schon ein Konto? Anmelden"** → Login, danach direkt zur Abstimmung.
- **„Konto anfragen"** → Name (vorbefüllt) und optional ein Kontakt (Handy, E-Mail oder
  Matrix-ID). Die Anfrage erscheint im Panel **„Login-Konten verwalten"** (nur mit
  Verwaltungsrecht) samt Kontakt und Abstimmung; **Admins mit verknüpftem Matrix-Chat** bekommen
  zusätzlich eine private Nachricht. **„Konto anlegen"** füllt das Anlege-Formular vor
  (Benutzernamen-Vorschlag, bei gleichem Namen die Stamm-Person); nach dem Anlegen verschwindet
  die Anfrage automatisch und die Einladung (Link/QR) erscheint wie gewohnt. **„Verwerfen"**
  löscht sie.
- Grenzen: höchstens 30 offene Anfragen; derselbe Name aktualisiert die bestehende Anfrage; je
  IP 3 Anfragen pro Minute; nur mit gültigem Gast-Link. Anfragen stehen nicht im bereinigten
  JSON-Export (nur in der Voll-Sicherung für Admins).

Endpunkte ohne Login (alle `POST` mit `X-Requested-With: fetch`):

| Methode | Pfad | Zweck |
| --- | --- | --- |
| GET | `/api/public/poll?token=…` | öffentliche Sicht einer Abstimmung |
| POST | `/api/public/poll/vote` | `{token, name, choice, guest?}` – `choice`: `"yes"`/`"no"` bzw. Liste von Options-IDs; Antwort enthält das Gast-Geheimnis |
| POST | `/api/public/access-request` | `{token, name, contact?}` |

Mit Verwaltungsrecht: `GET /api/users` liefert zusätzlich `requests`,
`DELETE /api/access-requests/:id` verwirft eine Anfrage, `POST /api/users` akzeptiert `requestId`.

### Matrix-Ankündigung & wöchentliche Erinnerung

- Beim **Erstellen** wird die Abstimmung im **zentralen Vereinsraum** angekündigt (bei
  Auswahl-Abstimmungen mit allen Antwortmöglichkeiten, mit Gast-Link zusätzlich mit dem Link für
  Personen ohne Konto).
- **Wöchentlich** erinnert der Server, solange die Abstimmung läuft und **noch nicht alle**
  abgestimmt haben: einmal in den **Vereinsraum** (mit den noch offenen Namen) und zusätzlich
  **privat** in den verknüpften Matrix-Raum jedes noch offenen Kontos.

Die Zustellung läuft – wie die Login-Links – über den **Matrix-Sidecar** (Datei-Spool
`data/matrix-outbox`); ohne laufenden Sidecar werden keine Matrix-Nachrichten verschickt, die
Abstimmung selbst funktioniert aber weiter. Enthält eine Nachricht einen Link zur App, muss dafür
`KKK_PUBLIC_URL` in `/opt/kkk58/kkk58.env` gesetzt sein (sonst wird der Link weggelassen).

**Zielraum konfigurieren** – zwei Wege:

1. **Sidecar kennt den Raum (empfohlen):** Die Node-App legt den Sentinel `__club__` ab, der
   Sidecar ersetzt ihn beim Senden durch seinen `KKK_MATRIX_ROOM`. Kein zusätzlicher Wert in der
   Node-Unit nötig – es genügt ein aktueller Sidecar (`kkk58_matrix_sync.py`).
2. **Raum in der Node-App setzen:** Alternativ `KKK_CLUB_ROOM=!raumId:server` (oder
   `#alias:server`) in `/opt/kkk58/kkk58.env` setzen; dann adressiert die App den Raum
   direkt (funktioniert auch mit einem älteren Sidecar).

Speicherung als `polls`/`seqPolls` in `data/db.json`: je Abstimmung `kind` (`yesno`/`multi`),
`options` (`[{id, label}]`), `multiple`, `publicToken` (oder `null`), Stimmen je `userId`
(`"yes"`/`"no"` bzw. Liste von Options-IDs) und Gaststimmen `guests` (`{<HMAC>: {name, choice, at}}`);
Zugangsanfragen als `accessRequests`/`seqAccessReq`. Bestehende Abstimmungen werden beim Start
automatisch als `yesno` übernommen. Änderungen laufen über die Live-Sync-Operationen `addPoll` /
`votePoll` / `setPollPublic` / `removePollGuest` / `closePoll` / `removePoll` und erscheinen sofort
bei allen angemeldeten Mitgliedern; Gaststimmen werden ebenfalls live verteilt und im
Änderungsverlauf als „Name (Gast)" protokolliert.

## Matrix-Raum (Unterseite)

Der Reiter **„Matrix-Raum"** zeigt die Adresse des Vereinsraums (Beitritts-Link + QR-Code) und
darunter den **Verlauf** der Raumnachrichten. Man kann nach oben scrollen, um ältere Nachrichten
nachzuladen; neue erscheinen automatisch (Abgleich alle ~20 s, solange der Reiter offen ist). Über
das Eingabefeld unter dem Verlauf kann man **selbst schreiben**. Die Raum-Adresse stammt aus
`KKK_MATRIX_ROOM` (siehe Env-Tabelle; wird bei Bedarf aus der Sidecar-Datei gelesen).

**Relay-Versand (Schreiben aus der Webapp):** Eine im Eingabefeld geschriebene Nachricht stellt der
Bot (`KKK_MATRIX_USER`) in den Raum, formatiert als **„Person: Nachricht"**. „Person" ist der dem
Konto zugeordnete **Stammname** (`rosterId` → Verzeichnis); ist keiner zugeordnet, wird der
**Benutzername** verwendet. Der Versand läuft – wie die Login-Links – über den **Sidecar** (Outbox),
weshalb die eigene Nachricht mit **kurzer Verzögerung** (bis zu einem Sidecar-Poll, Standard ~15 s)
im Verlauf und im Raum erscheint. Ohne laufenden Sidecar wird nichts gesendet. Ein einfacher
Schutz begrenzt den Versand auf ~eine Nachricht alle 2 s je Konto und 2000 Zeichen je Nachricht.

Wichtig zur Funktionsweise und zu den Grenzen:

- Der Vereinsraum ist **Ende-zu-Ende-verschlüsselt**. Die Node-App hat **keine** Schlüssel und kann
  den Inhalt nicht selbst lesen. Deshalb liefert der **Sidecar** (er ist im Raum und hat den
  Krypto-Store) die entschlüsselten Textnachrichten über die Datei `KKK_FEED_FILE`; die Node-App
  zeigt nur diese Datei an. **Ohne laufenden, aktuellen Sidecar bleibt der Verlauf leer.**
- Angezeigt werden **Textnachrichten** (`m.text`, `m.notice`, `m.emote`). Bilder/Dateien und der
  Nachrichten-**Inhalt** anderer Ereignistypen werden nicht dargestellt.
- Der Verlauf beginnt **ab dem Zeitpunkt, ab dem der Sidecar mitliest**. Ältere Nachrichten von
  davor liegen ihm i. d. R. nicht (bzw. ohne passende Schlüssel) vor und erscheinen nicht rückwirkend.
- **Schreiben** aus der Webapp läuft als Relay über den Bot (siehe oben); alle so gesendeten
  Nachrichten erscheinen im Raum unter dem Bot-Konto in der Form „Person: Nachricht". Eine echte
  Absender-Identität je Mitglied gibt es dabei nicht – dafür müsste jedes Mitglied ein eigenes
  Matrix-Konto nutzen.

## Kalender / Termine

Der Reiter **„Kalender"** zeigt die **heutigen und kommenden Termine** des Vereins als einfache
Liste **Datum | Beschreibung** (nach Datum sortiert, der heutige Tag ist markiert). Der Zeithorizont
umfasst die nächsten **12 Monate**.

- **Geburtstage:** Zusätzlich werden die **Geburtstage** aller aktiven Mitglieder eingeblendet –
  automatisch abgeleitet aus dem Feld `geburtsdatum` im **Mitgliedsverzeichnis** (mit Angabe, welches
  Alter erreicht wird). Über den Schalter **„Geburtstage"** lassen sie sich aus- und einblenden.
  Gepflegt werden die Geburtstage im Verzeichnis, nicht im Kalender.
- **Uhrzeit:** Ein Termin ist entweder **ganztägig** (Voreinstellung) **oder** hat eine
  **Startuhrzeit** und – optional – eine **Enduhrzeit**. Ohne Häkchen bei „ganztägig" wird die
  Startuhrzeit zur Pflicht; eine angegebene Enduhrzeit muss nach der Startuhrzeit liegen (Termine
  über Mitternacht werden nicht abgebildet). Die Uhrzeit erscheint in der Liste und im iCal-Export.
- **Ort:** Je Termin lässt sich optional ein **Ort** angeben (z. B. „Kegelbahn LTSV"); er erscheint
  in der Liste und im iCal-Export (`LOCATION`).
- **Termine anlegen/bearbeiten/löschen:** Nur mit **Verwaltungsrecht** (Admin, Kassenwart, Mitglied)
  – wie bei Preisen, Ausflügen und Chronik. Die Gruppe **„beschränkt" hat nur lesenden Zugriff**
  (sie sieht den Kalender und kann iCal herunterladen, aber nichts ändern). Unter der Terminliste
  steht für Berechtigte der Block **„Termine verwalten"** mit „＋ Termin", Bearbeiten und Löschen.
- **Wiederkehrende Termine:** Je Termin ist eine **Wiederholung** wählbar – **einmalig**,
  **wöchentlich**, **alle zwei Wochen**, **monatlich** oder **jährlich** – mit optionalem
  **Enddatum** („Wiederholen bis"). Die Vorkommen werden aus dem Starttermin berechnet; nur die
  künftigen (ab heute) werden angezeigt.
- **iCal-Export (.ics):** **Jedes angemeldete Konto** (auch „beschränkt") kann einen Termin über
  **„⬇ iCal"** herunterladen und in den eigenen Kalender (Google, Apple, Outlook …) importieren.
  Der Button **„⬇ iCal"** in der Kopfzeile exportiert **alle** Termine auf einmal (inkl. Geburtstage,
  wenn deren Anzeige eingeschaltet ist). Bei einem **wiederkehrenden Termin** wird stets die
  **komplette Terminreihe** exportiert (als **RRULE**, nicht nur das angeklickte Vorkommen) – der
  Button ist dort mit **„⬇ iCal (Reihe)"** gekennzeichnet. Ganztagestermine werden als
  `VALUE=DATE` exportiert; **getimte Termine** als lokale Zeit ohne Zeitzone (*floating time*,
  wird vom Kalender als Ortszeit gelesen – spart eine `VTIMEZONE`-Definition und passt für den
  Verein im selben Zeitraum). Ohne Enduhrzeit wird **kein `DTEND`** gesetzt (Zeitpunkt-Termin).
  Die Datei wird abhängigkeitsfrei im Browser erzeugt.

Speicherung als `events`/`seqEvents` in `data/db.json` (Felder `date`, `text`, `place`,
`startTime`, `endTime`, `repeat`, `until`; `startTime === null` = ganztägig); Änderungen laufen
über die Live-Sync-Operationen `addEvent` / `updateEvent` /
`removeEvent` und erscheinen sofort bei allen angemeldeten Mitgliedern. Beim Update einer
bestehenden Datenbank ohne diese Felder startet der Kalender leer.

## GnuCash-Export

In der Kasse gibt es den Button **„⬇ GnuCash-Export (.gnucash)"**. Er ist für **alle
angemeldeten Rollen** verfügbar (reiner Lese-Export, verändert nichts) und lädt die Kasse als
**unkomprimierte GnuCash-XML-Datei** herunter, die GnuCash direkt öffnen kann.

Der Export bildet die Kasse als **doppelte Buchführung** ab (jede Buchung balanciert auf 0):

- **Aktiva → Kasse (Bargeld)** – der Bargeldbestand.
- **Aktiva → Forderungen an Mitglieder → [je Person ein Konto]** – der Saldo jeder Person.
- **Erträge → Mitgliedsbeiträge / Abwesenheitsstrafen / Spielabrechnung / Korrekturen**.
- **Eigenkapital → Anfangsbestände** – für die dokumentierten Anfangsbestände.

Zuordnung der Buchungen: Beitrag/Strafe/Spiel/Korrektur = Forderung an die Person gegen das
jeweilige Ertragskonto; Zahlung = Kasse gegen Forderung; Anfangsbestand (Person bzw. Kasse) =
Konto gegen Eigenkapital. Beträge stehen als Cent-Brüche (`…/100`). Endpunkt:
`GET /api/cash/gnucash` (alle Angemeldeten). Der Export ist ein Momentaufnahme-Snapshot und
stößt **keinen** automatischen Beitragslauf an.

> Hinweis: Die Datei wurde strukturell und buchhalterisch geprüft (wohlgeformtes XML, jede
> Transaktion ausgeglichen, Salden identisch mit der App-Ansicht). Ein finaler Gegencheck durch
> tatsächliches Öffnen in GnuCash wird empfohlen.

## Ausgaben aus der Kasse (z. B. Kegelfahrt)

Admin und Kassenwart können in der Kasse über **„＋ Ausgabe buchen"** eine Ausgabe erfassen
(Betrag, Datum, Zweck). Die Ausgabe **verringert den Bargeldbestand** und wird als Aufwand
gebucht (Buchungsart `expense`, `rosterId=null`).

Im Dialog lässt sich angeben, **wer von der Ausgabe profitiert hat** (Mehrfachauswahl aus dem
Spielerstamm). Das dient ausschließlich der **Statistik** – die Begünstigten werden **nicht**
belastet (keine Umlage). Der Ausgabebetrag wird für die Nutzen-Statistik gleichmäßig auf die
gewählten Begünstigten verteilt; die Kasse zeigt unter **„Ausgaben & Nutzen"** je Person die
Summe des Nutzens (für alle Rollen sichtbar). Eine dritte Kennzahl **„Ausgaben gesamt"** ergänzt
Kassenbestand und offene Forderungen.

Für den Ausgabebetrag gibt es eine einstellbare Vorgabe (Standard 35 €), die den Dialog vorbelegt (Einstellung „Standard-Ausgabe"). Eine bereits gebuchte Ausgabe lässt sich von Admin/Kassenwart nachträglich bearbeiten (Betrag erhöhen/senken, Zweck, Datum und Begünstigte) – Bargeldbestand und Nutzen-Statistik werden dabei automatisch neu berechnet.

Endpunkt: `POST /api/cash/expense { euro, date?, note, beneficiaries?[] }` (nur `canCash`). Bearbeiten: `POST /api/cash/expense/:id { euro, date?, note?, beneficiaries?[] }`.
Ausgaben lassen sich im Kassenbuch einzeln stornieren. Im **GnuCash-Export** erscheinen sie als
Buchung **Ausgaben (EXPENSE) gegen Kasse**; die Begünstigten stehen in der Buchungsbeschreibung.

## Matrix-Protokoll & verschlüsseltes Backup (optionaler Sidecar)

Im Ordner `matrix-backup/` liegt ein optionaler, **separater Python-Dienst**
(`matrix-nio`), der jede Änderung in einen Matrix-Raum protokolliert und nach
Änderungen ein **Ende-zu-Ende-verschlüsseltes Backup** von `db.json` hochlädt – nur
für die Raummitglieder lesbar. Er liest `data/db.json` nur und lässt die
abhängigkeitsfreie Node-App unverändert. Einrichtung siehe `matrix-backup/README.md`.

## Matrix-Login (Anmeldung per Login-Link)

Wer den Sidecar betreibt, kann sich **statt per Passwort** über einen Login-Link
anmelden, den der KKK58-Bot in einen persönlichen Matrix-Chat schickt.

**Einrichten (je Mitglied, einmalig):**

1. In der App **oben auf den eigenen Namen** klicken → **Matrix-Login** →
   **„Bestätigungscode erzeugen"**. Die App zeigt einen Code der Form `KKK-XXXX-XXXX`
   (plus Bot-MXID und `matrix.to`-Link), **5 Minuten** gültig.
2. Im Matrix-Client einen **neuen privaten Chat mit dem KKK58-Bot** starten und ihm den
   Code als **erste Nachricht** schicken – erst dadurch entsteht der Raum. Der Sidecar
   nimmt die Einladung automatisch an (nach spätestens einem Poll-Intervall, Standard
   15 s) und liest die Nachricht aus der Raum-Historie.
3. Groß-/Kleinschreibung, Leerzeichen und Bindestriche im Code sind egal.
4. Der Sidecar reicht die Nachricht an die App weiter; die App merkt sich
   **Raum-ID des Chats** und **Absender-MXID**, trägt die MXID bei der zugeordneten
   Person im **Verzeichnis** ein (bei Änderung inkl. Einladung in den Vereinsraum) und
   bestätigt im Chat. Die Seite in der App aktualisiert sich von selbst.

Da der Code nur im eingeloggten Browser sichtbar ist und die MXID vom Homeserver als
Absender kommt, sind damit Konto, Chat-Raum **und** Matrix-ID gleichzeitig nachgewiesen.

**Anmelden:** Auf dem Login-Screen **„Kein Passwort? Login-Link per Matrix anfordern"**
wählen und **Benutzername oder Matrix-ID** eingeben. Der Bot schickt einen **5 Minuten
gültigen, einmal verwendbaren** Login-Link in den verknüpften Chat. Der Link geht immer
nur in den **verifizierten Raum**, egal ob Benutzername oder MXID eingegeben wurde – die
MXID ist daher nur ein bequemer Nachschlage-Schlüssel und muss serverseitig eindeutig
sein.

**Technik/Sicherheit:**

- Node-App und Sidecar tauschen die Nachrichten über **Datei-Spools** aus
  (`KKK_OUTBOX_DIR` App → Bot, `KKK_INBOX_DIR` Bot → App); die Node-App bleibt
  abhängigkeitsfrei, der Sidecar sendet **verschlüsselt**.
- Der Sidecar leitet nur Nachrichten weiter, die **nicht** aus dem Vereinsraum stammen,
  aus einem Raum mit **höchstens 2 Mitgliedern** kommen, nicht vom Bot selbst sind, nicht
  älter als 5 min sind und wie ein `KKK-`-Code aussehen.
- Codes (5 min, 40 Bit) und Login-Links (5 min) sind kurzlebig und einmal einlösbar; der
  Verknüpfungscode wird nur **gehasht** in `db.json` gehalten (`matrixPending`). Falsche
  Codes werden je Absender begrenzt (max. 10 Fehlversuche in 10 min, danach Funkstille).
- Ist eine MXID bereits mit einem anderen Konto verknüpft, wird die Verknüpfung abgelehnt.
- **„Verknüpfung entfernen"** (oder Neu-Verknüpfen mit einem anderen Chat): der Bot
  schickt eine kurze Abschiedsnachricht und **verlässt den bisherigen Chat-Raum**. Der
  Vereinsraum ist davon ausgenommen, ebenso ein Raum, den noch ein anderes Konto nutzt.
- Ist der Bot in einem Raum **allein** (Nutzer hat den Chat verlassen), verlässt er ihn
  ebenfalls; eine Verknüpfung auf diesen Raum wird in der App gelöst. Geprüft wird
  ereignisgesteuert (nur nach Austritten/Beitritten, einmal beim Start) anhand des
  lokalen Sync-Zustands – ohne zusätzliche Server-Abfragen.
- Die Login-Anforderung antwortet **immer generisch** – kein Rückschluss, ob ein Konto
  existiert oder verknüpft ist.
- Für absolute Login-Links `KKK_PUBLIC_URL` setzen (siehe Abschnitt 2).
- Datenmodell (Ergänzung in `data/db.json`): pro Konto `matrix`
  (`{ roomId, mxid?, verified }`) bzw. `matrixPending`; Liste `magic` für offene
  Login-Tokens. `magic` und `matrixPending` werden aus dem Matrix-Backup entfernt
  (`sanitize_db`).

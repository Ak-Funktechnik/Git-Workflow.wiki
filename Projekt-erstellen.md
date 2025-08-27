# Neues Repository erstellen

<img width="505" height="353" alt="grafik" src="https://github.com/user-attachments/assets/d9b16ca9-fb15-457f-b206-e09e90a28e94" />

## Dateien hochladen

* Im Dropdown-Menü Datei hinzufügen auswählen
* Datei hochladen
* Alle Dateien, die benötigt werden über Drag & Drop in den Browser ziehen
* Änderungen committen

## Dateien im lokalen Verzeichnis über die Befehlszeile verwalten (empfohlen)
### Lokales Verzeichnis anlegen

* git-bash öffnen
* _git clone_ kopiert das komplette Verzeichnis für die lokale Bearbeitung
* _git remote -v_ zeigt an, ob die Remote-Verbindung zu GitHub richtig eingerichtet ist. 
> (fetch) zeigt an, welches Repository zum holen der Remote-Daten auf das lokale Verzeichnis vorgesehen ist
> (push) zeigt an, auf welches Remote Repository geschrieben wird
* falls hier nicht das richtige Remote Repository angezeigt wird, kann das mit _git remote add origin_ nachgeholt werden

### Änderungen aus dem Remote Verzeichnis ins lokale Verzeichnis holen

* _git fetch origin_ holt alle Änderungen aller Branches ins lokale Verzeichnis. Will man nur einen Branch holen, dann mit _git fetch origin main_
* _git pull_ mergt die geholten Änderungen in den aktuellen Branch (git pull wirkt nur auf den aktuellen Branch)

### Änderungen des lokalen Verzeichnisses in das Remote Verzeichnis laden

* mit _git commit -m "comment"_ werden alle Änderungen der Dateien unter Versionsverwaltung committed.
* mit _git push REMOTE-NAME BRANCH-NAME_ (z.B. _git push origin myBranch_)
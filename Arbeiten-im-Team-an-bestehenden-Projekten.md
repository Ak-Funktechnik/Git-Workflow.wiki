# Lokales Verzeichnis erstellen

Wie im Punkt Projekt anlegen schon erwähnt, wird das Remote Repository ins lokale Verzeichnis kopiert und auf den neuesten Commit des Main Branches synchronisiert.

```
git clone 
git remote -v zeigt an, ob die Remote-Verbindung zu GitHub richtig eingerichtet ist
git remote add origin (optional) falls die Remote-Verbindung nicht richtig ist 
git fetch origin
git pull origin main oder git reset --hard origin/main
```

## Einen eigenen feature-branch erstellen

Keine Änderung wird direkt auf den Main Branch committed. Dazu erstellt jeder Mitarbeiter seinen eigenen Branch. Je nach Größe der Änderung kann eine Änderung auch einen eigenen Branch haben. 
Dazu wird zunächst der main-Branch ausgecheckt und dann auf dieser Grundlage ein neuer Branch erstellt

```
git checkout main
git checkout -b new-feature
```
> Für eine bessere Lesbarkeit der Branches könnte man die Feature-Branches wie folgt benennen: Initialien_Beschreibung, z.B. mf_neuesFeature

## Am Projekt arbeiten

Nachdem der eigene Branch ausgecheckt wurde, kann die Arbeit regelmäßig gesichert werden:
```
git commit -m "Kommentar"
git push -u origin new-feature bzw. git push
```
Mit git commit wird der Zwischenstand **lokal** committed. Mit dem push Befehl wird das Remote Repository mit dem lokalen Branch überschrieben.

## Ein Feature mit einem Pull Request abschließen

Nachdem die Arbeit beendet ist, wird ein Pull-Request ausgelöst. Ein Pull-Request ist in Git-Hub die Anfrage, Änderungen eines Branches mit einem anderen zusammenzuführen. 
Wird der Pull-Request akzeptiert, werden die Änderungen auf den Main-Branch gemergt.
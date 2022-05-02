git erzeugt die Datei .gitconfig im Home-Verzeichnis mit folgendem Inhalt:

````
[user]
        name = dabmake
        email = dab@ct.de
````

Die Konfiguration lässt sich abfragen:

````
dab@dab-Alpha:~/anki_ws$ git config --list
user.name=dabmake
user.email=dab@ct.de
core.repositoryformatversion=0
core.filemode=true
core.bare=false
core.logallrefupdates=true
````

Bislang ist noch nichts weiter mit git versioniert, wie folgender Befehl zeigt

````
dab@dab-Alpha:~/anki_ws$ git status

Auf Branch master

Noch keine Commits

Unversionierte Dateien:
  (benutzen Sie "git add <Datei>...", um die Änderungen zum Commit vorzumerken)

    drive.py
    image.py
    ruler.py

nichts zum Commit vorgemerkt, aber es gibt unversionierte Dateien
(benutzen Sie "git add" zum Versionieren)
````

Nun können wir Dateien zur Staging Area hinzufügen, und zwar mit git add -A oder git add . Im Unterschied zur letzteren Schreibweise fügt die erstere ALLE neuen und geänderten Dateien hinzu, auch die in Unterordnern.

````
dab@dab-Alpha:~/anki_ws$ git add -A
dab@dab-Alpha:~/anki_ws$ git status
Auf Branch master

Noch keine Commits

zum Commit vorgemerkte Änderungen:
  (benutzen Sie "git rm --cached <Datei>..." zum Entfernen aus der Staging-Area)

    neue Datei:     drive.py
    neue Datei:     image.py
    neue Datei:     ruler.py
````

Prinzipiell kann man Dateien erst in der Staging Area (index) sammeln und ggfs wieder rausnehmen. Damit ist man flexibler in der Vorbereitung der zu veröffentlichenden Daten für die nächste Version (Head), sprich Commit. Damit kann man zwar alle lokalen Daten ändern, ist aber nicht gezwungen, alle gleichzeitig zu “veröffentlichen”, sondern nur eine Auswahl.

````
git commit -m "add first scripts"
[master (Basis-Commit) 163443b] add first scripts
 3 files changed, 147 insertions(+)
 create mode 100644 drive.py
 create mode 100644 image.py
 create mode 100644 ruler.py
````

In diversen Ordner und Dateien haben sich nun Dinge verändert. Die drei Skripte sind in das Versioncontrol-System in die aktuelle Version eingegangen (HEAD).


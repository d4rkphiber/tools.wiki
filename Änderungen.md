# Dateien ändern

lädt man eine geänderte Datei auf github hoch, so kann man dort unter den einzelnen Dateien und dem den Punkt History die Änderungen einsehen. Alle comitteten Version sind in einer Liste zu finden. Klick man auf die Option mit den ID, so zeigt github die diff-Datei an, die sich auch zum Patchen benutzen lässt.

![](https://github.com/d4rkphiber/tools/blob/main/images/github-hist.png?raw=true)

So sehen die diffs aus

![](https://github.com/d4rkphiber/tools/blob/main/images/gitdiff.png?raw=true)

# Änderungen rückgängig machen

Wir haben im lokalen Verzeichnis die Datei drive.py verändert, merken aber, dass das keine gute Idee war. Mit git checkout lässt sich das reparieren

````
dab@dab-Alpha:~/anki_ws$ git status
Auf Branch master
Änderungen, die nicht zum Commit vorgemerkt sind:
  (benutzen Sie "git add <Datei>...", um die Änderungen zum Commit vorzumerken)
  (benutzen Sie "git checkout -- <Datei>...", um die Änderungen im Arbeitsverzeichnis zu verwerfen)

    geändert:       drive.py

keine Änderungen zum Commit vorgemerkt (benutzen Sie "git add" und/oder "git commit -a")

dab@dab-Alpha:~/anki_ws$ git checkout -- drive.py

dab@dab-Alpha:~/anki_ws$ git status
Auf Branch master
nichts zu committen, Arbeitsverzeichnis unverändert
````
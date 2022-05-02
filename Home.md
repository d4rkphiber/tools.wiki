Anlegen user id

`git config --global user.email "dab@ct.de"`
`git commit -m "changed system/openssl to pts/openssl"`
`[master 6a3acf1] changed system/openssl to pts/openssl`
 `1 file changed, 1 insertion(+), 1 deletion(-)`
`dab@dab-Predator:~/Makebench/single-board-computer$`

zum Repo pushen

`git push origin master`
`Username for 'https://github.com': `
`Password for 'https://dabmake@github.com': `
`Zähle Objekte: 4, Fertig.`
`Delta compression using up to 8 threads.`
`Komprimiere Objekte: 100% (3/3), Fertig.`
`Schreibe Objekte: 100% (4/4), 350 bytes | 0 bytes/s, Fertig.`
`Total 4 (delta 2), reused 0 (delta 0)`
`remote: Resolving deltas: 100% (2/2), completed with 2 local objects.`
`To https://github.com/dabmake/Makebench`
   `3b9af85..6a3acf1  master -> master`
`dab@dab-Predator:~/Makebench/single-board-computer$`

Gelöschte Dateien committen

`dab@dab-Predator:~/Makebench$ rm -rf singe-board-computer/`
`dab@dab-Predator:~/Makebench$ ls`
`README.md  single-board-computer`
`dab@dab-Predator:~/Makebench$ git add *`
`dab@dab-Predator:~/Makebench$ git commit -m "removed double folderl"`
`Auf Branch master`
`Ihr Branch ist auf dem selben Stand wie 'origin/master'.`
`Änderungen, die nicht zum Commit vorgemerkt sind:`
    `gelöscht:       singe-board-computer/suite-definition.xml`

`keine Änderungen zum Commit vorgemerkt`
`dab@dab-Predator:~/Makebench$ git add -u`
`dab@dab-Predator:~/Makebench$ git commit -m "removed double folderl"`
`[master 10c639c] removed double folderl`
 `1 file changed, 77 deletions(-)`
 `delete mode 100644 singe-board-computer/suite-definition.xml`
`dab@dab-Predator:~/Makebench$ git push origin master`
`Username for 'https://github.com': dabmake`
`Password for 'https://dabmake@github.com': `
`Zähle Objekte: 2, Fertig.`
`Delta compression using up to 8 threads.`
`Komprimiere Objekte: 100% (2/2), Fertig.`
`Schreibe Objekte: 100% (2/2), 271 bytes | 0 bytes/s, Fertig.`
`Total 2 (delta 0), reused 0 (delta 0)`
`To https://github.com/dabmake/Makebench`
   `6a3acf1..10c639c  master -> master`
`dab@dab-Predator:~/Makebench$`


Neues Repo für Python-Skripte für Anki Vector

`dab@dab-Alpha:~/anki_ws$ ls -al`
`insgesamt 20`
`drwxr-xr-x  2 dab dab 4096 Feb  9 12:24 .`
`drwxr-xr-x 31 dab dab 4096 Feb  7 00:29 ..`
`-rw-r--r--  1 dab dab 2566 Feb  8 20:00 drive.py`
`-rw-r--r--  1 dab dab  975 Feb  9 12:24 image.py`
`-rw-r--r--  1 dab dab 1056 Jan 19 09:16 ruler.py`

3 Dateien mit unterschiedlich langen Skripten

`dab@dab-Alpha:~/anki_ws$ git init`
`Leeres Git-Repository in /home/dab/anki_ws/.git/ initialisiert`

`dab@dab-Alpha:~/anki_ws$ ls -al`
`insgesamt 24`
`drwxr-xr-x  3 dab dab 4096 Feb 10 11:48 .`
`drwxr-xr-x 31 dab dab 4096 Feb  7 00:29 ..`
`-rw-r--r--  1 dab dab 2566 Feb  8 20:00 drive.py`
`drwxr-xr-x  7 dab dab 4096 Feb 10 11:48 .git`
`-rw-r--r--  1 dab dab  975 Feb  9 12:24 image.py`
`-rw-r--r--  1 dab dab 1056 Jan 19 09:16 ruler.py`

hinzugekommen ist ein Versteckter Ordner names .git

`dab@dab-Alpha:~/anki_ws$ cd .git`
`dab@dab-Alpha:~/anki_ws/.git$ ls -al`
`insgesamt 40`
`drwxr-xr-x 7 dab dab 4096 Feb 10 11:48 .`
`drwxr-xr-x 3 dab dab 4096 Feb 10 11:48 ..`
`drwxr-xr-x 2 dab dab 4096 Feb 10 11:48 branches`
`-rw-r--r-- 1 dab dab   92 Feb 10 11:48 config`
`-rw-r--r-- 1 dab dab   73 Feb 10 11:48 description`
`-rw-r--r-- 1 dab dab   23 Feb 10 11:48 HEAD`
`drwxr-xr-x 2 dab dab 4096 Feb 10 11:48 hooks`
`drwxr-xr-x 2 dab dab 4096 Feb 10 11:48 info`
`drwxr-xr-x 4 dab dab 4096 Feb 10 11:48 objects`
`drwxr-xr-x 4 dab dab 4096 Feb 10 11:48 refs`

`Die Daten und Ordner enthalten im Moment eher nur Dummy-Daten und müssen/sollten konfiguriert werden. Da wir planen, später das Repo auf Github zu pushen, konfigurieren wir die Nutzerdaten. Die kann man in die Datei config für jedes Repo einzeln schreiben, oder global mit folgenden Befehlen anlegen.`

dab@dab-Alpha:~/anki_ws$ git config --global user.name "dabmake"
dab@dab-Alpha:~/anki_ws$ git config --global user.email "dab@ct.de"


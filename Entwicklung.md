#  Git-Befehle

### Git Pull

`git pull remotename branchname` aktualisiert das lokale Repo mit dem von Github. Vorher bitte alle Änderung einchecken/commiten. Sollte jedes mal bevor Ihr an webtrack beginnt zu arbeiten gemacht werden Bei Merge-Errors abbrechen mit `git merge --abort`

### Git Add

Damit kann man einzelne Dateien in den Index schieben. Der Index kann danach als ganzes committet werden.`git add .` nimmt alle geänderten Dateien auf den Index, `git add dateiname` nur den gewünschten Dateiname

### Git Commit

Das lokale Repository wird mit allen Dateien im Index aktualisiert, das aus Github noch nicht! Danach sollte noch ein vernünftiger und selbsterklärender Kommentar erfasst werden. Befehl: `git commit`

### Git Remote

Mit `git remote -v` kann man die Remote-Verbindung anzeigen lassen, in unserem Fall das Repo auf Github.

### Git Status

`git status` Zeigt den aktuellen Status des lokalen Repositories. Rot sind alle veränderten und hinzugefügten Dateien, die noch nicht geaddet wurden. Grün sind die geaddeten Dateien.

### Git Log

`git log` zeigt alle Commits an im lokalen Repo.

#Yoeman

###Route-Generator

###Controller-Generator
**Die Erstellung der Vorlesungsunterlagen am Beispiel "Wissenschaftliche Methodik - Quantitative Datenanaylse" (WMQD):**

# Welche Skriptfassungen gibt es?

Die Vorlesungsskripte gibt es in den Versionen 
* **DozentenSkript** - enthält Übungsaufgaben inkl. der Lösungen, 
* **StudierendenSkript** - enthält Übungsaufgaben ohne Lösungen, sowie 
* **LösungsSkript** - enthält lediglich die Lösungen der Übungsaufgaben.

# Wie erstelle ich alles auf einmal?

Die Skriptfassungen für das Digitale Live-Studium werden über die `makerender.bat` oder `makerender.sh` Datei erstellt. 

## Verwendung der .bat oder .sh Datei
Beim erstmaligen Verwenden der .bat-Datei oder ggf. nach einem Update von R:
* Öffnen Sie die .bat Datei und passen Sie in Zeile 8 den Pfad und die R-Version so an, dass er auf Ihre lokal installierte R Installation verweist: 
```
set RSCRIPTEXE="%ProgramFiles%\R\R-4.2.2\bin\x64\Rscript.exe"
``` 
Falls R nicht standardmäßig unter "C:\Program Files" installiert sein sollte, müsste der Pfad `%ProgramFiles%` also entsprechend angepasst werden (z.B. `C:\Benutzer\Programme` o.ä.).

Zur Verwendung der .bat Datei wird das Terminal benutzt: 
* Falls das Terminal direkt in RStudio verwendet wird und dieses auf Git Bash eingestellt sein sollte (an der farbigen Pfaddarstellung zu erkennen), muss zunächst zur Eingabeaufforderung umgeschaltet werden. Hierzu kann man im Terminal `> cmd` eingeben und abschicken.
* Ist der Pfad zur R-Installation korrekt gesetzt, kann man sich im Terminal mit dem Befehl `> makerender --help` die Parameter anzeigen lassen, mit denen verschiedene Optionen für die Erstellung der Unterlagen angegeben werden können. Dies ist zugleich ein guter Test, ob Pfad und Versionsnummer korrekt gesetzt sind und die Installation von R gefunden wird. Andernfalls erhält man statt der Anzeige der Hilfe eine Fehlermeldung.
* Mit dem Befehl `> makerender.bat WissMethoden-QuantitativeDatenanalyse` wird zunächst mit den bereits vorhandenen Voreinstellungen das Skript zur Vorlesung in allen drei Fassungen (Dozierenden-, Studierenden und Lösungsskript) erstellt. Der Name der Vorlesung entspricht dem Namen der zugehörigen Rmd-Datei.

Folgende Parameter aus der `> makerender --help` Ausgabe können für die Ausführung mit angegeben werden:

```
Options: 
        -h, --help 
                show this help message and exit
        -v, --verbose
                Erweiterte Ausgabe von Laufzeitinformationen
        -c, --clean
                Zu Beginn alle temporären Dateien löschen 
        -d, --dls
                Erzeugen eines DLS Skripts
        -s SEMESTER, --semester=SEMESTER
                Semesteranagabe einstellen
        -o STUDIENORT, --studienort=STUDIENORT
                Studienort einstellen
        -l LECTURER, --lecturer=LECTURER
                Vortragende:n einstellen
        -a AUTHOR, --author=AUTHOR
                Vortragende:n einstellen
        -e LATEX-ENGINE, --lates-engine=LATEX-ENGINE
                LaTeX engine [xelatex/pdflatex/lualatex]
        --layout=LAYOUT
                Layout [FOM/eufom]
        -m MIDFIX, --midfix=MIDFIX
                Wird zwischen dem Dateinamen und der Endung eingefügt
        --nostudi
                Studierendenskript nicht erstellen
        --nolsg
                Lösungsskript nicht erstellen
```

## .bat-Datei ausführen
Wenn Sie nun z. B. die drei Skriptversionen für WMQD für das Sommersemester 2023 und den Studienort Essen erstellen wollen, können Sie dies über folgenden Befehl in der Kommandozeile anfordern:

**Prüfungsleistungen korrekt?** 

Überprüfen Sie die Prüfungsleistungen in der Datei `Inhalte/xxx-Organisatorisches.Rmd` - Zeilen 43-56 - auf Korrektheit / Aktualität, wobei `xxx` für die jeweilige Vorlesung (*WMQD, WM, QMEval, DES, QFM*) steht.


**_Soll noch personalisiert werden?_**

Dann zunächst noch in der `makerender.R` Datei Zeile 27 `ShowPrivate` auf `TRUE` setzen und die Dateien `Inhalte/private/private.R` und `Inhalte/private/private-Vorstellung.Rmd` anpassen. 
<br> _Siehe Wiki-Eintrag: **Erstellen einer privaten Vorstellung**_

**_Soll noch ein Vorlesungszeitplan eingebaut werden?_**

Dann noch in der `makerender.R` Datei in Zeile 34 `showVorlesungsplan` auf `TRUE` setzen und die Datei`Vorlesungstermine/xxx-default.Rmd` anpassen. 
<br> _Siehe Wiki-Eintrag: **Erstellen eines Vorlesungszeitplans**_

> **Dann:**
> ```
> > makerender.bat -s "SoSe 2023" -o "Essen" WissMethoden-QuantitativeDatenanalyse
> ```
>
> oder analog:
>
> ```
> > makerender.bat --semester="SoSe 2023" -studienort="Essen" WissMethoden-QuantitativeDatenanalyse
> ```
>
> Es werden standardmäßig alle drei Skriptfassungen erstellt. Mit den Parametern `--nostudi` und `--nolsg` kann jeweils die Studi- oder Lösungsversion ausgeschlossen werden. 

***
**Hinweis**: Genauso kann die `.sh`-Datei verwendet werden. Hier muss in der sh-Datei nichts weiter geändert werden. Die Angabe der Optionen erfolgt genauso wie bei der `.bat`-Datei.

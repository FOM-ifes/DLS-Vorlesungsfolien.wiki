# Fehlermeldungen und deren mögliche Ursachen

## Probleme mit `pandoc`/`LaTeX`

Ab und zu kommt es vor, dass folgende Fehlermeldung beim Übersetzen von R Markdown-Dokumenten auftritt:
```
Error producing PDF.
! Undefined control sequence.
<argument> ...onnumber title}\insertsectionnumber  
                                                  \hspace *{0.15em}}{\usebea...
l.269 ...anisatorisches}\label{organisatorisches}}

Error: pandoc document conversion failed with error 43

```

**Mögliche Fehler und Lösungen:**

1. Sehr oft lässt das auch eine veraltete oder schlecht gewartete LaTeX-Distribution schließen.
   
   Aktualisieren Sie ihre Pakete und Latex-Distribution! 

2. Eine veraltete Version des LaTeX-Pakets `beamer` könnte hier vorliegen. Update des `beamer` Pakets auf mindestens Release 3.57 dringend empfohlen!

***

## Probleme mit `panflute.py`

**Fehlermeldung:**

```
Traceback (most recent call last):
  File "typography.py", line XX, in <module>
    import panflute as pf
ModuleNotFoundError: No module names 'panflute'
Error running filter typography.py:
terminateProcess: permission denied (Permission denied)
Fehler: pandoc document conversion failed tieh error 83
[...]
```

**Mögliche Fehler und Lösungen:**

1. Die Pyhton Bibliothek `panflute` ist nicht oder nicht korrekt installiert.
   - Prüfen Sie ob Ihrem System Python 3.6 (oder später) richtig installiert wurde.
   - Installieren Sie das Paket `panflute` mit dem Befehl
```
pip install panflute
``` 
2. In einigen Versionen von `pip`(insbesondere unter Windows-Systemen) gibt es Probleme, wenn Teile des Pfads aus Umlauten bestehen.
    - Vermeiden Sie Umlaute im Pfad! - Notfalls bitte alles an einen Ort verschieben, der keine Umlaute enthält!

3. Auf macOS Systemen ist ein systemeigenes Python 2.7 vorinstalliert, welches nicht zu löschen ist aber leider oft zu Problemen führt. Wichtig ist, welches Python aus der R Shell heraus aufgerufen wird. Das sollte "python3" sein. Installieren Sie in Fällen in denen es Probleme gibt `panflute` ggf. wie folgt:
```
python3 -m pip install panflute
```

4. Auf macOS Systemen kann es sehr, sehr nützlich sein die System-Variable `RETICULATE_PYTHON` mit dem Pfad zur Wunschversion von Python vorgelegen. Eine gute Methode das zu machen ist die Datei `.Renviron` im Nutzer-Hauptverzeichnis. Tipp: Nutzen Sie den R Befehl 
`usethis::edit_r_environ()` um die Datei ggf. zu erstellen und zu editieren. Liegt das gewünschte Python z.B. an Pfad `/usr/local/bin/python3` so wäre die Zeile `RETICULATE_PYTHON=/usr/local/bin/python3` der Datei hinzuzufügen!


5. Sollte auf macOS Systemen das übersetzen der Skripte mit Hilfe des Kommandos `Rscript makerender.R` von einem Terminal aus funktionieren, aber innerhalb von RStudio bzw. mit dem Knitr-Button nicht funktionieren, so kann die folgende Zeile, eingegeben im Terminal, mitunter Hilfe bringen:
```
touch ~/.Renviron | R_PATH="PATH=$PATH" | echo $R_PATH >  ~/.Renviron
```


***

## Veraltete LaTeX-Hilfsdateien  

**Fehlermeldung:**


```
! Package babel Error: You haven't defined the language * yet.

Fehler: LaTeX failed to compile [...] for more info.
```

**Mögliche Ursache:**

Ein Wechsel der `pdf-engine` von **XeLaTeX** zu **pdfLaTeX** oder umgekehrt. (Auch herforgerufen durch eine Änderung in der `_output.yaml` nach einem *pull*.)

**Mögliche Lösung des Problems:**

Alle von (La-)TeX erzeugten Hilfsdateien löschen! Z.B. mit dem R skript "clean-up.R"

```
> source("clean-up.R")
```

Das Skript löscht für unsere Rmd-Skripte alle überflüssigen und erzeugbaren Hilfsdateien im Hauptverzeichnis. Auch die knitr Verzeichnisse `*_files` und `*_cache` werden gelöscht. Nicht aber die erzeugten PDF-Dokumente der R Markdown Dateien.


***

**Stand: 26. Feb. 2020 (nm)**
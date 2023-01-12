# Vorbereitung zur Folienerstellung
Wenn das VL-Vorlesungsfolien Repo als ZIP-Ordner vorliegt, muss dieser zunächst in einem lokalen Ordner entpackt werden.

In RStudio dann das _Working Directory_ auf diesen Ordner einstellen.

Anschließend können die Dateien verwendet und die Unterlagen erstellt werden wie in den Abschnitten **Eine Vorlesung, drei Skripte** oder **Erstellen eines einzelnen Skriptes** beschrieben.

***
## Bekannte Probleme und deren Lösung

### Rechte Probleme mit *nix und macOS

Treten beim Ausführen von knitr z.B. folgende Fehlermeldungen auf:

```
Error in file(file, ifelse(append, "a", "w")) : 
  cannot open the connection
Calls: <Anonymous> ... createPrivateYaml -> file -> .handleSimpleError -> h -> cat -> file
In addition: Warning messages:
1: In file(privymlfn, "w", encoding = "UTF-8") :
  cannot open file './private.yaml': Permission denied
2: In file(file, ifelse(append, "a", "w")) :
  cannot open file 'WissMethoden-QuantitativeDatenanalyse.knit.md': Permission denied
Execution halted
```

Dann liegt ein Rechteproblem vor! 

**Kurz:** Knitr hat keine Schreibrechte auf dem Verzeichnis / Ordner.

**Lösung:** Mit einem Terminal und root-Rechten kann man das Problem sehr einfach lösen:

Sie sollten sich nun in dem Verzeichnis befinden, in dem Sie das ZIP-Archiv entpackt haben. Nennen wir es "Vorlesung". Wechseln Sie in das Wurzel-Verzeichnis mittels:


```
> cd ..
```

Nun ändern Sie die Rechte mittels:

```
> sudo chmod -R 777  Vorlesung
> sudo chmod -R 777  Vorlesung/*
```

Dafür ist ggf. die Angabe des Administrator-Passwortes nötig! Ggf. geht is u.U. auch ohne das `sudo` am Anfang. -- Falls nicht, wenden Sie sich bitte an einen Administrator des Systems auf dem Sie arbeiten und lassen Sie sich das Verzeichnis freischalten.

Danach sollten die Rechte angepasst sein und der knitr-Vorgang problemlos durchlaufen.


### Copy&Paste Fehler bei Befehlen:

Es kann bei der Ausführung von Befehlen ab und zu Probleme geben. Z.B.:

Kann der Befehl
```
> chmod -R 777 Vorlesung
```
vom System mit einem
```
 chmod: Invalid file mode: –R
```
quittiert werden. 

Der Grund ist ein "Copy&Paste"-Fehler besonderer Art. 

**Kurz:** Das "-" Zeichen wurde -- aus welchem Grund auch immer -- durch ein "–" ersetzt.

Manche Systeme ersetzen in der Darstellung ein gewöhnliches Minuszeichen (Unicode simple dash (U+002D, hypen-minus)) durch einen verlängerten Gedankenstrich (Unicode em dash (U+2013)). 

**Lösung:** Schreiben Sie den Text von Hand neu! Auf der Tastatur ist in der Regel nur das Minuszeichen "-" und nicht der Gedankenstrich "–" zu finden. 

*Bemerkung:* Darum schreiben wir in Rmarkdown Gedankenstriche auch mit "--"! 
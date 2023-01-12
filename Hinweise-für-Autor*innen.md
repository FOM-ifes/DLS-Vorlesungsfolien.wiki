## Änderungen

1. Kleinere Verbesserungen: Einfach machen
2. Bei größeren Änderungen oder bei Widerspruch: Konsensdiskussion mit Frist (Also wenn es nicht drängend ist eine Woche oder zwei Wochen. Bei sehr drängenden Fragen auch 2-3 Tage. Ich denke das sollte reichen.)
3. Ist dann ein Konsens erreicht gut, wenn nicht: Abstimmung. Klassischer weise wird ja im Internet mit ":+1" bzw ":-1" abgestimmt, zum Glück wird hier daraus ja +1 und -1. ;-) Kommt auch dabei nichts heraus, also zum Beispiel ein Patt, dann:
4. Entscheidung durch die/den Verantwortliche*n. Jede Rmd-Datei hat ja einen Verantwortlichen. Bei Patt-Situation sollten diese dann auch entscheiden. Was LaTeX-/Python-/R-Skripts angeht entsprechend. Sollte es keine Verantwortlichen geben in dem Bereich, dann:
5. Entscheidung durch die/den Modulleiter*in. Will diese/r nicht entscheiden, dann:
6. Entscheidung durch Karsten. Weil das meiste hier sowieso von ihm ist.


## Typografie

- Abkürzungen wie "z.B.", "s.o.", "m.a.W.", "i.d.R." bitte möglichst _ohne_ Leerzeichen schreiben!
  Grund: Der Filter "typography.py" sorgt dafür, dass zwischen den inneren Punkten und dem nachfolgendem Buchstaben hier ein typographisch korrektes -- halbes Leerzeichen eingefügt wird.

- Die Schräge "/" am Ende von Aufzählungen oder ähnlichem, wie z.B.: "un-/ regelmässig" oder "I/ II"
  Abweichend vom Duden haben wir uns auf "un- / regelmässig" und "I / II" geeinigt, wobei die Leerzeichen durch den Filter "typography.py" zu halben Leerzeichen umgewandelt werden. 
  Um es dem Filter einfach zu machen sollte der Autor "un-/ regelmässig" bzw. "I/ II" in seinem Text schreiben.

## Überblicksfassungen der Skripte erstellen

Ab und an möchte man den "include-exclude"-Filter umgehen, um zu sehen was alles an Skriptmaterial überhaupt vorhanden ist. Dazu dient z.Zt. der Filter "watermark.py". Er wird wie folgt eingebunden:

In der Datei "_output.yaml" werden die Zeilen

```
    - --filter
    - pandoc-filter/include_exclude.py
#    - --filter
#    - pandoc-filter/watermark.py
```

durch die Zeilen

```
#    - --filter
#    - pandoc-filter/include_exclude.py
    - --filter
    - pandoc-filter/watermark.py
```

ersetzt. Damit ist zum einen der "include_exclude"-Filter deaktiviert. Zum anderen der "watermark"-Filter aktiviert. Dieser schreibt in roten Buchstaben z.B. "DEPRECATED" oder "MASTER ONLY!" bzw. "BACHELOR ONLY!" auf die ansonsten gefilterten Seiten. So kann man einen Überblick erhalten was eigentlich aktuell noch in den Skripten versteckt ist.


## R-Pakete

- Es gehört zum guten Stil in seinem Bereich die notwendigen R-Pakete mit `library(...)` zu laden (nicht mit `require()`!) und die Paketnamen ohne Anführungszeichen anzugeben. 

  Also bitte so:

```
library(mosaic) 
library(tidyverse)
```

  und ***nicht*** so:

```
library("mosaic")    # SO NICHT!
library("tidyverse") # SO NICHT!
```

- Benutzte Pakete, die *nur* im eigenen Abschnitt Verwendung finden, bitte am Ende mit `detach()` wieder aus dem Speicher entfernen.

- Alle Pakete bitte in der Liste `prelude.csv` eintragen und ggf. Mindestversionsnummern eintragen.

## Mehrspaltiges Layout einer Seite

Das Markdown von Pandoc ermöglicht es uns, auch mehrspaltige Layouts für eine(n Teilbereich einer) Seite zu erstellen. Dafür stehen zwei Methoden bereit:

1. **Div-Blöcke** (benötigt die Erweiterung `native_divs`)
    Div-Blöcke sind besondere Abschnitte im Quelltext, die von Pandoc besonders verarbeitet werden. (Stichwort: Div-Blöcke im AST) Hier ist es möglich z.B. die Beamer typischen "Notes" zu schreiben, aber eben auch mehrspaltige Layouts zu erzeugen.
  
   Ein Div-Block zeichnet sich durch eine an HTML erinnernde Struktur aus:
```
<div class="columns">
  <div class="column" width="40%">
    Hier steht der Text und beansprucht 40% der Seitenbereite!
  </div>
  <div class="column" width="60%">
    Dieser Text wird rechts von dem vorherigen Text mit 60% der Seitenbreite gesetzt.
  </div>
</div class="columns">
```

Dieses Beispiel würde Pandoc nun bei der Zielsprache *beamer* in etwa in folgendes übersetzen:

```
\begin{columns}[t]
  \begin{column}{.4\textwidth}
     Hier steht der Text und beansprucht 40\% der Seitenbereite!
   \end{column}
   \begin{column}{.6\textwidth}
     Dieser Text wird rechts von dem vorherigen Text mit 60\% der Seitenbreite gesetzt.
   \end{column}
\end{columns}
```

2. **Fenced-Div-Blöcke** (benötigt die Erweiterung `fenced_divs`)

    Fenced-Div-Blöcke sind eine Markdown nähere Methode Div-Blöcke in (Pandoc-)Markdown zu integrieren, ohne dabei auf HTML-Syntax auszuweichen. Das Beispiel von oben sähe als Fenced-Div-Block wie folgt aus:

```
::::::::: {.columns}
::: {.column width="40%"}
    Hier steht der Text und beansprucht 40% der Seitenbereite!
:::
::: {.column width="60%"}
    Dieser Text wird rechts von dem vorherigen Text mit 60% der Seitenbreite gesetzt.
:::
:::::::::
```

Weitere Informationen über die genaue Syntax von Div- und Fenced-Div-Blöcken können dem [Pandoc-Benutzerhandbuch](https://pandoc.org/MANUAL.html#divs-and-spans) entnommen werden.

In unserem Project steht in der `_output.yaml` der Block
```
beamer_presentation:
  template: NULL
  toc: no
  md_extensions: +raw_tex+header_attributes+fenced_divs
```

welcher uns das Arbeiten mit `native_divs` (diese sind default für Pandoc und nicht deaktiviert!) und `fenced_divs` (sind mittels "+fenced_divs" hinzugefügt!) ermöglicht.


## Richtige mehrzeilige Zitate

Markdown nutzt die Email-Konventionen um mehrzeilige Zitate (aka *block quotation* oder net-deutsch *Blockzitat*) in einem Text zu ermöglichen.
Ein Blockzitat besteht aus einem oder mehreren Paragraphen oder anderen Block-Elementen (wie Listen oder Kopfzeilen), wobei jede Zeile mit einem ">" Zeichen und einem (optionalen) Leerzeichen beginnt.

```
> This is a block quote. This
> paragraph has two lines.
>
> 1. This is a list inside a block quote.
> 2. Second item.
```
führt zu:
> This is a block quote. This
> paragraph has two lines.
>
> 1. This is a list inside a block quote.
> 2. Second item.

Eine vereinfachte Form, welche das ">" Zeichen nur bei der ersten Zeile eines Blocks benötigt, gibt es auch:

```
> This is a block quote. This
paragraph has two lines.

> 1. This is a list inside a block quote.
2. Second item.
```
führt dabei zu:

> This is a block quote. This
paragraph has two lines.

> 1. This is a list inside a block quote.
2. Second item.


**WICHTIG!**
Leider hat die vereinfachte Konvention mehrere Nachteile! So wird bei der Verwendung von LaTeX/beamer die Leerzeilen als Ende eines Blockzitats interpretiert. Dies führt dazu, dass jede ">" - Zeile in eine eigene `blockquote`-Umgebung gesetzt wird. Leider ist der Abstand zwischen zwei solchen Umgebungen nicht groß genug und diese werden somit quasi aneinander gesetzt, was sehr unschön aussieht.

Daher müssen wir **alle** Blockzitate (über mehrere Zeilen) in der _nicht vereinfachten_ Form eingeben!


## Bilddateien einbinden

Um Bilddateien einzubinden müssen diese zunächst richtig in der Verzeichnisstruktur abgelegt sein. Jede Datei hat dafür ein eigenes Unterverzeichnis im Unterverzeichnis "/images/".

Möchte man nun die Datei "Bild.png" an einer Stelle im Rmd-Dokument laden, so macht man dies mit

```
knitr::include_graphics(file.path(pathToImages, "Bild.png"))
```

**Wichtig:**

1. Nicht mit `paste0()` arbeiten!

2. Bitte immer mit einer **kleingeschriebenen Endung**, also "Bild.png" und nicht "Bild" oder "Bild.PNG"


## Liste von Slide-Tags und Slide-Classes

Wir entwickeln eine Liste von Tags (Schlagwörter, Kategorien) für Folien, um den Folien Kategorien zuzuweisen. Die Liste ist noch in Bearbeitung und umfasst aktuell folgende Tags:

### Slide-Classes

Slide-Classes sind dafür da um einen Slide einer bestimmten Klasse von Slide zuzuordnen. Hierbei geht es primär um eine Design Entscheidung. Eine Folie soll z.B. als eine Übungsfolie gekennzeichnet werden.

**Beispiel:**
```
### Übung: Wieso eigentlich Slide-Classes {.exercise}

Das ist eine Übungsfolie!
```

Zur Zeit gibt es folgende Slide-Classes:

- exercise    (Übung)
- example     (Beispiel)
- disgression (Exkurs)

### Slide-Tags

Slide-Tags sind dafür da um eine Slide einer bestimmten Verwendung zuzuordnen Hierbei geht es primär darum ob diese Slide einer bestimmten Gruppe gezeigt werden soll oder nicht. 

*Wichtig:* Hierfür ist der *pandoc-filter* "include_exclude.py" nötig!

**Beispiel:**
```
### Das ist eine normale Folie

Eine normale Folie

### Erklärung nur für die Master-Studiengänge {include-only=master}

Nur für die Master-Studiengänge

### Erklärung nur für die Bachelor-Studiengänge {include-ony=bachelor}

Nur für die Bachelor-Studiengänge

### Für alle bis auf Master-Studengänge {exclude=master}

Für alle bis auf Master-Studiengänge

### Wieder eine ...

... normale Folie

```

Zum Einsatz der Tags:
- Eine Seite kann mehrere Tags bekommen
- Nicht alle Tags sind schon implementiert
- Aktuell ist das Tag oder die Tags einer Folie nicht auf der Folie ersichtlich (Todo)

### Wie man die Tags auswählt

Um einen Tag zu aktivieren muss er gesetzt werden. Dies geschieht am besten in der zugehörigen Haupt-R Markdown Datei. Zum Beispiel "WissMethoden-QuantitativeDatenanalyse.Rmd" hat zu Beginn folgende Zeilen:

```
---
title: "Wissenschaftliche Methoden -- Quantitative Datenanalyse"
tag:
    - bachelor
    - shiny
    - wmqd
---
```

Damit werden alle `bachelor`, `shiny` und `wmqd` tags aktiviert. 


## Keine Frame-Nummerierung für den aktuellen Frame

Es gibt eine Möglichkeit den aktuellen Frame nicht zu nummerieren. Die geht mittels einem lang bekannten, aber dennoch noch undokumentierten Befehl in `beamer` (seit 3.08) und wird wohl auch von `pandoc` unterstützt. (vgl. https://tex.stackexchange.com/questions/30461/beamer-nonumber-equivalent-for-slides/49805#49805 und https://github.com/josephwright/beamer/commit/ff70090f36b631667b472cfe675fc3514fe46f7e)

```
### Ohne neue Framenummer {.noframenumbering}

Dieser Frame würde keine neue Framenummerierung bekommen. 

```

## Schriftgrößen ändern leicht (?) gemacht.

Durch den Einsatz des `pandoc`-Filters `style.py` kann man Teile des Skriptes in anderen Schriftgrößen schreiben.
Dabei hat man aber nicht direkt Einfluss auf den Wert der Schriftgröße (z.B. 10pt, 14pt, 16pt), sondern kann für einen Bereich die vordefinierten und aufeinander abgestimmten Größenvorgaben (z.Zt. die aus LaTeX bekannten) auswählen.

**Beispiel:**

```
Das ist ein normaler Abschnitt!

::: {.small}
Dieser Abschnitt wird kleiner als der vorherige Abschnitt.
:::

::: {.tiny}
Dieseer Abschnitt ist winzig!
:::

::: {.large}
Dieser Abschnitt wir größer als alle vorherigen Abschnitte!
:::

::: {.huge}
Aber dieser ist noch größer!
:::
```

### Schriftgrößen in `style.py`

Zur Zeit stehen in `style.py` die folgenden Werte (classes) zur Verfügung:

Von _superklein_ bis **RIESIG** sortiert:

.tiny
.scriptsize
.footnotesize
.small
.normalsize
.large
.Large
.LARGE
.huge
.Huge

Dabei ist *.normalsize* der Standardwert. 

### Zur Technik

Die Bereiche werden in (sogenannte) *native DIV* - Blöcke gepackt. Hierzu müssen (mindestens 3) Doppelpunkte gefolgt von einem `{.WERT}` als Blockanfang und einer genauso langen Doppelpunktkette am Ende gesetzt werden. Es dürfen zwar DIV Blöcke geschachtelt werden, dann müssen sich die Längen der Doppelpunkteketten aber immer unterscheiden und der innere Block vor dem äußeren geschlossen werden.

**Beispiel:**

```
## Das geht!

::::: {.large}
Wichtiger Text, daher große Schriftart
:::: {.huge}
Noch wichtigere Passage!
::: {.tiny}
Unwichtiger Einschub!
:::
::::
Noch mehr wichtiger Text
:::::
```

Neben *native DIV*-Blöcken kennt `pandoc` auch *native SPAN*-Blöcke. Damit kann man dann quasi "wortgenau" die Schriftgröße anpassen.

**Beispiel**

```
Das ist [ein kleiner]{.small} [GROSSER]{.Large} Text!
``` 

## Schriftarten anpassen

Ähnlich zu den Schriftgrößen können auch Schriftarten geändert werden.

**Beispiel:**

```
[normal]{.normalfont} [roman]{.romanfont} [sanserif]{.sansserif} [teletype]{.teletype} [smallcaps]{.smallcaps}
[slanted]{.slanted} [upright]{.upright} [italic]{.italic}
```

## DIV-Blöcke ausrichten 

Mit Hilfe der von DIV Blöcken können auch Abschnitte wahlweise linkbündig (".justifiedright"), rechtsbündig (".justifiedleft") oder zentiert (".center") werden.

**Beispiel:**

```
Auch gibt es niemanden, der den Schmerz an sich liebt, sucht oder wünscht, nur, weil er Schmerz ist, es sei denn, es kommt zu zufälligen Umständen, in denen Mühen und Schmerz ihm große Freude bereiten können.

::: {.justifiedleft}
Um ein triviales Beispiel zu nehmen, wer von uns unterzieht sich je anstrengender körperlicher Betätigung, außer um Vorteile daraus zu ziehen? Aber wer hat irgend ein Recht, einen Menschen zu tadeln, der die Entscheidung trifft, eine Freude zu genießen, die keine unangenehmen Folgen hat, oder einen, der Schmerz vermeidet, welcher keine daraus resultierende Freude nach sich zieht? 
:::

::: {.justifiedright}
Auch gibt es niemanden, der den Schmerz an sich liebt, sucht oder wünscht, nur, weil er Schmerz ist, es sei denn, es kommt zu zufälligen Umständen, in denen Mühen und Schmerz ihm große Freude bereiten können. Um ein triviales Beispiel zu nehmen, wer von uns unterzieht sich je anstrengender körperlicher Betätigung, außer um Vorteile daraus zu ziehen? 
:::

Aber wer hat irgend ein Recht, einen Menschen zu tadeln, der die Entscheidung trifft, eine Freude zu genießen, die keine unangenehmen Folgen hat, oder einen, der Schmerz vermeidet, welcher keine daraus resultierende Freude nach sich zieht? Auch gibt es niemanden, der den Schmerz an sich liebt, sucht oder wünscht, nur, weil er Schmerz ist, es sei denn, es kommt zu zufälligen Umständen, in denen Mühen und Schmerz ihm große Freude bereiten können.
```




**Work in progress**
Hier findet sich eine Ansammlung von erprobten Tipps und Ideen, die verwendet werden können, um die Lehre mit den Foliensätzen zu bereichern: 

# Generell

- Wer mag, zu Beginn der ersten Vorlesung: Song Swartzman A, I want to teach you stats [https://www.causeweb.org/cause/resources/library/r1774/](https://www.causeweb.org/cause/resources/library/r1774/)
- In jeder Vorlesung: Hinweis: Quizze und Mitdenken und -schreiben dient dem Lernerfolg
- Anschreiben, Folien ergänzen.
- **Wichtig:** Im Master: Klarstellen, dass der eLearning Kompaktkurs Statistik vorausgesetzt wird.
- Auf Übungshefte [https://github.com/luebby/Datenanalyse-mit-R/tree/master/Uebungshefte](https://github.com/luebby/Datenanalyse-mit-R/tree/master/Uebungshefte) und Literatur hinweisen. 
- Für CRS (z.&#8239;B. [tweedback](https://tweedback.de/)) Timer verwenden (max. 2 min.). Evtl. jemanden, der es richtig hatte bitten zu erklären wie er/sie darauf kam.
- Konzept und &bdquo;Sinn&ldquo; anhand der Formeln und Befehle verdeutlichen &ndash; die Abstraktion ist gewollt.
- Vor der Vorlesung und in der Pause: Schleife mit den Organisatorischen Hinweisen. Siehe z.&#8239;B. &bdquo;Schleife-xxx.Rmd&ldquo;. 
- Bei Interesse: Es gibt auch ein Repo, indem individuelle Datenbasen für Empirische Projekte erzeugt werden.
- Auf FOM Charta verweisen: Nacharbeitung ist gerade hier wichtig. [https://www.fom.de/die-fom/fom-charta.html](https://www.fom.de/die-fom/fom-charta.html)
- Auf Workload &bdquo;Strukturiertes Eigenstudium&ldquo; hinweisen &ndash; und dass dies hier während des Semesters nötig ist.
- **Pausen** zum mitschreiben, Code eintippen etc. lassen &ndash; erst dann nochmal oder weiter erklären.
- Zu Beginn der einzelnen Vorlesung: zentrale Konzepte anhand der Wordcloud (Schleife!) wiederholen und verbinden.
- Für die offenen Übungen: z.&#8239;B. zweimal 5 Min. einplanen: Zunächst 5 min für Code (die ohne Laptop sollen zumindest die Methoden überlegen), anschließend durchführen (R Notebook) und dann nochmal 5 min für Interpretation.
- Bei Formeln: einzelne Bestandteile farbig markieren und erklären.
- **Interaktive Didaktik**: Eigene Anwendungen, Anwendungen der Studierenden einbauen!
- Tweedback: Am Ende einen Timer auf dem Bildschirm laufen lassen, das motiviert noch einige Studies, ihre Antwort abzugeben. (Ich bin allerdings immer noch auf der Suche nach einem Timer mit akustischem Signal, z.&#8239;B. wie in Schlag den Raab.)

# R

- Schon am ersten Termin auf die Installation hinweisen und zeigen wie RStudio nach `library(mosaic)` aussieht. Und das die Installation vor dem nächsten Termin erfolgt sein muss: **Nicht** während der Vorlesung Installationsprobleme behandeln.
- Betonen: Sie schaffen das! Wir werden jedes R Problem lösen können. Bei **schwerwiegenden** Installationsproblemen: [https://login.rstudio.cloud/login](https://login.rstudio.cloud/login)
- Cheatsheet [https://github.com/NMarkgraf/DA-R-Cheatsheet](https://github.com/NMarkgraf/DA-R-Cheatsheet) verteilen.
- Code tippen und bei verschachtelten Befehlen *entwickeln*:
  1. `mean( total_bill ~ sex, data = tips)`
  2. `mean( total_bill ~ shuffle(sex), data = tips)`
  3. `mean( total_bill ~ shuffle(sex), data = tips)` # Ruhig wiederholen, um zu zeigen, dass auch im Modell von H_0 unterschiedliche Ergebnisse vorkommen
  4. `Nullvtlg <- do(10000)*mean( total_bill ~ shuffle(sex), data = tips)`
- Klarstellen, dass nicht R sondern der Erkenntnisgewinn aus Daten im Vordergrund steht.
- R Ausgaben ausführlich besprechen: Auch wenn das `estimate` steht, ist nicht allen klar, dass damit der Schätzwert gemeint ist.
- RStudio: Code Panel nach oben.
- Gute Tipps: [mosaic: Start Teaching using R](https://github.com/ProjectMOSAIC/LittleBooks/blob/master/Starting/MOSAIC-StartTeaching.pdf)
- Einlesen von Daten (csv-Dateien) üben. Viele wissen auch nicht, wohin sie Dateien heruntergeladen haben (z.&#8239;B. den Datensatz für die Seminararbeit, der ja über den OC heruntergeladen wird). Um file.choose und read.csv2 zu kombinieren (aber nicht in einem Befehl, da dann R Markdown meckert), haben wir heute folgendes gemacht: `file.choose()` in der Console eingegeben und die entsprechende Datei ausgewählt. Dann aus der Console die Pfad mit Dateinamen kopiert und in der Skript- bzw. RMarkdown Datei in den Befehl `read.csv2()` eingefügt.

# Einführung R

- Auch zu späteren Terminen immer auf &bdquo;Code: mosaic&ldquo; und &bdquo;Zentrale Fragen&ldquo; verweisen (Konzept mosaic)
- Tipp an Studierende: [Kurzreferenz](https://github.com/luebby/Datenanalyse-mit-R/blob/master/Installation/R-mosaic-Kurzreferenz.pdf) ausdrucken.

# Explorative Datenanalyse

- Auf der Folie &bdquo;Verteilungsformen&ldquo; haben diese auch alle gleichen Mittelwert und Standardabweichung (Zurückverweis von Anscombe, Notwendigkeit Visualisierung).
- Einkommensverteilung: [Statistisches Bundesamt: Verdienste auf einen Blick - Broschüre - Ausgabe 2017](unter https://www.destatis.de/DE/Themen/Arbeit/Verdienste/Verdienste-Verdienstunterschiede/Publikationen/Downloads-Verdienste-und-Verdienstunterschiede/broschuere-verdienste-blick-0160013179004.html)
- Quantile z.&#8239;B. Vermögen: [DIW Wochenbericht 9 / 2014 Anhaltend hohe Vermögensungleichheit in Deutschland Markus M. Grabka, Christian Westermeier S. 151-164](https://www.diw.de/documents/publikationen/73/diw_01.c.438710.de/14-9-1.pdf)
- Im Master: Offene Übung Kennzahlen überspringen
- Beim ersten `bargraph()` spielen: Titel hinzufügen `main = "Mein erstes Balkendiagramm"`, `col = "red"` usw. Dabei auf &bdquo;Pfeil oben&ldquo; und &bdquo;Tab&ldquo; eingehen, `?bargraph` zeigen usw.. Hier wir auch bei den gruppierten Abbildungen Variablen ändern. Evtl. wer mag: `histogram( ~ rnorm(1e6), col = colors()[grep("grey", colors())], nint = 108, main = "R’s 108 Shades of Grey")` (`fortunes::fortune(367)`)
- Einfache Variante von Simpson: <https://data-se.netlify.com/2018/03/16/beispiel-zu-simpsons-paradox/>

# Einführung Inferenz

- Nicht der Code sondern die Idee steht im Vordergrund: den Code anhand der Idee erklären
- Einstieg: Lady Tasting Tea: [https://youtu.be/lgs7d5saFFc](https://youtu.be/lgs7d5saFFc)
- Weiteres Video aus Open Intro: Gender Diskrimination [https://youtu.be/2pHhjx9hyM4](https://youtu.be/2pHhjx9hyM4)
- Zusätzliches (und einfacheres) Beispiel zum Biertest &ndash; der Münztest (&bdquo;Der zwielichte Dozent&ldquo;): <https://goo.gl/forms/XhudKgATft1MvbSh1>. Sie können den Link an Studierende geben. Die Ergebnisse finden sich unter diesem Link: <https://docs.google.com/forms/d/1Nw0OuTWvu_tD6BrPS3KsbdL8FS9dIrchGt0R5lL0j_Y/edit?usp=sharing>.
- Beruhigung der Studierenden: Seien Sie unbesorgt, wenn Sie am Ende des Kapitels noch unsicher sind: wir werden die Konzepte noch viele weitere Male sehen.
- Im Bachelor: Simulation per Hand. Z.&#8239;B. &bdquo;Sind Sie eine Frau? Aha, nicht 50&#8239;%. Kann die beobachtete Abweichung von 50&#8239;% plausibel durch Zufall erkärt werden, oder ist die Abweichung so groß, dass das ziemlich unwahrscheinlich ist? Spricht diese Vorlesung etwa Frauen und Männer nicht gleichermaßen an? Was meinen Sie? Wenn der Frauenanteil 50&#8239;% wäre (Modell H_0), dann können wir auch eine Münze werfen. Machen Sie das mal. Wie viele haben Kopf? (Wiederholen).&ldquo;
- Dreieckstest, `rflip()`: Stellen Sie sich eine dreiseitige Münze vor
- Randwahrscheinlichkeit des Stichprobenergebnisses im Dreieckstest: Verdeutlichen, dass es um x&#8239;=&#8239;12 oder mehr geht. Häufig kommt die Frage auf, ab wie viel mehr die H_0 denn verworfen werden kann. Hier ist es hilfreich, mittels des Codes ein Verständnis zu entwickeln: `prop( ~ (heads >= 12), data = Nullvtlg)`, `prop( ~ (heads >= 13), data = Nullvtlg)`, ... `prop( ~ (heads >= 20), data = Nullvtlg)`.
- Zum Bootstrap: Die Namen einer Reihe der Studierenden als Stichprobe verwenden: `stipro <- c("Horst", "Gabi", "Max", "Susi"); stipro`. &bdquo;Aha, Hälfte Frauen. Aber eine andere Stichprobe könnte ja ein anderes Ergebnis geben. Nun habe ich nur eine. Aber ich kann ja so tun als ob dies meine Grundgesamtheit wäre und den Vorgang zufällige Stichprobenziehung simulieren.&ldquo; Also: `resample(stipro)`. &bdquo;Jetzt habe ich 3/4 Frauen.&ldquo; `resample(stipro)` usw.
- Auch zu späteren (Inferenz) Terminen auf &bdquo;Schema Hypothesentest&ldquo; und &bdquo;Schema Bootstrap&ldquo; verweisen
- &bdquo;Merksatz&ldquo; 1: The Null hypothesis is the dull hypothesis.  
- &bdquo;Merksatz&ldquo; 2: If p is low the Null must go.
- Deutlich machen wie zentral dieser Teil ist &ndash; und dass er sich wiederholen wird.
- Klarstellen: Wer hier abhängt ist, hat es schwer, also **nacharbeiten**. Wer es hat, &bdquo;gähnt&ldquo; im folgenden.
- Grundkonzepte in den folgenden Vorlesungen wiederholen: Simulierung H_0, p-Wert; Bootstrap, Konfidenzintervall.
- Nachdem Fehler 1. und 2. Art eingeführt wurde: Wenn Fehler 1. Art &bdquo;teuer&ldquo;, dann alpha z.&#8239;B. 1&#8239;%, wenn Fehler 2. Art &bdquo;teuer&ldquo;, dann alpha z.&#8239;B. 10&#8239;%. ABER: vorher festgelegt!
- Im Master: Hier habe ich aus zeitgründen den R Code nicht live vorgeführt sondern nur die Folien besprochen.

# Normalverteilung (nur Bachelor)

- Vor den Übungen zur Verteilungsfunktion: mit der Punktzahl in `xpnorm()` spielen: Z.&#8239;B. nacheinander x&#8239;=&#8239;15, 30 usw. ausprobieren. Alternativ: 
  `manipulate(xpnorm(score, 55, 15 verbose = verbose), score = slider(0, 90), verbose = checkbox(TRUE, label = "Verbose Output"))`
- Konzept *z* betonen: Wann ist ein Wert groß? Wenn er größer ist als der Mittelwert. Wann ist er richtig groß? Wenn er weit weg ist. Wann ist er weit weg? Hängt von der Streuung/ Skalierung ab. Wie ganz häufig bei Kennzahlen: Im Zähler steht das was interessiert, im Nenner erfolgt die Einordnung/ Relativierung. 50 Punkte können viel oder wenig sein &ndash; hängt vom Mittelwert ab. Eine Abweichung von 5 kann viel oder wenig sein, hängt von der Streuung ab. Wenn die Streuung bei 50 liegt ist eine Abweichung von 5 klein, bei einer Streuung von 0.5 groß

# Einführung Inferenz kategorialer Daten

- Zeigen, dass es eine &bdquo;Wiederholung&ldquo; der &bdquo;Einführung Inferenz&ldquo; ist.
- Im Bachelor: Live Beispiel Chi-Quadrat &bdquo;rechnen&ldquo;: Geschlecht vs. Getränk: Bier, Wein/Sekt, Soft Drink. Mein Aufhänger: &bdquo;Wenn ich nicht weiß, welches Geschlecht ein Studierender hat, was ist dann die W.keit, dass er/sie Bier will? (Randwahrscheinlichkeit.) Wenn Männer &bdquo;normale Menschen&ldquo; wären, mit welcher W.keit würden sie dann Bier wollen? (Unter Unabhängigkeit: Randw.keit).&ldquo;
- Bei Zeitknappheit: Inferenz zweier Anteilswerte überspringen (geht auch mit Unabhängigkeitstest).

# Einführung Inferenz metrischer Daten

- Als Beispiel Haarlänge und Geschlecht verwenden: &bdquo;Wenn ich mir diese Reihe angucke sehe ich, dass die Frauen im Mittel eine Haarlänge von 20cm haben, die Männer von 5cm. Macht eine Differenz von 15. Zeigt dass, das sich die Haarlänge im Mittel der Population unterscheidet, oder kann das Zufall sein. Wenn die Haarlänge (im Mittelwert) nicht vom Geschlecht abhängt, kann ich dieses vertauschen.&ldquo; (Und hier wieder Verweis &bdquo;Schema Hypothesentest&ldquo;).
- &bdquo;Ähnlichkeiten&ldquo; zwischen z und t zeigen.
- Video zur &bdquo;Wiederholung&ldquo; [P-Value Extravaganza](https://youtu.be/bVMVGHkt2cg)
- Bei Zeitknappheit: t-Test für gepaarte Stichproben überspringen (ist ein Einstichprobentest der Differenz).

# Lineare Regression

- Mein Aufhänger: Warum sind Sie heute hier? Vielleicht, weil Sie die Hoffnung nicht aufgegeben haben hier was zu lernen. Lernergebnisse zeigen sich mit Abstrichen in Validität und Reliabilität auch in den Klausurpunkten. Nennen wir die y. Ihren Lerneinsatz, die Anzahl der besuchten Vorlesungen nennen wir x. Sie haben die Hoffnung, dass da ein Zusammenhang besteht, das nennen wir f(). Wie der Zusammenhang aussieht wissen wir nicht. Aber wir haben evtl. Daten. Damit können wir den Zusammenhang schätzen. Leider gibt es ziemlich viele mögliche Funktionen, fast unlösbar. Also nehmen wir als erste Nährerung eine die wir gut können: Geraden, lineare Funktionen. Dann müssen wir nur noch Achsenabschnitt (wie viele Punkte macht mensch ohne Vorlesungsbesuch) und Steigung (wie viele Punkte bringt ein Vorlesungsbesuch) schätzen &ndash; mit den Daten. Anders als in der Mathe gibt es aber auch bei gleich vielen Vorlesungsbesuchen unterschiedliche Punkte. Diesen Fehler nennen wir Residuum. Unbewusst hoffen Sie also, dass die Steigung größer als 0 ist.
- KQ-Kriterium: Studierenden bitten im Streudiagramm eine Linie durch die Punkte zu zeichnen, die diese möglichst gut beschreibt. &bdquo;Wie sind Sie darauf gekommen die so zu zeichnen?&ldquo; (@DrHorst)
- Regression mit kategorialem x. Angenommen Männer hätten im Durchschnitt 30 Paar Schuhe, Frauen 50. y&#8239;=&#8239;Schuhe, x&#8239;=&#8239;Geschlecht. Dann kann das dargestellt werden als y&#8239;=&#8239;30&#8239;+&#8239;20$\cdot$Frau oder y&#8239;=&#8239;50&#8239;&minus;&#8239;20$\cdot$Mann.
- Marginaler Effekt: Stellen Sie sich vor sie modellieren das Gewicht (y) durch das Geschlecht (x_1) und die Größe (x_2). Dann wäre der Effekt von x_2, wenn die Variable nicht im Modell ist in x_1 &bdquo;versteckt&ldquo; &ndash; geschätzte Koeffizient von x_1 ist ohne x_2 viel größer. Das Modell ist aber mit x_1 und x_2 viel besser (R^2).
- Neuer Motivationsschub vielleicht über [https://blog.linkedin.com/2016/10/20/top-skills-2016-week-of-learning-linkedin](https://blog.linkedin.com/2016/10/20/top-skills-2016-week-of-learning-linkedin)

# Fallstudie

- Es bietet sich an als Fallstudie einen Datensatz und Paper zu verwenden, z.&#8239;B. [http://chance.amstat.org/2013/04/looking-good/](http://chance.amstat.org/2013/04/looking-good/)
- Interaktiv mit den Studierenden entwickeln: Inhaltliche Fragestellung &rarr; Methodische Umsetzung &rarr; Inhaltliches Ergebnis

# Datenhandling

- Nicht unbedingt klausurrelevant, aber praxisrelevant. In Wissenschaftliche Methodik und Quantitative Forschungsmethoden kein Präsenztermin &ndash; nur Anhang.

# Umgang mit Dateien und Verzeichnissen

- Je nach Art und Weise wie RStudio gestartet wurde wird ggf. ein unterschiedliches Working Directory verwendet (`getwd()`). Wenn Rstudio immer gleich geöffnet wird werden dann auch alle Datendateien die dort gespeichert sind ohne Pfadangabe eingelesen. Für Projekte: `.Rmd` und Datendatei im selben Ordnen speichern und RStudio durch Doppelklick auf die .Rmd Datei öffnen.
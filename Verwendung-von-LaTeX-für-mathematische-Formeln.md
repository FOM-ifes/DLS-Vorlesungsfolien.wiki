Ein großer Vorteil von R Markdown ist es, dass mensch mathematische Formeln mit Hilfe von _(La-)TeX_ Syntax darstellen kann.

Aber nicht jede Art und Weise ist wirklich gut. `Pandoc`, unser R Markdown Übersetzer, kann mit einigen _(La-)TeX_ Schnipseln besser umgehen, als mit anderen. Daher hier eine Sammlung einiger Tipps und *good practice*, sowie *bad practice* Beispielen:

### Syntax für LaTeX-Formeln in R Markdown 
**Bitte mathematische Formeln mit "\$" bzw "\$\$" und nicht mit "\\(" oder "\\["!**

Es gibt einen Unterschied zwischen **gutem** *LaTeX* und **gutem** *R Markdown*. 
In _LaTeX_ ist man in den letzten Jahren den Weg gegangen und hat die klassischen mathematischen Umgebungen von
"\$...\$" nach "\\(...\\)" für mathematische Formeln im regulären Textsatz und von "\$\$...\$\$" nach "\\[...\\]" für mathematische Formeln im eigenen matmematischen Blocksatz geändert.

Dies sollte mensch aber **nicht** in *R Markdown* machen. Der Grund: `pandoc` mag das nicht! 

> Anything between two $ characters will be treated as TeX math. The opening $ must have a non-space character immediately to its right, while the closing $ must have a non-space character immediately to its left, and must not be followed immediately by a digit. Thus, $20,000 and $30,000 won’t parse as math. If for some reason you need to enclose text in literal $ characters, backslash-escape them and they won’t be treated as math delimiters.

In einem Text wie:

```
Der individuelle kausale Effekt ist z.B.:

\[
\delta_i=y^1_i-y^0_i
\]

Das fundamentale Problem ist, dass dieser Effekt nicht bestimmt werden kann, da nur eines der potentiellen Ergebnisse beobachtet werden kann.  
```

Wird der "\\[...\\]" Block zwar erkannt, aber als natives _LaTeX_ geschrieben. Das kann zu Problemen führen, wenn mensch die Ausgabeart verändert. Denn in Sprachen, die selber kein _LaTeX_ verstehen, können sie nicht richtig berücksichtigt werden!

Daher ist es besser den Block als

```
Der individuelle kausale Effekt ist z.B.:

$$
\delta_i=y^1_i-y^0_i
$$

Das fundamentale Problem ist, dass dieser Effekt nicht bestimmt werden kann, da nur eines der potentiellen Ergebnisse beobachtet werden kann.  
```

mit "\$\$...\$\$" Block zu schreiben.


**STAND: 01. Feb. 2019**
... wie mache ich dabei am wenigsten kaputt?

In jeder R Markdown Skript-Datei gibt es einen Code-Chuck wie diesen:

```{r setUpChildren, eval=TRUE, include=FALSE}
ChildList <- c(
    {if_else(my.options$get("Corona"),
             'WM-Organisatorisches-CORONA.Rmd',  # 60-min Klausur-Fassung
             'WM-Organisatorisches.Rmd')},
    {if_else(my.options$get("privateVorstellung"),
             'private/private-Vorstellung.Rmd', NULL)},
    'Organisatorisches/Hinweise.Rmd', 
    'Grundlagen-Wissenschaft.Rmd', 
    'Grundlagen-QuantDat.Rmd',
    {if_else(my.options$get("MasterNeu"),
            'KeinInhalt.Rmd', 'Einfuehrung-R.Rmd')},
    'EDA.Rmd',
    # 'Normalverteilung.Rmd', # --> Optional
    'Regression.Rmd',
    {if_else(my.options$get("MasterNeu"),  
              'KeinInhalt.Rmd', 'Inferenz.Rmd')},
    {if_else(my.options$get("MasterNeu"),  
              'Kausalanalyse.Rmd', 
              'Inferenz-Beispiele.Rmd')},
    # 'Datenhandling.Rmd',  # -> Anhang!
    'Abschluss.Rmd'
)
if (FALSE) { # Zum Debuggen einfach auf TRUE setzen!
  ChildList <- c(
#    'Organisatorisches/Hinweise.Rmd'
#    'Grundlagen-Wissenschaft.Rmd'
#    'Grundlagen-QuantDat.Rmd'
#    'Einfuehrung-R.Rmd'
#    'EDA.Rmd'
#    # 'Normalverteilung.Rmd', # --> Optional
    'Regression.Rmd'
#    # 'Inferenz.Rmd'        # gestrichen in MasterNeu
#    # 'Datenhandling.Rmd',  # -> Anhang!
#    'Kausalanalyse.Rmd'
#    'Inferenz-Beispiele.Rmd'
#    'Abschluss.Rmd'
  )
}
IncludeChildList <- file.path('Inhalte', na.omit(ChildList))
```

Dieser besteht aus zwei Teilen:

1. Der Teil in dem alle zum Model gehörenden Teile gespeichert sind:
```
```{r setUpChildren, eval=TRUE, include=FALSE}
ChildList <- c(
    {if_else(my.options$get("Corona"),
             'WM-Organisatorisches-CORONA.Rmd',  # 60-min Klausur-Fassung
             'WM-Organisatorisches.Rmd')},
    {if_else(my.options$get("privateVorstellung"),
             'private-Vorstellung.Rmd', NULL)},
    'Organisatorisches/Hinweise.Rmd', 
    'Grundlagen-Wissenschaft.Rmd', 
    'Grundlagen-QuantDat.Rmd',
    'Einfuehrung-R.Rmd',
    'EDA.Rmd',
    # 'Normalverteilung.Rmd', # --> Optional
    'Regression.Rmd',
    'LogistischeRegression.Rmd',
    'Inferenz.Rmd',
    'Inferenz-Beispiele.Rmd',
    # 'Datenhandling.Rmd',  # -> Anhang!
    'Kausalanalyse.Rmd',
    'Abschluss.Rmd'
)
```

2. Der Teil den man nutzen kann um 'schnelle Tests' zu machen:
```
if (FALSE) { # Zum Debuggen einfach auf TRUE setzen!
  ChildList <- c(
    #"Grundlagen-Wissenschaft.Rmd", 
    #"Abschluss.Rmd"
    #'EDA.Rmd'
    'Kausalanalyse.Rmd'
    # 'Regression.Rmd'
  )
```

Bitte an dem 1. Teil nicht herumspielen! -- Danke! -- Wenn mensch etwas testen will dann bitte im 2. Teil aus `FALSE` einfach `TRUE` machen und die `ChildList` auf die Kapitel setzen, die mensch übersetzt haben will.

Anschließend wie im Wiki-Eintrag **Eine Vorlesung, drei Skripte** beschrieben die Unterlagen erstellen.

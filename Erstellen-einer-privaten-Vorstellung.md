In der Datei `Inhalte/private/private.R` ist es möglich einige allgemeine (Kontakt-) Infos wie Titel, Namen, Email, Web-URL u.a. von sich anzugeben: 

```
7   # DozentInnen Information
8   DozInfo <- list(
9     PreTitel = "",               # "Prof. Dr.", "Dr.", ""
10    PostTitel = "",              # "(MBA), "(LL.B)", "(M.Sci)"
11    Vorname = "",                # "Karla Antonia Sybilla"
12    Nachname = "" ,              # "Säuerreich-Weinenie"
13    Geschlecht = "",             # "m" männlich, "w" weiblich und "d" drittes Geschlecht
14    Email = "", 
15    WebURL = "",
16    Avatar = NULL,
17    Telegram = "",
18    WhatsApp = "",
19    Skype = "",
20    ORCID = ""
21  )
```

Diese Informationen werden über die Datei `Inhalte/private/private-Vorstellung.Rmd` eingebunden. In dieser Datei müssen als nächstes noch die Zeilen 20-34 angepasst werden:

```
20  [Akademische Ausbildung:]{.cstrong}
21  
22  - hat studiert
23  - und ggfs. auch promoviert
24  - vielleicht sogar habiliert
25      
26  [Beruflicher Werdegang:]{.cstrong}
27  
28  - xxxx bis xxx: Spannender Job 1
29  - xxxx bis xxx: Spannender Job 2
30  - Seit yyyy: Neue Herausforderung an der FOM
31  
32  [Forschungsinteressen:]{.cstrong}
33  - General Abstract Nonsense 1
34  - General Abstract Nonsense 2c
```

Die Änderungen speichern und mit der Erstellung der Unterlagen fortfahren, wie unter 
* **Erstellen eines einzelnen Skriptes** bzw. 
* **Eine Vorlesung, drei Skripte** 

beschrieben.

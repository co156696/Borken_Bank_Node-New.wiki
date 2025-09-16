Tabelle 1NF
```
1NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
```

Tabelle 2NF
```
2NF_Zeugnis (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_,  Beruf, Fachklasse, Fehlstd, UnetschFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

2NF_Schueler (_Nachname_, _Vorname_, _Geburtsdatum_, Geburtsort)

2NF_ Fehlstunden (_Nachname_, _Vorname_, _Geburtsdatum_, Fachklasse, Fehlstd, UnetschFehlstd)

2NF_lernbereich (_Nachname_, _Vorname_, _Schuljahr_, _Fächer_, _Halbjahr_, _Geburtsdatum_,  Beruf, Fachklasse, Noten, Zeugnisdatum, Bestanden, Bemerkung, Lernbereich)

2NF_Noten (_Nachname_, _Vorname_, _Geburtsdatum_, _Schuljahr_, _Fächer_, _Halbjahr_, Noten)






```



# Normalisierung 

These: 20% der unternehmen werden in excel verwaltet.

## was ist der Vorteil einer relationalen Datenbank gegenüber Excel ?

##mit lese-und schreiberechten kann der zugriff in datenbanken gesteuert werden 

##Excel: Wird bei großen Datenmengen (z. B. >1 Million Zeilen) langsam oder unbenutzbar.
##Datenbank: Entwickelt, um große Datenmengen effizient zu speichern und zu verarbeiten (Millionen bis Milliarden Datensätze).

##Excel: Schwierigkeiten bei gleichzeitiger Bearbeitung durch mehrere Benutzer, Konflikte und Dateisperrungen möglich.
##Datenbank: Unterstützt gleichzeitige Zugriffe, mit Benutzerverwaltung und Sperrmechanismen.

|Vorname|Nachname|PLZ  |  Ort|
|Pit    |Kiff    |46325|Borken|
|Till   |Muster  |46327|Borken|

in der beispieltabelle widersprechen sich die postleitzahlen. es ist unklar welche PLZ richtig ist. 

wie speichern wir datem in eiiner datenbank so ab dass die fehler oben vermieden werden

# daten werden schrittweise verarbeitet

1. daten werden in die erste normalform gebracht.
2. daten werden in die zweite normalform gebracht.
3. daten werden in die dritte normalfrom gebracht.

tabelle ist 3NF wenn 2NF erfüllt werden konnte
tabelle ist 2 NF wenn 1NF erfüllt werden konnte

-Jede Zelle der Tabelle enthält genau einen Wert (keine Mengen, Listen oder verschachtelte Strukturen).
-Es gibt keine Wiederholungsgruppen oder mehrwertigen Attribute.
-Die Werte sind atomar — also nicht weiter zerlegbar in sinnvolle Einzelteile innerhalb der Datenbank

## wir bringen die cd sammlung in schritt 1 nach NF

problem: liedernamensind falschaufgezählt
lösung: lieder müssen in weitere neu zeilen aufgeteilt werden


## Forderung nach 2 NF


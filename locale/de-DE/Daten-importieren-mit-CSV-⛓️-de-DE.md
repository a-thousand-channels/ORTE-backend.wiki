![](https://github.com/a-thousand-channels/a1000c-assets/blob/d5244e8c2fe00f2dc6a87342e03064bb1fe695cf/wiki/Titelbilder/4.datenimportieren.png)

# Daten importieren mit CSV ⛓️
Mit dieser Funktion können strukturierte Daten, die einzelne Orte beschreiben und im [CSV-Format](https://de.wikipedia.org/wiki/CSV_(Dateiformat))  vorliegen, importiert werden. 

Die Importfunktion für unser Backend kann sowohl für den Import neuer Daten, als auch für die Aktualisierung bestehender Daten genutzt werden.

❗️CSV kann genutzt werden, wenn ihr Daten mit einer Tabelle organisiert habt, etwa mit LibreOffice, MS Office oder Apple Numbers. Diese Programme bieten eine mehr oder weniger komfortable Exportfunktion in das CSV Dateiformat. 

Diese Daten können für eine bestimmte Karten-Ebene („layer“) importiert werden, oder für eine ganze Karte. Da jeder Ort in der Karte einem Layer zugeordnet sein muss, ist es sinnvoll, in der CSV-Datei als eigene Spalte einen passenden Layer anzugeben, etwa durch die Angabe der ID („1“) oder des Slug („layername“) des Layers. 

![](https://github.com/a-thousand-channels/a1000c-assets/blob/1fac48f52e12ce53e8cc2fe5e58e23a71d3fe648/wiki/import/import%20button%20map%20%26%20layer%20.jpg)

❗️Andernfalls wird der Importer Euch fragen, welchem Layer alle Orte der Datei zugeordnet werden sollen. Bevor ihr mit dem Import eurer Daten beginnt, muss aus diesen Grund mindesten ein Layer bereits in der Karte angelegt sein.

❗️ Die Tabelle muss je Eintrag folgende Mindestangaben enthalten: Titel des Eintrags („title“), Geokoordinaten mit Längengrad („lat“) und Breitengrad („lon“) jeweils als eigenes Feld.

❗️ Die Spalten müssen jeweils einen Kopfzeile (eine Beschriftung oder Header) haben.

❗️ Das Format der CSV Datei muss UTF-8 sein, und kann als Trennzeichen Komma, Semikolon oder Tab haben.



<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20menu.png" alt="import menu.png" width="75%" height="auto">





Die Importfunktion bietet folgende Features:

## Mapping zwischen den Kopfzeilen der Tabelle und den Datenfeldern 

Mit dem Mapping ist es möglich, einzelne Spalten in der CSV Datei manuell den Feldern der Datenbankstruktur („Model properties“) zu zuordnen. So können die Felder ausgewählt und bezeichnet werden, die importiert werden sollen, etw awenn die Beschriftung der Spalten von der Benennung in der Datenbankstruktur abweichen. Andere Spalten sind vielleicht für den Import nicht relevant oder es gibt für sie keine passenden Datenfelder. Durch das Mapping wird es alos möglich unterschiedliche, nicht exakt für diese Struktur erstellte Tabellen für den Import zu nutzen.

## Werte für den Import anpassen („parsen“)
Im Mapping können auch automatische Datenanpassungen („Parser“) einem Feld zugeordnet werden. Etwa wenn das Datumsformat angepasst werden muss, damit sie für das Format in der Datenbank entsprechen. Zum Beispiel wenn das Datum in der Tabelle im europäischen Format 1.12.2025 („dd.mm.yyyy“) gespeichert ist, muss das Datum in das interne Speicherformat konvertiert werden. Gleiches gilt für das us-amerikanische Format 12/1/2025 („mm/dd/yyyy“). Wenn die Geokoordinaten eines Ortes in einer Spalte definiert sind („Lat, Lon“) dann lassen sich deren Bestandteile in zwei Werte („Lat“ und „Lon“) aufsplitten. 
Auch ist es möglich, in Tags das Hash-Zeichen („#“) automatisch zu entfernen, dass Tags in der Datenbank ohne Hash gespeichert werden.


<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20available%20parsers.png" alt="import available parsers.png" width="75%" height="auto">


## Speicherung der Mappings 
Ein Mapping kann unter einem passenden Namen gespeichert und bei sich wiederholenden Imports wieder genutzt werden.

<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20mapping%20column%20names.png" alt="import mapping column names.png" width="75%" height="auto">

## Dupletten Kontrolle
Im Mapping können bestimmte Felder als Schlüsselfelder („key“) definiert werden, damit lässt sich das Überschreiben von bestehenden Einträgen verhindern. 


<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/invalid%20entries.png" alt="import entries.png" width="75%" height="auto">

## Gültigkeitsüberprüfung
In allen Schritten des Imports wird die Gültigkeit der Daten bzw. deren Importierbarkeit überprüft. Bei Einträgen, die bereits in der Datenbank vorhanden sind, wird eine Warnung ausgegeben. Diese Einträge können aber auch durch Aktivierung der Option „Overwrite“ überschrieben bzw. aktualisiert werden.



<img src="https://github.com/a-thousand-channels/a1000c-assets/blob/7b188fcc0c3f135eaa9accd9a3a27bb7298eea0f/wiki/import/import%20mapping%20succsesful.png" alt="import mapping successful.png" width="75%" height="auto">


## ...was nicht geht
Mit der Import-Funktion ist es derzeit nicht möglich mehrere Bilder oder Audiodateien und deren Zuordnung zu Orten zu importieren. Ebenfalls ist es nicht möglich Annotationen oder Relationen zu importieren. Wenn ihr diese Funktionen vermisst, gebt uns Bescheid, und wir überlegen gemeinsam was zu tun wäre. 

Vielleicht habt ihr auch selber Kapazitäten, diese Features dazu zu bauen, Euch an der Entwicklung zu beteiligen oder sie zu sponsoren? [Meldet Euch bei uns.](https://www.a-thousand-channels.xyz/#kontakt-)






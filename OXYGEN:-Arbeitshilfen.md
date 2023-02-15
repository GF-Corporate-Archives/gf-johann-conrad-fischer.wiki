
# Websites 

## TEI Publisher

Website: 

```https://georg-fischer.tei-publisher.com/index.html```


(Alte Addresse: ```https://sources-online.org/exist/apps/gf-annotate/index.html``` )


Vorgehensweise File-Management:

- Aktuellste .xml File auf *sources-online* hochladen
- Taggen
- Speichern
- die bearbeitete File von *sources-online* als .xml Datei herunterladen
- Die heruntergeladene Datei in den Github-Ordner *src* ablegen. Wenn die Frage auftaucht: "Bestehende Datei ersetzen?" ==> JA

## Website-Demo

```https://gf.tei-publisher.com/start.html```


(Alte Versionen:
[```https://demo.teipublisher.com/exist/apps/gf-tagebuecher/itinerary/reisetagebuch-01.xml?root=1.4.4.2```](https://demo.teipublisher.com/exist/apps/gf-tagebuecher/start.html))



# Einzeiler

## Seitenumbrüche erstellen
```bash 
for i in {1..50}; do echo '<pb n="'$i'" facs="https://www.e-rara.ch/ebs/content/zoom/'$[16618116+$i]'"/>'>>test.txt
;done
```
Folgende Inhalte/Referenzen werden in der Edition gekennzeichnet und mit Einträgen in der [Archivdatenbank des GF Konzernarchivs](https://archives.georgfischer.com/) ("**Anton**") verlinkt:
* **Akteure**: Personen und Gesellschaften, die JCF trifft oder erwähnt
* **Orte**: einerseits Punkte der Reiseroute von JCF, andererseits geografische Orte, die im Text erwähnt sind
* **Keywords/Terms**: technische Objekte, Kunstwerke (Art der Verlinkung tbd)

## Actors

Im Text:
```xml
<persName ref="gfa-actors-7372">Christoph Jetzler</persName>
```
Akteure (Personen und Körperschaften) werden standardisiert erfasst in der [Akteursliste](https://archives.georgfischer.com/actors) in Anton.

Referenzbeispiele:
* Christoph Jetzler ([ID 7372](https://archives.georgfischer.com/actors/7372))
* Andreas Schalch ([ID 7373](https://archives.georgfischer.com/actors/7373))
* Lateinische Schule ([ID 7375](https://archives.georgfischer.com/actors/7375))

<table>
  <thead>
    <tr>
      <th>Feld</th>
      <th>Inhalt/Schreibweise</th>
      <th>Bemerkungen</th>
      <th>Beispiele</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Akteurstyp</td>
      <td>Person oder Körperschaft</td>
      <td>Alle Einträge müssen typisiert werden. Firmen und Organisationen als Körperschaften aufnehmen. Familien (z.B. Familie Gott) als Person aufnehmen.</td>
      <td>Person</td>
    </tr>
    <tr>
      <td>Name</td>
      <td>[Nachname, Vorname]</td>
      <td>ohne akademische oder Adelstitel // ev. mit Zusatz wie "der Ältere" oder römischer Zählung // bei unterschiedlichen Schreibweisen wird die Schreibweise der GND-Normdatei übernommen</td>
      <td>Jetzler, Christoph</td>
    </tr>
    <tr>
      <td>Andere Namensformen</td>
      <td>[Vorname Nachname]</td>
      <td>ev. auch Abkürzungen</td>
      <td>Christoph Jezler, Christof Jezler</td>
    </tr>
    <tr>
      <td>von/bis</td>
      <td>Lebensdaten in Form [JJJJ-MM-TT]</td>
      <td>wenn nur Jahr bekannt für Monat und Tag "xxxx-00-00" setzen // Bei vorchristlichen Daten leerlassen und Lebensdaten in Beschreibung nehmen</td>
      <td>1734-12-20</td>
    </tr>
    <tr>
      <td>Geschichte</td>
      <td>biografische Angaben</td>
      <td>kurze Charakterisierung mit Haupttätigkeit und Verbindung zu JCF (wenn ersichtlich bzw. relevant)</td>
      <td>Professor der Mathematik und Physik am Collegium Humanitatis in Schaffhausen. Johann Conrad Fischer besuchte seine Abendkurse in Mathematik.</td>
    </tr>
    <tr>
      <td>Quellen</td>
      <td>bibliografische Angaben</td>
      <td>bibliografische Angaben, die nicht in den externen Links abgedeckt werden // Schreibweise wie im Bestand Publikationen (GFA 30) ABER mit "Nachnahme, Vornahme"</td>
      <td>Aerni, Agathon: Andreas Schalch. In: Schaffhauser Biographien Band IV (Schaffhauser Beiträge zur Geschichte 58/1981), S. 260–265. (e-periodica, Stand 31.01.2023)</td>
    </tr>
    <tr>
      <td>Geschichte intern</td>
      <td>Vermerk "Reisetagebücher JCF, Tagebuch [xxxx]"</td>
      <td>Bezug zu Onlineedition</td>
      <td>Reisetagebücher JCF, Tagebuch 1794</td>
    </tr>
    <tr>
      <td>externe Links</td>
      <td>alle möglichen Links zu GND, Wikipedia etc.</td>
      <td>Achtung: Suche nach Links auch mit verwandten Schreibweisen des Namens</td>
      <td>...</td>
    </tr>
  </tbody>
</table>

### Sonderfälle und Sonderregeln Actors 

- Familien als Actors (z.B. Familie Gott) werden als Person typisiert.
- Personen oder Gruppen als Nationalität bezeichnet (Araber, Türke) = Ortsschlagworte.
- Fiktive Personen und Gottheiten (Anubis, Prometheus, Harry Potter) = Akteure.
- Monarchen: Punkt nach der Nummer, und Land in Klammern. **Beispiel:** "Louis-Philippe I. (Frankreich)".
- Betriebe, Organisationen, Institutionen, etc.: Bei Akteurinnen/Akteuren mit verwandtem Registereintrag bei den Orten, soll am Ende der Beschreibung mit folgendem Satz darauf verwiesen und verlinkt werden: "Siehe Standort: [Name Ort](Link zu Eintrag)."


## Places
Im Text:
```xml
<placeName ref="gfa-places-1493">Shoe Lane</placeName>
```

Geografische Orte und Standorte von Institutionen werden standardisiert erfasst in der [Ortsliste](https://archives.georgfischer.com/places) in Anton.

Referenzbeispiele:
* Shoe Lane ([ID 1493](https://archives.georgfischer.com/places/1493))
* Grossenhain ([ID 1484](https://archives.georgfischer.com/places/1484))
* Thüringen ([ID 1481](https://archives.georgfischer.com/places/1481))

WICHTIG: 
ALLE Orte auf dem Itinerar müssen über Koordinaten verfügen. Die Koordinaten werden direkt auf Anton im Koordinaten-Feld erfasst.

<table>
  <thead>
    <tr>
      <th>Feld</th>
      <th>Inhalt/Schreibweise</th>
      <th>Bemerkungen</th>
      <th>Beispiele</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Typ</td>
      <td>Art des Ortes (Stadt, Land, Fluss, Berg etc.)</td>
      <td>Auswahlliste</td>
      <td>Stadt/Dorf</td>
    </tr>
    <tr>
      <td>Name</td>
      <td>[Name]</td>
      <td>i.d.R. aktuelle Schreibweise auf Deutsch (z.B. Mailand), ausser bei auf Deutsch unbekannten Namen (z.B. Shoe Lane) // für alle Orte ausser Städte/Gemeinden (diese werden im Feld "Stadt/Gemeinde" eingetragen)</td>
      <td>Thüringen</td>
    </tr>
    <tr>
      <td>Stadt/Gemeinde</td>
      <td>[Name]</td>
      <td>i.d.R. aktuelle Schreibweise auf Deutsch (z.B. Mailand), ausser bei auf Deutsch unbekannten Namen (z.B. Plymouth) // für alle politisch eigenständigen Eineiten (Städte, Gemeinden, Dörfer)</td>
      <td>Grossenhain</td>
    </tr>
    <tr>
      <td>Bundesland/Kanton</td>
      <td>[offizielle Abkürzung]</td>
      <td>wird nur bei Orten in der Schweiz und in den USA verwendet // in anderen Ländern Anmerkung im Feld "Beschreibung"</td>
      <td>SH</td>
    </tr>
    <tr>
      <td>Land</td>
      <td>heutige nationale Zugehörigkeit</td>
      <td>Auswahlliste // wenn Ort über mehrere Länder wird kein Land ausgewählt (z.B. Alpen)</td>
      <td>Deutschland</td>
    </tr>
    <tr>
      <td>Adresse</td>
      <td>heutige Postadresse</td>
      <td>bleibt meistens leer // kann bei Standorten zur besseren Lokalisierung verwendet werden</td>
      <td>[Ort "ETH Zürich"] Rämistrasse 101, Zürich</td>
    </tr>
    <tr>
      <td>Andere Namensformen</td>
      <td>[Name]</td>
      <td>Name in anderen Sprachen // frühere Schreibweisen // ev. auch Abkürzungen</td>
      <td>Milano // Thuringia</td>
    </tr>
    <tr>
      <td>Beschreibung</td>
      <td>Beschreibung von Ortstyp und Lokalisierung</td>
      <td>Siehe unten für Sonderregeln</td>
      <td>[Ort "Jugoslawien"] Ehemaliger Staat auf dem Balkan</td>
    </tr>
    <tr>
      <td>Quellen</td>
      <td>bibliografische Angaben</td>
      <td>bibliografische Angaben, die nicht in den externen Links abgedeckt werden // Schreibweise wie im Bestand Publikationen (GFA 30) ABER mit "Nachnahme, Vornahme" // inkl. Verlinkung</td>
      <td>Aerni, Agathon: Andreas Schalch. In: Schaffhauser Biographien Band IV (Schaffhauser Beiträge zur Geschichte 58/1981), S. 260–265. (e-periodica, Stand 31.01.2023)</td>
    </tr>
    <tr>
      <td>Kommentar</td>
      <td>Vermerk "Reisetagebücher JCF, Tagebuch [xxxx]"</td>
      <td>Bezug zu Onlineedition</td>
      <td>Reisetagebücher JCF, Tagebuch 1794</td>
    </tr>
    <tr>
      <td>Koordinaten</td>
      <td>Koordinaten des Ortes als Dezimalgrad</td>
      <td>Breitengrad vor Längengrad mit Leerschlag dazwischen</td>
      <td>49.003268567188 8.398956087035</td>
    </tr>
    <tr>
      <td>externe Links</td>
      <td>alle möglichen Links zu Geonames, Wikipedia etc.</td>
      <td>Achtung: Suche nach Links auch mit verwandten Schreibweisen des Namens</td>
      <td>...</td>
    </tr>
  </tbody>
</table>

### Sonderfälle und Sonderregeln Places

- Berkwerke, Minen, Steinbrüche, Geologische Erscheinungen (Ölquellen, Geysire) = Berg, Hügel, Felsen. 
- Brücken, Tunnels = Strasse, Eisenbahnlinie
- Quartier, Stadtteil = Stadt, Dorf
- Kleine u. Mittlere Inseln = Park, Flächen
- Fabriken, Geschäfte, etc.: Bei Orten mit verwandtem Registereintrag bei den Akteurinnen/Akteuren, soll am Ende der Beschreibung mit folgendem Satz darauf verwiesen und verlinkt werden: "Siehe Organisation: [Name Akteur](Link zu Eintrag)."  
- Falls die Koordinaten des Ortes nicht bekannt sind und geschätzt wurden, muss folgender Satz am Ende der Beschreibung ergänzt werden: "Hinweis zur Karte: Die Koordinaten des Standorts sind nicht bekannt. Für die Lokalisierung wurden sie aus dem Kontext abgeleitet."



## Keywords/Terms

Im Text und bei der ID "term":
```xml
<term ref="gfa-terms-8386">Kaiserkrönung Franz II.</term>
```

Objekte, Ereignisse... werden standardisiert erfasst in der [Keywordliste](https://archives.georgfischer.com/keywords) in Anton.

Referenzbeispiele:
* Amor and Psyche von Sergel ([ID 8395](https://archives.georgfischer.com/keywords/8395 ))
* dephlogistierte Salzsäure ([ID 8405](https://archives.georgfischer.com/keywords/8405))
* Kaiserkrönung Franz II. (HRR) ([ID 8386](https://archives.georgfischer.com/keywords/8386 ))

<table>
  <thead>
    <tr>
      <th>Feld</th>
      <th>Inhalt/Schreibweise</th>
      <th>Bemerkungen</th>
      <th>Beispiele</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Typ</td>
      <td>Art des Keywords (Ereignis, Objekt, Masseinheit, Verfahren, etc.)</td>
      <td>Auswahlliste</td>
      <td>Sammlung, Kunstwerk</td>
    </tr>
    <tr>
      <td>Label (de)</td>
      <td>[Name]</td>
      <td> Moderne Schreibweise (Zylinder statt Cylinder) // Bei Kunstwerken: [Titel des Kunstwerks] von [Nachnahme des Kunstschaffenden]</td>
      <td>Amor und Psyche von Sergel</td>
    </tr>
    <tr>
      <td>Beschreibung (de)</td>
      <td>Beschreibung des Keywords</td>
      <td>Bei Kunstwerken: Typ des Kunstwerkes, Name des Kunstschaffenden, Datum der Fertigstellung, gegenwärtiger Standort // Bei allen anderen Kategorien: knapper Beschreib in vollständigen Sätzen</td>
      <td>Marmorskulptur von Johan Tobias Sergel (1787). Die Skulptur befindet sich seit 1866 im Nationalmuseum in Stockholm.</td>
    </tr>
    <tr>
      <td>Label (en)</td>
      <td>[Name auf Englisch]</td>
      <td>Bei Kunstwerken: [Titel des Kunstwerks] von [Nachnahme des Kunstschaffenden]</td>
      <td>Amor and Psyche by Sergel</td>
    </tr>
    <tr>
      <td>Beschreibung (en)</td>
      <td>Beschreibung des Keywords auf Englisch</td>
      <td>Bei Kunstwerken: Typ des Kunstwerkes, Name des Kunstschaffenden, Datum der Fertigstellung, gegenwärtiger Standort // Bei allen anderen Kategorien: knapper Beschreib in vollständigen Sätzen</td>
      <td>Marble sculpture by Johan Tobias Sergel (1787). The sculpture has since 1866 been located at the National Museum in Stockholm.</td>
    </tr>
    <tr>
      <td>Quellen</td>
      <td>bibliografische Angaben</td>
      <td>Bibliografische Angaben, die nicht in den externen Links abgedeckt werden // Schreibweise wie im Bestand Publikationen (GFA 30) ABER mit "Nachnahme, Vorname" // inkl. Verlinkung</td>
      <td>Aerni, Agathon: Andreas Schalch. In: Schaffhauser Biographien Band IV (Schaffhauser Beiträge zur Geschichte 58/1981), S. 260–265. (e-periodica, Stand 31.01.2023)</td>
    </tr>
    <tr>
      <td>Kommentar</td>
      <td>Vermerk "Reisetagebücher JCF, Tagebuch [xxxx]"</td>
      <td>Bezug zu Onlineedition</td>
      <td>Reisetagebücher JCF, Tagebuch 1794</td>
    </tr>
    <tr>
      <td>externe Links</td>
      <td>alle möglichen Links zu Wikipedia, Wikimedia Commons, HLS etc.</td>
      <td>Wikimedia Commons-Einträge und Wikipedia-Einträge in anderen Sprachen müssen unter dem Rider "manual-input" eingetragen werden // Verlinkung von Bildern nur mit Public Domain-Lizenz</td>
      <td>...</td>
    </tr>
  </tbody>
</table>

## Allgemeines

### Verlinkung von Bildeinträgen aus GFD 

Bei den "Externen Links" in der Provider-Liste **"manual-input"** auswählen und die Felder folgendermassen ausfüllen:

<table>
   <thead>
      <tr>
        <th>Feld</th>
        <th>Inhalt</th>
        <th>Beispiel</th>
      </tr>
    </thead>
     <tbody>
      <tr>
        <th>Provider</th>
        <th>"anton image"</th>
        <th></th>
       </tr>
      <tr>
        <th>Provider ID</th>
        <th>Die Objekt-Nummer des GFD-Archiveintrags (ersichtlich im Permalink)</th>
        <th>124044</th>
       </tr>
      <tr>
        <th>URL</th>
        <th>Permalink des GFD-Archiveintrags im Anton</th>
        <th>https://archives.georgfischer.com/objects/124044</th>
       </tr>
   </tbody>
</table>


### Manuelle Verlinkung von externen Links 

Bei den "Externen Links" in der Provider-Liste **"manual-input"** auswählen und die Felder folgendermassen ausfüllen:

<table>
   <thead>
      <tr>
        <th>Feld</th>
        <th>Inhalt</th>
        <th>Beispiel</th>
      </tr>
    </thead>
     <tbody>
      <tr>
        <th>Provider</th>
        <th>Name des Providers</th>
        <th>wikipedia (en); wikipedia (fr)</th>
       </tr>
      <tr>
        <th>Provider ID</th>
        <th>Der letzte Teil des Links</th>
        <th>Royal_Exchange,_Manchester</th>
       </tr>
      <tr>
        <th>URL</th>
        <th>Permalink der Seite</th>
        <th>https://en.wikipedia.org/wiki/Royal_Exchange,_Manchester</th>
       </tr>
   </tbody>
</table>


### Einträge im Feld "Beschreibung"

Der Erste Satz wird wie in Enzyklopädien ohne Verb geschrieben und beinhaltet nur die wesentlichste Beschreibung des Ortes/Person/Schlagwort. Es folgt ein Absatz und alle weiteren Angaben. Diese können verschieden lang oder kurz sein (max. 150 Zeichen!), aber sollen eine Erklärung der Beziehung des Keywords mit Johann Conrad Fischer beinhalten. 

Andere Namensformen oder Namen in anderen Sprachen kommen ans **Ende** der Beschreibung.

Publikationen sind kursiv gesetzt und allfällige Verknüpfungen zu Onlineausgaben sind darauf anschliessend eingefügt. 

### Spezialfälle bei der Ortstypisierung

- Berkwerke, Minen, Steinbrüche, Geologische Erscheinungen (Ölquellen, Geysire) = Berg, Hügel, Felsen
- Brücken = Strasse, Eisenbahnlinie
- Quartier, Stadtteil = Stadt, Dorf
- Kleine u. Mittlere Inseln = Park, Flächen

### Gegenseitige Verlinkung von Gleichlautenden Akteuren und Orten

Bei Fällen wie Deutsche Schule Stockholm (existiert als Körperschaft und als Ort): 

In der Beschreibung als Separate Zeile: "Standort: [Link]" // "Organisation: [Link]"


### Sonderfälle Actors, Places, Keywords

- Personen oder Gruppen als Nationalität bezeichnet (Araber, Türke) = Ortsschlagworte 
- Fiktive Personen und Gottheiten (Anubis, Prometheus, Harry Potter) = Akteure
- Gekrönte Häupter: Punkt nach der Nummer, und Klammer des Landes
- Fiktive Orte (Paradies, Fegefeuer, Hogwarts) = TBD (Liste führen)
- Ehemalige Gebietskörperschaften (Grossherzogum Baden, DDR, Polen-Litauen) = Orte
- Schlachten (Waterloo) = Als Ereignis in Keywords und (falls im Text vorkommend) als Schlachtfeld in Orte


### Bibliographische Angaben 

Beispiele:

- Aerni, Agathon: Andreas Schalch. In: Schaffhauser Biographien Band IV (Schaffhauser Beiträge zur Geschichte 58/1981), S. 260–265. (e-periodica, Stand 31.01.2023)

### GeoNames

- Website:   https://www.geonames.org/login
- Username:  Eisenbibliothek_GF
- PW:        Anfragen bei N_Lutz

## Export der Registerdaten

Die Entitäten können auf die in der Edition vorkommenden eingeschränkt werden:

```bash
php artisan anton:export actors --where='history_intern like "%Reisetagebücher JCF%"' --env archives -vv
```


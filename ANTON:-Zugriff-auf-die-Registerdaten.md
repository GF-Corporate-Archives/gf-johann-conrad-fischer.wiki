## API Token
Die Bilder werden im Archiv GFD: Georg Fischer Dokumentation gesammelt. Dieses Archiv ist gesperrt. Deshalb wurde ein User `reisetagebuecher` angelegt, ein api_token erstellt und dieses Archiv für diesen User freigegeben. Bei API Anfragen auf die Anton Objekte in diesem Archiv ist deshalb der `?api_token=...` mitzugeben.

## TEI
filenames: `archives-actors-tei.xml`, `archives-keywords-tei.xml`, `archives-places-tei.xml`  

- https://archives.georgfischer.com/api/tei/download/archives-actors-tei.xml
- https://archives.georgfischer.com/api/tei/download/archives-places-tei.xml
- https://archives.georgfischer.com/api/tei/download/archives-keywords-tei.xml


Mit api_token können die Daten neu erzeugt werden: 

  https://archives.georgfischer.com/api/tei/refresh


## Api JSON
`api/actors`, `api/places`, `api/keywords`, `api/objects` sollten wie dokumentiert funktionieren und ohne Einschränkungen funktionieren.  
vgl. https://kraenzle-ritter.github.io/anton-documentation/api/ 

## Bilder

Wenn ein Datensatz eine Resource hat, deren provider "anton image" ist bzw. dessen Textinhalt von `/list/bibl/ref` "anton image" ist. Dann gibt es in Anton en Bild. Das `@target` verweist auf das AntonObject, also den Datensatz, der das Bild enthält.

`object_id` = 127170
```
<bibl>
  <ref target="https://archives.georgfischer.com/objects/127170">anton image</ref>
</bibl>
```

JSON des AntonObject: `https://archives.georgfischer.com/api/objects/127170`  
Direkte Abfrage des Bildes: `https://archives.georgfischer.com/objects/127170/media/first`



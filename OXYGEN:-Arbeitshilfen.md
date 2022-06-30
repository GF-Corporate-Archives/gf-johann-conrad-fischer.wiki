
# Websites 

## TEI Publisher

Website: 

```https://sources-online.org/exist/apps/gf-annotate/index.html```

# Einzeiler

## Seitenumbrüche erstellen
```bash 
for i in {1..50}; do echo '<pb n="'$i'" facs="https://www.e-rara.ch/ebs/content/zoom/'$[16618116+$i]'"/>'>>test.txt
;done
```
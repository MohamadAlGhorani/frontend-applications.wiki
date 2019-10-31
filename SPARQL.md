Nadat we het workshop hebben gehad van Ivo heb ik daarvan veel geleerd en ik kon tijdens de les mijn eigen query schrijven die ik nodig heb voor mijn concept.


Eerst heb ik deze query geschreven om de locatie, link van de foto, titel en soort object terug te krijgen van de data. 
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?obj ?objLabel ?link ?title ?placeName  WHERE {
  ?obj edm:isShownBy ?link .
  ?obj dc:title ?title .
  <https://hdl.handle.net/20.500.11840/termmaster2706> skos:prefLabel ?objLabel .
#<https://hdl.handle.net/20.500.11840/termmaster7745> skos:broader* ?place .
#<https://hdl.handle.net/20.500.11840/termmaster8161> skos:broader* ?place .
  <https://hdl.handle.net/20.500.11840/termmaster3> skos:broader* ?place .
  ?place skos:prefLabel ?placeName .
  ?obj dct:spatial ?place .
  
  FILTER langMatches(lang(?title), "ned")
} 
```
Maar blijkbaar had ik verkeerde data gekregen ik wilde alleen objecten die kleding zijn maar door de vorige query had ik alle soort objecten. En dat komt dat ik een regel verkeerd heb geschreven. Volgende query is de goede query die de gewenste resultaat aanbiedt.

```
#+ summary: Get all subjects through edm:isRelatedTo

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?obj ?objLabel ?link ?title ?placeName  WHERE {
  ?obj edm:isShownBy ?link .
  ?obj dc:title ?title .
  ?obj edm:isRelatedTo <https://hdl.handle.net/20.500.11840/termmaster2706> .
  <https://hdl.handle.net/20.500.11840/termmaster2706> skos:prefLabel ?objLabel .
#<https://hdl.handle.net/20.500.11840/termmaster7745> skos:broader* ?place .
#<https://hdl.handle.net/20.500.11840/termmaster8161> skos:broader* ?place .
  <https://hdl.handle.net/20.500.11840/termmaster3> skos:broader* ?place .
  ?place skos:prefLabel ?placeName .
  ?obj dct:spatial ?place .
  
  FILTER langMatches(lang(?title), "ned")
} 
```

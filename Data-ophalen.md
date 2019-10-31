Nadat ik de tutorial heb gevolgd en de SPARQUL query heb geschreven, ben ik meteen begonnen met het data binnenhalen zodat ik met het logica bouwen kan beginnen. Aan het begin was het een beetje onduidelijk hoe het precies in Angular Data binnen kan halen met een query. Iedereen in het groepje van Angular heeft geprobeerd en niemand kon het oplossen. Daarna zatten we samen om het probleem te fixen. Door het query in de eindpoint te plaatsen, JSON te kiezen in de drop down menu en op run query te klikken, hebben we een API gekregen met JSON Data erin. Zie screenshots hieronder

<img width="958" alt="Screenshot 2019-10-31 at 22 51 48" src="https://user-images.githubusercontent.com/45425087/67988731-26704600-fc31-11e9-9032-f69371300ad5.png">
<img width="1280" alt="Screenshot 2019-10-31 at 22 52 20" src="https://user-images.githubusercontent.com/45425087/67988788-4869c880-fc31-11e9-88e8-7eb8df881cb9.png">

Door de URL (API) te kopiëren konden we een script schrijven die de data binnenhaalt. Voor mijn concept moest ik drie API maken om de data van drie verschillende gebieden te krijgen.
Daarnaast heb ik de resultaten van de drie API's in een Array opgeslagen "allData"
Waar ik ook tegenliep in het data gedeelte in mijn app is dat ik bij de herkomst van de objecten van een gebied krijg ik verschillende resultaten b.v. bij het halen van de data van Afrika krijg ik soms Afrika en soms Geografisch herkomst. Daarom heb ik het verbeterd aan in mijn script. zie hieronder de oplossing:
```
 url1 = `https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-22/sparql?default-graph-uri=&query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+dc%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0D%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+edm%3A+%3Chttp%3A%2F%2Fwww.europeana.eu%2Fschemas%2Fedm%2F%3E%0D%0APREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fobj+%3FobjLabel+%3Flink+%3Ftitle+%3FplaceName++WHERE+%7B%0D%0A++%3Fobj+edm%3AisShownBy+%3Flink+.%0D%0A++%3Fobj+dc%3Atitle+%3Ftitle+.%0D%0A++%3Fobj+edm%3AisRelatedTo+%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster2706%3E+.%0D%0A++%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster2706%3E+skos%3AprefLabel+%3FobjLabel+.%0D%0A++%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster3%3E+skos%3Abroader*+%3Fplace+.%0D%0A++%3Fplace+skos%3AprefLabel+%3FplaceName+.%0D%0A++%3Fobj+dct%3Aspatial+%3Fplace+.%0D%0A++%0D%0A++FILTER+langMatches%28lang%28%3Ftitle%29%2C+%22ned%22%29%0D%0A%7D+&format=application%2Fsparql-results%2Bjson&timeout=0&debug=on`;
  url2 = `https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-22/sparql?default-graph-uri=&query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+dc%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0D%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+edm%3A+%3Chttp%3A%2F%2Fwww.europeana.eu%2Fschemas%2Fedm%2F%3E%0D%0APREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fobj+%3FobjLabel+%3Flink+%3Ftitle+%3FplaceName++WHERE+%7B%0D%0A++%3Fobj+edm%3AisShownBy+%3Flink+.%0D%0A++%3Fobj+dc%3Atitle+%3Ftitle+.%0D%0A++%3Fobj+edm%3AisRelatedTo+%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster2706%3E+.%0D%0A++%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster2706%3E+skos%3AprefLabel+%3FobjLabel+.%0D%0A++%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster8161%3E+skos%3Abroader*+%3Fplace+.%0D%0A++%3Fplace+skos%3AprefLabel+%3FplaceName+.%0D%0A++%3Fobj+dct%3Aspatial+%3Fplace+.%0D%0A++%0D%0A++FILTER+langMatches%28lang%28%3Ftitle%29%2C+%22ned%22%29%0D%0A%7D+&format=application%2Fsparql-results%2Bjson&timeout=0&debug=on`;
  url3 = `https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-22/sparql?default-graph-uri=&query=PREFIX+rdf%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F1999%2F02%2F22-rdf-syntax-ns%23%3E%0D%0APREFIX+dc%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Felements%2F1.1%2F%3E%0D%0APREFIX+dct%3A+%3Chttp%3A%2F%2Fpurl.org%2Fdc%2Fterms%2F%3E%0D%0APREFIX+skos%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3E%0D%0APREFIX+edm%3A+%3Chttp%3A%2F%2Fwww.europeana.eu%2Fschemas%2Fedm%2F%3E%0D%0APREFIX+foaf%3A+%3Chttp%3A%2F%2Fxmlns.com%2Ffoaf%2F0.1%2F%3E%0D%0A%0D%0ASELECT+%3Fobj+%3FobjLabel+%3Flink+%3Ftitle+%3FplaceName++WHERE+%7B%0D%0A++%3Fobj+edm%3AisShownBy+%3Flink+.%0D%0A++%3Fobj+dc%3Atitle+%3Ftitle+.%0D%0A++%3Fobj+edm%3AisRelatedTo+%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster2706%3E+.%0D%0A++%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster2706%3E+skos%3AprefLabel+%3FobjLabel+.%0D%0A++%3Chttps%3A%2F%2Fhdl.handle.net%2F20.500.11840%2Ftermmaster7745%3E+skos%3Abroader*+%3Fplace+.%0D%0A++%3Fplace+skos%3AprefLabel+%3FplaceName+.%0D%0A++%3Fobj+dct%3Aspatial+%3Fplace+.%0D%0A++%0D%0A++FILTER+langMatches%28lang%28%3Ftitle%29%2C+%22ned%22%29%0D%0A%7D+&format=application%2Fsparql-results%2Bjson&timeout=0&debug=on`;

  allData = [];
constructor(private http: HttpClient) {
 this.allData = [];
    this.http.get(this.url1).subscribe(response1 => {
      var responseData1 = response1;
      this.allData.push(responseData1);
      this.allData[0].results.bindings.forEach(item => {
        item.placeName.value = "Afrika";
      });
      // console.log(("b" + "a" + +"a" + "a" + "s").toLowerCase());
    });
    this.http.get(this.url2).subscribe(response2 => {
      var responseData2 = response2;
      this.allData.push(responseData2);
      this.allData[1].results.bindings.forEach(item => {
        item.placeName.value = "India";
      });
    });
    this.http.get(this.url3).subscribe(response3 => {
      var responseData3 = response3;
      this.allData.push(responseData3);
      this.allData[2].results.bindings.forEach(item => {
        item.placeName.value = "Indonesië";
      });
    });
}

```
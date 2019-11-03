Nadat ik de data heb opgehaald wilde ik de data printen aan de voorkant. Om dat te doen heb ik eerst componenten aangemaakt door de volgende regel te schrijven in de terminal `ng generate component naam-van-de-component` 
Daarna heb ik de data die ik nodig had in variabelen opgeslagen zoals de src van de images, de tekst van de titel en de herkomst van het object. Nadat ik de juiste data in de variabelen heb opgeslagen wilde ik deze data printen in componenten. ik heb het zoals de volgende gedaan en opgelost.
## image-component.ts
```
// plaats de variabel die aangemaakt wordt in app-component.ts in de src van de image
import { Component, Input } from "@angular/core";

@Component({
  selector: "app-image",
  styleUrls: ["./image.component.scss"],
  template: `
    <img class="object-image" src="{{ srcImage }}" alt="" />
  `
})
export class ImageComponent implements OnInit {
  @Input("src") srcImage: string;
}
```
## app-component.ts 

```
// loading state als placeholder
loading = "https://cdn.dribbble.com/users/69182/screenshots/2151363/animated_loading__by__amiri.gif";
// variabel aangemaakt en als placeholder heb ik de src loading gemaakt deze component wordt gebruikt om de src van de images op te slaan 
srcImage = this.loading;
// update de src door de data van een random object
constructor(private http: HttpClient) {
      this.srcImage = this.allData[this.randomGebied].results.bindings[
        this.randomObject
      ].link.value;
}
```

## app-component.html 

```
// link de functie aan de component.
<div class="container">
    <app-image [src]="srcImage"></app-image>
</div>
```
Angular maakt automatisch update op de voorkant als de waarde van de variabel verandert.
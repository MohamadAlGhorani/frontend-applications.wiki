Ik heb voor mijn applicatie een plek nodig om de variabel score op te slaan daarom heb ik localStorage gebruikt om het doel te bereiken. Om localStorage te bouwen had ik mijn variabel score moeten splitsen naar drie variabelen variabel om de waarde van de localStorage erin op te slaan en een variabel om die geprint gaat worden op de voorkant  en een variabel om de score getal erin op te slaan.
Hieronder kan je de typescript code lezen:

```
// variabelen aanmaken 
  scoreCheck: any;
  scoreGetal: any;
  score: any;

// localStorage op 0 zetten aan het begin van de game 
    if (localStorage.getItem("userScore") == null) {
      localStorage.setItem("userScore", "0");
      this.score = 0;
    } else {
      this.score = parseInt(localStorage.getItem("userScore"));
    }

// localStorage aanmaken, aanpassen en terugzetten in de variabels om het waarde geprint te worden op de voorkant
      this.scoreGetal = parseInt(localStorage.getItem("userScore"));
      this.scoreCheck = this.scoreGetal + 1;
      localStorage.setItem("userScore", this.scoreCheck);
      this.score = parseInt(localStorage.getItem("userScore"));
```
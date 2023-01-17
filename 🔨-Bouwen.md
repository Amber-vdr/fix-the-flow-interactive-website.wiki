De bouwfase ben ik begonnen door naar de feedback te luisteren van mij leraar Koop. Ik had het met Koop gehad over hoe het het beste is om te beginnen met het bouwen voor de mobiel. Ik heb naar Koop zijn feedback geluisterd en ben dan ook daarmee begonnen. Ik wist niet echt waar ik moest beginnen omdat ik altijd eerst begon met het bouwen voor de desktop (ook bij mijn vorige opleiding) en heb daarom hulp gevraagd aan mijn klasgenoten waar ik mee zit aan het eiland. Ik heb voor het bouwen Polypane gedownload zodat je vanaf meerdere apparaten kan zien hoe je website eruit ziet.

Ik heb tijdens het bouwen eerst enkele custom properties gemaakt. Dit gaat vooral om de kleuren die ik vaker zal gaan gebruiken binnen het project. Dit zorgt voor een overzichtelijke css.
 ```html
:root{
    /* ===== Colors ===== */
    --body-color: #E4E9F7;
    --sidebar-color: #FFF;
    --primary-color: #FF0000;
    --primary-color-light: #F6F5FF;
    --toggle-color: #DDD;
    --text-color: #707070;
```

Ik heb tijdens het bouwen natuurlijk gebruik gemaakt van JavaScript voor de animaties. Voor het openen en dichtslaan van de animatie heb ik de onderstaande JavaScript code gebruikt. Wanneer er wordt geklikt op de knop zorgt JavaScript dat de class met close 'aan gaat' waardoor de navigatie inklapt. En wanneer er vervolgens weer wordt geklikt, dan wordt de class met close verwijderd waardoor de navigatie weer open gaat.
```js
sidebar = body.querySelector('nav'),
toggle = body.querySelector(".toggle"),
searchBtn = body.querySelector(".search-box"),

toggle.addEventListener("click" , () =>{
    sidebar.classList.toggle("close");
})

searchBtn.addEventListener("click" , () =>{
    sidebar.classList.remove("close");
})
```

Voor de dark mode heb ik ook toggle gebruikt. Wanneer er op de knop wordt geklikt, gaat JavaScript zoeken naar de class 'dark'. Als de classList 'dark' ziet staan, dan switcht de code naar light mode.

```js
modeText = body.querySelector(".mode-text");

modeSwitch.addEventListener("click" , () =>{
    body.classList.toggle("dark");
    
    if(body.classList.contains("dark")){
        modeText.innerText = "Light mode";
    }else{
        modeText.innerText = "Dark mode";
        
    }
```
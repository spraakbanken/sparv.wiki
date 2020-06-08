Vissa flerordsenheter (t.ex. till godo, i förväg) får följande lemmatisering: om det finns en FOE  "a b", så får a lemmat `a|a b`, medan b får lemmat `a b:n`, där n är dephead till b och ref till a. 

De flerordsenheter som blir uppmärkta på det här viset är sådana som finns i SALDO. Varje ord i flerordsenheten får samma analys som om det inte vore del av en flerording, plus analys för flerordingen. Så för "komma på tal" blir det:
```
komma: komma|komma på tal
på: på|komma på tal:1
tal: tal|komma på tal:1
```

Alla ord förutom det första i flerordingen får ett siffersuffix som pekar tillbaka på det första ordets ref-värde för att visa att de hänger ihop. Ingen hänsyn tas till dephead-värden här, utan det är bara en pekare till första ordet i flerordsenheten.
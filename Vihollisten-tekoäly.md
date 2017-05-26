# Tekoäly

## Yleiskuvaus
Jokaisella vihollistyypillä on käytettävissä  käyttäytymispuut:
- Vartio (Guard)
- Partio
- Suojele kohdetta
- Siirry

### Vartio (Toteutettu)
- Vihollinen priorisoi tietyn paikan tai alueen vartioimisen. Jos pelaaja huomataan vihollinen hyökkää ja siirtyy ampumaetäisyydelle, mutta jos pelaaja siirtyy tietyn matkan kauemmas suojatusta alueesta, vihollinen ei jatka pelaajan seuraamista ja palaa suojaamaan aluetta.

[Tekoälyn alku](http://student.labranet.jamk.fi/~K1967/gameprogramming/peliprojo/ai_main.PNG)

[Tekoäly pelaajan lähestyminen](http://student.labranet.jamk.fi/~K1967/gameprogramming/peliprojo/ai_moveToPlayer.PNG)

[Tekoäly pelaajan ampuminen](http://student.labranet.jamk.fi/~K1967/gameprogramming/peliprojo/ai_shoot.PNG)

[Tekoäly pelaajan etsiminen](http://student.labranet.jamk.fi/~K1967/gameprogramming/peliprojo/ai_lookfor.PNG)

### Partio (Suunniteltu)
- Vihollinen liikkuu määrättyä polkua / polkuaja pitkin etsien pelaajaa. Jos pelaaja löydetään ryhtyy vihollinen hyökkäämään pelaajan kimpuun kunnes pelaaja kuolee.

### Suojele kohdetta (Suunniteltu)
- Vihollisen tehtävänä on suojella liikkuvaa objektia. Saman tapainen kuin vartio, mutta vartoitava kohde liikkuu

### Siirry (Suunniteltu)
- Vihollinen siirtyy paikasta A paikkaan B ja vaihtaa tilaansa.
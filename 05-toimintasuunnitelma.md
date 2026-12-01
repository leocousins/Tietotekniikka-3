# Toimintasuunnitelma

## Osallistujat ja kunkin osuus
Leo Cousins, Misto Pantzar

## Palautteen analyysi ja kehityskohteiden tärkeysjärjestys
1. Yleisin kehityskohde jota palautteista löytyy, on automaattisten ilmoitusten lisääminen. Tällä hetkellä käyttäjä joutuu manuaalisesti tarkistaa kasvien tilat sovelluksesta. 
## Toimenpiteet

| Havainto ja merkitys | Toimenpide ja järjestys | Vastuu ja työmäärä | Onnistumiskriteeri ja tarkistustapa |
|---|---|---|---|
| Automaattiset ilmoitukset tekevät kasvien tilojen seuraamisesta helpompaa | 1. Määritellään milloin automaattinen ilmoitus laukeaa (esim. siirtymä OK-tilasta ALERT-tilaan tai kosteuden pysyminen alle raja-arvon). 2. Toteutetaan ilmoituslogiikka ja selkeä ilmoitus-/yhteenvetonäkymä sovellukseen (analyzer.py ja app.py). 3. Testataan ilmoitusten toiminta sekä oletusrajoilla että liukusäätimiä säätämällä ja uutta dataa generoimalla. | Täydennä | Täydennä |

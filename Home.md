Tervetuloa, sinä kadotettu sielu, joka joudut tulevaisuudessa päivittämään kiltisautomaattia. 

Kiltisautomaatti koostuu kolmesta itsenäisestä osasta, Arduinolla toteutetusta lukijasta, pythoninilla toteutetusta API:sta ja react frontista.

[Reader](https://github.com/Mnemosyn3/kiltisautomaatti/wiki/Reader)

Toteutettu Arduinolla, joka saa tägin numeron Wiegand nimisen protokollan kautta. Tämä protokolla on hyvin yleinen kulunvalvontalaitteissa. Arduino kähettää datan tietokoneelle sarjaliikenteenä USB:n yli. Tämä moduuli on käytännössä valmis, eikä sitä välttämättä tarvitse muuttaa edes vaihtaessa lukijan tyyppiä.

ReaderApp

Pythonin pätkä, joka hoitaa backendin virkaa. Tällä hetkellä se ei ole liitetty mihinkään tietokantaan, vaan data säilytetty listassa, joka sisältää olioita. Tämä tehtiin testauksen nopeuttamiseksi. Tietokanta lisätään tulevaisuudessa. Nyt API tukee tägin lukemista ja asiakkaan datan tulostusta, jos asiakas on olemassa. Lisäominaisuuksia on asiakkaan lisääminen ja credittien määrän lisääminen ja vähentäminen.

Store

React frontti, tätä osaan kehittää vähiten, jälki voi olla sen mukaista. Täysin kesken. Tarkoitus on luoda kolme näkymää, joista ensimmäinen kehottaa lukemaan tägi. Toinen sivu mahdollistaa credittien lisäämisen ja tuotteiden ostamisen. KOlmas sivu on käyttäjän luomista varten, jos tägin numero ei löydy tietokannasta.
# K-Rauta Porin ulkomyymälän kartan backend

Toteutin myymäläkartan taustapalvelun Node.js:llä ja Expressillä. Se tarjoaa React-käyttöliittymälle REST-rajapinnan, jonka kautta käyttöliittymä hakee tuotteiden tiedot ja päivittää varastosaldoja. Tiedot tallennetaan paikalliseen MySQL-tietokantaan.

## Mitä rajapinta tekee?

- Hakee tietokannasta kartalla näytettävät tuotetiedot ja varastosaldot.
- Päivittää tuotteen saldon tuotetunnuksen perusteella. Päivityksessä käytetään parametrisoitua SQL-kyselyä.
- Käsittelee kirjautumiseen liittyviä JWT-tunnisteita ja niiden uusimista.

## Projektin tausta

Kartta on henkilökohtainen prototyyppi, jonka idea syntyi työssäni K-Rauta Porin ulkomyymälässä. Käytin kehityksessä itse keksimiäni tuote- ja saldotietoja. Projekti on julkaistu kauppiaan luvalla.

[Kartan käyttöliittymä GitHubissa](https://github.com/AaroKivimaki/K-rauta-Pori-ulkomyymalan-kartta)

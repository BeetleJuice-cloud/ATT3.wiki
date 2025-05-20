Tehtävissä joutui vaihtaa kaikkiin komentoihin master -> main.

Projektissa luotiin NodeJS-sovellus, joka deployattiin pilveen Herokun avulla.
Käytössä olivat seuraavat komponentit:
* Heroku-sovellus (viet1405)
* Node.js ja Procfile
* package.json määrittää sovelluksen riippuvuudet
* Sovellus toimii Herokussa, ja sen pystyy ajamaan sekä manuaalisesti että automaattisesti

Deployment testattiin onnistuneesti ja sovellus saatiin ajettua pilviympäristöön.

Integraatio on toteutettu suoraan Herokun ja GitHubin välille:
* Herokun Deploy-välilehdellä yhdistettiin GitHub-repo BeetleJuice-cloud/ATT3
* Otettiin käyttöön "Enable Automatic Deploys"
* Nyt joka kerta kun main-haaraan tehdään push, Heroku tekee automaattisen deployn.

Tämä vastaa jatkuvaa toimitusta (Continuous Delivery) – sovellus on aina ajan tasalla ilman manuaalista työtä.

Ongelmia suorituksessa:
* Herokun kanssa oli aluksi ongelmia sen yhdistämiseen.(väärä sähköposti)
* Tehtävissä ei oikeastaan tullut ongelmia sen jälkeen. Ainoa asia, joka piti ottaa huomioon oli vaihtaa komennoissa master->main.
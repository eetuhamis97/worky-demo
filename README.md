# WORKY – Nuorten rekryalusta (demo)

Tämä repo sisältää staattisia HTML-sivuja (`index.html` + erilliset sivut nuorten eduista, yritystiedoista ja tietosuojasta). Alla on ohjeet, joiden avulla saat sivut nopeasti nettiin ja pidät muokkausoikeudet rajattuina.

Saat käyttöön myös uudet sivut:
- `nuorten-edut.html` (nuorten hyödyt ja esimerkit)
- `yritys.html` (yrityksen info, yhteydenotto- ja näytehakemus)
- `tietosuoja-kirjautuminen.html` (roolit, tietosuoja ja kirjautumislinjaukset)
- `tarinat.html` (inspiroiva tarina ja motivaatio-osio)

## Vaihtoehto 1: Julkaisu GitHub Pagesilla (automaattinen)
GitHub Pages sopii, jos sivun saa olla julkinen. Repo sisältää valmiin GitHub Actions -workflowin (`.github/workflows/pages.yml`), joka julkaisee sivun automaattisesti.

1. Luo GitHub-repo tästä projektista (suositus: **private**-repo + branch protection, jotta muut eivät voi pushata).
2. Pushaa koodi GitHubiin. Varmista repoasetuksissa **Settings → Pages → Build and deployment**: **Source = GitHub Actions**.
3. Ensimmäisen pushin jälkeen workflow ajaa ja julkaisee sivun. URL muodostuu muotoon `https://<käyttäjä>.github.io/<repo>`.

> Huom: en voi julkaista sivua puolestasi, koska GitHub-tiliäsi ja oikeuksia ei voi käyttää täältä. Ohjeiden noudattaminen vie sivun verkkoon parilla klikkauksella.

## Vaihtoehto 2: Netlify + salasanasuojaus (Basic Auth)
Netlifyllä saat sivun julki nopeasti ja voit suojata sen salasanalla.

1. Luo Netlify-tili ja tuo tämä repo Netlifyyn.
2. Rakenna-asetusta ei tarvita (staattinen sivu). Julkaisukansioksi `.` (juuri).
3. Lisää projektijuureen tiedosto `_headers` (tai tee Netlify UI:ssa) sisällöllä:
   ```
   /*
     Basic-Auth: käyttäjä salasana
   ```
   Korvaa `käyttäjä` ja `salasana` omilla arvoillasi. Näin koko sivu vaatii perusautentikoinnin.
4. Deployaa site; Netlify antaa uniikin URL:n, jonka voit tarvittaessa sitoa omaan domainiin.

## Muokkausoikeuksien rajaaminen
- Pidä Git-repo **privaatina** ja kutsu vain tarvittavat yhteistyökumppanit.
- Käytä branch protection -sääntöjä (review-pakko, status-checkit) estämään suorat pushit.
- Säilytä julkaisuavain/tunnukset salassa (esim. GitHub Secrets, Netlify env-variablit), jotta ulkopuoliset eivät voi tehdä uusia deployeja.

## Paikallinen testaus
Avaa `index.html` suoraan selaimessa tai käynnistä yksinkertainen kehityspalvelin esim.

```sh
python -m http.server 8000
```

Sivun pitäisi näkyä osoitteessa `http://localhost:8000`.

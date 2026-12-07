## tehtävä x)

## tehtävä a)

Tätä tehtävää varten tein ensin virtuaalikoneellani uuden kansion johon voin kloonata uuden repon. Tämän jälkeen asetin oman public avaimen githubin asetuksista, jotta voin heitellä committeja repoihin.
Tein uuden repon githubissa nimellä GitarHero_sunshine:

<img width="675" height="475" alt="image" src="https://github.com/user-attachments/assets/0dd2d838-9145-4ec2-a927-3df1cabf7220" />

## tehtävä b)

kloonasin uuden repon komennolla `git clone git@github.com:vesa43/GitarHero_sunshine.git`.

<img width="684" height="49" alt="image" src="https://github.com/user-attachments/assets/c4be5f34-ee3c-470a-b101-73a4ab18a9c1" />

<img width="431" height="92" alt="image" src="https://github.com/user-attachments/assets/b1443b55-e37c-44ad-9cad-7be8cc4af187" />

Niinkuin kuvassa näkyy repo kloonattiin onnistuneesti virtuaalikoneelle ja README.md, sekä LICENSE tiedostot ilmestyivät kansioin mukana.

Tein muutoksena nopean python skriptin:

```python
for i in range(1, 11):
    print(f"Hello {i}")
```
Tämän jälkeen käytin komentoja `git add .` `git commit`, jonka jälkeen `git pull && git push`.

<img width="567" height="444" alt="image" src="https://github.com/user-attachments/assets/25a361e8-cf3a-4f3d-876d-8366bcc012ae" />

Kaikki näytti toimivan oikein, mutta tarkistin vielä github sivulta oliko muutokset näkyvillä myös siellä.

<img width="197" height="129" alt="image" src="https://github.com/user-attachments/assets/c69b5c17-6a28-4f75-a3b8-bd021448feb6" />

Kaikki näyttää olevan paikallaan ja hello10.py on lisätty.

## tehtävä c)

Kokeilin tehdä muutoksen poistamalla python tiedoston sekä readme tiedoston. 
Tämän jälkeen ajoin komennon git reset --hard ja se resetoi tilan viimeiseen committiin, jossa olin lisännyt python tiedoston.

Eli komento siis toi tiedostot takaisin, alla vielä havainnollistava kuva.

<img width="657" height="190" alt="image" src="https://github.com/user-attachments/assets/5436845b-ac8c-4f35-9ab4-35c230b76230" />


## tehtävä d)

Komennolla `git log`, näkyy nyt tekemäni muutokset eli initial commit, jossa näkyy oma github käyttäjäni ja sen lisäksi virtuaalikoneella luoma tiedosto, jonka authorina on virtuaalikoneen käyttäjä. En ole itse muokannut asetuksia, joten virtuaalikoneelta tehdyt muutokset käyttävät jotain oletusarvoista konfiguraatiota, jonka huomaa email osoitteesta.

<img width="800" height="246" alt="image" src="https://github.com/user-attachments/assets/f72bd0fd-930b-454e-9618-793ec5e8c2cd" />

Komennolla `git log --patch`, voi nähdä vielä yksityiskohtaisemmin, mitä muutoksia on tehty, kuten hello10.py tiedostoon on lisätty rivit jotka näkyvä vihreällä etu-merkillä "+".

<img width="884" height="577" alt="image" src="https://github.com/user-attachments/assets/906e5e08-68d3-481f-87d9-f9d5420039b6" />

Kuvassa ei näy koko initial committia, jossa suurin osa on oikestaan lisenssiä, joka lisättiin kun repo luotiin. 

## tehtävä e)

Loin tehtävää varten uuden kansion gitti kansion sisälle komennolla `git init gitanbile`.
tämän jälkeen kopioin ansible kansion sisältöineen uuteen kansioon komennolla `cp -r ../../ansible/ .`.
Tein vielä väli commitin, jotta tämän hetkinen tilanne näkyy ensimmäisenä, jolloin pienemmän muutoksen näkee heti seuraavassa commitissa, eikä sitä tarvitse etsiä kaikkien tiedostojen joukosta jota kansiossa jo oli.

<img width="585" height="127" alt="image" src="https://github.com/user-attachments/assets/00dd9b06-8c93-4634-9291-b6fa0dfb5e49" />

Seuraavaksi muutin ansiblen paketit roolia niin, että se asentaa paketin ncdu, ja ajoin playbookin.

<img width="467" height="139" alt="image" src="https://github.com/user-attachments/assets/492bad34-6086-49e4-9a5e-5d4e9073da42" />

Nyt kun paketti oli asennettu ansiblella, tein commitin uudelle versiolle komennolla `git add . && git commit`
Ja komennolla `git log --patch`, voidaan taas nähdä, mitä muutoksia on tehty.

<img width="796" height="379" alt="image" src="https://github.com/user-attachments/assets/1348ad71-8570-4a77-bba2-fa71d96b2400" />

## Lähteet

Karvinen, T. 2026. Palvelinten hallinta. Luento 26.11.2026. Haaga-Helia ammattikorkeakoulu. Helsinki.

Karvinen, T. 2026. Palvelinten hallinta. Luettavissa: https://terokarvinen.com/palvelinten-hallinta/. Luettu: 27.11.2026.

2*izrada frontend i backend foldera: mkdir frontend backend
3*kreiranje quasar projekta unutar frontenda: npm init quasar@latest
4*kreiranje stranice UnosKorisnikaPage: quasar new page UnosKorisnikaPage
5*poveznica za stranicu: http://localhost:9000/#/unos
7*instalacija Node.js paketa u backendu: npm install express cors body-parser
8*poveznica za backend iz postmana: http://localhost:3000/korisnik
  unutar POSTMANA: POST, Body>raw>JSON, 
{
  "ime": "Patrik",
  "prezime": "Briski"
}                         vraća: Patrik Briski
  pokretanje index.js na port 3000: node index.js
9*postavljanje git korisničkih podataka: git config --global user.name "patrikbriski"
                                         git config --global user.email "patrik.briski2@gmail.com"
  git status: provjera statusa
  dodavanje promjena: git add .
  slanje na github: git push -u origin main                                 
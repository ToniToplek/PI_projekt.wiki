# 1. Arena Ticket Shop
Arena Ticket Shop je desktop aplikacija koja služi za prodaju karata na ticket pointu neke dvorane.
# 2. Prijava
# 3. Uloga "Administrator"
Nakon prijave administratoru se otvara sljedeći prozor.

![](https://i.imgur.com/JWMmHBo.png)

U prozoru možemo vidjeti popis dvorana, te za odabranu dvoranu popis svih dolazećih događaja.
Klikom na gumb "Uredi dvoranu" administratoru se otvara prozor u kojem može vršiti sve CRUD operacije nad dvoranom, te njezinim sektorima i sjedalima.
### Uredi dvoranu

![](https://i.imgur.com/eFzcqpB.png)

U podnožju prozora nalaze se gumbi za upravljanje dvoranama. Klikom na gumb "Nova dvorana" otvara se prozor u koji upisujemo željeni naziv dvorane.

![](https://i.imgur.com/oouhr9p.png)

Klikom na "Uredi dvoranu" otvara se prozor u kojem uređujemo ime trenutno odabrane dvorane.

![](https://i.imgur.com/1xJTF8x.png)

Klikom na "Obriši dvoranu" pojavljuje se upozorenje koje još jednom od nas traži potvrdu za brisanjem. 

![](https://i.imgur.com/TuJ5m44.png)

Upozorenje se javlja kod svih gumbova koji žele obrisati nešto iz baze.
Potvrdnim odgovorom briše se odabrana dvorana, no samo ako su prethodno obrisani svi sektori dvorane.

Klikom na "Novi sektor" kreira se novi sektor u odabranoj dvorani sa nazivom zapisanim u textboxu iznad.
Klikom na "Izmjeni" mijenja se ime odabranog sektora u naziv zapisan u textboxu iznad.
Klikom na "Obriši" briše se odabrani sektor ukoliko u njemu nema sjedala.

Isto kao kod sektora postoje i za sjedala tri gumba za kreiranje, izmjenjivanje i brisanje sjedala. 
Klikom na "Novo" kreira se sjedalo sa odabranim redom i brojem. 
Klikom na "Izmjeni" mijenjaju se red i broj odabranog sjedala na odabrane vrijednosti.
Klikom na "Obriši" briše se odabrano sjedalo.

Kod sjedala dodana su još dva gumba kako bi nam ubrzala rad.
Klikom na "Brzi unos" otvara se novi prozor u koji upisujemo koliko redova želimo kreirati, te koliko će biti brojeva odnosno sjedala u svakom redu. Klikom na unesi kreiraju se sva odabrana sjedala.

![](https://i.imgur.com/piMoQw7.png)

Klikom na "Obriši sve" brišu se sva sjedala odabranog sektora.
Klikom na "Odustani" zatvara se trenutno otvoreni prozor.

Drugi po redu od gumbova u prozoru "Odabir događaja" kod administratora je "Uredi događaj". Klikom na njega otvara se novi prozor za uređivanje trenutno odabranog događaja.
### Uredi događaj

![](https://i.imgur.com/wW3oqdJ.png)

Treći je gumb "Novi događaj" kod kojeg se također otvara novi prozor kod kojeg ispunjavamo mini obrazac sa potrebnim podacima o događaju, te klikom na "U redu" stvaramo novi događaj.
### Novi događaj

![](https://i.imgur.com/jLJYbFS.png)

Četvrti gumb je "Prošli događaji". Klikom na njega otvara se novi prozor u kojem je popis svih prošlih događaja. U prozoru se nalaze i gumb "Uredi", klikom na njega otvara se identičan prozor kao kod prethodno navedenog gumba **"Uredi događaj"** za uređivanje odabranog događaja, te gumb "Obriši"  sa kojim brišemo trenutno odabran događaj.
### Prošli događaji

![](https://i.imgur.com/DoYDPcO.png)

**Napomena:**Mogu se obrisati samo prošli događaji. Ukoliko se želi obrisati događaj koji nije ni počeo (npr. zbog otkazivanja) potrebno ga je prvo urediti tako da mu datum stavimo na prošlo vrijeme i tada ga možemo pronaći klikom na "Prošli događaji" i obrisati.

Posljednji peti gumb na prozoru "Odabir događaja" je "Odabir" no više o njemu u nastavku kod uloge "Blagajnik".

# 4. Uloga "Blagajnik"
Nakon prijave blagajniku se otvara sljedeći prozor.

![](https://i.imgur.com/iQZcCZl.png)

Zaprima informacije od kupca ulaznice, te odabire najprije dvoranu, zatim željeni događaj. Nakon toga ide na gumb "Odaberi" koji otvara novi prozor sa popisom svih sektora i sjedala.

![](https://i.imgur.com/gr5NoXU.png)

Blagajnik odabire željeni sektor, te sjedalo iz odabranog sektora. Klikom na "Odaberi" odabrano sjedalo se prebacuje na popis desno gdje može vidjeti sve odabrane ulaznice za tog kupca (Ukoliko kupuje više ulaznica). Kada je odabrao sve karte pritišće gumb "Račun", te ispisuje poruku o uspješnoj kupovini.

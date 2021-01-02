# Tehnička dokumentacija

# 1. Uvod

Ovaj dokument je tehnička dokumentacija projekta i u njemu ćemo prikazati:

* Dijagram slučajeva korištenja
* Dijagrame aktivnosti
* Dijagram klasa
* ERA model

Dijagrami aktivnosti imaju kategorije:

* Dijagram prijave
* Dijagram kreiranja događaja
* Dijagram prodaje ulaznice
* Dijagram cijene ulaznice

# 2. Opseg projekta
Arena Ticket Shop je aplikacija namijenjena za prodaju karata za neku dvoranu. Administrator može dodavati događaje te određivati koji sektori dvorane su u prodaji i po kojoj cijeni. Administrator ujedno može dodavati, ažurirati i brisati korisnike iz baze podataka. Aplikacija može raditi na više računala istovremeno, jer koristi zajedničku bazu podataka. Registrirani korisnici (blagajna) ima mogućnost prodaje karata za pojedini događaj, te izdavanje računa.

# 3. Cjelokupni opis

## 3.1. Perspektiva projekta
Ovaj proizvod olakšava prodaju karata, uvijek je dostupna evidencija broja prodanih karata odnosno broj preostalih mjesta po pojedinom sektoru. Od hardverskog sučelja na računalu koje će pokretati aplikaciju bitno nam je jedino mrežno sučelje za povezivanje na bazu podataka te je potrebno neko prosječno računalo i printer. Što se tiče softverskog sučelja potrebno nam je okruženje koje može koristi Windows Forms aplikacije.

## 3.2. Osobine i mogućnosti proizvoda
Aplikacija omogućuje korisniku da vidi za koji dio dvorane kupuje karte i po kojoj cijeni. Ujedno olakšava blagajnicama koje jednostavno mogu pokazat na monitoru koje ulaznice korisnik kupuje. 

## 3.3. Operativno okruženje
Sustav će moći raditi na više blagajni istovremeno. Sva računala(blagajne) bile bi spojene na jednu bazu podataka iz koje bi se povlačili podaci svi potrebni podaci. Preporučljivo je koristiti Windows 10 operacijski sustav.

## 3.4. Prijetnje
Prekid internetske veze dovodi do prekida veze s bazom podataka.

# 4. Dijagram slučajeva korištenja
![](https://i.imgur.com/UnrnD7n.png)

# 5. Dijagrami aktivnosti
## 5.1. Dijagram prijave
![](https://i.imgur.com/hWS8Tsu.png)

Aktivnost započinje blagajnik koji otvara formu za prijavu u sustav. Nakon toga upisuje podatke potrebne za prijavu. Sustav provjerava da li su uneseni podaci ispravni. Ako su podaci ispravni otvara se glavna forma. Ako uneseni podaci nisu ispravni, šalje se povratna informacija pogrešan unos te se daje mogućnost ponovnog upisa. 

## 5.2.1. Dijagram upravljanja događajima
![](https://i.imgur.com/DIm04I2.jpg)

Aktivnost započinje administrator odabirom željene dvorane. Nakon odabira dvorane prikazuju se događaji vezani uz tu dvoranu. Odabire događaj i pritišće gumb "Uredi događaj" ili gumb "Novi događaj". Ako odabere uređivanje, otvara mu se forma ispunjena s podacima o odabranom događaju koje može izmijeniti po želji i spremiti ih u bazu. Nakon spremanja forma za izmjenu događaja se zatvara. Ako administrator pritisne gumb "Novi događaj" otvara mu se gotovo identična forma samo što je prazna i tek mora popuniti podatke. Nakon što popuni sve podatke sprema događaj u bazu.

## 5.2.2. Dijagram upravljanja prošlim događajima
![](https://i.imgur.com/tXMX1sS.jpg)

Kod otvaranja forme prvo se ucitavaju svi prošli događaji. Administrator odabire jedan od događaja, te pritišće gumb "Uredi" nakon čega se otvara forma sa podacima o odabranom događaju koje administrator mijenja po želji. Kada je unio sve promjene potvrađuju svoj unos nakon kojeg se zatvara forma za uređivanje.

## 5.3.1. Dijagram upravljanja dvoranama
![](https://i.imgur.com/9CaK1nv.jpg)

Nakon otvaranja forme administrator odabire željenu dvoranu i automatski mu se prikazuju sektori u toj dvorani. Klikom na obriši dvoranu briše odabranu dvoranu ukolko su prije obrisani svi njezini sektori. Klikom na gumb "Nova dvorana" otvara se forma za kreiranje nove dvorane. Nakon što se popuni klikom na potvrdi kreira se nova dvorana. Klikom na "Uredi dvoranu" otvara se forma s podacima iz odabrane dvorane koji se mogu promjeniti, te klikom na potvrdi u bazi se ažurira ta dvorana. U svakom trenutku možemo kliknuti na gumb odustani koji zatvara trenutno otvorenu formu bez ikakvih drugih radnji.

## 5.3.2. Dijagram upravljanja sektorima
![](https://i.imgur.com/I1uFRnb.jpg)

Nakon otvaranja forme administrator odabire željenu dvoranu i automatski mu se prikazuju sektori u toj dvorani, nakon toga odabire sektor, te mu se prikazuju sjedala od tog sektora. Nakon toga odabire jedan od gumbova. Klikom na obriši briše iz baze odabrani sektor ukoliko ne postoje sjedala u njemu. Pritiskom na gumb izmjeni mijenja naziv sektora u naziv unešen u textboxu iznad. Klikom na novi sektor kreira novi sektor sa imenom koje je iznad u textbox zapisao.

## 5.3.3. Dijagram upravljanja sjedalima
![](https://i.imgur.com/dvCK7qX.jpg)

Nakon otvaranja forme administrator odabire željenu dvoranu i automatski mu se prikazuju sektori u toj dvorani, nakon toga odabire sektor, te mu se prikazuju sjedala od tog sektora. Nakon toga odabire jedan od gumbova. Klikom na obriši briše iz baze odabrano sjedalo. Pritiskom na gumb izmjeni mijenja red i broj sjedala u odabrane. Klikom na novo sjedalo kreira novo sjedalo sa odabranim redom i brojem. Jos su ostale opcije obriši sve klikom na koju briše sva sjedala iz odabranog sektora, te brzi unos klikom na koji se otvara forma za brzi unos. U formi se bira broj redova, te broj sjedala u redu nakon potvrde kreiraju se sva sjedala koja se nalaze u toj matrici. Ukoliko postoji vec neko sjedalo javlja se obavjest.


## 5.4. Dijagram odabira ulaznica
![](https://i.imgur.com/V3T52cR.jpg)

Aktivnost počinje kada kupac zatraži karte za neki događaj. Blagajnik nakon prijave otvara glavnu formu u kojoj mu se prikazuju sve dvorane. Odabire zahtjevanu dvoranu i tada mu se prikazuju svi nadolazeci događaji u toj dvorani. Odabire zahtjevani događaj i pritišće gumb "Odaberi", te prelazi na formu sa sektorima za odabrane dvorane. Odabire željeni sektor, te mu se tada prikazuja sva slobodna mjesta u tom sektoru. Odabire sjedala tako da klikne na njih, a ona se prebace u drugi element za prikaz podataka. Kada je blagajnik siguran da je odabrao sva zahtjevana sjedala pritišće gumb "Račun", te time završava ova aktivnost.

## 5.5. Dijagram prijave korisnika
![](https://i.imgur.com/OmtJ2T5.png)

Prilikom pokretanja aplikacije otvara se forma za unos korisničkih podataka, lozinke i odabira blagajne. Korisnik unosi svoje korisničko ime, lozinku te odabire blagajnu. Prilikom klika na gumb "Prijavi se" aplikacija provjerava da li postoji korisnik s unešenim podacima, ako postoji otvara se forma "Odabir događaja". Ako su unešeni podaci netočni, ispisuje se poruka s netočnim podacima te se od korisnika traži ponovni unos podataka. 

## 5.6. Dijagram odabira korisnika
![](https://i.imgur.com/d4Wrq0b.png)

Aktivnost počinje kada korisnik odabere gumb "Korisnik". Otvara se nova forma koja prikazuje sve postojeće korisnike. Korisnik odabire između 3 mogućnosti: Uredi, Novi ili Odustani. Prilikom odabira "Novi" otvara se nova forma u koju korisnik unosi podatke novog korsnika. Ti podaci se spremaju u bazu podataka i vraća se popis korisnika. Prilikom odabira "Uredi" otvara se forma "Korisnik" u kojoj korisnik može urediti podatke za navedenog korisnika. Ti podaci se spremaju i popis se osvježava. Klikomna odustani, aplikacija vraća formu "Odabir događaja".

## 5.7. Dijagram odabira blagajne
![](https://i.imgur.com/xRQ2qKM.png)

Aktivnost počinje kada korisnik odabere gumb "Blagajne". Otvara se nova forma koja prikazuje postojeće blagajne. Korisnik odabire između 3 mogućnosti: Uredi, Novi ili Odustani. Prilikom odabira "Novi" otvara se nova forma u koju korisnik kreira novu blagajnu. Ti podaci se spremaju u bazu podataka i vraća se popis blagajna. Prilikom odabira "Uredi" otvara se forma "Blagajne" u kojoj korisnik može urediti podatke za navedenu blagajnu. Ti podaci se spremaju i popis se osvježava. Klikomna odustani, aplikacija vraća formu "Odabir događaja".

# 6. Dijagram klasa
![](https://i.imgur.com/fb2yCAD.jpg)

# 7. ERA dijagram
![](https://i.imgur.com/Rjsb2xn.png)

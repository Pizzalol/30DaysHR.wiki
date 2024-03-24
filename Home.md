# 1. Uvod
## 1.1. Svrha
Svrha izoliranog SRS dokumenta (engl. Software requirements specification) je opis softverskog sustava (rješenja) koji treba razviti u sklopu modela praćenja /seminarske nastave kolegija Programsko inženjerstvo na preddiplomskom studiju Fakulteta organizacije i informatike u Varaždinu koji je dio Sveučilišta u Zagrebu.

Dokument je namijenjen prvenstveno mentorici koja valorizira dokument, ali i ostalim nadležnim profesorima ovog kolegija te ujedno služi kao dokaz da sam ja, kao 'vlasnik' dokumenta, pridonijela predmetu vlastito programsko rješenje problema.

Važno je napomenuti kako se struktura dokumenta bazira na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications te INCOSE predlošku.

## 1.2. Opseg
U dokumentu navedena je problematika iz perspektive (u kontekstu) radnika Centra za recikliranja te vlasnika reciklabilnih centara. Glavni problem je nedostatak centraliziranog sustava kritičnim problemima, a to su nemogućnost pregleda trenutno dostupnih reciklabilnih materijala, nedostatak evidencije o rezervacijama, nedostatak sustava za praćenje recikliranih materijala i nedostatak generiranja izvještaja o recikliranju te su navedeni problemi upravo oni s kojima se susreću radnici. No, nedostatak centraliziranog sustava zakazuje pri praćenju trendova u recikliranju i  izdavanju statističkih podataka  koji su nužni za donošenje strateških odluka vlasnika, odnosno praćenju učinkovitosti i donošenje informiranih odluka.

Softversko rješenje, Recy, koje je novo rješenje za praćenje i održavanje standarda zaštite okoliša u gradu Varaždinu. Recy je softver koji će biti korišten od centra za recikliranje, koji se trenutno suočavaju s brojnim izazovima zbog nedostatka centraliziranog sustava. Recy bi omogućio evidenciju i praćenje dostupnih materijala (stanje na skladištu) i kupljenih materijala , omogućio uvid i evidenciju trenutne rezervacije materijala, praćenje recikliranja te punu transparentnost statističkih podataka.

Naručitelj same aplikacije, odnosno softverskog rješenja problema je grad Varaždin (prema zahtjevu vlasnika centara), no korisnici su upravo radnici centara koji će unositi podatke o materijalima, procesu reciklaže te rezervacijama, a sami vlasnici zbog mogućnosti uvida u stanje cijelog procesa recikliranja, odnosno zbog potrebnih informacija i uvida u poslovanje centra te mogućih promjena i odluka.

|**Materijal**|**Cijena po kilogramu (u eurima)**|
|---|:---:|
|Papir|0.03|
|Plastika|0.04|
|Staklo|0.02|
|Metal|0.06|

U svrhu poboljšanja učinkovitosti i upravljanja kapacitetima Recy aplikacija imati će trenutne cijene reciklabilnih materijala (Tablica 1) i kritično stanje koje je u izraženo u postocima (Tablica 2). Cijene materijala u sustavu trebale bi omogućiti korisnicima jasno praćenje cijena reciklabilnih materijala. Jedan od važnih ciljeva uključuje optimizaciju kapaciteta skladišta što prevenira kreiranje kritičnog stanja zaliha na skladištu. Kritično stanje zaliha je kada količina materijala opadne ispod navedenog postotka kapaciteta.

|**Materijal**|**Kapacitet skladišta (kg)**|**Kritično stanje (postotak kapaciteta)**|
|---|:---:|:---:|
|Papir|2000|20%|
|Plastika|3000|15%|
|Staklo|2500|10%|
|Metal|1500|5%|

## 1.3. Definicije, akronimi i skraćenice

**Recy** - Softversko rješenje za upravljanje recikliranjem i kapacitetima u gradu Varaždinu

**INCOSE** – smjernice za pisanje zahtjeva

**Recikliranje** - Proces ponovnog korištenja materijala

**Centar za recikliranje** - Mjesto gdje rade korisnici sustava Recy 

**Reciklabilni materijali** - Materijali koji se kategoriziraju pod papir, plastiku, staklo i metal koji se mogu reciklirati

**Kritično stanje zaliha** - Minimalno stanje reciklabilnih materijala koje treba postojati u skladištu za funkcioniranje centra za recikliranje

## 1.4. Reference

* IEEE 830-1998 Recommended Practice for Software Requirements Specifications https://ieeexplore.ieee.org/document/720574 
* Dokument opisa problemske domene “Korisnički zahtjevi za Softver za upravljanje recikliranjem i kapacitetima u gradu”
* INCOSE, Incose.org
* Gmail, https://gmail.com/

## 1.5. Struktura dokumenta

U drugom dijelu je detaljnije opisano softversko rješenje Recy, objašnjene su osnovne funkcionalnosti koje će softversko rješenje moći izvršavati, karakteristike njegovih korisnika, ograničenja koja potencijalno mogu utjecati na razvoj softverskog rješenja te pretpostavke i ovisnosti.

U daljnjem dijelu definiramo funkcionalne zahtjeve za Recy na specifičnoj razini koja je potrebna za daljnju izvedbu i razvoj softvera  programerima, dizajnerima te testerima kako bi imali bolje shvaćanje sustava prilikom implementacije, dizajna i osmišljavanja testnih slučajeva, ali i nefunkcionalne zahtjeve za Recy koji se trebaju uzeti u obzir.
 
U zadnjem dijelu će se vizualizirati način interakcije korisnika s Recy softverskim rješenjem na način da skiciramo grafičko sučelje i njegovu interakciju s radnikom centra za recikliranje ili iz perspektive vlasnikova korištenja.

# 2. Općeniti opis
## 2.1. Perspektiva proizvoda

Recy, softversko rješenje, je osmišljeno kao potpuno samostalno i neovisno softversko rješenje.
Vanjski sustavi i softveri koje programsko rješenje Recy koristi su DMBS, C# API za Mailove, Gmail web servis te je zamišljen da funkcionira na operacijskim sustavima od Windows 10 do najnovije verzije Windows operacijskih sustava.

## 2.2. Funkcije proizvoda

Prema željama naručitelja i zahtjevima vlasnika reciklabilnih centara softversko rješenje Recy  će budućim korisnicima, radnicima i vlasnicima, omogućiti sljedeće:
* Unos podataka o reciklabilnim materijalima
* Prikaz stanja na skladištu
* Prikaz kritičnog stanja
* Rezervacija reciklabilnih materijala
* Obavijesti o kritičnom stanju
* Izrade izvještaja
* Praćenje procesa recikliranja (otprema)
* Unos novih korisnika
* Prikaz statističkih podataka

Vlasnici reciklabilnih centara traže centralizirani sustav koji bi im omogućio bolje praćenje dostupnih materijala, rezervacije materijala te praćenje recikliranja.

## 2.3. Karakteristike korisnika

Korisnici Recy dijele se na radnike u centrima za recikliranje te na vlasnike centra za recikliranje. Radnici su primarni korisnici, odnosno grupa za koju se planira sama kompleksnost sustava, odnosno jednostavnost unosa, generirana izvještaja i slično. Upravo za radnike su namjenjene jednostavne funkcionalnosti te jednostavan pristup informacijama o materijalima, rezervacijama, ali i statističkim podacima.

Drugoj vrsti korisnika, vlasnici, njima su potrebni statistički podaci i izvještaji koje aplikacija pruža iako imaju ovlast na svaku funkcionalnost. Zbog važnosti podataka u njihovom segmentu rada i razini donošenja odluka baziranih na informacijama unesenih od strane radnika. Smatra se da će vlasnici koristiti znatno manje softver iako će im Recy i dalje biti znatno koristan zbog poboljšanja učinkovitosti reciklabilnog centra; praćenjem statističkih podataka i trendova u recikliranju koje aplikacija nudi na temelju unosa podataka od strane radnika.

Treća vrsta korisnika je Administrator. Administrator je bitan u samom početku kako bi kreirao korisničke račune za vlasnike i radnike te kasnije ukoliko dolazi do promjena osoba u ulozi vlasnika. Administrator je ujedno i osoba s najnaprednijim znanjem o funkcionalnosti sustava te je primarna svrha Administratora da se osigura sigurnost i ispravnost ovlasti za pristup sustavu.

## 2.4. Ograničenja

S obzirom da sustav Recy sadrži popis svih korisnika i njihovih podataka, potrebno je poštivati GDPR odredbe te osigurati da samo ovlaštene osobe, u ovom slučaju samo vlasnici i administrator, imaju pristup podacima svih korisnika te da se prate standardi i sigurnosne politike za zaštitu informacija i podataka.

Uz zaštitu informacija i podataka potrebno je sustav razviti pomoću pristupa za programiranje i testiranje koji su usklađeni s najboljim praksama industrije iako naručitelj u ovom slučaju nije naveo specifična ograničenja u vidu pristupa implementaciji sustava.

## 2.5. Pretpostavke i ovisnosti

Pretpostavlja se da nije potreban uvoz starih podataka za svaki reciklažni centar te da će se arhiviranje tih podataka provesti individualno na razini centra. Ne očekuju se izmjene zakonskih regulativa niti izmjene u razvojnoj tehnologiji koje bi zahtijevale značajnu izmjenu sustava. Jedina značajna ovisnost je o Gmail servisu, ali ni tu se ne očekuje izmjena te postoji mogućnost izmjene e-mail servisa putem konfiguracije sustava.

## 2.6. Ostalo

Trenutno nema dodatnih podataka koji nisu predviđeni u ostalim dijelovima dokumenta.

# 3. Funkcionalni zahtjevi
TODO

## 3.1. Dinamika realizacije zahtjeva

U inicijalnoj verziji Recy razvile bi se samo funkcijski zahtjevi s najvišim prioritetom:

**FZ-1**: Sustav će omogućiti prijavu korisnika u sustav aplikacije uz verifikaciju identiteta korisnika.

**FZ-2**: Sustav će omogućiti dodavanje i brisanje novih korisnika u ulozi radnika od strane vlasnika.

**FZ-3**: Sustav će omogućiti unos podataka o reciklabilnim materijalima.

**FZ-4**: Sustav će omogućiti prikaz stanja o reciklabilnim materijalima.

**FZ-7**: Sustav će omogućiti praćenje procesa recikliranja.

U narednim verzijama planirana je realizacija preostalih zahtjeva:

**FZ-5**: Sustav će omogućiti prikaz kritičnog stanja.

**FZ-6**: Sustav će omogućiti obavještavanje o kritičnom stanju

**FZ-8**: Sustav će omogućiti izradu izvještaja.

**FZ-9**: Sustav će omogućiti prikaz statističkih podataka.

**FZ-10**: Sustav će omogućiti pregled svih korisnika u centru za recikliranje uz ograničenje da je trenutni korisnik u ulozi administratora ili vlasnika

# 4. Nefunkcionalni zahtjevi

## 4.1. Izgled softvera

**NFZ-1** – Sustav će interakciju s korisnikom provoditi preko grafičkog sučelja.

**NFZ-2** – Sustav će pratiti formalan/korporativni stil grafičkog sučelja

## 4.2. Upotrebljivost softvera

**NFZ-3** - Sustav će koristiti grafove za statističke prikaze

## 4.3. Performanse softvera

**NFZ-4** - Sustav će u izvještajima zaokruživati na 2 decimale

**NFZ-5** - Sustav će biti dostupan 365 dana u godini, 24 sata na dan

## 4.4. Izvođenje softvera i okruženje

**NFZ-6** - Sustav treba raditi na računalima s instaliranim operacijskim sustavom Windows 10 ili novijim verzijama Windows operacijskog sustava

## 4.5. Sigurnost i privatnost

**NFZ-7** - Sustav omogućuje samo vlasnicima i administratoru unos novih korisnika u ulozi radnika

**NFZ-8** - Sustav omogućuje samo administratoru unos novih korisnika u ulozi vlasnika

**NFZ-9** - Sustav omogućuje samo korisnicima u ulozi administratora ili vlasnika pregled podataka o svim korisnicima

## 4.6. Ostalo

Svi planirani nefunkcionalni zahtjevi za softversko rješenje su prezentirani.

# 5. Skice zaslona

TODO

![test](https://github.com/Pizzalol/30DaysHR/blob/f026cdcaf0e648f4813cdc94fa48840b64be1866/Documentation/pamti.jpg)


![jojioij](https://github.com/Pizzalol/30DaysHR/blob/f026cdcaf0e648f4813cdc94fa48840b64be1866/Documentation/pamti.jpg)

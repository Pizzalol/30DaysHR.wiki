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
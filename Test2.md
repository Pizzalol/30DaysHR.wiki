# 2.1. Opis slučajeva korištenja
Prikazan slučaj korištenja Recy sa funkcionalnim zahtjevima inicijalne verzije uz jedan dodatak (<<extend>>) iz verzija koje su planirane za realizaciju u narednim fazama razvoja, prema specifikaciji korisničkih zahtjeva.

Na slici su prikazane sljedeće funkcionalnosti:
* **FZ-1:** _Prijava korisnika u sustav aplikacije uz verifikaciju identiteta korisnika. ili Prijava korisnika u sustav (FZ-1)_
* **FZ-3:** _Unos podataka o reciklabilnim materijalima._
* **FZ-4:** _Prikaz stanja o reciklabilnim materijalima._
* **FZ-5:** _Prikaz kritičnog stanja._

SLIKA OVDJE! ! ![test](https://github.com/Pizzalol/30DaysHR/blob/f026cdcaf0e648f4813cdc94fa48840b64be1866/Documentation/pamti.jpg)

Svaki slučaj korištenja započinje prijavom korisnika u sustav aplikacije uz verifikaciju identiteta korisnika (FZ-1).

# 2.2. Specifikacija slučaja korištenja Unos i Prikaz stanja o reciklabilnim materijalima UC1

## 2.2.1. Detaljna specifikacija Unos/Prikaz stanja o reciklabilnim materijalima UC1

|**Naziv**|**Opis**|
|---|:---:|
|**Naziv**|Unos i prikaz stanja o reciklabilnim materijalima|
|**Kratki opis**|Korisnici imaju mogućnost pregleda stanja o reciklabilnim materijalima dok samo radnici smiju unositi i mijenjati stanje reciklabilnih materijala|
|**Sudionici**|Vlasnici i radnici|
|**Okidači**|Korisnik pristupa pregledu stanja reciklabilnih materijala.
Radnik pristupa unosu stanja|
|**Preduvjet**|Korisnik je prijavljen u sustav.
Korisnik je u ulozi radnika ili vlasnika.|
|**Stanje sustava nakon uspješnog izvršenja**|Prikaz ažurnog stanja o reciklabilnim materijalima|
|**Iznimke**|Unos neispravnih podataka (npr. unos teksta za količinu kada se očekuje broj) ili neispravan datum(datum u budućnosti)|
|**Stanje sustava nakon pojave iznimke**|Nema promjena nad postojećim podacima te se pojavljuje se upozorenje da se provjeri točnost unesenih podataka|
|**Standardni proces**|<ul><li>1) Pregled stanja:</li><li>1.1) Korisnik se prijavljuje u sustav sa svojim podacima</li><li>1.2) Korisnik odabire pregled stanja o reciklabilnim materijalima</li><li>1.3) Podaci se prikažu</li><li>2) Unos stanja reciklabilnih materijala:</li><li>2.1) Korisnik se prijavljuje u sustav sa svojim podacima</li><li>2.2) Korisnik je u ulozi radnika</li><li>2.3) Korisnik odabire unos stanja reciklabilnih materijala</li><li>2.4) Korisnik unese podatke</li><li>2.5) Podaci se pohrane u bazu podataka</li></ul>|
|**Alternativni procesi**|<ul><li>1) Pregled stanja:</li><li>1.1) Korisnik se prijavljuje u sustav sa svojim podacima</li><li>1.2) Korisnik odabire pregled stanja o reciklabilnim materijalima</li><li>Korisnik odabere jednu od atributa po kojima bi će se filtrirati/sortirati podaci</li><li>1.4) Podaci se prikažu</li><li>2) Unos stanja reciklabilnih materijala:</li><li>2.1) Korisnik se prijavljuje u sustav sa svojim podacima</li><li>2.2) Korisnik je u ulozi radnika</li><li>2.3) Korisnik odabire unos stanja reciklabilnih materijala</li><li>2.4) Korisnik unese neispravne podatke</li><li>2.5) Podaci se ne pohrane u bazu podataka</li><li>2.6) Javlja se upozorenje o neispravnim podacima</li></ul>|
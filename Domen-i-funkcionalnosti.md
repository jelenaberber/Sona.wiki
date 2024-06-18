# Domen

* Domen koji aplikacija pokusava da resi je online rezervisanje soba u hotelu i moguce je ostaviti recenziju za svaku sobu.
* Dodeljivanje JWT tokena u skladu sa tim koji korisnik se ulogovao, koji definiše njegov identitet i privilegije.
* Audit Log (odnosno beleženje pristupa korisnika, sa mogućnošću pretraživanja).
* U zavisnosti od privilegija korisnici mogu da menjaju celokupan sadržaj aplikacije (npr. izmena proizvoda, specifikacija, kategorija itd.)

## Funkcionalnosti projekta

Svaki prikaz koji je namenjen da vrati više rezultata - uključuje straničenje i pretragu po ključnim rečima, a u nekim slučajevima i više od toga (npr. pretraga po datumu)

### Neregistrovani korisnici

Prilikom dolaska na sajt korisnik može da vidi sve sobe koje postoje u hotelu I njene specifikacije. Takođe može I da vidi koje sobe su dostupne za period koji je trazio. U pretrazi je potrebno ostaviti sledeće podatke: checkIn, CheckOut, NumberOfAdults, NumberOfChildred. Ukoliko je neka soba dostupna u tom period biće prikazana sa svim svojim specifikacijama. Dostupnost sobe se proverava na osnovu NumberOfUnits (broj soba ovog tipa) I na osnovu toga koliko ovih soba je bookirano u tom period, ovaj podatak se izvlaci iz tabele BookingRooms.  Ukoliko želi da izvrši rezervaciju mora da se registruje.

### Registrovani korisnik

Kada se korisnik registruje dobija dodatne mogućnosti na sajtu. Može da izvrši registraciju, može ostavi recenziju, može da izmeni recenziju ili da je obriše. Samo korisnik koji je napisao recenziju može da je izmeni ili obriše. 

### Dodatne funkcionalnosti namenjene adminu

Registrovan korisnik može imati I dodatne funkcionalnosti koje će mu biti pripisane u tabeli UserUseCases. 
Mogu se dodavati, menjati, brisati I prikazivati podaci o uslugama u restoranu I uslugama u sobi.
Usluge u restoranu predstavljaju npr. doručak, polupansion, pun pansion.. Dok su usluge u sobi npr. fen, terasa, balkon…
Pored ovoga admin može I da izvrši izmenu rezervacije ili da je obriše. 
Admin može I da vidi sve korisnike I da im dodeli još neke use case-ve ili da ih obrise 
 
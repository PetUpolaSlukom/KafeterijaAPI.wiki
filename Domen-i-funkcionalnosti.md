# Domen
Domen koji aplikacija pokusava da resi je online prodavnica pica i proiizvoda (po uzoru na sajt domace firme Kafeterija). Proizvodi su rasporedjeni u kategorije i svaki proizvod ima pakovanje u koje moze da bude upakovan (Ista kafa od 100g i 200g i dzak te kafe).Korisnik moze da dodaje proizvode u korpu, menja proizvode u korpi i na kraju da kreira porudzbinu.

# Funkcionalnosti
* Autorizacija se vrsi uz pomoc JWT Tokena, koji definise korisnikove privilegije i identitet.
* U zavisnosti od privilegija korisnici mogu da menjaju celokupan sadrzaj aplikacije.
* Korisnik sa privilegijom 4 moze da menja privilegije drugih korisnika, osim ako taj korisnik za koga se menja privilegija takodje moze da menja privilegije.
* Svaki prikaz koji vraca niz objekata ukljucuje stranicenje i pretragu po kljucnim recima, a negde i po datumu, ceni i slicno.
* Log - belezenje svakog pokusaja izvrsavanja use case-a sa mogucnoscu pretrazivanja istih.
* Svaki endpoint koji menja stanje aplikacije ima detaljnu validaciju svih podataka koji stizu sa fronta.
* Prilikom kreiranja proizvoda vrsi se upload jednog filea(slike).

## Neregistrovani korisnik
Moze da vidi sve proizvode

## Registrovani korisnik
Kada se korisnik registruje dobija dodatne mogućnosti na sajtu. Može da izvrši registraciju, može dodati proizvod u korpu, menjati istu i napraviti porudzbinu od stavki dodatih u korpu.

## Dodatne funkcionalnosti namenjene adminu
Registrovan korisnik može imati I dodatne funkcionalnosti koje će mu biti pripisane u tabeli UserUseCases. Mogu se dodavati, menjati, brisati I prikazivati podaci o proizvodima. Admin može I da vidi sve korisnike I da im dodeli još neke use case-ve ili da ih obrise


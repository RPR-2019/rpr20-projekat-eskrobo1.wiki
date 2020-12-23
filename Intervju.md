Naziv teme: "Aplikacija za upravljanje knjižarom"

1. Treba li se na početku rada aplikacije omogućiti LOGIN, koji ce sadržavati korisničko ime i password, te omogućuje pristup i nastavak rada zaposlenima sa aplikacijom?
2. Može li ovlaštena osoba nakon LOGIN-a dodati novog zaposlenika i koje bi informacije bile potrebne za dodavanje novog radnika?
> Prijedlog: ime, prezime, korisničko ime, password.

3. Mogu li se osim kniga unositi i drugi artikli poput npr. školskog pribora?
4. Treba li se pri unosu birati vrsta artikla, gdje je u izboru knjiga i ostalo?
5. Od čega se sastoji unos artikla?
> Prijedlog: naziv artikla, šifra artikla, barkod, cijena, količina, nabavna cijena, prodajna cijena.
6. Ukoliko se unosi knjiga, jesu li potrebne dodatne informacije o knjizi i koje?
> Prijedlog: naziv knjige, naziv autora, izdavač, broj stranica, kategorija/žanr, kratak opis, naslovna slika.
7. Prilikom unosa knjige može li se, za tu knjigu, odabrati više od jedne kategorije?
8. Pored unosa, trebaju li se implementirati izmjena i brisanje artikla?
9. Treba li se šifra artikla (ukoliko je potrebna) sastojati samo od brojeva?
10. Da li šifru artikla treba automatski generirati pri unosu, tako da krene od 1 i povećava se prilikom svakog sljedećeg unosa?
11. Mogu li dva artikla imati isti naziv, sa različitim šiframa i barkodovima?
12. Da li je obavezno pri unosu artikla unijeti barkod, tj. da li se može unijeti artikal bez ovog podatka?
13. Treba li se onemogućiti ponavljanje istog barkoda, odnosno da tačno jedan artikal ima određeni barkod?

14. Da li je potrebno praviti listu svih artikala sa njihovim informacijama u formi tabele?
15. Ukoliko odaberemo neki artikal iz tabele, koje akcije je moguće izvršiti nad odabranim artiklom?
> Prijedlog: Dodavanje novog artikla, Izmjena/Brisanje artikla, Dodaj artikal na račun, Prikaži informacije o artiklu
16. Treba li se vršiti filtriranje artikala i koje vrste filtriranja su potrebne. 
> Prijedlog:    Filtriranje prema:
  >>              -vrsti proizvoda(knjiga ili ostalo)
  >>              -za knjige -filtriranje prema kategorijama
  >>              -opsegu cijena

17. Treba li vršiti izradu računa?
18. Za dodavanje artikla na račun, koje informacije je potrebno unijeti?
> Prijedlog: Možemo li birati artikal prema npr. barkodu, šifri artikla ili nazivu proizvoda. Kao pocetne informacije koristiti: Kolicina(1), popust(0%) i na osnovu odabranog artikla imamo ostale informacije potrebne za izradu racuna.
19. Može li se vršiti izmjena ili brisanje dodatog artikla na računu?
20. Treba li se pri ispisu računa, osim ukupno iznosa za plaćanje, prikazati i iznos bez pdv-a?
21. Treba li se omogućiti ispis računa u pdf formatu?
22. Prilikom dodavanja artikla na račun, treba li se onemogućiti dodavanje artikla ukoliko nema tog artikla trenutno na stanju, tj. ako je Tražena kolicina > Dostupna kolicina?
23. Da li je potrebno, prije ispisa računa, birati nacin plaćanja (gotovina, virman, kartica) ?

24. Da li je potrebno prikazivati izvještaje? 
25. Kakve sve vrste izvještaja treba uzeti u obzir? 
> Prijedlog: Dnevni izvještaj, Mjesečni izvještaj, Godišnji izvještaj, Izvještaj po artiklima..
26.  Zavisno od vrste izvještaja koje stvari je potrebno prikazati?
> Prijedlog: 
> >        Za dnevni izvještaj: prikazati listu svih racuna i na kraju ukupni promet i ukupnu zaradu.
> > 	   Za mjesecni izvještaj: prikazati ukupni promet i zaradu po dana
> > 	   Za godišnji izvještaj: prikazati ukupni promet i zaradu po mjesecu
> > 	   Za izvještaj po artiklima: prikazati sve artikle sa osnovnim informacijama
27. Treba li se praviti izvještaj samo za trenutni dan/mjesec/godinu ili treba omoguciti unos datuma (za dnevni izv.), mjeseca (za mjesecni izv.), godine(za godišnji izv.) i na osnovu unosa praviti izvještaj?











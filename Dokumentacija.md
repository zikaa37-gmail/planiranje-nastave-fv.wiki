# Dokumentacija za program Planiranje nastave fizickog vaspitanja
<a id="section-vrh"></a>
***


**Sadrzaj**
#### [Opste informacije](#section-info)
#### [Ucesnici projekta](#section-ucesnici)  
#### [Otvorena pitanja](#section-pitanja) 
#### [Cilj Projekta](#section-cilj)
#### [Zadaci](#section-zadaci)
#### [Strucni saradnici](#section-saradnici)
#### [Licni podaci](#section-licni-podaci)
#### [Besplatni sadrzaji](#section-besplatno)
#### [Korisnici ](#section-korisnici)
#### [Odrzavanje](#section-odrzavanje)
#### [Uredjaji](#section-uredjaji)
#### [Komunikacija](#section-komunikacija)
#### [Obuka](#section-obuka)
#### [Nivoi pristupa](#section-pristup)

***

<a id="section-info"></a>
# Aplikacija
* Frontend deo (Angular 14+, web/mobile), 
* Backend (.NET / .NET Core)
* Baza (Postgres/SQL)
* Dizajn [Figma](https://www.figma.com/file/xsylKDPrSBDOQEWBHznOtM/Untitled?node-id=0%3A1&t=eTfwhR055hdRtpXm-0)

<a id="section-ucesnici"></a>
# Ucesnici projekta
## Tehnicki tim
* Stefan Kraljevic (BE)
* Igor Zivanovic (FE)
* XX (QA)
* XX CI/CD (postavljanje na server)

## Ostali ucesnici u projektu
* Rade Kraljevic (predstavnik Udruzenja Palilule - posrednik)
* Miroslav Markovic (predstavnik ZUOV-a - klijent)

Dokumentaciju u vezi zahteva koje aplikacija mora da ispuni pise narucilac posla (Udruzenje).
Tehnicku dokumentaciju vode zasebno izvrsioci posla.

<a id="section-pitanja"></a>
# Otvorena pitanja
Pitanja na koje treba da se odgovori pre pokretanja projekta:

* Koji su kljucni pokazatelji uspeha (KPI) i definicija zavrsenog zahteva (DoD)?
* Koji su okvirni zahtevi aplikacije?
* Kome je aplikacija namenjena, potencijalni broj korisnika?
* Na kojim uredjajima se aplikacija moze koristiti?
* Gde i kako postaviti BE i FE deo aplikacije (server, prava pristupa, kolicina protoka …)?
* Eventualno uklapanje sa ostalim aplikacijama iz ove oblasti u portal?
* Nacin punjenja baze, brisanja/dodavanja/menjanja vezbi? 
* Pracenje korisnika i odobravanje pristupa?
* Obuka korisnika?
* Kanali komunikacije izvrsilaca posla (aplikacije, ko zakazuje sastanke, dinamika sastanaka …)?
* Komunikacija sa korisnicima, tehnicka podrska?
* Nivoi pristupa?

<a id="section-cilj"></a>
# **Cilj projekta**
Napraviti aplikaciju koja ce profesorima fizickog vaspitanja omoguciti brzu i laku pripremu za cas. Aplikacija treba da bude lako dostupna i po mogucnosti besplatna.

<a id="section-zadaci"></a>
# Zadaci
* Napraviti bazu korisnika (registracija korisnika) 
* Omoguciti izmenu zaboravljene lozinke
* Omoguciti im koriscenje aplikacije sa predefinisanim vezbama i sablonima
* Omoguciti im dodavanje licnih sadrzaja uz prethodno logovanje
* Napraviti CRUD za vezbe koje ce moci da dodaju ulogovani korisnici (draft) i administratori (publish)
* Napraviti sablone (vec gotove predloge planova) koje ce moci da menjaju ulogovani korisnici (draft) i dodaju administratori (publish)
* Napraviti dashboard za aplikacije koje ce se kasnije dodavati i za literaturu, zanivljivosti, primere dobre prakse i propise

<a id="section-saradnici"></a>
# Strucni saradnici
Za potrebe popunjavanja aplikacije potrebno je pronaci dokazane kolege koje ce, svako u svojoj oblasti, dati primere planova (sabloni) i nadgledati/odobravati dodavanje novih vezbi u bazu. Prakticno, svaki korisnik ce moci da dodaje vezbe koje ce biti dostupne samo njemu, a ako administrator konkretne nastavne oblasti dozvoli, vezba se moze objaviti, cime postaje dostupna ostalim kolegama za koriscenje. Predlog strucnih saradnika:
### Obavezni sadrzaji:
* Rukomet - Manisa Vukmirovic
* Odbojka - XX
* Kosarka - Branko Karalejic
* Atletika - Milan Stosic
* Gimnastika - XX

### Izborni sadrzaji:
* Jadzent - Rade Kraljevic
* Skijanje - Miroslav Markovic
* Plivanje - XX

<a id="section-licni-podaci"></a>
# Licni podaci
Registrovani korisnici ce imati mogucnost da popune svoj profil podacima koji nisu bili trazeni prilikom registracije. Svaki korisnik koji ima popunjen profil moci ce da besplatno skida sadrzaje sa aplikacije. Ostaje otvoreno pitanje JMBG-a (da li prikupljati te podatke, odnosno pod kojim uslovima).

<a id="section-besplatno"></a>
# Besplatni sadrzaji
Na dashboard-u treba da postoji prostor (link) koji ce ulogovanim korisnicima sa popunjenim profilom omoguciti da otvore besplatno dostupne sadrzaje u pdf formatu. Pre toga treba dobiti potpisanu pisanu saglasnost od autora

<a id="section-korisnici"></a>
# Korisnici
tbd

<a id="section-odrzavanje"></a>
# Odrzavanje
## Postavljanje aplikacije
tbd

## Azuriranje aplikacije
tbd

<a id="section-uredjaji"></a>
# Uredjaji na kojima ce moci da se koristi aplikacija
tbd

<a id="section-komunikacija"></a>
# Komunikacija u timu i komunikacija sa korisnicima
tbd

<a id="section-obuka"></a>
# Obuka korisnika
tbd

<a id="section-pristup"></a>
# Nivoi pristupa
User management ce se koristiti za sve aplikacije. Jedan korsnik ce imati odredjena prava za svaku aplikaciju koja bude na portalu. To prakticno znaci da ce jedan korisnik biti administrator za jednu aplikaciju, a 'samo' korisnik za neku drugu aplikaciju. Nivo pristupa dolazice preko tokena koji ce generisati BE deo aplikacije, tako da korisnike necemo opterecivati suvisnim detaljima.

#### [Idi na vrh strane](#section-vrh)
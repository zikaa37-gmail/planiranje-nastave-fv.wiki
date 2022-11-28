Dokumentacija za program Planiranje nastave fizickog vaspitanja

Aplikacija sadrzi: 
* Frontend deo (Angular 14+, web/mobile), 
* Backend (.NET / .NET Core)
* Baza (Postgres/SQL)
* Dizajn [Figma](https://www.figma.com/file/xsylKDPrSBDOQEWBHznOtM/Untitled?node-id=0%3A1&t=eTfwhR055hdRtpXm-0)

Tehnicki tim cine:
* Stefan Kraljevic (BE)
* Igor Zivanovic (FE)
* XX (QA)
* XX CI/CD (postavljanje na server)

Ostali ucesnici u projektu:
* Rade Kraljevic (predstavnik Udruzenja Palilule - posrednik)
* Miroslav Markovic (predstavnik ZUOV-a - klijent)

Dokumentaciju u vezi zahteva koje aplikacija mora da ispuni pise narucilac posla (Udruzenje).
Tehnicku dokumentaciju vode zasebno izvrsioci posla.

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


Cilj projekta
Napraviti aplikaciju koja ce profesorima fizickog vaspitanja omoguciti brzu i laku pripremu za cas. Aplikacija treba da bude lako dostupna i po mogucnosti besplatna.

Zadaci
* Napraviti bazu korisnika (registracija korisnika) 
* Omoguciti izmenu zaboravljene lozinke
* Omoguciti im koriscenje aplikacije sa predefinisanim vezbama i sablonima
* Omoguciti im dodavanje licnih sadrzaja uz prethodno logovanje
* Napraviti CRUD za vezbe koje ce moci da dodaju ulogovani korisnici (draft) i administratori (publish)
* Napraviti sablone (vec gotove predloge planova) koje ce moci da menjaju ulogovani korisnici (draft) i dodaju administratori (publish)
* Napraviti dashboard za aplikacije koje ce se kasnije dodavati i za literaturu, zanivljivosti, primere dobre prakse i propise

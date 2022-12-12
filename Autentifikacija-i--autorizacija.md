Autentifikacija (ko je korisnik) se vrsi na standardan nacin koriscenjem kombinacije korisnickog imena (email-a) i lozinke.

Model za autentifikaciju
```javascript
export interface Login {
username: string;
password: string;
}
```

Autorizacija se vrsi slanjem POST API poziva za dobijanje role, tokena i ostalih podataka o korisniku. Ti podaci se upisuju u localStorage pretrazivaca i koriste se u aplikaciji.

Access token se dobija pozivanjem API-ja na ruti '/token'. U njemu se nalaze podaci o korisniku i vreme kada token istice. Token se pridodaje kroz header prilikom slanja svih opstalih API poziva kroz header ({ Authorization: `Bearer ${token}` }).

Kada token istekne, a postojao je ranije, salje se zahtev za obnavljanje tokena ka API-ju na ruti '/refreshtoken', uz slanje prethodnog tokena.

Model za autorizaciju
```javascript
export interface Credentials{
name: string;
initials: string;
username: string;
token: string;
role: string;
}
```

Registracija novog korisnika vrsi se popunjavanjem forme, gde se podaci privremeno upisuju u bazu podataka. Zatim se salje email korisniku na navedeni email sa parametrom '**confirmationid**'. Korisnik klikom na link otvara aplikaciju sa rutom '/confirmation/:confirmationid'. Poslati guid se izvlaci iz url-a i dalje salje na proveru preko POST API-ja na ruti '/confirm', a u telu poziva prosledjuje se confirmationid. Ako je confirmationid pronadjen i ako nije istekao (7 dana), korisnik je uspesni registrovan i redirektuje se na login stranicu. 

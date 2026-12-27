# The-Grip
The Grip – pokretanje i podešavanje baze
Uputstvo za pokretanje aplikacije i podešavanje baze podataka
O projektu
The Grip je web aplikacija posvećena brdskom biciklizmu na području Sarajeva. Izrađena je pomoću tehnologija React, TypeScript i Vite. Za bazu podataka, autentifikaciju korisnika i pohranu slika koristi se servis Supabase. Zaseban serverski dio aplikacije nije potreban.

Potrebni preduslovi
• Instaliran Node.js (aktuelna LTS verzija).
• Uređivač koda (preporučuje se VS Code).
• Internet konekcija.

Varijanta A: korištenje postojeće baze podataka
Ovo je najjednostavniji način pokretanja. Potrebna je datoteka (.env.local), koju student dostavlja uz projekat. Datoteka se smješta u glavni direktorij projekta, uz datoteku (package.json), i ima sljedeći sadržaj:

VITE_SUPABASE_URL=https://wxckrqmbuqssozqeutoh.supabase.co

VITE_SUPABASE_PUBLISHABLE_KEY=ovdje_publishable_kljuc

U ovom slučaju nije potrebno dodatno podešavati bazu te se može preći na pokretanje aplikacije.

Varijanta B: postavljanje nove baze podataka
1.  Potrebno je otvoriti korisnički nalog i novi projekat na stranici supabase.com.

2.  U alatu (SQL Editor) potrebno je izvršiti sadržaj sljedećih datoteka, pojedinačno i navedenim redoslijedom:
  
    1.  (supabase.sql): tabele, korisnički profili i pravila pristupa
	   
    2.  (supabase-2.sql): slike profila i dodjela uloga
	  
    3.  (supabase-3.sql): rang i opis korisnika
	   
    4.  (photos.sql): slike bicikala
	   
3.  Iz postavki projekta potrebno je preuzeti (Project URL) i (publishable key) te ih upisati u datoteku (.env.local). Tajni ključ se ne koristi.

   
5.  Radi jednostavnijeg testiranja, u postavkama autentifikacije može se isključiti potvrda email adrese (Confirm email).
Pokretanje aplikacije


U terminalu, unutar glavnog direktorija projekta, potrebno je izvršiti sljedeće naredbe:

npm install

npm run dev

Zatim je potrebno otvoriti adresu koju terminal ispiše (najčešće http://localhost:5173). Terminal mora ostati otvoren tokom korištenja aplikacije. Rad se prekida kombinacijom tipki (Ctrl+C).

Dodjela administratorske uloge

Najprije je potrebno registrovati nalog u aplikaciji, a zatim u alatu (SQL Editor) izvršiti sljedeći upit, uz odgovarajuću email adresu:

update public.profiles set role = 'admin'

where id = (select id from auth.users where lower(email) = lower('email@primjer.com'))

returning username, role;

Nakon ponovne prijave administratorski panel dostupan je na putanji (/admin). U varijanti A ovu radnju može izvršiti samo vlasnik Supabase projekta, stoga student dostavlja testni administratorski nalog.

Poznato ograničenje

Slike bicikala, korisnički podaci, poruke i eventi pohranjuju se u bazi. Izmjene bicikala, opreme, prodavnica i objava iz administratorskog panela pohranjuju se samo u pregledniku u kojem su izvršene.

Najčešće poteškoće
• Prazna bijela stranica: provjeriti postoji li datoteka (.env.local) u glavnom direktoriju, a zatim ponovo pokrenuti aplikaciju.

• Naredba (npm) nije prepoznata: instalirati Node.js i otvoriti novi terminal.

• Administratorski panel traži prijavu: provjeriti ima li nalog ulogu (admin) i ponovo se prijaviti.

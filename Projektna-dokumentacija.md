## 1. Metodološki pristup
Prilikom odabira modela razvoja našeg programskog rješenja, nakon timske rasprave, došli smo do zaključka da ćemo primijeniti objedinjeni proces, specifično **_racionalni objedinjeni proces_** (Rational Unified Process, RUP). On je odličan izbor za razvoj ovog projekta jer omogućava iterativan i inkrementalan pristup koji smanjuje rizik i omogućava prilagodljivost tijekom razvoja. Kroz četiri faze: inicijalizacija, razrada, izgradnja i prijelaz, projekt sustavno napreduje. To osigurava da se ključne funkcionalnosti razvijaju u logičnim koracima. Korištenjem UML dijagrama bolje ćemo razumjeti i planirati sustav, dok se kroz iteracije dobivaju povratne informacije koje se koriste za optimizaciju i smanjenje grešaka. RUP osigurava kvalitetu integriranjem testiranja u sve četiri faze, čime se svi dijelovi sustava kontinuirano provjeravaju i poboljšavaju.

![RUP](https://github.com/user-attachments/assets/4e3f7f5c-31ee-4ddc-a12e-5d192d92e211)

## 2. Terminski plan projekta (inicijalna verzija)
Terminski plan projekta razvijen je koristeći alat monday.com, koji je omogućio da završeni terminski plan exportamo u Excel tablicu. Plan sadrži sve korake razvoja softverskog rješenja AgroManager, usklađene s izabranim metodološkim pristupom. Projekt je započeo 4. studenog 2024., a predviđeni datum završetka je 22. siječnja 2025., što daje procijenjeno radno trajanje od oko 266 sati, odnosno otprilike 80 dana.

Planirano je da će neki vikendi biti radni, dok će drugi biti rezervirani za odmor, s obzirom na blagdane oko Božića i Nove godine kada neće biti aktivnosti. Satnica za rad svakog člana tima postavljena je na $9, pa ukupni trošak za razvoj softvera iznosi približno $9576.

## 3. Zaduženja članova tima
Oznaka | Naziv | Kratki opis | Odgovorni član tima
------ | ----- | ----------- | -------------------
F01 | Registracija i prijava | Omogućava registraciju i prijavu korisnika u sustav. | Jakov Malović
F02 | Upravljanje silosima | Omogućava administraciju silosa unutar sustava. Korisnici mogu dodavati nove silose u bazu podataka unosom ključnih informacija, pregledavati detalje o svakom silosu, uređivati podatke poput kapaciteta, lokacije ili statusa, te po potrebi brisati silose iz sustava. Cilj je omogućiti učinkovito upravljanje resursima u realnom vremenu, kako bi korisnici mogli brzo i precizno donositi odluke na temelju ažuriranih podataka, optimizirajući iskorištenost dostupnih resursa i poboljšavajući operativnu učinkovitost. | Filip Markić
F03 | Praćenje kapaciteta silosa | Ova funkcionalnost omogućava kontinuirano praćenje zauzetosti silosa, kako bi korisnici mogli vidjeti trenutnu razinu popunjenosti i preostali kapacitet. Na taj način mogu donijeti bolje odluke o skladištenju i distribuciji, te optimizirati korištenje prostora u silosima. | David Šimičević
F04 | Upravljanje farmama | Omogućava administraciju farmi unutar sustava. Korisnici mogu dodavati nove farme, pregledavati podatke o farmama kao što su veličina, vrsta farme, broj životinja ili kultura, uređivati postojeće informacije te brisati farme koje više nisu u funkciji. | Filip Markić
F05 | Praćenje kapaciteta farme| Ova funkcionalnost omogućava praćenje kapaciteta farmi u pogledu broja životinja, biljnih kultura ili drugih resursa. Korisnici mogu vidjeti trenutnu popunjenost i kapacitete, te na temelju tih podataka optimizirati operativne procese na farmi. | Filip Markić
F06 | Upravljanje zaposlenicima | Obuhvaća dodavanje i brisanje zaposlenika u sustav, kao i pregled i uređivanje njihovih osnovnih podataka poput kontakt informacija i radnih preferencija. Također omogućuje prikaz povijesti poslova koje su zaposlenici obavili, te praćenje radnog učinka kroz statistiku i analizu. | Antonio Martinaga
F07 | Upravljanje poslovima | Pokriva zadavanje novih poslova, uključujući specifične zadatke i rokove, te pregled dostupnih poslova za zaposlenike. Omogućuje prihvaćanje i označavanje poslova kao dovršenih, praćenje statusa (zauzeti ili dostupni), te automatsko obavještavanje šefa o promjenama. | Antonio Martinaga
F08 | Upravljanje radnim nalozima | Omogućuje prikaz, dodavanje, uređivanje i brisanje radnih naloga. Ovime korisnici mogu pregledati koji poslovi su im zadani, koji je krajnji rok, što trebaju odraditi i slično. | Antonio Martinaga
F09 | Upravljanje vozilima i priključcima | Aplikacija će omogućiti praćenje vozila i priključaka unutar sustava. Korisnici mogu dodavati nova vozila i priključke u bazu podataka unosom ključnih informacija, pregledavati detalje o svakom vozilu i priključke, pratiti lokaciju i dostupnost vozila i priključke, te po potrebi brisati vozila i priključke iz baze podataka. Cilj je omogućiti efikasno upravljanje dostupnošću vozila i priključke u stvarnom vremenu. | Jakov Malović
F10 | Preuzimanje opreme sa vozilom | Korisnik će nakon odabira posla i vozila moći vidjeti koji priključci su mu dostupni i ako je potrebno koja količina gnojiva ili sjemena mu je potrebna za izvršavanje zadatka. | Jakov Malović
F11 | Upravljanje poljima | Ova funkcionalnost omogućava korisnicima detaljno upravljanje podacima o svakom polju na farmi. Korisnici mogu pretraživati postojeća polja, dodavati nova polja u bazu podataka, unositi informacije kao što su veličina polja, geografska lokacija, tip tla, te razne poljoprivredne karakteristike. Svako polje može imati svoje posebne atribute, poput vrste kulture koja se uzgaja, vodećih problema s tlom, ili specifičnih klimatskih uvjeta. Pored dodavanja i uređivanja, polja koja su napuštena ili više nisu u upotrebi mogu se lako obrisati iz sustava. Također, polja su prikazana na interaktivnoj karti, što omogućava vizualnu identifikaciju njihovih pozicija. | David Šimičević
F12 | Praćenje povijesti polja | Ova funkcionalnost omogućava detaljno praćenje povijesti radnji i kultura na svakom polju. Kasnije korisnici mogu pregledati svaku prethodno uzgajanu kulturu, uključujući datume sadnje i žetve, korištene tehnike obrade tla, količine gnojiva i pesticida, kao i rodnost polja. Takvo praćenje pomaže u analizi kako različite kulture utječu na kvalitetu tla i ukupnu rodnost. Sustav pruža podatke koji pomažu u planiranju rotacije kultura, smanjujući rizik od iscrpljivanja tla i bolesti specifičnih za određene vrste biljaka. Na temelju tih podataka, korisnici mogu donositi informirane odluke o budućim zasada, optimizirajući rodnost i održivost poljoprivrednih operacija. | David Šimičević

## 4 Izračun troškova
Kako je prethodno navedeno, satnica za svakog developera na projektu AgroManager iznosi $9/h. Budući da procijenjeno trajanje iznosi oko 266 sati, osnovni troškovi za razvoj softverskog rješenja iznosili bi približno $9576, bez uračunavanja dodatnih troškova kao što su najam prostora ili potrošnja struje.

Uključimo li i ostale troškove, izračun bi izgledao ovako:

* Najam prostora za rad u periodu od 80 dana - $500
* Licenciranje softverskog rješenja - $300
* Cijena računalne opreme - $1500

Zbrajanjem ovih dodatnih troškova s osnovnom cijenom od $9576, ukupni troškovi projekta dolaze na $11876. Uključimo li PDV po stopi od 25%, konačna cijena softverskog rješenja iznosi $14845.

## 5 Ponuda naručitelju

## 6 Izvješća o provedbi
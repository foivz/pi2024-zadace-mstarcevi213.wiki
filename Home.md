# Specifikacija softverskih zahtjeva za sustav za praćenje narudžbi u studentskom restoranu
# 1. UVOD
## 1.1. Svrha
SRS dokument ima svrhu definiranja specifičnih zahtjeva i funkcionalnosti koje bi softversko rješenje trebalo ispuniti. Ovaj dokument je namijenjen svim sudionicima u procesu razvoja softvera uključujući programere, dizajnere i testere softvera. Također dokument služi krajnjim korisnicima to jest studentima i zaposlenicima studentskog restorana kako bi mogli vidjeti koliko će se softversko rješenje uskladiti s njihovim očekivanjima.
## 1.2. Opseg
Problemska domena kojom se rješenje bavi jest poboljšanje usluge i zadovoljstva korisnika studentske menze u Varaždinu putem informacijskog sustava. Softversko rješenje koristit će se u kontekstu studentske prehrane, omogućujući studentima lakši pristup hrani putem mobilne aplikacije, recenziranje obroka, a-la-carte narudžbe te nagrađivanje korisnika bodovima odnosno kuponima. Ovo je potpuno novo softversko rješenje nazvano "Menzarica" i njezina inicijalna verzija 1.0. Menzarica će omogućiti korisnicima praćenje statusa narudžbi te zaposlenicima praćenje popularnosti jela i izvještavanje o brzini pripreme kako bi se moglo identificirati koja jela stvaraju gužvu i jel potrebno ta jela prilagoditi ili maknuti s ponude. U određenom trenutku narudžba može imati jedan od definiranih statusa, a prilikom promjene svakog od njih bit će zabilježeno trenutno vrijeme u svrhu praćenja. Mogući statusi prikazani su u Tablici 1:


![statusi narudzbe](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/ffcca881-fd7a-4eec-be8a-34e5764f36c3)

Zaposlenici menze moći će definirati katalog svih dostupnih jela. Za svaki dan u tjednu definirat će se tri menija, gdje svaki od njih mora imati po jednu od stavki iz svake od sljedećih kategorija:

![nuzne stavke menija](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/1941cb19-4018-4e84-b09d-19ff4fdded2e)

Menzarica neće omogućiti individualno naručivanje stavki iz menija. Očekuje se da će Menzarica donijeti brojne dobrobiti, uključujući poboljšanje zadovoljstva korisnika, učinkovitiju upravu menze i smanjenja vremena čekanja narudžbi.

## 1.3. Definicije, akronimi i skraćenice
* SRS (Software Requirements Specification) - Dokument koji definira zahtjeve softverskog sustava.
* SCVZ (Studentski centar Varaždin) - Organizacija koja brine o prehrani, zapošljavanju i stanovanju studenata specifična za grad Varaždin
* ISSP (Informacijski sustav studentskih prava) - Služi za evidentiranje i praćenje prava studenata u skladu s važećim propisima i aktima Ministarstva znanosti obrazovanja i sporta te visokih učilišta na kojima studenti studiraju.
* A-la-carte - Izbor jela prema jelovniku.
* Baza podataka - Organizirana zbirka logički povezanih, pretražljivih i međusobno ovisnih podataka (informacija), pohranjena u nekom od računalno čitljivih medija.
* NFC (Near Field Communication) - U prijevodu bežična tehnologija prijenosa podataka na male udaljenosti. Koristi se za prijenos podataka između dva uređaja. Podaci mogu biti fotografije, video zapisi, dokumenti ili čak plaćanje usluga i proizvoda. 

## 1.4. Reference
https://ieeexplore.ieee.org/document/720574
***
https://elf.foi.hr/pluginfile.php/201855/mod_resource/content/11/Zadatak%20-%20SCVZ.pdf
***
https://rjecnik.sjedi5.com/sto-je-i-sto-znaci/strana-rijec/a-la-kart/?cn-reloaded=1
***
https://www.scvz.unizg.hr
***
https://www.mobis.hr/blog/savjeti/sto-nfc-mobitelu-i-kako-se-koristi-182/
***
https://issp.srce.hr

## 1.5. Struktura dokumenta
* U poglavlju 2 Menzaricu stavljam u kontekst i opisujem interakciju s korisnicima ali i drugim sustavima, softverskim rješenjima, hardverom, i komunikacijskim tehnologijama. Nadalje ću sažeto opisati osnovne funkcije koje će Evaluation Manager izvršavati, karakteristike korisnika koji će koristiti softver, te ograničenja koja mogu utjecati na sam razvoj softverskog rješenja.
* U poglavlju 3 definiram funkcionalne zahtjeve za Menzaricu na onoj razini detalja koja je dovoljna dizajnerima i programerima da započnu sa osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve.
* U poglavlju 4 definiram nefunkcionalne zahtjeve za Menzaricu koje dizajneri i programeri trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa.
* U poglavlju 5 vizualno ću predočiti Menzaricu tako što ću prikazati skice grafičkog korisničkog sučelja.

# 2. OPĆENITI OPIS
## 2.1 Perspektiva proizvoda
Kao softversko rješenje, Menzarica je dio SCVZ i ISSP jer su tamo već postojeći sustavi za upravljanje studentskim identitetima i podacima pravno regulirani. Naravno postojala bi određena autonomija Menzarice u smislu da je to jedna od sekundarnih funkcija SCVZ-a jer prioritet za ovakvo softversko rješenje nije isti kao primjerice prijava za studentski dom. Također Menzarica mora koristiti i vanjske sustave kao što su baze podataka koje bi služile za pohranu podataka o korisnicima, narudžbama, recenzijama i bodovima. Za komunikaciju s vanjskim sustavima ili uređajima, Menzarica može koristiti komunikacijske protokole poput HTTP i HTTPS. Da bi se sakupljeni bodovi odnosno kuponi mogli skenirati potrebno je sučelje za komunikaciju s vanjskim uređajima koji su dio studentskog restorana, a komunikacija bi se odvijala uz pomoć NFC tehnologije.

## 2.2 Funkcije proizvoda
Budući korisnici softverskog rješenja Menzarica očekuju od softvera sljedeće mogućnosti:
* recenzija obroka 
* a-la-carte narudžbe
* mogućnost praćenja statusa narudžbe
* nagrađivanje korisnika
* evidentiranje narudžbi za zaposlenike
* izvještavanje zaposlenika 
 
## 2.3. Karakteristike korisnika
* Studenti - glavni korisnici sustava i imaju različite razine računalne pismenosti i iskustva s tehnologijom. Studenti se mogu razlikovati prema preferencijama hrane, učestalosti posjeta menzi i očekivanjima za aplikaciju. Što se tiče učestalosti korištenja Menzarice studenti će aplikaciju koristiti redovito, ovisno o njihovim potrebama za prehranom. Studenti će isključivo imati pristup funkcijama kao što su naručivanje obroka, recenziranje jela i praćenje statusa narudžbi.
* Zaposlenici studentskog restorana - osoblje zaduženo za obradu narudžbi i upravljanje restoranom. Zaposlenici se mogu razlikovati prema poziciji primjerice blagajnica/blagajnik i kuhar/kuharica te po razinama pristupa sustavu. Blagajnici će imati pristup unosa narudžbi, dok će kuhari imati uvid u recenzije jela. Očekuje se da će zaposlenici sustav koristiti tijekom radnog vremena restorana. 
* Administratori sustava - odgovorni za održavanje i administraciju Menzarice. Administratori mogu biti interni IT stručnjaci i programeri ili vanjski pružatelji usluga. Učestalost korištenja administatora ovisit će o kvaliteti same Menzarice odnosno o potrebi njezinih ažuriranja. Naravno administratori će imati potpune administratorske ovlasti za održavanje sustava, sigurnosne postavke i konfiguraciju korisnika.

## 2.4. Ograničenja
Postoje razni aspekti kojima treba dati pažnju tijekom razvoja Menzarice kako bi se osigurala usklađenost s propisima, optimizacija resursa, integracija s drugim sustavima, sigurnost aplikacije te pouzdanost i stabilnost rješenja. Što se tiče pravne regulative postoji potreba za usklađenosti s GDPR-om i drugim zakonima o zaštiti podataka te zahtjevi za fiskalizacijom zbog kupona s kojima će studenti plaćati. Hardverska ograničenja ne bi trebala biti problem, ali važno je da je Menzarica optimizirana za mobilne uređaje s ograničenom baterijom, prostorom i brzinom procesora. Nadalje sustav traži potrebu za integracijom s postojećim sustavima za identifikaciju studenata, upravljanje zalihama hrane ili financijsko praćenje kao što je sustav ISSP srce. Od možda i najveće važnosti je potreba za zaštitom korisničkih podataka i transakcija tijekom plaćanja korištenjem sigurnosnih protokola poput HTTPS, ali i potreba za korištenjem pouzdanih pristupa, alata i standarda u programiranju, modeliranju i testiranju Menzarice radi osiguranja njezine stabilnosti i performansi.

## 2.5. Pretpostavke i ovisnosti
Pretpostavke i otvorena pitanja važno je pratiti tijekom razvoja softverskog rješenja kako bi se pravovremeno reagiralo na eventualne promjene i osigurala uspješna implementacija sustava. Ako primjerice dođe do promjena u zakonskoj regulativi, poput novih zahtjeva GDPR-a ili fiskalizacije, moguće je da će biti potrebno prilagoditi Menzaricu kako bi se osigurala usklađenost s novim propisima. Promjene u tehnološkom okruženju, poput novih verzija operacijskih sustava ili web preglednika, mogu zahtijevati prilagodbe u softverskom rješenju radi očuvanja kompatibilnosti i performansi.

## 2.6. Ostalo
Treba naglasiti potrebu za osiguravanjem pristupačnosti Menzarice za osobe s invaliditetom, uključujući prilagodbe za slabovidne, gluhe ili motorički ograničene korisnike. Također u slučaju za povećanim brojem korisnika potrebno je osigurati mogućnost prilagodbe Menzarice rastućim potrebama korisnika te podrška za skaliranje infrastrukture.

# 3. FUNKCIONALNI ZAHTJEVI

|Identifikator|FZ-01
|-|-|
|**Zahtjev**|Sustav će omogućiti pregled dostupnih obroka u menzi.
|**Obrazloženje**|Korisnicima odnosno studentima treba omogućiti uvid u ponudu hrane kako bi mogli odabrati obrok koji žele. Prikazivat će se samo oni obroci koji su taj dan ili u to vrijeme dostupni.
|**Način provjere**|Korisnik može uspješno vidjeti popis dostupnih obroka na ekranu aplikacije.
|**Prioritet [1-5]**|2
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![fz-01](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/7bf9d109-b73e-4dbf-99c0-afa838192df2)


|Identifikator|FZ-02
|-|-|
|**Zahtjev**| Sustav će omogućiti pristup samo registriranim korisnicima.
|**Obrazloženje**| Menzarica mora ograničiti svoje funcionalnosti samo korisnicima koji su autentificirani i potvrđeni studenti ili djelatnici menze.
|**Način provjere**| Unosom točnih korisničkih podataka korisnici će moći pristupiti funkcionalnostima Menzarice.
|**Prioritet [1-5]**| 1
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu


![fz-02](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/894c71a4-49b2-48ee-bf99-43935336119b)

|Identifikator|FZ-03
|-|-|
|**Zahtjev**| Sustav će omogućiti recenziranje obroka nakon konzumacije.
|**Obrazloženje**| Korisnicima odnosno studentima je važno da mogu izraziti svoje mišljenje o kvaliteti obroka radi poboljšanja usluge menze na način da ocjene okus i količinu hrane te da imaju mogućnost pisanja opcionalnog komentara. Recenziranje je moguće samo onda kad je narudžba potvrđena.
|**Način provjere**| Nakon izvršene narudžbe korisnik odnosno student može dodati recenziju obroka i ocijeniti ga.
|**Prioritet [1-5]**| 2
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![fz-03](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/b5ec9fbf-1f4d-42b3-bcf3-6f96fd07e3da)


|Identifikator|FZ-04
|-|-|
|**Zahtjev**| Sustav će omogućiti praćenje statusa narudžbe.
|**Obrazloženje**| Studentima je važno da mogu pratiti tijek svoje narudžbe zbog informiranosti, a i kako bi se mogli vremenski orijentirati u slučaju da nisu blizu menze.
|**Način provjere**| Korisnik može vidjeti status svoje narudžbe i eventualne promjene iste.
|**Prioritet [1-5]**| 2
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![fz-04](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/0a9dcb31-6c9b-4811-9e55-cbb3bccd15c3)


|Identifikator|FZ-05
|-|-|
|**Zahtjev**| Sustav će omogućiti unos narudžbi na blagajni menze.
|**Obrazloženje**| Zaposlenici će moći unijeti narudžbe na blagajni tako što sa uređajem očitaju kod putem NFC tehnologije. To će rezultirati učinkovitijem upravljanju narudžbama i smanjenju vremena čekanja na blagajni jer neće biti potreban ručni unos.
|**Način provjere**| Zaposlenik može uspješno unijeti i skenirati kod narudžbe.
|**Prioritet [1-5]**| 1
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![fz-05](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/14316ac9-fb96-454f-aa52-67ff477bffc2)


|Identifikator|FZ-06
|-|-|
|**Zahtjev**| Sustav će omogućiti kreiranje a-la-carte narudžbi.
|**Obrazloženje**| A-la-carte narudžbe će omogućiti korisnicima odnosno studentima naručivanje pojedinačnih jela putem aplikacije umjesto naručivanja na blagajni u menzi. Naravno kako bi mogućnost takvog naručivanja funkcionirala mora postojati mogućnost praćenja statusa narudžbe o kojoj je nešto više rečeno u FZ-04.
|**Način provjere**| Studenti će imati opciju a-la-carte narudžbi nakon prijave u sustav.
|**Prioritet [1-5]**| 2
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![FZ-06](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/1fef39d6-8f16-4f10-877d-2489f31dd974)

|Identifikator|FZ-07
|-|-|
|**Zahtjev**| Sustav će omogućiti nagrađivanje studenata bodovima i kuponima
|**Obrazloženje**| Korisnici će imati priliku biti nagrađeni na način da dobivaju određene bodove u slučaju kada su stvorili recenziju za obrok. Bodovi imaju svrhu trošenja na kupone. Kupon se može iskoristiti na blagajni menze uz pomoć NFC tehnologije. 
|**Način provjere**| Vidljivi saldo bodova u aplikaciji koji se promijeni nakon korištenja kupona. 
|**Prioritet [1-5]**| 4
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![fz-07](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/d77acfd5-2028-4869-acdb-6c658a00da39)


|Identifikator|FZ-08
|-|-|
|**Zahtjev**| Sustav će omogućiti izvještavanje statistike zaposlenicima.
|**Obrazloženje**| Zaposlenici će u Menzarici moći vidjeti koja su najpopularnija odnosno najbolje ocijenjena jela, te koja jela stvaraju gužvu kod a-la-carte narudžbi kako bi se takva jela mogla maknuti iz ponude.
|**Način provjere**| Nakon unosa ispravnih korisničkih podataka, zaposlenici odnosno kuhari će moći vidjeti relevantu statistiku o jelima.
|**Prioritet [1-5]**| 3
|**Izvor/Porijeklo**|Dokument Korisnički zahtjevi za sustav za praćenje narudžbi u studentskom restoranu

![fz-08](https://github.com/foivz/pi2024-zadace-mstarcevi213/assets/162261986/6f9a9805-da67-4d8b-b055-66cd2445a360)

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji sustava biti će realizirani svi prioritetni zahtjevi što uključuje:
* FZ-01 - Sustav će omogućiti pregled dostupnih obroka u menzi.
* FZ-02 - Sustav će omogućiti pristup samo registriranim korisnicima.
* FZ-03 - Sustav će omogućiti recenziranje obroka nakon konzumacije.
* FZ-04 - Sustav će omogućiti praćenje statusa narudžbe.
* FZ-05 - Sustav će omogućiti unos narudžbi na blagajni menze.
* FZ-06 - Sustav će omogućiti kreiranje a-la-carte narudžbi.
***
U nadolazećim verzijama planirana je realizacija ostalih zahtjeva:
* FZ-07 - Sustav će omogućiti nagrađivanje studenata bodovima i kuponima.
* FZ-08 - Sustav će omogućiti izvještavanje statistike zaposlenicima.

# 4. NEFUNKCIONALNI ZAHTJEVI
## 4.1. Izgled softvera
* NFZ-1 – Sustav će pratiti korporativan stil grafičkog sučelja
* NFZ-2 - Sustav će koristiti smirujuće boje grafičkog sučelja kao što su plava i zelena

## 4.2 Performanse softvera
* NFZ-3 - Sustav treba imati brz odaziv prilikom obrade narudžbi.
* NFZ-4 - Sustav će biti dostupan 24 sata na dan 365 dana u godini.

## 4.3. Upotrebljivost softvera
* NFZ-5 - Sustav treba biti intuitivan i jednostavan za korištenje.

## 4.4. Sigurnost i privatnost
* NFZ-6 - Sustav će upotrebljavati podatke o studentima u skladu sa odredbama GDPR-a.

## 4.5. Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

# 5. SKICE ZASLONA
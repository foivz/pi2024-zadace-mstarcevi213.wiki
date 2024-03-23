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

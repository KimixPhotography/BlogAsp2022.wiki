# Za sve važi
1. Zabranjena deaktivacija deaktiviranog Entiteta


# Postovi
1. Brisanje - vrši se brisanje i iz vezivnih tabela
2. Deaktivacija - Vrši se samo njegova deaktivacija, ali ne i brisanje iz vezivnih tabela
3. Kreiranje - proveravanje jedinstvenosti, postojanosti id-eva, slika koja se koristi kao slika nekog usera ne može biti korišćena kao slika posta

# Korisnici
1. Brisanje/Deaktivacija - vrši se brisanje/deaktivacija svih njegovih lajkova, komentara i slika
2. Kreiranje - **KROZ FORM BODY** + polje Image koji je fajl (opciono) -> javlja se stat.code 500 zbog mejla, ali klikom na CONTINUE korisnik je uspešno kreiran

# Uloge
1. Brisanje/Deaktivacija - nemoguće brisanje/deaktivacija ako ulogu poseduje neki user

# Tag
1. Brisanje/Deaktivacija - nemoguće brisanje/deaktivacija ako je tag povezan sa nekim postom

# UseCaseLogs
1. dateFrom, dateTo su obavezni parametri, opseg dana je max 30.

# Komentari
## Kreiranje: 
* zabranjeno je komentarisanje posta koji ne postoji od str. usera koji ne postoji.
* zabranjena su 2 komentara iste sadržine za post od strane istog usera (primer: spam komentari)

# Lajkovanje
## Kreiranje: 
* zabranjeno je lajkovanje posta koji ne postoji od str. usera koji ne postoji.
* zabranjena su duplo lajkovanje iste objave 

# Slike
1. Prikazaće se slika i u nizu postova kada neki bude kreiran

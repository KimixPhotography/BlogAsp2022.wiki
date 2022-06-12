# Opšte funkcionalnosti projekta

1. Arhitektura - u skladu sa principima dobre prakse
2. Detaljna serverska validacija svakog endpointa koji menja stanje sistema
3. Paginacija i pretraga endpointa gde postoji mogućnost za veliki broj kolona
4. Swagger specifikacija svakog endpointa sa opisom, statusnim kodovima ili primerom upotrebe
5. Optimalan dizajn baze podataka + code first pristup
6. Autorizacija upotrebom JWT-a
7. Autorizacija na nivou slučaja korišćenja / uloge
8. Slanje e-maila - ne radi zbog Google-a, ali je ispravno iskonfigurisana u skladu sa pokaznim materijalima i vraća ispravnu grešku
9. Ispravno vraćanje statusnih kodova uz HTTP response
10. Audit log + endpoint za pretragu audit log-a na osnovu korisnika, naziva slučaja korišćenja i datuma (opseg datuma od - do koji su obavezni parametri)
11. Upload fajla - slike za više entiteta
12. Ukljucen je i konzolni log

# Funkcionalnosti projekta po kontrolerima
**Paginacija i search su odrađeni za većinu httpget endpointa**
## DataController
1. Popunjavanje baze podataka 
## CategoriesController
1. Dohvatanje svih/pojedinačne kategorije
2. Kreiranje kategorije
3. Deaktivacija kategorije
4. Brisanje kategorije
## CommentsController
1. Dohvatanje svih/pojedinačnog komentara
2. Kreiranje komentara
3. Deaktivacija komentara
4. Brisanje komentara
## ImagesController
1. Dohvatanje svih/pojedinačne slike
2. Upload slike i upis u bazu
3. Deaktivacija slike
4. Brisanje slike
## LikesController
1. Dohvatanje svih/pojedinačog lajka
2. Kreiranje lajka
3. Deaktivacija lajka
4. Brisanje lajka
## PostCategoryController
1. Dohvatanje svih postova sa kategorijama
## PostImagesController
1. Dohvatanje svih postova sa slikama
## PostTagsController
1. Dohvatanje svih postova sa tagovima
## PostsController
1. Dohvatanje svih/pojedinačnog posta
2. Kreiranje posta
3. Deaktivacija posta
4. Brisanje posta
## RolesController
1. Dohvatanje svih/pojedinačne uloge
2. Kreiranje uloge
3. Deaktivacija uloge
4. Brisanje uloge
## TagsController
1. Dohvatanje svih/pojedinačog taga
2. Kreiranje taga
3. Deaktivacija taga
4. Brisanje taga
## TokenController
1. Generisanje tokena za korisnika
## UseCaseLogsController
1. Pretraga svih logova po korisniku, naziva slučaja korišćenja i datuma (opseg datuma od - do *obavezni parametri)
## UsersController
1. Dohvatanje svih/pojedinačog usera
2. Kreiranje usera sa mogućnošću uploada slike koja se direktno upisuje u bazu i uploaduje lokalno
3. Deaktivacija usera
4. Brisanje usera
## UserUseCasesController
1. Updatovanje user use Caseova

# Konfiguracije 
Odrađene su sve potrebne konfiguracije za entitete

# Extension metode
Kreirane su i upotrebljene neke extension metode 

# Validacije
Svaki endpoint koji menja stanje sistema je detaljno validiran sa odgovarajućom ispravnom porukom o grešci
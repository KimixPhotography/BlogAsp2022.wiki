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

# Funkcionalnosti projekta po kontrolerima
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



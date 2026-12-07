# NutriTrack PWA

## Ce include
- Profil local: sex biologic pentru formula Mifflin-St Jeor, vârstă, înălțime, greutate, nivel de activitate și obiectiv.
- Estimare BMR, TDEE și ținte de macronutrienți.
- Jurnal pe date și mese; calcul automat după gramaj.
- Bază inițială de alimente generice; alimente personalizate cu valori de pe etichetă.
- Căutare online Open Food Facts și căutare după cod de bare.
- Istoric greutate, istoric caloric și export/import JSON.
- IndexedDB pentru persistență locală; service worker pentru resursele aplicației offline.
- Manifest și pictograme pentru instalare ca PWA.

## Rulare locală
Necesită un server local sau HTTPS; nu deschide index.html direct prin file://.
Cu Python instalat:
    python -m http.server 8000
Apoi deschide http://localhost:8000 în Chrome.

## Instalare pe Android
1. Publică folderul pe un host HTTPS (de exemplu GitHub Pages, Netlify sau alt hosting static).
2. Deschide URL-ul în Chrome pe Android.
3. Alege meniul Chrome > „Instalează aplicația” sau „Adaugă la ecranul de pornire”.

## Date și confidențialitate
Profilul, mesele, greutatea și produsele introduse manual rămân în IndexedDB în browserul dispozitivului. Nu există server de cont, sincronizare sau backup automat. Exportă periodic backup-ul JSON. Ștergerea datelor site-ului din browser poate șterge și datele aplicației.
Căutarea Open Food Facts trimite termenul căutat sau codul de bare către serviciul extern. Nu trimite profilul ori analizele medicale.

## Limitări și atenționări
- Valorile generice sunt orientative; la produsele ambalate, eticheta produsului are prioritate.
- Open Food Facts este o bază colaborativă; verifică denumirea și valorile rezultate.
- Caloriile pentru alimentele crude și gătite sunt diferite; selectează forma corectă.
- Uleiul este exprimat în ml folosind aproximația 100 ml = 100 g în această versiune; pentru precizie, cântărește-l în grame și folosește un produs personalizat.
- BMR/TDEE sunt estimări, nu măsurători clinice. Factorul de activitate nu trebuie dublat prin adăugarea separată a caloriilor de exercițiu.
- Informațiile medicale sunt doar notițe personale; aplicația nu interpretează analize și nu oferă diagnostic.
- Datele persistă pe același browser/dispozitiv; nu se sincronizează între dispozitive.

## Tehnologie
HTML, CSS, JavaScript fără framework; IndexedDB; Service Worker; Open Food Facts API.

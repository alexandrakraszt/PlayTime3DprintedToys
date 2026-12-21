# PlayTimeToys

Magazin online de jucării, în limba română, adaptat pentru telefon și calculator. Realizat în HTML, CSS și JavaScript, fără framework, compilare sau server propriu. Demo-ul folosește fotografii ale produselor reale, nu randări generate cu AI.

## Testare locală

Deschide `index.html` într-un browser modern sau pornește un server web static local în acest director. Fișierul HTML demonstrativ separat conține toate fotografiile inițiale, stilurile și scripturile și poate fi deschis independent.

## Publicare pe GitHub Pages

1. Creează un repository GitHub (de exemplu, `PlayTimeToys`).
2. Încarcă **conținutul** acestui director în rădăcina repository-ului: `index.html`, `styles.css`, `app.js`, `catalog.js`, directorul `assets/` și fișierul `.nojekyll`.
3. Salvează modificările (commit). În GitHub, deschide **Settings → Pages**, selectează **Deploy from a branch**, ramura principală și directorul **/ (root)**, apoi salvează.
4. După publicare, deschide adresa GitHub Pages afișată în setări. Aplicația folosește căi relative, astfel încât funcționează și la adresa proiectului.

## Actualizarea produselor și a stocului

- Administrarea este ascunsă. Deschide adresa magazinului cu `?admin` (de exemplu `https://alexandrakraszt.github.io/PlayTime3DprintedToys/?admin`) sau apasă de 5 ori rapid pe sigla din subsolul paginii, apoi introdu PIN-ul. La prima accesare setezi PIN-ul (4–12 cifre); îl poți schimba din **Setări magazin și comenzi**. PIN-ul doar ascunde editorul: site-ul public se modifică numai prin contul GitHub.
- Pentru fiecare produs definește părțile colorabile (ex. „Cornet” și „Înghețată”) și bifează culorile permise pentru fiecare parte. O parte cu o singură culoare este fixă. Clientul alege câte o culoare pentru fiecare parte, iar alegerile apar în coș și în comanda trimisă pe e-mail. Paleta (`settings.colors` din `catalog.js`, cu mostrele din `assets/colors/`) se poate completa din **Paleta de culori**.
- Adaugă, editează sau șterge jucării. Completează donația recomandată în RON, categoria, stocul disponibil, termenul de realizare la comandă, descrierea și maximum 12 fotografii. Poți încărca imagini sau indica adrese HTTPS ori căi către imagini din assets.
- Salvează produsul pentru a-l vedea în browser. Stocul disponibil este separat de producția la comandă; se pot comanda și jucării cu stoc zero.
- **Publicare automată:** în administrare, la „Publicare automată pe GitHub”, lipește un token GitHub fine-grained (Repository access: doar PlayTime3DprintedToys; Permissions → Contents: Read and write). Tokenul rămâne doar în browserul respectiv, criptat cu PIN-ul. Apoi fiecare modificare salvată publică automat `catalog.js` și fotografiile noi (în `assets/products/`), iar GitHub Pages actualizează site-ul în 1–2 minute. Pe fiecare dispozitiv conectezi tokenul o singură dată.
- Fără token, apasă **Exportă catalog.js**, înlocuiește fișierul din repository-ul GitHub și salvează modificarea (commit). GitHub Pages va publica noul catalog.
- **Donații, coș și „Îmi place”:** din **Setări magazin și comenzi** poți afișa sau ascunde donațiile recomandate (**Afișează donațiile recomandate**) și poți activa coșul și comenzile (**Activează coșul și comenzile**). Ambele sunt oprite implicit: vizitatorii văd fotografiile, descrierile și culorile, apasă „Îmi place” (fără obligații) și își văd lista în **Preferate**, de unde o pot descărca, copia sau trimite opțional pe e-mail prin FormSubmit.
- Exportă periodic o copie JSON. O poți importa pe alt dispozitiv. Dacă este necesar, apasă **Restaurează catalogul publicat** pentru a elimina modificările locale.

Catalogul conține 13 produse și 29 de fotografii. Cele 26 de fotografii individuale originale sunt păstrate nemodificate. Pentru gogoașa cu flori, singura imagine furnizată conținea trei panouri fotografice; acestea au fost extrase separat. Donațiile recomandate, termenele și stocurile sunt orientative. Verifică descrierile, componentele incluse în fiecare produs, donațiile recomandate și disponibilitatea înainte de lansare. Spațiul de stocare al browserului este limitat. Păstrează copii ale fișierelor exportate. Catalogul extins folosește o cheie de stocare locală nouă pentru a afișa toate produsele. Modificările din vechile demonstrații rămân păstrate separat în browser; exportă o copie pentru a le conserva și integrează manual eventualele modificări în catalogul nou.

## Configurarea comenzilor cu predare personală

1. Deschide **Administrare produse → Setări magazin și comenzi**.
2. Completează instrucțiunile de predare și adresa de e-mail pentru comenzi și/sau numărul WhatsApp cu prefix internațional. Folosește date de contact pe care dorești să le faci publice.
3. Dezactivează modul demonstrativ, salvează setările, apoi exportă și înlocuiește `catalog.js` în repository.
4. Testează trimiterea unei cereri de comandă către propriile date de contact înainte de a distribui magazinul.

Clientul adaugă produse în coș, completează numele și datele de contact, apoi pregătește cererea de comandă și o trimite prin e-mail sau WhatsApp. Jucăriile nu au preț fix: fiecare are o donație recomandată, oferită la predare. Donațiile primite acoperă costul filamentului pentru imprimarea de jucării noi. Nu se colectează adresă de livrare sau date de plată online și nu se percep taxe de curier. Vânzătorul confirmă manual comanda și disponibilitatea. În modul demonstrativ nu este transmis niciun mesaj. Rezumatul cererii poate fi copiat sau descărcat.

## Limitele versiunii statice

GitHub Pages găzduiește fișiere statice. Nu există o bază de date comună pentru comenzi, autentificare securizată pentru administrator, scădere automată a stocului, rezervare automată sau procesare automată a comenzilor. Modificările din editor sunt locale până la publicarea fișierului exportat. Magazinul public citește catalogul publicat. Nu include parole sau credențiale private în repository. Pentru administrare securizată, centralizarea comenzilor și stocuri automate se poate adăuga ulterior un serviciu backend.

Înainte de lansare, completează informațiile reale privind vârsta recomandată, avertismentele pentru piese mici, datele vânzătorului, cerințele de siguranță și politicile pentru clienți. Nu indica certificări sau vârste recomandate neconfirmate.

# ATLAS 3D — Inimă / Capitolul 1

Dosar separat pentru sursele, modelele, rapoartele QA și istoricul de lucru ale modelului cardiac.

## Reguli de control
- Modelul candidat GLB V1.2 rămâne sursa autoritară și se păstrează nemodificat.
- SHA-256: `1421ebb3a45977a8a3310949c630da6569bb53312c403f307f4379ab0de77cb9`.
- Nu se creează V1.3 și nu se aplică modificări geometrice în etapele de diagnostic.
- Nu se inventează suprafețe anatomice; nu se folosesc cap-uri, convex hull sau umpleri artificiale.
- Orice actualizare se adaugă incremental, cu versiune, proveniență, SHA-256 și raport QA.
- GLB/BLEND se păstrează separat de arhiva QA ZIP. Arhiva QA conține imagini, rapoarte, documentație, manifest și inventarul dependențelor/licențelor.

## Stare la 2 decembrie 2026
- Capitolul 1 este în lucru; nu este declarat complet sau validat medical.
- Stage 06P.27: audit read-only pentru clusterele 210, 102, 256, 76 și 161; 40/40 perechi reconciliate prin două metode.
- Stage 07BU: conform raportării din conversația de lucru, 64/64 comparații P1–P3 reconciliate. Raportul și fișierele-sursă aferente trebuie încă transferate și verificate în acest dosar.
- Nicio modificare geometrică nu este autorizată prin acest index.

## Structură
- `models/` — modele GLB/BLEND, fiecare cu manifest și checksum.
- `qa/reports/` — rapoarte Markdown/PDF pe etape.
- `qa/tables/` — CSV/JSON cu măsurători, comparații și dependențe.
- `qa/images/` — perspective, secțiuni, detalii, comparații și diagnostice.
- `provenance/` — proveniență, software, dependențe și licențe.
- `stages/` — index cronologic și decizii pentru fiecare etapă.

## Convenții
Nu suprascrie o versiune validată sau o sursă autoritară. Pentru documente revizuite, păstrează versiunea anterioară și înregistrează schimbarea. Pentru fișiere binare, verifică hash-ul înainte și după transfer.

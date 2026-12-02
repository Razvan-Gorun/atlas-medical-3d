# Inventar — Capitolul 1 (actualizat 02.12.2026)

Acest fișier separă strict trei stări: **identificat în Library**, **copiat în repository** și **verificat prin hash**. Un fișier nu este considerat transferat doar pentru că îi cunoaștem numele sau îl avem în Library.

## Starea repository-ului
- Repository: `Razvan-Gorun/atlas-medical-3d`
- Branch de lucru: `docs/heart-chapter-01`
- Vizibilitate: **Private** (confirmată în setările GitHub la 02.12.2026).
- Fișiere efectiv prezente în folder la momentul inventarului: `README.md`, `INVENTAR_INITIAL.md`.
- Transferul binarelor și al arhivelor QA în GitHub este încă în așteptare. Nu declarăm încă folderul complet.

## Modele GLB identificate

| Rol | Fișier identificat | Detalii cunoscute | Stare GitHub |
|---|---|---|---|
| Sursă autoritară curentă | `ATLAS3D_CAP01_MODEL_COMPLET_CANDIDAT_V1_2_25_OBIECTE.glb` | 10.774.828 bytes; 25 geometrii; SHA-256 `1421ebb3a45977a8a3310949c630da6569bb53312c403f307f4379ab0de77cb9` | Neîncărcat |
| Model anatomic original V4.2 | `ATLAS3D_Capitolul_01_V4_2.glb` | 10.127.824 bytes; SHA-256 `90391ec423544f1b15832fb2e764b776ff2fd8bd2f9c42fefbfcf2667045e307` | Identificat și hash verificat local; neîncărcat |
| Papilari V1.1 separat | `ATLAS3D_CAP01_MUSCHI_PAPILARI_5_OBIECTE_V1_1.glb` | 5 geometrii; SHA-256 `a4715dd0232d97b82241378a0be9627f0d729a69d37c80d8e14c0ddaca64779a` | Neîncărcat |
| Model diagnostic V1.1 | `ATLAS3D_CAP01_MODEL_DIAGNOSTIC_25_OBIECTE_PLUS_52_AUXILIARE_V1_1.glb` | 77 geometrii; SHA-256 `70637fa672f43b0abbf7d3d79caa11ed8fb584a05712148c594bbcdae0ce53c6` | Neîncărcat |
| Trabecule + componente septomarginale V1.2 extrase | `ATLAS3D_CAP01_TRABECULE_VENTRICULARE_SI_SEPTOMARGINALE_V1_2_EXTRASE.glb` | 16 geometrii; SHA-256 `d94ed10d7f77fb21f82c856b45628e469b9033078e21354720d09f9ed1b0c245`; subset extras din candidatul V1.2 | Neîncărcat |
| Papilar septal V1.2 izolat | `ATLAS3D_CAP01_PAPILAR_SEPTAL_CANDIDAT_V1_2.glb` | 1 geometrie; SHA-256 `7df474e3bb554c466dd532de7ad7884623707bcbac44f144bc5e49b4e47ac8a2` | Neîncărcat |

**Regulă critică:** GLB-ul complet candidat V1.2 rămâne sursa autoritară curentă și trebuie păstrat byte-for-byte. Nu îl suprascriem, nu îl redenumim ca versiune nouă și nu generăm V1.3 fără autorizare explicită. GLB-urile istorice și diagnostice se păstrează separat, cu rolul lor clar etichetat.

## Arhive QA identificate

### Etapele 07
- `ATLAS3D_QA_STAGE_07A_BASELINE_25_MESH.zip`
- `ATLAS3D_QA_STAGE_07B_AABB_INTERFETE_25_MESH.zip`
- `ATLAS3D_QA_STAGE_07C_TRIANGLE_PAIR_INTERSECTIONS_25_MESH.zip`
- `ATLAS3D_QA_STAGE_07F_ANATOMICAL_REVIEW_REGISTER_55_INTERFACES.zip`
- `ATLAS3D_QA_STAGE_07AP_P2_FULL_RECONCILIATION_27.zip`

Aceste arhive sunt identificate în Library, dar nu sunt încă transferate în repository. Stage 07BU este raportat în conversație ca având 64/64 comparații reconciliate pentru dependențele P1–P3; arhiva/raportul complet și tabelele aferente nu au fost încă identificate și verificate aici. Nu confundăm Stage 07AP cu Stage 07BU.

### Etapele 06
În Library există numeroase arhive QA pentru etapele 06A–06P, inclusiv baseline-ul posteromedial, localizarea intersecțiilor, coordonatele curbei endocardiale, diagnosticele Clusterelor 2, 25, 35, 55, 183 și 30, inspecția proeminențelor terminale, scanarea interfețelor inter-obiect și auditurile succesive de clustere. Se păstrează arhiva QA pentru fiecare etapă, fără a înlocui istoricul cu duplicate sau versiuni incomplete. Inventarul exhaustiv pe fișier va fi completat la transferul fizic.

### Pachete de transfer și audit mai vechi
Au fost identificate și pachete istorice pentru Capitolul 1, auditul conturului 259 muchii și transferul QA V1.1/V1.2. Acestea trebuie păstrate ca pachete istorice, dar nu substituie arhivele QA individuale ale etapelor recente.

## Fișier BLEND
În verificările de transfer anterioare, `blend_file_found=false`. Nu avem în prezent un fișier Blender `.blend` confirmat. Nu inventăm unul și nu marcăm proiectul Blender ca transferat. Dacă apare un fișier BLEND valid în sursele ulterioare, îl adăugăm separat și îi verificăm hash-ul.

## Structura țintă în repository
```
docs/heart-chapter-01/
  README.md
  INVENTAR_INITIAL.md
  01_MASTER_MODELS/
  02_REFERENCE_MODELS/
  03_QA_STAGES_01_07/
  04_REPORTS/
  05_DATA_CSV_JSON/
  06_VISUAL_DIAGNOSTICS/
  07_PROVENANCE_LICENSES/
  08_MANIFESTS/
```

## Reguli obligatorii
1. Un singur ZIP QA pentru fiecare etapă, cu imagini, rapoarte, date brute, scripturi relevante, proveniență, inventar de dependențe/licențe și manifest SHA-256.
2. GLB/BLEND/PLY se păstrează separat de ZIP-ul QA, cu excepția unui caz experimental justificat și documentat.
3. Nu se modifică GLB V1.2 autoritar în timpul auditurilor.
4. Nu se inventează suprafețe anatomice pentru închiderea volumelor; fără plane caps, convex hull sau substituții similare.
5. Se păstrează toate versiunile originale și experimentale distincte.
6. Fiecare încărcare în GitHub se verifică prin existența fișierului în branch și prin compararea hash-ului când este posibil.
7. Nicio verificare software nu este prezentată drept validare medicală.

## Următorul pas de transfer
Încărcarea binarelor GLB și a arhivelor QA identificate, începând cu GLB-ul autoritar V1.2, apoi modelul original V4.2, modelele de referință și arhivele etapelor 06–07. După fiecare lot se verifică fișierele efectiv prezente și integritatea lor.
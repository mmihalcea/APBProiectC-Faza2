# Proiect C - Aprovizionare si stocuri (faza 2)

Robot clasic UiPath, Cross-platform, expresii C#. Lucreaza doar prin API-ul hub-ului
(`GET`/`POST` HTTP), fara automatizarea interfetei. Vezi "01 Ghid student" si
"05 UiPath - fazele 2 si 3" pentru regulile comune, "04 Proiect C - Aprovizionare si
stocuri" pentru enuntul complet (C-R01..C-R14) si "02 Cereri de modificare - Faza 2"
pentru CR-2 (C-R15).

## Versiunea Studio si pachetele

- UiPath Studio 2026.0 sau mai nou, proiect **Process**, **Cross-platform**, limbaj de
  expresii **C#** (nu se poate schimba dupa creare).
- Pachete: `UiPath.System.Activities` (26.10.0), `UiPath.WebAPI.Activities` (2.5.2).
- Fara `UiPath.UIAutomation.Activities` si fara `UiPath.PDF.Activities` (nu sunt
  necesare pentru Proiect C).

## Cum se ruleaza

Din Studio:

```
python bpa_runner.py --project C --suite public --manual
```

Comanda afiseaza `BASE_URL`; puneti-l ca `Default Value` la `in_BaseUrl` pe `Main.xaml`,
rulati `Main.xaml`, apoi apasati Enter in terminal. **Stergeti valoarea din
`Default Value` inainte de commit.**

Din linia de comanda, cu [uip CLI](https://docs.uipath.com/coding-agents/standalone/latest/user-guide/install-and-set-up)
(`npm install -g @uipath/cli`, apoi `uip login`):

```
python bpa_runner.py --project C --suite public -- uip rpa run --file-path Main.xaml --project-dir "CALEA_PROIECTULUI" --input-arguments "in_BaseUrl={base_url}"
```

Testul de repornire (`--kill-after-writes 5 --invocations 2`), inainte de `--`:

```
--kill-after-writes 5 --invocations 2 --stop-command "uip rpa execution cancel --project-dir 'CALEA_PROIECTULUI'"
```

## Arhitectura proiectului

```
Main.xaml                                  orchestrarea completa a rularii
ProcessItem.xaml                           decizia unui articol: C-R01 -> C-R09
HubRequest.xaml                            un apel HTTP cu politica de reincercare (din sablon)
Rules/
  C_R01_Discontinued.xaml                  C-R01: discontinued -> NO_ACTION
  C_R02_R03_PositionAndReorderPoint.xaml    C-R02: poziția de stoc; C-R03: punctul de reaprovizionare
  C_R04_R05_R06_R07_SelectOffer.xaml        C-R04: cantitate; C-R05: eligibilitate; C-R06: pret/cost; C-R07: alegere
  C_R08_R09_PriceAndBudget.xaml             C-R08: scumpire; C-R09: buget
  C_R10_R12_BuildAndCreateOrders.xaml       C-R10: construieste si creeaza comanda unui furnizor; C-R12: esec 500x3
  C_R13_RecordDecision.xaml                 C-R13: POST /replenishment-decisions
  C_R14_SendNotification.xaml               C-R14: POST /notifications (po_created / replenishment_review / stockout_risk)
  C_R15_OrderValueReview.xaml                CR-2: C-R15, limita de valoare pe comanda
```

### Fluxul din `Main.xaml`

1. `GET /context` (`run_id`, `business_date`), `GET /config` (parametrii regulilor).
2. `GET /items`, `/stock`, `/demand`, `/suppliers`, `/cost-centers`, `/fx-rates`,
   `/purchase-orders`.
3. Ordinea canonica: criticitate `A`, `B`, `C`, apoi `sku` crescator (text).
4. **Bucla 1** (`ProcessItem.xaml` per articol, in ordinea canonica): decide C-R01..C-R09.
   `ProcessItem` citeste `GET /offers?sku=` doar daca articolul nu a fost deja oprit de
   C-R01/C-R03. Rezultatul `ORDER_CREATED` e **tentativ** (`out_IsOrderCandidate`): bugetul
   (`spentByCostCenter`) se actualizeaza imediat (secvential, in ordinea canonica, cum cere
   C-R09), iar liniile candidate se adauga la `linesBySupplier[supplier_id]`. Nu se scrie
   nimic inca pe hub.
5. **Bucla 2** (pe furnizorii cu linii candidate): mai intai se calculeaza valoarea comenzii
   (suma `total_cost_ron` a liniilor ei) si se verifica CR-2/C-R15 (`max_order_value_ron`
   din `GET /config`). Daca valoarea trece strict peste limita, comanda nu se trimite deloc
   (nu se apeleaza `POST /purchase-orders`); altfel, `C_R10_R12_BuildAndCreateOrders.xaml`
   construieste si trimite `POST /purchase-orders` (liniile sortate dupa `sku`, cheia
   `{supplier_id}:po`). Daca toate cele 3 incercari au dat 500 (C-R12): furnizorul nu
   primeste `po_created`. Altfel: `po_created` o singura data per comanda.
6. **Bucla 3** (pe articole, in ordinea canonica): rezultatul final — `MANUAL_REVIEW` /
   `ORDER_VALUE_REVIEW` daca CR-2/C-R15 a retinut comanda furnizorului; altfel
   `ORDER_CREATED` daca furnizorul a creat comanda, `MANUAL_REVIEW`/`PO_CREATION_FAILED`
   daca C-R12 a picat; altfel rezultatul deja stabilit de `ProcessItem` (`NO_ACTION`,
   `MANUAL_REVIEW`/`NO_ELIGIBLE_SUPPLIER`, `PRICE_INCREASE_REVIEW` si/sau
   `BUDGET_EXCEEDED`). Inregistreaza decizia (C-R13) si, pentru `MANUAL_REVIEW` final,
   trimite notificarile de revizuire (C-R14: `replenishment_review` catre
   `PROCUREMENT_MANAGER`; `stockout_risk` catre `WAREHOUSE_MANAGER` doar pentru
   criticitate `A`).
7. `POST /report` cu cheia `report`, o intrare per articol in ordinea din `GET /items`.

### Unde sta fiecare regula

| Regula | Workflow |
|---|---|
| C-R01 | `Rules/C_R01_Discontinued.xaml` |
| C-R02, C-R11 (incoming exclude rularea curenta) | `Rules/C_R02_R03_PositionAndReorderPoint.xaml` |
| C-R03 | `Rules/C_R02_R03_PositionAndReorderPoint.xaml` |
| C-R04 | `Rules/C_R04_R05_R06_R07_SelectOffer.xaml` |
| C-R05 | `Rules/C_R04_R05_R06_R07_SelectOffer.xaml` |
| C-R06 | `Rules/C_R04_R05_R06_R07_SelectOffer.xaml` |
| C-R07 | `Rules/C_R04_R05_R06_R07_SelectOffer.xaml` |
| C-R08 | `Rules/C_R08_R09_PriceAndBudget.xaml` |
| C-R09 | `Rules/C_R08_R09_PriceAndBudget.xaml` (verificare) + `Main.xaml` (`spentByCostCenter`, actualizat secvential) |
| C-R10 | `Rules/C_R10_R12_BuildAndCreateOrders.xaml` + `Main.xaml` (agregarea liniilor per furnizor) |
| C-R12 | `Rules/C_R10_R12_BuildAndCreateOrders.xaml` |
| C-R13 | `Rules/C_R13_RecordDecision.xaml` |
| C-R14 | `Rules/C_R14_SendNotification.xaml` + `Main.xaml` (declansarea per eveniment) |
| CR-2 (C-R15) | `Rules/C_R15_OrderValueReview.xaml` + `Main.xaml` (calculul valorii comenzii, inainte de C-R10/C-R12) |
| Politica de reincercare | `HubRequest.xaml` (nemodificat fata de sablon) |

Nu exista niciun `Invoke Code`, coded workflow sau alt cod in afara workflow-urilor UiPath:
0 linii.

## Ipoteze si decizii de implementare

- **C-R12 vs. esec ambiguu.** Enuntul spune ca C-R12 e *doar* "500 la toate cele 3
  incercari". `HubRequest.xaml` a fost extins cu `out_StatusHistory` (istoricul
  statusurilor incercate, separate prin virgula) pentru ca `C_R10_R12_BuildAndCreateOrders`
  sa poata verifica exact asta, excluzand asteptarile 429 (care nu consuma o incercare,
  conform politicii). Un amestec ca `503,500,500` sau orice alt rezultat al politicii de
  reincercare (inclusiv un 422 de validare, semn de bug in C-R04/C-R05) e tratat ca eroare
  fatala (robotul se opreste cu cod diferit de 0), nu ca rezultat de business, pentru ca
  raspunsul se poate sa fi fost pierdut si comanda sa existe deja.
- **Ordinea scrierilor.** Comenzile (C-R10/C-R12) se creeaza inaintea deciziilor (C-R13),
  asa cum cere enuntul (decizia `ORDER_CREATED` are nevoie de `po_number`). Notificarile
  (C-R14) se trimit abia dupa ce rezultatul final al articolului e cunoscut.
- **Bugetul (C-R09).** `spentByCostCenter` porneste la 0 la fiecare pornire si se
  actualizeaza secvential, in ordinea canonica, in timpul primei bucle (nu se asteapta
  crearea comenzii): un articol `MANUAL_REVIEW` nu consuma buget, asa cum cere enuntul.
- **Repornire.** Toate scrierile (`/purchase-orders`, `/replenishment-decisions`,
  `/notifications`, `/report`) folosesc cheile de idempotenta fixe din enunt
  (`{supplier_id}:po`, `{sku}:decision`, `{po_number}:po_created`,
  `{sku}:replenishment_review`, `{sku}:stockout_risk`, `report`). Automatizarea nu tine
  nimic persistent local: la o repornire reciteste tot de la hub si decide din nou toate
  articolele; hub-ul raspunde cu replay pentru cheile deja folosite.
- **Notificare imposibil de trimis.** Daca `POST /notifications` esueaza (500 x3 sau alt
  rezultat al politicii), notificarea e sarita si logata, robotul continua — enuntul spune
  explicit ca notarea nu o mai asteapta.

## CR-2: limita de valoare pe comanda (C-R15)

Cererea de modificare "02 Cereri de modificare - Faza 2" adauga, pentru Proiectul C,
regula **C-R15, ORDER_VALUE_REVIEW** (clasa `MANUAL_REVIEW`): auditul cere aprobarea
directorului pentru orice comanda peste `max_order_value_ron` (sir zecimal din
`GET /config`; cheie lipsa sau `null` = fara limita, deci fara nicio schimbare de
comportament).

- Se decid articolele ca inainte (C-R01..C-R09), apoi se grupeaza pe furnizor articolele
  `ORDER_CREATED` (C-R10), exact ca pana acum.
- Pentru fiecare furnizor, **inainte** de `POST /purchase-orders`, `Main.xaml` calculeaza
  valoarea comenzii ca suma `total_cost_ron` (deja rotunjite, in RON) a liniilor ei si o
  verifica prin `Rules/C_R15_OrderValueReview.xaml` (comparatie stricta: `valoare > limita`;
  egalul lasa comanda sa se creeze).
- Daca valoarea trece strict peste limita: comanda **nu se trimite deloc**
  (`POST /purchase-orders` nu se apeleaza), furnizorul nu primeste `po_created`, iar fiecare
  articol al ei devine `MANUAL_REVIEW` cu **doar** codul `ORDER_VALUE_REVIEW` (decizia
  pastreaza campurile ofertei alese, cu `po_number` null).
- `spent` nu se modifica: banii articolelor retinute raman consumati din buget (ca si cand
  comanda ar fi fost trimisa), exact cum cere enuntul ("Banii raman in spent"), pentru ca
  bugetul a fost deja actualizat in prima bucla, la momentul deciziei `ORDER_CREATED`
  tentative, inainte de a se afla ca comanda va fi retinuta.
- O comanda retinuta de C-R15 nu e `PO_CREATION_FAILED` (nu s-a facut niciun apel HTTP), nici
  dupa o repornire: la o repornire, `max_order_value_ron` si valoarea comenzii se recalculeaza
  identic din datele de pe hub, deci decizia e determinista si nu necesita nicio stare locala.
- Notificarile raman cele standard pentru `MANUAL_REVIEW` final (`replenishment_review` catre
  `PROCUREMENT_MANAGER`, plus `stockout_risk` catre `WAREHOUSE_MANAGER` la criticitate `A`);
  nu exista o notificare separata pentru C-R15.
- **Testare**: `python bpa_runner.py --project C --suite change-request --change-request CR-2`
  (din `Instrumente/Instrumente`), cu solutia dupa `--` sau cu `--manual`.

## Logul unei rulari publice

A se adauga in repository (`log-public.txt` sau similar) logul complet al unei rulari
`--suite public`, cu `run_id`-ul afisat de runner.

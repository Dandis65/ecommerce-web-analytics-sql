# E-Commerce Performance Case Study: Kde unikají tržby a jak postavit kampaně (Fuzzy Factory)

> **O projektu:** Případová studie na veřejném datasetu e-commerce obchodu *Fuzzy Factory*. Ukazuje, jak propojuji **data v SQL, Power BI, UX webu, Google Ads, Meta Ads, kreativní koncepty (AI vs. grafik) a obchodní uvažování** – místo izolované správy kliků v jedné platformě.

> **Limity dat, se kterými je potřeba počítat hned na úvod:**
> - **Chybí náklady na reklamu (ad spend):** Z datasetu nevím útratu za jednotlivé kampaně, takže nedokážu spočítat ziskovostní metriky jako **PNO** ani **POAS**. Pracuji proto s konverzním poměrem, tržbou a hrubým ziskem na návštěvu.
> - **Historicky vysoká konverze (6,83 %):** Jde o starší, výukový dataset. Cílem tedy není uměle hnát celkové `%` nahoru, ale opravovat největší úniky v trychtýři a zvedat zisk na návštěvu.
> - **Průměr za celý e-shop vs. konkrétní produkt:** Hodnota `45,17 %` u kroku *Detail produktu ➔ Košík* je průměr za všechny 4 produkty dohromady, ne izolovaně za *Mr. Fuzzy*. Před ostrým testem je nutné vytáhnout výchozí číslo pro konkrétní SKU z `vw_product_yearly_performance`.
> - **Jak je spočítaný trychtýř:** Podmínka `MAX(CASE WHEN ...)` v SQL měří výskyt stránky během návštěvy, nikoli přísné pořadí kroků ani přímé přistání z reklamy mimo `/products`. Krok `/cart` značí zobrazení košíku, ne samostatnou událost vložení položky.
---

## Shrnutí pro klienta (co se děje a co dělat první)

Než nalijeme další peníze do reklam, musíme zastavit únik na webu. Přes **93 % návštěvníků** odejde bez nákupu a dva největší propady leží přímo na **detailu produktu → košík (-54,83 %)** a v **platební bráně → dokončení (-37,93 %)**.

Druhé zásadní zjištění přinesl rozpad podle kampaní a zařízení: **PC návštěvnost konvertuje napříč kanály zhruba 2,5× až 4× lépe než mobil** (přičemž právě nebrandová reklama na Googlu přivádí obrovský objem návštěv na obou zařízeních).

**Hlavní závěr:** Samotné přepsání reklam nebo navýšení rozpočtu problém nevyřeší. Reklama dokáže přivést návštěvníky s přesnějším očekáváním a zachytit nerozhodnuté uživatele zpět přes remarketing a e-mailing, ale hlavní rezerva v tržbách leží na detailu produktu, v pokladně a v mobilním zážitku.

**Doporučené pořadí kroků:**
1. Prověřit a otestovat detail produktu a zjednodušenou pokladnu (`/billing-2`).
2. Rozpadnout celý nákupní trychtýř zvlášť pro **PC a mobil**, abychom zjistili přesné místo mobilního propadu dřív, než začneme krátit rozpočty.
3. Spustit maržově řízený pilot **Google Ads (Search) + Meta Ads (remarketing)** zaměřený na konkrétní úzká hrdla a sběr e-mailů – vyhodnocovaný podle skutečných objednávek a hrubého zisku.

---

## Přehled výkonu a nová zjištění (Power BI & SQL)

<img width="1315" height="727" alt="image" src="https://github.com/user-attachments/assets/52a461af-6d5e-447e-9f0a-74347d24bb5b" />


**Základní obchodní čísla a ekonomika jedné návštěvy:**
- **Návštěvy:** 472 871 *(473K)*
- **Objednávky:** 32 313 *(32K)*
- **Tržby:** cca $1,94M *(průměrná objednávka AOV cca $60)*
- **Hrubý zisk:** cca $1,22M *(hrubá marže cca 63 %, průměrný hrubý zisk na objednávku cca $38)*
- **Celková konverze webu:** 6,83 %
- **Tržba na návštěvu:** cca $4,10
- **Hrubý zisk na návštěvu:** cca $2,58 *(teoretický bod zvratu odpovídá PNO cca 63 %, resp. ROAS cca 1,6 – před započtením dalších provozních nákladů)*



### 1. Kde odpadávají návštěvníci (Konverzní trychtýř)

- **Kritický bod 1 (Detail produktu ➔ Košík):** Ze 210 214 relací na detailu produktu přejde do košíku pouze **45,17 %** (**-54,83 %** ztráta).
- **Kritický bod 2 (Platební brána ➔ Dokončení):** Z 52 058 relací na platební bráně transakci nedokončí **37,93 %** uživatelů. Tento propad přímo motivuje A/B test zjednodušené pokladny (`/billing-2`).

| Krok trychtýře | Počet relací | Mezikroková průchodnost | Ztráta (Drop-off) |
| :--- | :--- | :--- | :--- |
| **1. Vstup na web** | 472 871 | — | — |
| **2. Katalog produktů** (`/products`) | 261 231 | 55,24 % | -44,76 % |
| **3. Detail plyšáka** (všechny 4 produkty) | 210 214 | 80,47 % | -19,53 % |
| **4. Vložení do košíku** (`/cart`) | 94 953 | **45,17 %** *(Kritický bod 1)* | **-54,83 %** |
| **5. Způsob dopravy** (`/shipping`) | 64 484 | 67,91 % | -32,09 % |
| **6. Platební brána** (`/billing` & `/billing-2`) | 52 058 | 80,73 % | -19,27 % |
| **7. Dokončený nákup** (`/thank-you-for-your-order`) | 32 313 | **62,07 %** *(Kritický bod 2)* | **-37,93 %** |
| **Celková konverze webu (End-to-End)** | **32 313** | **6,83 %** | — |

### 2. Výkon podle zdroje, kampaně a zařízení (konverze + hodnota návštěvy)

<img width="1313" height="745" alt="image" src="https://github.com/user-attachments/assets/cf83d3e6-a10a-4007-ad91-5eecdc77105f" />

Rozpad podle `utm_campaign` (`brand` vs. `nonbrand`, `pilot` vs. `desktop_targeted`) a `device_type` ukazuje rozdíly v konverzi i přesnou tržbu a hrubý zisk na jednu návštěvu:

| Zdroj (`utm_source`) | Kampaň (`utm_campaign`) | Návštěvy (PC / Mobil) | CVR PC | CVR Mobil | Tržba za návštěvu (PC / Mobil) | Hrubý zisk za návštěvu (PC / Mobil) | Hlavní poznatek |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Google Ads** (`gsearch`) | `brand` (Brandová) | 19 922 / 13 407 | **10,5 %** | **3,1 %** | $6,36 / $1,86 | **$4,01 / $1,17** | Nejvyšší výkon na PC, ale řádově menší objem než nebrand. |
| **Google Ads** (`gsearch`) | `nonbrand` (Nebrandová) | 195 155 / 87 551 | **8,2 %** | **3,2 %** | $4,90 / $1,92 | **$3,07 / $1,21** | Hlavní tahoun návštěvnosti – klíčový prostor pro zlepšení mobilu. |
| **Bing Ads** (`bsearch`) | `brand` (Brandová) | 6 867 / 1 047 | **9,9 %** | **2,3 %** | $6,06 / $1,40 | **$3,81 / $0,87** | Silná efektivita na PC, ale malý celkový objem. |
| **Bing Ads** (`bsearch`) | `nonbrand` (Nebrandová) | 47 395 / 7 514 | **7,6 %** | **3,1 %** | $4,46 / $1,88 | **$2,80 / $1,18** | Stabilní sekundární akviziční kanál na PC. |
| **Organic / Direct** | `none` (Bez kampaně) | 51 576 / 31 752 | **9,9 %** | **3,2 %** | $6,01 / $1,93 | **$3,78 / $1,21** | Silná neplacená poptávka na PC; na mobilu klesá na úroveň placeného vyhledávání. |
| **Social** (`socialbook`) | `desktop_targeted` | 5 590 / — | **5,2 %** | — | $3,31 / — | **$2,10 / —** | Cíleno jen na PC – výrazně lepší než raný pilot. |
| **Social** (`socialbook`) | `pilot` (Pilotní) | 522 / 4 573 | **3,3 %** | **0,8 %** | $2,22 / $0,57 | **$1,42 / $0,36** | Úvodní test kanálu; nelze jej průměrovat s optimalizovanou kampaní. |

> **Co z toho plyne pro praxi:**
> - **Brand vs. nebrand nelze míchat:** Brandová kampaň sklízí lidi, kteří už obchod znají a hledají název značky (`10,5 %` PC vs. nebrand `8,2 %`). Nebrand cílí na obecné dotazy typu *„plyšový medvěd“* nebo *„valentýnský dárek“* (v ostrém účtu je nutné vlastní brand vyloučit přes *negative keywords*, aby se kampaně nemíchaly).
> - **Objem rozhoduje víc než samotná procenta:** `Bing Brandová` (`$3,81` zisku na návštěvu na PC) vypadá líp než `Google Nebrandová` (`$3,07`), přesto hlavní část tržeb táhne Google Nebrandová díky nesrovnatelně větší návštěvnosti.
> - **Meta Ads (`socialbook`) zatím nejde ani odepsat, ani chválit:** Oddělením `pilot` od `desktop_targeted` jsme se vyhnuli nespravedlivému průměru. Bez ceny za proklik / zobrazení (CPC, CPM) pořád nevíme, jestli reklama vydělává – i levný mobilní klik při `$0,36` zisku na návštěvu může teoreticky fungovat, zatímco drahý prodělává.
> - **Propad mobilu je varovný signál:** U běžných současných e-shopů mívá mobil často srovnatelnou konverzi s PC. Takhle velký rozdíl (`$2,80–$4,01` PC vs. `$0,87–$1,21` mobil u search/organic) proto spíš ukazuje na tření v mobilním zážitku než na to, že by „lidé na telefonu nekupovali“.
---

## Prioritní doporučení (web, e-mailing a analytika)

Protože z dat nevidím reálnou vizuální podobu webu ani výši dopravy a cenovou hladinu konkurence, beru tyto kroky jako **hypotézy seřazené podle očekávaného obchodního dopadu**:

1. **Oprava konverze Detail produktu ➔ Košík (-54,83 %)**
   - Nad ohybem stránky (zvlášť na mobilu) jasně zobrazit cenu i cenu dopravy, termín odeslání, podmínky vrácení, reálné recenze a fotky produktu v lidské ruce kvůli měřítku velikosti.
2. **Snížení drop-offu v pokladně (`/billing-2`, -37,93 %) a opuštěný košík**
   - A/B test zjednodušené pokladny bez zbytečných polí s rychlými platbami (Apple Pay / Google Pay).
   - Navázat automatizovaný e-mail a remarketing pro uživatele, kteří nechali zboží v košíku.
3. **Záchrana odcházejících návštěvníků (Exit-Intent & e-mailing)**
   - Protože přes 93 % návštěv skončí bez nákupu, nasadil bych při odchodu z webu jednoduchý *exit-intent* pop-up se snahou získat alespoň **e-mailovou adresu** a otestoval bych dvě varianty (A/B test: *připomínka vybraného plyšáka na e-mail* vs. *sleva 10 % na první objednávku*). Cílem je proměnit jednorázový proklik v kontakt pro e-mailingový remarketing a vyhodnotit nejen míru přihlášení, ale i navazující objednávky a marži.
4. **Rozpad trychtýře na PC vs. mobil před zásahem do rozpočtů**
   - Nejdřív zjistit, *ve kterém konkrétním kroku* mobilní návštěvníci odpadávají (pomalé načítání detailu produktu, nepřehledný formulář, platba) a kolik nákupů mobil pomáhá nastartovat – až pak sahat na rozpočty.
5. **Řízení rozpočtu podle zisku, ne podle objemu kliků**
   - Alokovat rozpočet podle kombinace kanál × kampaň × zařízení × produkt s nejvyšší hrubou marží po odečtení vratek (`vw_channel_performance`, `vw_product_yearly_performance`), nikoli podle ceny za proklik nebo surových tržeb.
6. **Oprava mobilního webu a UX (zlepšení průchodnosti na telefonu)**
   - Protože mobil má zhruba 2,5× až 4× nižší konverzi než PC (a jen na `Google Nebrandová` přivede 87 551 návštěv), po odhalení přesného místa propadu zjednodušit mobilní zážitek: zrychlit načítání stránek, udržet tlačítko *Přidat do košíku*, cenu i dopravu pohodlně dosažitelné palcem hned po otevření, omezit zbytečná pole ve formulářích a nasadit rychlé platby (Apple Pay / Google Pay).


---

## Návrh pilotní cross-channel kampaně (Google Ads + Meta Ads)

Namísto plošného navýšení rozpočtu bych spustil propojený **30denní pilot** na nejziskovější produkt potvrzený z `vw_product_yearly_performance` (pracovně *The Original Mr. Fuzzy*):

- **Role kanálů:**
  - **Google Ads (Search):** zachytí aktivní poptávku, nastaví přesné očekávání už před proklikem a přivede návštěvníka přímo na detail produktu (ne na homepage).
  - **Meta Ads (Remarketing):** zachytí část z těch 54,83 % uživatelů, kteří si detail produktu prohlédli, ale nevložili do košíku – vizuálně rozbije hlavní nákupní námitku (kvalita vs. cena, termín doručení) a sjednotí vnímání značky.
- **Hlavní metriky úspěchu:**
  - *Primární KPI:* produktově izolované `detail_to_cart_pct` (cíl +4–5 p. b. oproti vlastní baseline daného SKU), počet objednávek a celkový hrubý zisk po vratkách *(kdybychom v ostrém účtu znali i útratu za reklamu, dopočítali bychom rovnou **POAS** a hrubou marži na klik)*.
  - *Kvalita a diagnostika reklamy:* **CTR** (ukazuje, jestli reklama a kreativa sedí dotazu a publiku), získané e-maily z exit-intentu (cíl např. 3–5 % odcházejících návštěv) a asistované konverze mezi zařízeními.

> **Poznámka k modelovým tvrzením v textech:** Ve veřejném datasetu *Fuzzy Factory* nejsou uvedeny reálné podmínky dopravy ani lhůty vrácení. V ukázkách pracuji s modelovou nabídkou (*doručení do 2 dnů, vrácení zdarma do 30 dnů, vánoční výměna do 31. 1.*). U reálného klienta by všechny sliby musely být před spuštěním ověřené přímo na detailu produktu.

---

### 1. Google Ads (Search) – ukázka textových reklam

Do samotné reklamy v Google Ads patří pouze zobrazovaná cesta (max. 15 znaků na pole), nadpisy (max. 30 znaků každý) a popisy (max. 90 znaků každý). U všech tří variant míříme přímo na `/the-original-mr-fuzzy`. Do rotace se navíc vyplatí doplnit rozšíření o cenu (předfiltr proti nerelevantním klikům) a fotku produktu bez textu (Image Assets).

**1. Obecná varianta (celoroční – jistota kvality a nákup bez rizika):**
> `Sponzorováno · www.fuzzyfactory.cz/plysak/mr-fuzzy`  
> **Hledáte plyšáka, co vydrží? | Originální Mr. Fuzzy skladem | Vyzkoušejte ho 30 dní doma**  
> Kupujete plyšáka naslepo? Mr. Fuzzy drží tvar i hebkost roky, ne jen první týden. Zítra odesíláme, do 2 dnů doma. Nesedne? Vrátíte zdarma do 30 dnů. Vyzkoušejte ho.

*Insight & test: Nahrazuje defenzivní „nepouští chlupy“ pozitivní odolností a snižuje riziko přes 30denní vrácení zdarma. Testujeme proti popisu parametrů přes `detail_to_cart_pct` a hrubou marži na klik.*

**2. Vánoční varianta (stres z dárků a termín doručení):**
> `Sponzorováno · www.fuzzyfactory.cz/vanocni-darek/mr-fuzzy`  
> **Chybí vám dárek pod stromeček? | Mr. Fuzzy do 2 dnů u vás | Vyřešte dárek ještě dnes**  
> Davy v obchodě nechte ostatním. Hebký Mr. Fuzzy drží tvar roky a přijde vám už do 2 dnů. Netrefíte se? Výměna zdarma až do 31. 1. Skladem: odškrtněte si dárek během chvilky.

*Insight & test: Konkrétní datum výměny (31. 1.) a scénář bez davů řeší vánoční stres i obavu z nevhodného dárku. Držet jen do reálné uzávěrky dopravce a souběžně hlídat lednovou vratkovost.*

**3. Valentýnská varianta (kontrast proti klišé):**
> `Sponzorováno · www.fuzzyfactory.cz/valentyn/mr-fuzzy`  
> **Lepší než vadnoucí růže | Valentýnský Mr. Fuzzy skladem | Doma do Valentýna bez stresu**  
> Kytka za tři dny zvadne a čokoláda zmizí. Mr. Fuzzy zůstane na polštáři i příští rok. Zítra odesíláme, do 14. 2. je doma. Vrácení zdarma 30 dnů – vyřešte Valentýn dnes.

*Insight & test: Kontrast oproti krátkodobým dárkům (kytka, čokoláda) dělá z plyšáka obhajitelný dárek i pro dospělý pár. Slib „do 14. 2.“ vypnout po uzávěrce přepravce.*

---

### 2. Meta Ads (Remarketing) – jednotný vizuální koncept a AI varianty

**Proč právě tato kampaň:** Search neumí uživatele oslovit podruhé, když z detailu produktu odejde bez přidání do košíku. Meta Ads tuto mezeru zaplní vizuálním důkazem kvality, měřítkem velikosti a rozpoznatelnou značkou ve feedu.

- **Cílení:** Návštěvníci detailu produktu (posledních 7–14 dní) bez návštěvy košíku a bez nákupu (vyloučení kupujících).
- **Zákaznický insight:** *„Líbil se mi, ale nechci riskovat, že přijde řídká napodobenina, nebo že jako dárek vyhořím.“*

**Ukázka textů ke kreativám (AIDA v obecné variantě):**
> Pořád váháš, jestli Mr. Fuzzy vypadá naživo stejně dobře jako na fotce? *(Attention)*
>
> Známe ten pocit – prohlížíš plyšáka, říkáš si „ten by udělal radost“, ale nechce se ti riskovat, že z balíku vytáhneš řídkou hračku, která za měsíc slehne. *(Interest)*
>
> Mr. Fuzzy drží tvar i hebkost roky. Skladem ho odešleme hned zítra a do 2 dnů ho máš doma. A když se doma přece jen netrefíš, do 30 dnů ho bez otázek vrátíš zdarma. *(Desire)*
>
> **Podívej se na detaily a vyzkoušej ho 30 dní doma bez rizika.** *(Action)*

| 1. Obecná varianta | 2. Vánoční varianta | 3. Valentýnská varianta |
| :---: | :---: | :---: |
| ![Obecná Meta Ads – Žádné zklamání po rozbalení](https://github.com/user-attachments/assets/cd9c4498-4541-4f77-b1e1-b58f71a47237) | ![Vánoční Meta Ads – Chybí dárek pod stromeček?](https://github.com/user-attachments/assets/78f0942c-e088-4a09-98d9-0b761ee8fd44) | ![Valentýnská Meta Ads – Lepší než vadnoucí růže](https://github.com/user-attachments/assets/6cdde966-2df4-47d1-84c3-ce9b1c924878) |
| *„Žádné zklamání po rozbalení“* – plyšák v rukou ukazuje skutečnou velikost a hustotu materiálu. | *„Chybí dárek pod stromeček?“* – modrá mašle sjednocuje produkt i zabalené dárky. | *„Lepší než vadnoucí růže“* – ostrý Mr. Fuzzy v popředí vs. rozostřená kytice vadnoucích růží v pozadí. |

---

## Jak vyhodnocovat a kdy změnit směr

- **Roste CTR, ale `detail_to_cart_pct` stojí na místě:** problém většinou není v reklamě – prověřujeme cenu, dopravu, důvěryhodnost detailu produktu nebo chybu na mobilu.
- **Roste počet objednávek, ale klesá hrubý zisk po vratkách:** okamžitě kontrolujeme marži produktů, dopad slev z exit-intentu a podíl vratek u sezónních kampaní.
- **Vyhraje varianta s nižším CTR, ale vyšším POAS / marží na klik:** necháváme ji – levný klik bez reálného nákupního záměru nechceme.
- **Další analytický krok:** doplnit SQL pohled `vw_funnel_by_device` (celý trychtýř zvlášť pro PC a mobil) a sledovat výsledky průběžně podle `utm_campaign` a `utm_content`.

---

## Technické a datové zázemí (SQL & Power BI)

Analytická vrstva je postavená v **MySQL** (CTEs, okenní funkce `ROW_NUMBER()`, podmíněná agregace `MAX(CASE WHEN...)`, DDL/DML operace, explicitní `FOREIGN KEY`, analytická Views) nad veřejným datasetem [Maven Analytics – Toy Store E-Commerce Database](https://mavenanalytics.io/data-playground/toy-store-e-commerce-database) a napojená do **Power BI**.

**Struktura repozitáře:**
- `01_data_cleaning.sql` – profilování dat, ošetření `NULL` a prázdných řetězců, validace finančních rozsahů (`MIN`/`MAX`, detekce neplatných nekladných hodnot `refund_amount_usd <= 0`), deduplikace přes `ROW_NUMBER()` a nastavení `FOREIGN KEY`.
- `02_analytical_views.sql` – produkční pohledy:
  - `vw_channel_performance` (návštěvnost, konverze, tržby a zisk podle zdroje, kampaně a zařízení),
  - `vw_landing_page_bounce_rates` (Bounce Rate vstupních stránek),
  - `vw_conversion_funnel` (průchodnost a drop-off napříč webem),
  - `vw_product_yearly_performance` (tržby, COGS, hrubá marže a meziroční žebříček ziskovosti),
  - `vw_cross_sell_performance` (úspěšnost doplňkového zboží v košíku).
- `README.md` – tato případová studie a dokumentace.

**Práce s `NULL` v UTM parametrech:**
V čisté zdrojové tabulce zůstává původní `NULL` beze změny. Až v analytických pohledech pro Power BI se nahrazuje pomocí `CASE` / `COALESCE` tak, aby se nesměšoval organic s chybou měření:
- chybějící `utm_source` → `'direct'` (když je prázdný i `http_referer`) nebo `'organic_or_referral'`,
- chybějící `utm_campaign` / `utm_content` → `'none'` u neplacené návštěvnosti, `'not_set'` u placeného zdroje.

<details>
<summary><strong>Zobrazit SQL dotaz pro výpočet konverzního trychtýře</strong></summary>

```sql
WITH page_visits_flags AS (
    SELECT 
        website_session_id,
        MAX(CASE WHEN pageview_url = '/products' THEN 1 ELSE 0 END) AS saw_products,
        MAX(CASE WHEN pageview_url IN (
            '/the-original-mr-fuzzy',
            '/the-forever-love-bear',
            '/the-birthday-sugar-panda',
            '/the-hudson-river-mini-bear'
        ) THEN 1 ELSE 0 END) AS saw_product_detail,
        MAX(CASE WHEN pageview_url = '/cart' THEN 1 ELSE 0 END)     AS saw_cart,
        MAX(CASE WHEN pageview_url = '/shipping' THEN 1 ELSE 0 END) AS saw_shipping,
        MAX(CASE WHEN pageview_url IN ('/billing', '/billing-2') THEN 1 ELSE 0 END) AS saw_billing,
        MAX(CASE WHEN pageview_url = '/thank-you-for-your-order' THEN 1 ELSE 0 END) AS saw_thank_you
    FROM website_pageviews
    GROUP BY website_session_id
),
funnel_aggregates AS (
    SELECT 
        COUNT(website_session_id) AS total_sessions,
        SUM(saw_products)         AS step_products,
        SUM(saw_product_detail)   AS step_product_detail,
        SUM(saw_cart)             AS step_cart,
        SUM(saw_shipping)         AS step_shipping,
        SUM(saw_billing)          AS step_billing,
        SUM(saw_thank_you)        AS step_thank_you
    FROM page_visits_flags
)
SELECT 
    total_sessions,
    step_products,
    ROUND(100.0 * step_products / total_sessions, 2)          AS session_to_products_pct,
    step_product_detail,
    ROUND(100.0 * step_product_detail / step_products, 2)      AS products_to_detail_pct,
    step_cart,
    ROUND(100.0 * step_cart / step_product_detail, 2)          AS detail_to_cart_pct,
    step_shipping,
    ROUND(100.0 * step_shipping / step_cart, 2)                AS cart_to_shipping_pct,
    step_billing,
    ROUND(100.0 * step_billing / step_shipping, 2)             AS shipping_to_billing_pct,
    step_thank_you,
    ROUND(100.0 * step_thank_you / step_billing, 2)            AS billing_to_thank_you_pct,
    ROUND(100.0 * step_thank_you / total_sessions, 2)          AS overall_conversion_pct
FROM funnel_aggregates;
```

</details>

<details>
<summary><strong>Zobrazit SQL dotaz pro rozpad podle zdroje, kampaně a zařízení</strong></summary>

```sql
SELECT 
    COALESCE(ws.utm_source, 'organic / direct')          AS traffic_source,
    ws.device_type,
    ws.utm_campaign,
    COUNT(ws.website_session_id)                         AS total_sessions,
    COUNT(o.order_id)                                    AS total_orders,
    ROUND(100.0 * COUNT(o.order_id) / COUNT(ws.website_session_id), 2) AS conversion_rate_pct,
    ROUND(SUM(o.price_usd), 2)                           AS total_revenue_usd,
    ROUND(SUM(o.price_usd - o.cogs_usd), 2)              AS total_gross_profit_usd,
    ROUND(AVG(o.price_usd), 2)                           AS avg_order_value_usd
FROM website_sessions ws
LEFT JOIN orders o 
    ON ws.website_session_id = o.website_session_id
GROUP BY 
    COALESCE(ws.utm_source, 'organic / direct'),
    ws.device_type,
    ws.utm_campaign
ORDER BY 
    total_revenue_usd DESC
```

</details>



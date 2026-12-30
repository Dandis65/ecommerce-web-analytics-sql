# E-Commerce Web Analytics & Conversion Funnel Optimization (SQL)

End-to-end data analytics projekt zaměřený na profilování, čištění, relační modelování a pokročilé analytické zpracování databáze e-commerce webového provozu (*Fuzzy Factory*). Projekt demonstruje transformaci surových webových a transakčních logů do produkčního relačního schématu a tvorbu analytických Views připravených pro reportingovou vrstvu v Power BI.

---

## Použité technologie & Zdroj dat
- **Databázový systém:** MySQL (CTEs, okenní funkce `ROW_NUMBER()`, podmíněná agregace `MAX(CASE WHEN...)`, DDL/DML operace, explicitní cizí klíče `FOREIGN KEY`, analytická Views).
- **Vývojové prostředí:** MySQL / DBeaver / VS Code.
- **Zdroj dat:** [Toy Store E-Commerce Database](https://mavenanalytics.io/data-playground/toy-store-e-commerce-database) (472 871 návštěv, 32 313 objednávek).

---

## Struktura repozitáře
- `01_data_cleaning.sql` – profilování dat, ošetření `NULL` a prázdných řetězců, validace finančních rozsahů, deduplikace přes `ROW_NUMBER()` a tvorba cizích klíčů (`FOREIGN KEY`).
- `02_analytical_views.sql` – sada produkčních analytických SQL pohledů (Views) řešících atribuci kanálů, bounce rate, nákupní trychtýř, produktové marže a cross-sell.
- `README.md` – technická, metodická a byznysová dokumentace projektu.


---

## Datová architektura & Model

Data pokrývají 6 vzájemně provázaných entit:
- **Zdrojové tabulky:** `website_sessions`, `website_pageviews`, `orders`, `order_items`, `order_item_refunds`, `products`.
- **Čištění dat & Integrita (`01_data_cleaning.sql`):**
  - Validace chybějících hodnot a finančních rozsahů (`MIN`/`MAX` check, `refund_amount_usd <= 0`).
  - Deduplikace transakčních záznamů pomocí okenní funkce `ROW_NUMBER() OVER (PARTITION BY ...)`.
  - Zajištění referenční integrity pomocí explicitních cizích klíčů (`FOREIGN KEY`).
  - Správná interpretace `NULL` hodnot v UTM parametrech jako přirozené organické a přímé návštěvnosti (SEO / Direct).
- **Analytická Views (`02_analytical_views.sql`):**
  - `vw_channel_performance`: Sledování návštěvnosti, konverzí, tržeb a zisku podle zdroje a zařízení (`desktop` vs. `mobile`).
  - `vw_landing_page_bounce_rates`: Výpočet míry okamžitého opuštění (Bounce Rate) pro jednotlivé vstupní stránky.
  - `vw_conversion_funnel`: Kompletní nákupní trychtýř a identifikace propadů (Drop-off) mezi jednotlivými fázemi webu.
  - `vw_product_yearly_performance`: Vývoj tržeb, COGS, hrubé marže a dynamický meziroční žebříček ziskovosti produktů (`ROW_NUMBER()`).
  - `vw_cross_sell_performance`: Úspěšnost doporučování doplňkového zboží v košíku a podíl sekundárních položek.

---

## 🔍 Příklad zjištění: Úzká hrdla konverzního trychtýře (Funnel Bottlenecks)

Analýzou průchodnosti návštěvníků nákupním procesem (472 871 relací) byly pomocí techniky podmíněné agregace `MAX(CASE WHEN...)` lokalizovány dva zásadní propady:
- **Kritický bod 1 (Detail produktu ➔ Košík):** Ze zákazníků, kteří si prohlédnou detail plyšáka (210 214 relací), jich do košíku vloží zboží pouze 45,17 %. Více než **54,83 % zájemců v této fázi web opouští**. Zde vzniká hlavní prostor pro A/B testování sociálních důkazů (recenze) a úpravy CTA tlačítek.
- **Kritický bod 2 (Platební brána ➔ Dokončení):** Téměř **37,93 % uživatelů**, kteří již vyplnili doručovací adresu a pokračovali k platbě, transakci nedokončí. Tento vysoký propad přímo inicioval vývoj a A/B testování optimalizované pokladny `/billing-2`.

### Výsledná data konverzního trychtýře:

| Krok trychtýře | Počet relací | Mezikroková průchodnost | Ztráta (Drop-off) |
| :--- | :--- | :--- | :--- |
| **1. Vstup na web** | 472 871 | — | — |
| **2. Katalog produktů** (`/products`) | 261 231 | 55,24 % | -44,76 % |
| **3. Detail plyšáka** (konkrétní produkt) | 210 214 | 80,47 % | -19,53 % |
| **4. Vložení do košíku** (`/cart`) | 94 953 | **45,17 %** *(Kritický bod 1)* | **-54,83 %** |
| **5. Způsob dopravy** (`/shipping`) | 64 484 | 67,91 % | -32,09 % |
| **6. Platební brána** (`/billing` & `/billing-2`) | 52 058 | 80,73 % | -19,27 % |
| **7. Dokončený nákup** (`/thank-you`) | 32 313 | **62,07 %** *(Kritický bod 2)* | **-37,93 %** |
| **Celková konverze webu (End-to-End)** | **32 313** | **6,83 %** | — |

<img width="1323" height="725" alt="image" src="https://github.com/user-attachments/assets/802327df-dbf7-48aa-a481-b27547a2c19e" />

### SQL dotaz pro výpočet konverzního trychtýře:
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

## Akční doporučení pro marketing & UX
Protože z dostupných dat nevidím reálnou vizuální podobu stránek (pouze chování uživatelů a průchodnost), beru následující body jako **datově podložené hypotézy**, které bych před navyšováním rozpočtu ověřil:

1. **Oprava konverze Detail produktu ➔ Košík (-54,83 %):**
   - Otestovat výraznější CTA tlačítko, jasnou komunikaci dopravy/vrácení zboží a sociální důkazy (recenze zákazníků) přímo nad ohybem stránky.
2. **Snížení drop-offu v pokladně / Platební bráně (-37,93 %):**
   - Spustit A/B test zjednodušené pokladny (`/billing-2`) s důrazem na rychlé platby (Apple Pay / Google Pay) a odstranění zbytečných polí.
   - Využít data z košíku pro nastavení automatizovaného opuštěného košíku v e-mailingu a remarketingu.
3. **Vytěžení odcházejícího návštěvníka (Lead Capture / Exit-Intent):**
   - Při tak vysokých propadech (více než 93 % návštěv skončí bez nákupu) je cílem získat z odcházející návštěvnosti alespoň **e-mailovou adresu**. Nasadil bych jednoduchý *exit-intent* pop-up (např. *„10 % sleva na první objednávku“* nebo *„Pošleme vám připomínku na vybraného plyšáka“*), čímž se z jednorázově zaplaceného prokliku stane kontakt pro levný e-mailingový remarketing.
4. **Alokace rozpočtu podle ziskovosti (`vw_channel_performance` & `vw_product_yearly_performance`):**
   - Neřídit kampaně jen podle kliků nebo tržeb, ale prioritně tlačit kombinaci kanál / zařízení / produkt s nejvyšší hrubou marží.
5. **Další krok – rozpad funnelu na Desktop vs. Mobile:**
   - Z `vw_channel_performance` je vidět výrazný propad konverzí na mobilních zařízeních (`gsearch`: 8,43 % desktop vs. 3,17 % mobil; `socialbook`: 4,99 % vs. 0,83 %). Jako logický navazující krok bych rozdělil celý konverzní trychtýř podle `device_type`, aby bylo přesně vidět, ve kterém kroku mobilní uživatelé odpadávají.

---

## Návrh pilotní kampaně na základě dat (Koncept)

Místo plošného navyšování rozpočtu bych spustil úzce zaměřenou, maržově řízenou kampaň:

- **Cíl:** Maximalizovat hrubý zisk při zachování efektivní ceny za konverzi (CPA) a zároveň sbírat e-maily od nenakupujících návštěvníků.
- **Kanál & Zařízení:** **Google Ads (Search)** s prioritním zacílením na **Desktop** (úprava nabídek *Device bid adjustment*: Desktop `+20 %`, Mobil `-50 %` do doby, než se opraví mobilní konverzní trychtýř).
- **Produkt:** Hlavní bestseller s nejvyšší hrubou marží z `vw_product_yearly_performance` (*např. The Original Mr. Fuzzy*).
- **Kreativa / Textace reklamy (řeší identifikovaný propad před košíkem):**
  -### Ukázka textových reklam (Google Ads)

**1. Obecná varianta (celoroční – jistota a kvalita):**
> **Originální plyšák Mr. Fuzzy | Skladem - Doručení do 2 dnů & vrácení zdarma**  
> `www.fuzzyfactory.cz/the-original-mr-fuzzy`  
> Měkký dárek, který vydrží roky a nezačne po týdnu pouštět chlupy. Objednejte dnes, zítra odesíláme – nesedí? Do 30 dnů vrátíte bez otázek.

**2. Vánoční varianta (řeší stres z dárků a termín doručení):**
> **Vánoční dárek, který neskončí ve skříni - Mr. Fuzzy skladem | Doručíme pod stromeček**  
> `www.fuzzyfactory.cz/the-original-mr-fuzzy`  
> Už žádné shánění dárků na poslední chvíli. Pošleme ho připravený rovnou k zabalení a do 2 dnů ho máte doma. Výměna po Vánocích zdarma až do konce ledna.

**3. Valentýnská varianta (emoce a jednoduché řešení):**
> **Dárek k Valentýnu, který řekne vše za vás - Plyšák Mr. Fuzzy | Přijde do Valentýna**  
> `www.fuzzyfactory.cz/the-original-mr-fuzzy`  
> Chcete potěšit bez klišé a zbytečného obíhání obchodů? Mr. Fuzzy udělá radost hned po rozbalení. Objednejte online za 2 minuty a máte o dárek postaráno.

- **Návaznost po prokliku:** Přistání přímo na detailu produktu (ne na homepage). Při pokusu o odchod bez vložení do košíku se zobrazí *exit-intent* formulář pro sběr e-mailu.

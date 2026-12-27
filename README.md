# Rodinný kalendář (GitHub Pages + Supabase)

Samostatná webová appka pro Toma, Maminku, Agu a Alex: denní plán,
měsíční kalendář, domácí úkoly s opakováním a odškrtáváním.
Na iPhonu se přidá na plochu a chová se jako appka. Muse k tomu nikdo nepotřebuje.

Dokud nevyplníš `config.js`, appka běží v **demo režimu** (data jen v daném
zařízení, ukázkové úkoly). Po nasazení podle kroků níže se data sdílejí mezi
všemi čtyřmi a chrání je **rodinný kód** – bez kódu appka nic neukáže,
i když má někdo odkaz.

---

## Krok 1: Supabase (databáze, zdarma)

1. Jdi na [supabase.com](https://supabase.com) → **Start your project** → přihlas se (třeba přes GitHub).
2. **New project**: název třeba `rodinny-kalendar`, vymysli silné heslo k databázi
   (ulož si ho, nebudeš ho běžně potřebovat), region vyber **Central EU (Frankfurt)**.
   Počkej asi minutu, než se projekt vytvoří.
3. V levém menu otevři **SQL Editor** → **New query**.
4. Otevři soubor [`supabase/schema.sql`](supabase/schema.sql), zkopíruj celý obsah do editoru.
5. **Než to spustíš:** najdi v textu `ZMEN-ME-1234` a **všechny výskyty**
   nahraď svým rodinným kódem (v editoru pomůže najít a nahradit vše) – minimálně 8 znaků, ideálně krátká věta, kterou si
   rodina zapamatuje, třeba `meda-je-nejlepsi-pes`. Kód nikam jinam nepiš a neposílej
   ho nikomu mimo rodinu.
6. Klikni **Run**. Mělo by to projít bez chyby („Success“).

Tím vzniknou tabulky a vaše rodina. Přímý přístup k tabulkám je zakázaný (RLS),
appka se k datům dostane jen přes funkce, které ověří rodinný kód. V databázi
je uložený jen hash kódu, ne kód samotný.

### Změna rodinného kódu později
V SQL Editoru spusť (nahraď oba kódy):

```sql
update public.families
set code_hash = encode(digest('NOVY-KOD', 'sha256'), 'hex')
where code_hash = encode(digest('STARY-KOD', 'sha256'), 'hex');
```

Pak si všichni v appce v záložce **Rodina → Změnit rodinný kód** zadají nový.

## Krok 2: Připojení appky k Supabase

1. V Supabase otevři **Project Settings** (ozubené kolo) → **API**.
2. Zkopíruj **Project URL** a klíč **anon public**.
3. V souboru [`config.js`](config.js) nahraď placeholdery:

```js
window.RK_CONFIG = {
  SUPABASE_URL: "https://abcdefgh.supabase.co",
  SUPABASE_ANON_KEY: "eyJhbGciOi..."
};
```

Anon klíč je určený pro prohlížeč a smí být veřejně v kódu – data chrání
rodinný kód, ne tento klíč. **Nikdy** sem nedávej klíč `service_role`.

## Krok 3: GitHub Pages (hosting, zdarma)

1. Založ si účet na [github.com](https://github.com), pokud ho nemáš.
2. **New repository**: název třeba `rodinny-kalendar`, viditelnost **Public**
   (Pages zdarma funguje z veřejného repozitáře; data rodiny v kódu nejsou,
   jsou v Supabase za kódem). Zaškrtni „Add a README“ nemusíš.
3. Nahraj do repozitáře obsah této složky (`index.html`, `config.js`,
   `manifest.webmanifest`, složky `icons/` a `supabase/`, `README.md`):
   - nejjednodušeji v prohlížeči: **Add file → Upload files**, přetáhni soubory
     a složky, pak **Commit changes**.
4. V repozitáři otevři **Settings → Pages**. U „Build and deployment“ zvol
   **Deploy from a branch**, větev **main**, složku **/ (root)** a **Save**.
5. Po chvíli se tam objeví adresa typu
   `https://tvoje-jmeno.github.io/rodinny-kalendar/`. To je odkaz pro rodinu.

Když později appku upravíme, stačí nahrát změněné soubory znovu (Upload files
je přepíše) a Pages se během minuty aktualizuje.

## Krok 4: Přidání na plochu iPhonu (každý člen rodiny)

1. Otevři odkaz v **Safari** (musí to být Safari, ne Chrome).
2. Při prvním otevření appka požádá o **rodinný kód** – zadej ho.
3. Klepni na ikonu **Sdílet** (čtverec se šipkou nahoru).
4. Zvol **Přidat na plochu** → **Přidat**.
5. Na ploše se objeví ikona „Kalendář“ a appka se otevírá na celou obrazovku.

Kód si appka pamatuje v daném zařízení, takže se zadává jen poprvé.

---

## Aktualizace: úkol pro více lidí + nový vzhled

Nová verze umí přiřadit úkol více lidem najednou (třeba Alex a Agu) –
stačí, když ho splní kdokoli z nich. Sekce **Den** je dashboard se čtyřmi
okny (Alex, Agu, Maminka, Tom) a vzhled je v liquid glass stylu:
světlý režim bílo-béžový, tmavý béžovo-šedý až antracit.

Nasazení aktualizace, v tomto pořadí:

1. **Nejdřív migrace databáze:** v Supabase otevři **SQL Editor → New query**,
   vlož celý obsah [`supabase/migration-multi-assignee.sql`](supabase/migration-multi-assignee.sql)
   a klikni **Run**. Stávající úkoly zůstanou, jen se jim doplní pole
   `member_ids`. Migraci lze spustit i opakovaně.
2. **Pak frontend:** nahraj na GitHub soubory z aktualizovaného ZIPu
   (Add file → Upload files, přepíšou se) a počkej minutu na Pages.
   Rodina si appku jen znovu otevře, data v Supabase se nemění.

## Jak to funguje

- **Den** – týdenní proužek, karta Google kalendáře a čtyři okna pro Alex,
  Agu, Maminku a Toma; v každém okně jsou odděleně události a úkoly
  daného člověka, k tomu pruh splněných úkolů.
- **Kalendář** – měsíční přehled a přepínač **☑ Úkoly / 🗓 Události**;
  tečky i seznam dne se řídí přepínačem (modrá tečka = Google událost).
- **Google kalendář** – po napojení (sekce výše) se události ze sdíleného
  Google kalendáře ukazují s modrým štítkem Google a nové události jdou
  z appky zapisovat rovnou do něj.
- **Rodina** – přehled členů a kolik úkolů tento týden splnili, změna kódu.
- Úkoly jdou přiřadit jednomu i více členům (stačí, když úkol splní kdokoli
  z nich – odškrtnutí v okně jednoho ho splní všude) a opakovat:
  jednorázově, každý den, ve všední dny, každý týden. Splnění se odškrtává
  pro konkrétní den.
- Vzhled: liquid glass (průsvitné skleněné plochy), světlý režim
  bílo-béžový, tmavý režim zařízení přepne appku do béžovo-šedé
  až antracitové.
- Změny ostatních se načítají automaticky každých 15 sekund a při návratu do appky.

## Soubory

| Soubor | Co to je |
|---|---|
| `index.html` | celá appka (HTML + CSS + JS) |
| `config.js` | adresa a anon klíč Supabase (krok 2) |
| `manifest.webmanifest`, `icons/` | ikona a PWA nastavení pro plochu iPhonu |
| `supabase/schema.sql` | databáze, zabezpečení a založení rodiny (krok 1) |
| `supabase/migration-multi-assignee.sql` | migrace na úkoly pro více lidí (spustit před aktualizací appky) |
| `supabase/functions/google-calendar/index.ts` | Edge Function, most do Google kalendáře (krok C výše) |

## Bezpečnost stručně

- Tabulky mají zapnuté RLS bez jediné policy → přes REST API se k nim
  s anon klíčem nikdo nedostane.
- Jediné povolené operace jsou RPC funkce `rk_*`, každá nejdřív ověří
  rodinný kód proti hashi v databázi.
- Kód volte dost dlouhý; appka nemá omezení počtu pokusů, takže krátký
  číselný kód by šlo hádat. Věta o 3–4 slovech je ideální.

---

## Aktualizace: Google kalendář + přepínač Úkoly / Události

Nová verze umí obousměrně napojit váš sdílený Google kalendář: události
z něj se ukazují v rodinné appce (modrý štítek **Google**) a při přidání
události si vybereš, jestli se uloží jen do rodinného kalendáře, nebo
rovnou do Google kalendáře. V záložce **Kalendář** je přepínač
**☑ Úkoly / 🗓 Události** jako v iOS a v záložce **Den** má každé okno
člena oddělené sekce Události a Úkoly. Úkoly mají zelený štítek, rodinné
události béžový, Google události modrý.

Dokud Google napojení nenastavíš podle kroků níže, appka funguje dál
jako dosud a v kartě Google kalendář napíše, že ještě není napojený.
Žádná migrace databáze není potřeba.

Jak to funguje technicky: Google klíč (service account) **nikdy není
v kódu na GitHubu**. Drží ho Supabase Edge Function `google-calendar`
v secrets a appka jí posílá jen rodinný kód, který funkce ověří stejně
jako ostatní data. Bez správného kódu funkce nic nevrátí ani nezapíše.

### Krok A: Google Cloud projekt a service account (jednorázově, asi 10 minut)

1. Jdi na [console.cloud.google.com](https://console.cloud.google.com)
   a přihlas se účtem, který má přístup k vašemu sdílenému kalendáři.
2. Nahoře vytvoř **nový projekt**, název třeba `rodinny-kalendar`.
3. V menu **APIs & Services → Library** najdi **Google Calendar API**
   a klikni **Enable**.
4. V menu **IAM & Admin → Service Accounts** klikni
   **Create service account**, název třeba `rodinny-kalendar`,
   další kroky přeskoč (žádné role nejsou potřeba) a vytvoř ho.
5. U vytvořeného účtu si **zkopíruj jeho e-mail** – vypadá jako
   `rodinny-kalendar@rodinny-kalendar-123456.iam.gserviceaccount.com`.
   Budeš ho potřebovat v kroku B.
6. Otevři účet → záložka **Keys → Add key → Create new key → JSON**.
   Stáhne se soubor s klíčem. **Ten soubor nikam nenahrávej na GitHub
   a nikomu ho neposílej** – v kroku C jeho obsah vložíš do Supabase.

### Krok B: Nasdílet kalendář service accountu a zjistit ID kalendáře

1. Jdi na [calendar.google.com](https://calendar.google.com) →
   ozubené kolo → **Nastavení**.
2. Vlevo vyber váš sdílený kalendář → **Sdílení s konkrétními lidmi**
   → **Přidat lidi** → vlož e-mail service accountu z kroku A a nastav
   oprávnění **Provádět změny v událostech**. Ulož.
   (Bez tohohle kroku kalendář neuvidí; s oprávněním jen pro čtení
   by nešlo zapisovat.)
3. U téhož kalendáře otevři **Integrovat kalendář** a zkopíruj
   **ID kalendáře** – vypadá jako `neco@group.calendar.google.com`,
   případně jako e-mailová adresa. To je `GOOGLE_CALENDAR_ID`.

### Krok C: Edge Function v Supabase

1. V Supabase projektu otevři **Edge Functions → Deploy a new function**
   (případně **Create function**), název přesně **`google-calendar`**.
2. Smaž ukázkový kód a vlož celý obsah souboru
   [`supabase/functions/google-calendar/index.ts`](supabase/functions/google-calendar/index.ts).
3. **Vypni ověřování JWT** pro tuhle funkci (volba typu
   „Verify JWT“ / „Enforce JWT verification“ musí být **vypnutá**) –
   appka se prokazuje rodinným kódem, ne přihlášením uživatele.
   Funkce si kód ověřuje sama.
4. Klikni **Deploy**.
5. V **Edge Functions → Secrets** (případně Project Settings →
   Edge Functions) přidej dva secrety:
   - `GOOGLE_SERVICE_ACCOUNT_JSON` – **celý obsah** staženého JSON
     souboru z kroku A (včetně složených závorek, klidně na jeden řádek),
   - `GOOGLE_CALENDAR_ID` – ID kalendáře z kroku B.
   Po uložení secrety funkci případně znovu nasaď (Deploy), aby si je načetla.

Alternativa přes příkazovou řádku (Supabase CLI), pokud ji používáš:

```bash
supabase functions deploy google-calendar --no-verify-jwt
supabase secrets set GOOGLE_CALENDAR_ID="...@group.calendar.google.com"
supabase secrets set GOOGLE_SERVICE_ACCOUNT_JSON="$(cat klic.json)"
```

### Krok D: Frontend a ověření

1. Nahraj na GitHub soubory z aktualizovaného ZIPu
   (Add file → Upload files, přepíšou se) a počkej minutu na Pages.
   Frontend můžeš nahrát i před kroky A–C, appka mezitím jen napíše,
   že Google kalendář není napojený.
2. Otevři appku, zadej rodinný kód. V záložce **Den** by karta
   **Google kalendář** měla ukázat dnešní události z Google kalendáře
   s modrým štítkem. V záložce **Rodina** je v Nastavení stav napojení.
3. Vyzkoušej zápis: **+ Událost** → vyplň → u „Kam uložit“ zvol
   **Google kalendář** → Přidat. Událost se objeví v appce i
   v Google kalendáři (bez času jako celodenní, s časem na hodinu).

### Když to nefunguje

- **„Google kalendář ještě není napojený“** – funkce `google-calendar`
  není nasazená, má jiný název, nebo chybí secrety (krok C).
- **Chyba 401 / špatný kód** – v appce zadej správný rodinný kód
  (Rodina → Změnit rodinný kód).
- **„Service account nemá ke kalendáři přístup“** – kalendář není
  nasdílený na e-mail service accountu, nebo je sdílený jiný kalendář
  než ten v `GOOGLE_CALENDAR_ID` (krok B).
- **„smí kalendář jen číst“** – při sdílení změň oprávnění na
  **Provádět změny v událostech**.
- **„Google odmítl přihlášení service accountu“** – v secretu
  `GOOGLE_SERVICE_ACCOUNT_JSON` není celý JSON, nebo je klíč smazaný
  v Google Cloudu. Vytvoř nový klíč (krok A6) a secret přepiš.
- Události z Google se obnovují při otevření appky a pak nejvýš
  jednou za 5 minut, takže změna v Google kalendáři se v appce
  může ukázat s malým zpožděním.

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

- **Den** – týdenní proužek, události dne a čtyři okna s úkoly pro Alex,
  Agu, Maminku a Toma, pruh splněných úkolů.
- **Kalendář** – měsíční přehled, barevné tečky podle členů rodiny, po klepnutí
  na den jeho plán.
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

## Bezpečnost stručně

- Tabulky mají zapnuté RLS bez jediné policy → přes REST API se k nim
  s anon klíčem nikdo nedostane.
- Jediné povolené operace jsou RPC funkce `rk_*`, každá nejdřív ověří
  rodinný kód proti hashi v databázi.
- Kód volte dost dlouhý; appka nemá omezení počtu pokusů, takže krátký
  číselný kód by šlo hádat. Věta o 3–4 slovech je ideální.

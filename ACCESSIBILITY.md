# Zpráva o přístupnosti

Zpráva vychází z kontroly HTML a CSS a z autorova sdělení o provedených testech.
Přesné výsledky nástrojů ani protokoly testů se nedochovaly, proto nejsou uváděna
neověřitelná skóre.

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | Údaj se nedochoval | Podle sdělení autora dopadl test velmi dobře; přesné skóre se nedochovalo |
| WAVE (Errors a Contrast Errors) | Údaj se nedochoval | Podle sdělení autora bez chyb; výstup ani přesné počty se nedochovaly |
| Test klávesnicí | Údaj se nedochoval | Podle sdělení autora proběhl bez chyb; podrobný záznam se nedochoval |

Výsledky po opravách jsou uvedeny podle vzpomínky autora, nikoli podle uložených
protokolů. Přesná skóre ani výsledky před opravami proto nelze zpětně ověřit.

## Nalezené problémy a jejich opravy

Níže jsou zapsané čtyři skutečné nálezy. Poslední dvě opravy jsou v pracovním
stromu; jejich commit hash se doplní po vytvoření commitu.

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Odkazy ve `forced-colors` neměly explicitní systémový obrys `Highlight` kvůli specificitě selektoru | Kontrola kaskády CSS | `4bddb79` | 2.4.7 |
| Karty v `prefers-contrast: more` zachovávaly průhledné pozadí a rozostření | Kontrola pravidla vyššího kontrastu v CSS | `4bddb79` | 1.4.3 (související opatření; selhání kontrastu nebylo naměřeno) |
| Ohraničení tabulky mělo v běžném světlém režimu kontrast jen 1,29:1 vůči záhlaví tabulky | Výpočet kontrastu barev v CSS | Opraveno změnou `--line` na `#817c72`; hash doplní autor po commitu | 1.4.11 |
| Alternativní text obrázku mapy projektu neodpovídal jeho obsahu | Vizuální kontrola obrázku a porovnání s atributem `alt` | Opraveno přesnějším popisem; hash doplní autor po commitu | 1.1.1 |

U druhého bodu šlo o úpravu chování v režimu vyššího kontrastu, nikoli o
naměřené porušení minimálního poměru kontrastu.
U třetího bodu má nová barva okraje kontrast 3,52:1 vůči záhlaví tabulky,
3,68:1 vůči pozadí stránky a 4,15:1 vůči bílému povrchu.
Čtvrtý bod byl opraven popisem mapy místností místo nesouvisejícího popisu knihy.

## Test media rules

| Nastavení | Výsledek testu / kontrola | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Podle sdělení autora byl režim otestován bez chyb; konkrétní pozorování se nedochovalo | Ano, podle sdělení autora |
| prefers-contrast: more | Autor režim po poslední CSS opravě znovu otestoval a nepozoroval problém; podrobný protokol se nedochoval | Ano, podle sdělení autora |
| prefers-reduced-motion: reduce | Podle sdělení autora byl režim otestován bez chyb; konkrétní pozorování se nedochovalo | Ano, podle sdělení autora |
| prefers-reduced-transparency: reduce | Podle sdělení autora byl režim otestován bez chyb; konkrétní pozorování se nedochovalo | Ano, podle sdělení autora |
| forced-colors: active | Autor režim po poslední CSS opravě znovu otestoval a nepozoroval problém; podrobný protokol se nedochoval | Ano, podle sdělení autora |

Výsledky označené „podle sdělení autora“ nejsou doložené uloženým protokolem.

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

Ve sloupci Stav je u každého kritéria použit jeden z těchto stavů:

- **Splněno**: důkaz je uveden v posledním sloupci (například „všechny obrázky mají alt“).
- **Nevztahuje se**: důvod je uveden v posledním sloupci (například „na stránce není video“).
- **Nesplněno**: kritérium vyžaduje opravu; v této zprávě takové kritérium nezůstává.

Kritéria označená „nové“ přibyla ve verzi 2.2.

Posouzení kritérií vychází z HTML/CSS a z autorova sdělení o testování. Přesná
zpráva z testů se nedochovala.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Všechny fotografie a projektové ilustrace mají popisný atribut `alt`, včetně slovního popisu mapy místností. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje nahrávky zvuku ani videa. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje předtočené video. |
| 1.3.1 | Info and Relationships | A | Splněno | Obsah používá sémantické oblasti, navazující úrovně nadpisů a tabulku s `caption` a hlavičkami `th scope`. |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM vede od úvodu a navigace přes obsah ke kontaktu a patičce. |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny ani význam obsahu nejsou založeny pouze na barvě, tvaru, poloze nebo zvuku. |
| 1.3.4 | Orientation | AA | Splněno | Stránka nezamyká orientaci zařízení a rozložení se přizpůsobuje šířce. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje vstupní pole, u kterých by se určoval účel osobních údajů. |
| 1.4.1 | Use of Color | A | Splněno | Odkazy v textu mají kromě barvy výchozí podtržení; navigační odkazy mají také ohraničení. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na stránce se nepřehrává zvuk. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Kontrolované páry textu a pozadí mají vypočtený kontrast nejméně 6,09:1 ve světlém a 8,28:1 v tmavém režimu. |
| 1.4.4 | Resize Text | AA | Splněno | Písmo používá relativní jednotky a `clamp()`; autor uvádí, že změnu velikosti textu testoval. Přesný protokol se nedochoval. |
| 1.4.5 | Images of Text | AA | Splněno | Text obsahu je skutečný text HTML; mapa projektu je ilustrace a její smysl je shrnut v textovém popisu. |
| 1.4.10 | Reflow | AA | Splněno | Rozložení používá pružné šířky a breakpointy, nikoli pevnou šířku stránky; autor uvádí test malého displeje a přiblížení. Záznam se nedochoval. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Po opravě mají okraje tabulky nejméně 3,52:1 vůči sousedním plochám; navigační rámeček má 3,63:1. Tmavý a vynucený režim používá kontrastnější okraje. |
| 1.4.12 | Text Spacing | AA | Splněno | CSS neurčuje pevnou výšku textových bloků; řádkování je relativní a obsah může přetékat do dalšího řádku. |
| 1.4.13 | Content on Hover or Focus | AA | Splněno | Při najetí ani zaměření se neobjevuje dodatečný obsah, který by bylo třeba zavřít nebo podržet. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Interaktivní prvky jsou nativní odkazy ovladatelné klávesnicí; autor uvádí úspěšný test klávesnice. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Stránka nemá vlastní widgety ani prvky, které by zachytávaly fokus. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje klávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka nemá časové limity ani automaticky ukončované úlohy. |
| 2.2.2 | Pause, Stop, Hide | A | Splněno | Jediná animace karty trvá 0,4 s; nic se automaticky nepohybuje déle než pět sekund ani se samo neobnovuje. |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Odkaz „Přejít na obsah“ přeskočí opakovanou navigaci a vede na `main`. |
| 2.4.2 | Page Titled | A | Splněno | Dokument má výstižný titulek „Marek Šmíd – osobní stránka“. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá pořadí obsahu v DOM; není použito vlastní pořadí pomocí `tabindex`. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Navigační, kontaktní i projektové odkazy mají srozumitelný text popisující cíl. |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Jde o jednostránkový web, takže není sada více stránek, mezi nimiž by bylo třeba hledat konkrétní stránku. |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy „O mně“, „Projekty“, „Dovednosti“ a „Kontakt“ popisují obsah jednotlivých částí. |
| 2.4.7 | Focus Visible | AA | Splněno | Odkazy mají viditelný obrys při `:focus-visible`; ve `forced-colors` používají systémovou barvu `Highlight`. Autor viditelnost po poslední opravě ověřil. |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nemá pevné překryvné panely ani dialogy; zaměřený odkaz není zakryt obsahem vytvořeným autorem. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Ovládání stránky nevyžaduje vícedotykové ani cestou založené gesto. |
| 2.5.2 | Pointer Cancellation | A | Splněno | Nativní odkazy provedou akci až po běžném aktivování; stránka nespouští vlastní akce při stisku ukazatele. |
| 2.5.3 | Label in Name | A | Splněno | Přístupné názvy odkazů odpovídají jejich viditelnému textu; nejsou použity ikonové ovladače. |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Funkce stránky nejsou ovládány pohybem zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka neobsahuje funkce ovládané přetahováním. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigační odkazy mají svislé odsazení a řádkovou výšku přes 24 CSS px; ostatní odkazy jsou běžné textové odkazy. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový element dokumentu má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Splněno | Text je česky; názvy projektů, technologií a žánrové označení jsou vlastní jména nebo běžné technické termíny. |
| 3.2.1 | On Focus | A | Splněno | Zaměření odkazu samo nemění kontext ani nespouští navigaci. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka nemá formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jde o jedinou stránku bez opakované navigace napříč sadou stránek. |
| 3.2.4 | Consistent Identification | AA | Splněno | Odkazy se stejnou funkcí mají konzistentní a srozumitelné textové označení. |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web nenabízí mechanismus nápovědy, který by se měl na více stránkách opakovat. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Stránka neobsahuje formulář ani vstup, při kterém by vznikaly chyby. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje vstupní pole vyžadující popisky či instrukce. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Stránka neobsahuje formulářová pole ani chybové stavy vstupu. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neprovádí právní, finanční ani jiné změny uložených dat. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Stránka neobsahuje formulář ani opakované zadávání údajů. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje přihlašování ani ověřování uživatele. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Interaktivní prvky jsou nativní HTML odkazy a navigace; stránka nemá vlastní ovládací widgety. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nevytváří dynamická stavová hlášení. |

# Osobní stránka Marka Šmída

Statická osobní stránka představuje autora, jeho projekty, dovednosti a kontakt.
Je vytvořená pomocí HTML a CSS bez buildovacího nástroje.

## Spuštění lokálně

Otevři `index.html` v prohlížeči, nebo spusť v kořenové složce projektu jednoduchý
lokální server:

```powershell
python -m http.server 8000
```

Potom otevři <http://localhost:8000>.

## Responzivní rozložení

| Media query | Chování |
| --- | --- |
| `(min-width: 40em)` | Navigační odkazy se zobrazí v řádku. |
| `(min-width: 60em)` | Projekty se zobrazí ve dvou sloupcích. |
| `(min-width: 80em)` | Projekty se zobrazí ve třech sloupcích a zvětší se odstupy. |

## Nastavení přístupnosti a barev

| Media query | Chování |
| --- | --- |
| `(prefers-color-scheme: dark)` | Přepne stránku na tmavou barevnou paletu. |
| `(prefers-contrast: more)` | Zesílí kontrast, podtrhne odkazy a použije neprůhledné karty. |
| `(prefers-color-scheme: dark) and (prefers-contrast: more)` | Použije samostatnou tmavou paletu s vyšším kontrastem. |
| `(prefers-reduced-motion: reduce)` | Vypne animace, přechody a plynulé posouvání. |
| `(prefers-reduced-transparency: reduce)` | Vypne průhlednost a rozostření karet. |
| `(forced-colors: active)` | Použije systémové barvy a viditelný systémový obrys fokusu. |

## Přístupnost

Stránka používá sémantické oblasti, nadpisy ve správném pořadí, popisné texty
obrázků, tabulku s popisky a odkazy ovladatelné klávesnicí. Podrobnosti o
kontrole a použitých kritériích jsou v [ACCESSIBILITY.md](./ACCESSIBILITY.md).

## Nasazení na GitHub Pages

Workflow v `.github/workflows/pages.yml` nasadí statickou stránku po změně větve
`main` nebo po ručním spuštění. V nastavení repozitáře otevři **Settings → Pages**
a jako zdroj nasazení zvol **GitHub Actions**. URL stránky se zobrazí u úspěšného
běhu workflow.

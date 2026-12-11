---
version: alpha
name: "Smer 1: Oravský Majster"
description: "Teplý, ľudský a dôveryhodný dizajnový systém pre mobilný IT a elektro-hardvérový servis na Orave. Bez technického žargónu, s dôrazom na osobný prístup a cenu schválenú vopred."
---

# Smer 1: Oravský Majster — Dizajnový systém

## Overview

**Oravský Majster** stavia na charaktere poctivého lokálneho remeselníka, ktorý príde s kufríkom priamo k zákazníkovi domov alebo do menšej prevádzky na Orave. Namiesto chladného technologického vzhľadu volí teplý prírodný podklad, hlbokú jedľovú zeleň a medený akcent evokujúci poctivú elektroinštaláciu, kabeláž a domáce zázemie. Rozhranie pôsobí pokojne, vzdušne a odbúrava strach z neznámeho IT žargónu.

## Colors

Paleta spája prírodnú dôveryhodnosť regiónu Orava s vysokým kontrastom pre pohodlné čítanie aj pre seniorov a menej technicky zdatných používateľov.

- **Primary (`#1E4D40` — Hlboká oravská jedľa):** Hlavná farba značky, loga, hlavičiek a primárnych akcií. Vyjadruje stabilitu a lokálnu spoľahlivosť.
- **Secondary (`#4A5D57` — Tlmená bridlicová zeleň):** Podporný text, popisky krokov a pomocné štítky.
- **Tertiary (`#B84E14` — Teplá medená):** Akcent pre kľúčové výzvy k akcii (*Požiadať o opravu / diagnostiku*) a zvýraznenie ceny vopred.
- **Surface (`#FAF8F4` — Teplý papier):** Vzdušný krémový podklad stránky, príjemnejší pre oči ako ostrá biela.

```yaml
colors:
  primary: "#1E4D40"
  on-primary: "#FFFFFF"
  secondary: "#4A5D57"
  on-secondary: "#FFFFFF"
  tertiary: "#B84E14"
  on-tertiary: "#FFFFFF"
  surface: "#FAF8F4"
  on-surface: "#1A2421"
  surface-container: "#FFFFFF"
  border-subtle: "#E3DDD2"
```

## Typography

Typografia kombinuje priateľskú geometrickú antikvu **Plus Jakarta Sans** pre ľudskú komunikáciu a **JetBrains Mono** pre prehľadné orientačné ceny a telefónne čísla.

- **Display & Headings:** `Plus Jakarta Sans` (700/600) s prívetivým otvoreným kreslením písmen.
- **Body:** `Plus Jakarta Sans` (400) pri veľkosti `16px` a riadkovaní `1.6` pre čitateľnosť bez námahy.
- **Data & Ceny:** `JetBrains Mono` (600) pre „od“ ceny, telefónne kontakty a výjazdové hodiny.

```yaml
typography:
  headline-display:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.25
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.35
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
  mono-price:
    fontFamily: "JetBrains Mono"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 1.3
```

## Layout

Rozloženie sa riadi princípom **proti rozhodovacej paralýze**: mobile-first štruktúra s maximálnou šírkou `1120px`, veľkorysým voľným priestorom (`32px`–`64px` medzi sekciami) a maximálne 3–4 kartami služieb v jednom riadku.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 24px
```

## Elevation & Depth

Hĺbka je riešená **tonálnym vrstvením** a jemnými orámovaniami bez ťažkých tieňov: karty sedia na bielom podklade (`#FFFFFF`) nad teplým plátnom (`#FAF8F4`), oddelené tenkým okrajom `{colors.border-subtle}` a mäkkým tieňom `0 4px 16px rgba(26, 36, 33, 0.05)`.

## Shapes

Mäkké, priateľské zaoblenie rohov vyjadruje prístupnosť a ľudskosť bez ostrosti priemyselného softvéru.

```yaml
rounded:
  sm: 6px
  md: 12px
  lg: 20px
  full: 9999px
```

## Motion & Micro-interaction

Pohyb je pokojný a predvídateľný. Tlačidlá a karty reagujú jemným posunom alebo zmenou tónu bez rušivého blikania. Rešpektuje `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-in
```

## Voice & Content Strategy

- **Tón hlasu:** Ľudský, trpezlivý, priamy a regionálne blízky. Žiadne skratky bez vysvetlenia.
- **Veľkosť písmen:** Vetná kapitalizácia (*Požiadať o opravu*, nie všetko veľkými písmenami).
- **Terminológia:** Hovoríme cez príznaky (*pomalý štart, vypadávajúca Wi-Fi, záchrana fotiek*), nikdy nie cez abstraktné kódy služieb.
- **Tlačidlá:** Konkrétne akcie (*Objednať výjazd technika*, *Zistiť orientačnú cenu*), nie generické *Odoslať*.
- **Ceny a garancie:** Vždy s predponou `od` a jasným pravidlom *Diagnostika zdarma pri realizácii opravy*.

## Components

Komponenty používajú výhradne tokeny z definovanej palety so splnením WCAG AA kontrastu (>= 4.5:1).

```yaml
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  button-secondary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  badge-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  card-service:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  divider-line:
    backgroundColor: "{colors.border-subtle}"
    height: 1px
  page-canvas:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    padding: "{spacing.xl}"
```

## Do's and Don'ts

- **Do** používajte medenú akcentovú farbu (`{colors.tertiary}`) iba pre jediné hlavné CTA na obrazovke.
- **Do** zachovávajte teplý papierový podklad (`{colors.surface}`) pre vzdušný a pokojný dojem.
- **Don't** nepoužívajte neónové farby, tmavé „kyber“ pozadia ani ostré 0px rohy.
- **Don't** nepridávajte viac ako 4 karty služieb vedľa seba, aby nevznikla rozhodovacia paralýza.

---
version: alpha
name: "Smer 2: Čistý Signál"
description: "Vzdušný, prehľadný a bezžargónový dizajnový systém inšpirovaný severskou čistotou. Dôraz na transparentný cenník vopred, rýchly kontakt a okamžitú čitateľnosť na mobile."
---

# Smer 2: Čistý Signál — Dizajnový systém

## Overview

**Čistý Signál** je postavený na maximálnej prehľadnosti, poriadku a otvorenej komunikácii. Predstavuje moderný servis, kde zákazník na prvý pohľad vidí telefónne číslo, 3 jasné kroky opravy a orientačný cenník bez hľadania. Vizuálny jazyk kombinuje spoľahlivú kobaltovú modrú so signálnou tyrkysovou („všetko funguje“) na svetlom dennom podklade.

## Colors

Kontrastná denná paleta navrhnutá pre rýchlu orientáciu na obrazovke mobilu aj na dennom svetle v exteriéri.

- **Primary (`#0F4C81` — Spoľahlivá kobaltová):** Hlavná identita loga, primárne akcie a nadpisy s pocitom odbornosti bez chladu.
- **Secondary (`#475569` — Chladná bridlica):** Doplnkové popisky, pomocné linky a otváracie hodiny.
- **Tertiary (`#0F766E` — Signálna tyrkysová):** Potvrdenie bezplatnej diagnostiky, funkčného Wi-Fi signálu a garancií.
- **Surface (`#F8FAFC` — Denná beloba):** Čisté, vzdušné plátno s maximálnou čitateľnosťou.

```yaml
colors:
  primary: "#0F4C81"
  on-primary: "#FFFFFF"
  secondary: "#475569"
  on-secondary: "#FFFFFF"
  tertiary: "#0F766E"
  on-tertiary: "#FFFFFF"
  surface: "#F8FAFC"
  on-surface: "#0F172A"
  surface-container: "#FFFFFF"
  border-hairline: "#CBD5E1"
```

## Typography

Spojenie otvoreného displejového písma **Outfit** pre sebavedomé ľudské nadpisy a extrémne čitateľného písma **Inter** pre texty, kroky a orientačné ceny.

- **Headlines:** `Outfit` (600/700) s čistou geometriou.
- **Body & UI:** `Inter` (400/500/600) optimalizovaný pre drobné mobilné obrazovky.

```yaml
typography:
  headline-display:
    fontFamily: "Outfit"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.12
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
  headline-md:
    fontFamily: "Outfit"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.35
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  label-md:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.02em
```

## Layout

Prísny **8px rytmus** a mobile-first mriežka s maximálnou šírkou `1160px`. Každá sekcia má jeden jasný cieľ na obrazovku (Hero → 4 problémové okruhy → 3 kroky → Ukážky pred/po → Orientačný cenník → Formulár).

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

Čisté oddelenie rovín pomocou tenkých `1px` liniek (`{colors.border-hairline}`) a veľmi jemného rozptýleného tieňa `0 2px 10px rgba(15, 23, 42, 0.04)` pri interaktívnych kartách.

## Shapes

Vyvážený moderný rádius (`8px` pre tlačidlá a polia, `14px` pre karty) udržuje vizuálnu disciplínu a ľahkosť.

```yaml
rounded:
  sm: 4px
  md: 8px
  lg: 14px
  full: 9999px
```

## Motion & Micro-interaction

Rýchle a presné prechody (`150ms`), ktoré potvrdia kliknutie alebo otvorenie detailu bez čakania. Animácie neobsahujú zbytočné poskakovanie.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: ease-in
```

## Voice & Content Strategy

- **Tón hlasu:** Jasný, úprimný, bez príkras. Zákazník presne vie, čo dostane a koľko to bude stáť.
- **Veľkosť písmen:** Vetná kapitalizácia v nadpisoch aj v tlačidlách.
- **Terminológia:** Konzistentné pojmy (*Výjazd technika*, *Bezplatná diagnostika pri oprave*, *Schválenie ceny vopred*).
- **Tlačidlá:** Akčné slovesá (*Zavolať technikovi*, *Požiadať o diagnostiku*).

## Components

Všetky komponenty majú overený kontrast >= 5.4:1 pre bežný text a >= 8.8:1 pre primárne prvky.

```yaml
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  badge-guarantee:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.full}"
    padding: "{spacing.sm}"
  tag-meta:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.on-secondary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.sm}"
    padding: "{spacing.sm}"
  card-service:
    backgroundColor: "{colors.surface-container}"
    textColor: "{colors.on-surface}"
    rounded: "{rounded.lg}"
    padding: "{spacing.lg}"
  divider-line:
    backgroundColor: "{colors.border-hairline}"
    height: 1px
  page-canvas:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    padding: "{spacing.xl}"
```

## Do's and Don'ts

- **Do** umiestnite hlavné telefónne číslo a primárne CTA priamo do hornej lišty a hero sekcie.
- **Do** používajte signálnu tyrkysovú (`{colors.tertiary}`) pre dôveryhodné záruky (diagnostika zdarma, záruka na prácu).
- **Don't** neschovávajte orientačné ceny za formuláre alebo rozbaľovacie záložky.
- **Don't** nekombinujte viac ako dve rodiny písiem v jednom pohľade.

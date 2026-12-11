---
version: alpha
name: "Smer 3: Presný Impulz"
description: "Technicky sebavedomý, vysoko kontrastný dizajnový systém pre rýchly výjazdový servis elektroniky, počítačov a sietí na Orave. Skvelá viditeľnosť na webe, aute aj pracovnom oblečení."
---

# Smer 3: Presný Impulz — Dizajnový systém

## Overview

**Presný Impulz** spája precíznosť elektrotechnického a hardvérového remesla s energiou rýchleho mobilného výjazdu. Vysoký kontrast technického grafitu a signálnej jantárovej žltej okamžite upúta pozornosť a pôsobí profesionálne ako na displeji telefónu, tak aj na polepe servisného auta či pracovnej bunde technika na Orave.

## Colors

Vysokokontrastná technická paleta s výbornou čitateľnosťou v teréne a jednoznačným vizuálnym podpisom.

- **Primary (`#18181B` — Precízny grafit):** Pevná technická základňa pre logo, typografiu a štruktúru stránky.
- **Secondary (`#52525B` — Brúsený zinok):** Doplnkové technické parametre, časy dostupnosti a vedľajšie popisky.
- **Tertiary (`#F59E0B` — Impulzná jantárová):** Vysoko viditeľný akcent energie, elektrického napájania a rýchlej reakcie (vždy s tmavým písmom `#18181B` pre kontrast 8.25:1).
- **Surface (`#F4F4F5` — Dielenská svetlosivá):** Čistý, neutrálny technický podklad bez rušivého šumu.

```yaml
colors:
  primary: "#18181B"
  on-primary: "#FFFFFF"
  secondary: "#52525B"
  on-secondary: "#FFFFFF"
  tertiary: "#F59E0B"
  on-tertiary: "#18181B"
  surface: "#F4F4F5"
  on-surface: "#18181B"
  surface-container: "#FFFFFF"
  border-crisp: "#D4D4D8"
```

## Typography

Výrazný technický charakter písma **Space Grotesk** v nadpisoch doplnený o priateľskú čitateľnosť **DM Sans** v bežnom texte a **IBM Plex Mono** pre orientačné ceny a číselné údaje.

- **Headlines:** `Space Grotesk` (700) s pevnými geometrickými proporciami.
- **Body:** `DM Sans` (400/500) prináša ľudskosť a ľahkosť čítania.
- **Technical & Prices:** `IBM Plex Mono` (500/600) pre ceny, časy odozvy a štítky krokov.

```yaml
typography:
  headline-display:
    fontFamily: "Space Grotesk"
    fontSize: 42px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
  body-md:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.55
  label-md:
    fontFamily: "IBM Plex Mono"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.04em
```

## Layout

Modulárna mriežka s `4px` základnou jednotkou a pevnými blokmi, kde každá služba a príklad „pred a po“ má jasné ohraničenie a čisté vertikálne zarovnanie.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  gutter: 20px
```

## Elevation & Depth

Hĺbka je tvorená ostrými `1.5px` kontúrami (`{colors.border-crisp}`) a výrazným farebným oddelením bielej karty (`#FFFFFF`) od sivého podkladu (`#F4F4F5`). Bez rozmazaných tieňov — čistý technický rez.

## Shapes

Ostré až jemne zrazené inžinierske rohy (`2px`–`10px`), ktoré podčiarkujú precíznosť hardvéru a elektrických spojov.

```yaml
rounded:
  sm: 2px
  md: 6px
  lg: 10px
  full: 9999px
```

## Motion & Micro-interaction

Rýchla a rázna odozva (`120ms`) pripomínajúca presné cvaknutie konektora alebo prepínača. Žiadne zdĺhavé rozpúšťanie.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.25, 1, 0.5, 1)
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-in
```

## Voice & Content Strategy

- **Tón hlasu:** Stručný, vecný, sebavedomý a férový. Priamo k riešeniu problému.
- **Veľkosť písmen:** Nadpisy vo vetnej kapitalizácii, technické štítky (`01 / DIAGNOSTIKA`) v uppercase mono písme.
- **Terminológia:** Jasné garancie (*Záruka na prácu aj diely*, *Výjazd do domácnosti aj firmy*).
- **Tlačidlá:** Rázne a zrozumiteľné (*Objednať servis*, *Zavolať technikovi*).

## Components

Komponenty dosahujú kontrastný pomer minimálne 7.0:1 (WCAG AAA pre kľúčové akcie).

```yaml
components:
  button-primary:
    backgroundColor: "{colors.tertiary}"
    textColor: "{colors.on-tertiary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  button-dark:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
  badge-spec:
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
    backgroundColor: "{colors.border-crisp}"
    height: 1px
  page-canvas:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.on-surface}"
    padding: "{spacing.xl}"
```

## Do's and Don'ts

- **Do** vždy kombinujte jantárovú (`{colors.tertiary}`) s tmavým grafitovým textom (`{colors.on-tertiary}`), nikdy nie s bielym textom.
- **Do** používajte jednotnú geometriu rohov (`6px` pre tlačidlá, `10px` pre karty).
- **Don't** nepoužívajte veľké zaoblenia (20px+) ani mäkké pastelové odtiene, ktoré by zoslabili technickú presnosť.
- **Don't** nezahusťujte rozhranie drobnými ikonkami — nechajte vyniknúť čistý kontrast a typografiu.

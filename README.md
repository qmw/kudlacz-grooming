# KUDŁACZ — salon groomerski (strona pokazowa)

Przykładowa strona-wizytówka z portfolio [100strona.pl](https://100strona.pl):
fikcyjny salon pielęgnacji psów w Katowicach (strzyżenie rasowe, trymowanie,
kąpiel z suszeniem, rozczesywanie kołtunów, psie SPA).

## Styl

Neo-brutalizm playful: grube czarne ramki, twarde przesunięte cienie, obrócone
naklejki, komiksowe dymki z „opiniami psów”, monospace w cenniku, marquee
i ślady łap jako pattern tła.

- Paleta: turkus `#1FB9A8`, pomarańcz `#FF7A29`, krem `#FFF6E8`, czerń `#121212`, róż `#FF4D8D`.
- Fonty (Google Fonts): **Titan One** (display), **Sora** (body), **Fragment Mono** (mono).

## Sekcje

Hero z naklejkami → marquee → usługi → cennik „metryczka psa” → przebieg wizyty
(4 kroki) → galeria metamorfoz (przed/po) → opinie „mówią psy” → zasady salonu →
kontakt z mapą i godzinami → stopka.

## Stack

Astro 5 + Tailwind CSS 4 (`@tailwindcss/vite`), one-page, statyczny build.

```bash
npm install
npm run dev     # podgląd lokalny
npm run build   # build produkcyjny do dist/
```

Hosting: Vercel (Astro wykrywany automatycznie, output `dist/`).

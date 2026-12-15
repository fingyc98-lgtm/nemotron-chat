# Nemotron Chat

Chat s AI Nemotron (NVIDIA) zdarma přes OpenRouter – text i fotky. Funguje v prohlížeči
a jde přidat na plochu iPhonu i Androidu jako aplikace.

## Jak začít (každý uživatel sám)

1. Otevři odkaz na aplikaci.
2. Na iPhonu v **Safari**: tlačítko Sdílet (čtvereček se šipkou) → **Přidat na plochu**.
   Na Androidu v **Chrome**: menu ⋮ → **Přidat na plochu / Instalovat aplikaci**.
3. Spusť aplikaci z plochy. Při prvním spuštění vlož svůj klíč z
   [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys)
   (přihlášení třeba přes Google → Create API Key → Credit limit **0** → zkopírovat).

Klíč, chaty i nastavení zůstávají jen v daném zařízení. Každý má mít vlastní klíč.

## Soukromí

U modelů zdarma NVIDIA ukládá zprávy a fotky a může na nich trénovat.
Neposílej doklady, hesla ani soukromé fotky.

## Úpravy

Celá aplikace je statická (`index.html`, `sw.js`, `manifest.webmanifest`, ikony).
Po změně souborů zvyš `VERSION` v `sw.js`, ať se telefonům stáhne nová verze.

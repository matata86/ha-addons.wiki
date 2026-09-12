# Řešení problémů

## Luna po instalaci nejde spustit / hned padá

Nejčastější příčina je chybějící binárka. Zkontroluj, že ve sdílené složce HA je soubor přesně na cestě `share/luna/luna-<amd64|aarch64|armv7>` podle architektury tvého Home Assistantu (viz [Luna — Binárka Luny](Luna#binárka-luny)). Log addonu (záložka **Log**) napíše, kterou architekturu čekal a jestli soubor našel.

## Stremio odmítá adresu doplňku

Stremio v LAN **vyžaduje HTTPS** — použij adresu z `https_port` (výchozí 7127), tvaru `https://192-168-x-y.my.local-ip.co:7127/…`, ne obyčejné HTTP. Tu HTTP adresu (port 7126) je naopak potřeba pro Nuvio a Kodi (Nokturno) — je to schválně jinak pro každého klienta, ne omyl.

## Setup stránka Luny (`/setup`) se nenačte

- Ověř, že addon opravdu běží (Supervisor → Luna → má být "Started").
- Addon poslouchá v `host_network` — pokud máš na síti firewall/VLAN oddělující HA od zbytku sítě, ověř, že porty 7126/7127 jsou z klientského zařízení dosažitelné.

## Po výměně binárky se nic nezměnilo

Restartuj addon — binárku ze sdílené složky si natahuje jen při startu, ne za běhu.

## Nuvio hlásí chybu při načtení Sosáče (`JsonArray is not a JsonPrimitive` apod.)

Přesně tohle řeší [Sosáč proxy](Sosac-proxy) — nainstaluj ji a v Nuviu použij její adresu (`http://IP-HA:7128/manifest.json…`) místo originální adresy Sosáče.

## Sosáč proxy — v Nuviu pořád nic

- Zkontroluj, že originální Sosáč doplněk je v Nuviu **odinstalovaný** (ne jen vypnutý) — dvě registrace téhož manifestu občas dělají zmatek.
- Ověř `user_id` — musí být přesně ta hodnota za `?userId=` z tvé Stremio adresy Sosáče, ne ID účtu odjinud.

## Nic z tohohle nepomohlo

Nahlas to na [Issues](https://github.com/matata86/ha-addons/issues) — napiš, který addon, jeho verzi (Supervisor → addon → Info) a architekturu Home Assistantu.

# FNS addons — wiki

Doplňky pro Home Assistant kolem českého streamování. Společně s Kodi doplňkem [Nokturno](https://github.com/matata86/plugin.video.nokturno) tvoří jeden celek: **Luna** běží jednou na Home Assistantu a obslouží Stremio, Nuvio i Kodi v celé domácnosti.

| Addon | K čemu |
|---|---|
| **[Luna: Absolute Cinema](Luna)** | server pro Stremio/Nuvio/Kodi — přehrávání z WebShare, TMDB katalogy, rozpoznaná kvalita a jazyky. Jedna instalace pro celou síť, HTTP i HTTPS. |
| **[Sosáč proxy pro Nuvio](Sosac-proxy)** | opravuje odpovědi Stremio doplňku Sosáč TV tak, aby je přečetl striktní parser Nuvia — bez ní se v Nuviu nenačte detail titulu. |

## Architektura

```
              ┌────────────────────────── Home Assistant ──────────────────────────┐
WebShare ───▶ │  Luna (7126 HTTP / 7127 HTTPS)      Sosáč proxy (7128) ───▶ stremio.sosac.tv
              └───────┬───────────────┬────────────────────┬───────────────────────┘
                      │               │                    │
                 Stremio (HTTPS)   Nuvio (HTTP)      Kodi – Nokturno (HTTP)
```

Luna je jeden server, ale funguje současně jako zdroj pro tři různé kliency — Stremio (přes HTTPS, to vyžaduje), Nuvio a Kodi doplněk [Nokturno](https://github.com/matata86/plugin.video.nokturno) (oběma stačí obyčejné HTTP).

## Stránky

- **[Instalace](Instalace)** — přidání repozitáře do Home Assistantu
- **[Luna: Absolute Cinema](Luna)** — binárka, architektury, nastavení, setup stránka, provoz i bez Home Assistantu
- **[Sosáč proxy pro Nuvio](Sosac-proxy)** — k čemu slouží, nastavení, provoz i bez Home Assistantu
- **[Řešení problémů](Reseni-problemu)**

## Odkazy

- Repozitář: <https://github.com/matata86/ha-addons>
- Oficiální vlákno o Luně: <https://stremio.cz/d/47-luna-absolute-cinema-addon-pro-prehravani-sifrovaneho-obsahu-z-webshare>
- Kodi doplněk Nokturno (klient Luny): <https://github.com/matata86/plugin.video.nokturno>
- HA integrace Nokturno: <https://github.com/matata86/nokturno-ha>

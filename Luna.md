# Luna: Absolute Cinema

Server pro Stremio, Nuvio i Kodi (doplněk [Nokturno](https://github.com/matata86/plugin.video.nokturno)) — přehrávání z WebShare, TMDB katalogy, rozpoznaná kvalita a jazyky u nalezených streamů. Jedna instalace na Home Assistantu obslouží všechny klienty v celé síti najednou.

**Co Luna dělá a jak funguje princip přehrávání šifrovaného obsahu z WebShare je popsané na oficiálním vlákně:** [Luna: Absolute Cinema — addon pro přehrávání šifrovaného obsahu z WebShare (stremio.cz)](https://stremio.cz/d/47-luna-absolute-cinema-addon-pro-prehravani-sifrovaneho-obsahu-z-webshare). Tenhle addon je jen pohodlný obal — spouští přesně tu binárku, o které je řeč na fóru, jako službu Home Assistantu. Vlákno je i místo, odkud se **binárka Luny stahuje** (viz níž) a kam patří obecné dotazy k provozu/aktualizacím samotné Luny.

## Binárka Luny

Luna není volně šiřitelná, addon ji sám o sobě neobsahuje. Stáhni ji z fóra [stremio.cz](https://stremio.cz/d/47-luna-absolute-cinema-addon-pro-prehravani-sifrovaneho-obsahu-z-webshare) podle architektury svého Home Assistantu:

| Architektura HA | Soubor z fóra | Ulož jako |
|---|---|---|
| **amd64** (PC, Intel NUC, většina VM) | `luna-x_y_z-linux-amd64` | `share/luna/luna-amd64` |
| **aarch64** (64bit HAOS — dnes většina Raspberry Pi instalací) | `luna-x_y_z-linux-arm64` | `share/luna/luna-aarch64` |
| **armv7** (32bit HAOS, starší Raspberry Pi) | `luna-x_y_z-linux-arm` | `share/luna/luna-armv7` |

Soubor nahraj přes Samba addon do sdílené složky HA, do podsložky `luna` (tedy `share/luna/…`), pod názvem podle tabulky výše. Klidně tam nahraj **všechny tři najednou** — addon při startu sám zjistí architekturu HA (`uname -m`) a použije odpovídající soubor, ostatní ignoruje. Jedna sdílená složka tak funguje pro všechny instalace v síti bez ohledu na to, na jakém HW běží. Starší jednoarchové instalace mohou dál používat `share/luna/luna` (bez přípony) jako zálohu, když soubor pro danou architekturu chybí.

Alternativa bez Samby: vyplň v nastavení **`luna_binary_url`** — přímou adresu ke stažení (např. z vlastního NAS/webu). Obsahuje-li adresa `{arch}`, addon ho při stahování nahradí za `amd64`/`aarch64`/`armv7` podle zjištěné architektury — jedna URL tak může mířit na všechny varianty najednou.

Addon si binárku uloží do `/data` a při každém startu ji ze sdílené složky obnoví, pokud se změnila — aktualizace Luny na novou verzi = jen přepsat soubor(y) ve `share/luna/` a restartovat addon.

## Nastavení

| Volba | Výchozí | Význam |
|---|---|---|
| **Adresa ke stažení binárky** (`luna_binary_url`) | prázdné | Použije se, když binárka chybí ve `/share/luna/`. Podporuje `{arch}` jako zástupný symbol. |
| **Architektura binárky** (`luna_arch`) | `auto` | `auto` = podle HW Home Assistantu, nebo vynuceně `amd64` / `aarch64` / `armv7` (např. pro test jiné architektury). |
| **Port** (`port`) | `7126` | HTTP port — stačí pro Nuvio a Kodi (Nokturno). |
| **HTTPS port** (`https_port`) | `7127` | HTTPS port — **Stremio v LAN jiné než HTTPS nepřijme.** |
| **Povolit HTTPS** (`enable_https`) | zapnuto | Zapíná HTTPS s certifikátem `local-ip.co`. |
| **Vypnout autoaktualizaci** (`no_update`) | zapnuto | Vypne autoaktualizaci uvnitř samotné Luny — verzi řídíš výměnou binárky v `share/luna/`. |

Addon běží v **`host_network`** (ne v izolované síti Dockeru) — je to nutnost: Luna nabízí instalační adresu doplňku podle IP, na které poslouchá, a v bridge síti by nabídla vnitřní IP kontejneru, ne skutečnou adresu Home Assistantu v LAN.

## Použití

Po spuštění addonu otevři jeho webové rozhraní (tlačítko **Otevřít webové rozhraní**, nebo přímo `http://IP-HA:7126/setup`) a přihlas WebShare. Setup je průvodce o třech krocích:

### 1. Vyberte přehrávač

![Vyberte přehrávač](images/setup-vyberte-prehravac.png)

Kam se mají doplňky nainstalovat — **Stremio** nebo **Nuvio** (obojí umí vygenerovat instalační odkazy/QR rovnou pro danou aplikaci). Dole je i **Ruční instalace** — vygeneruje adresy bez přihlášení do konkrétní appky, což je přesně to, co potřebuješ pro **Kodi doplněk Nokturno** nebo **HA integraci Nokturno** (ty se Stremiem/Nuviem nemají nic společného, chtějí jen adresu serveru).

### 2. Konfigurace

![Konfigurace Luny](images/setup-konfigurace.png)

Priority jazyka zvuku a titulků (přetahováním pořadí) a přepínače pod nimi. Tahle sekce mění, co přesně Luna vrací jako metadata a streamy — a promítne se to i do Nokturna (Kodi i HA). Luna totiž **není jeden doplněk, ale tři samostatné Stremio addony na stejném tokenu** (viz krok 3 níže) a část těchto přepínačů přímo řídí, které z nich vůbec běží — ověřeno přímo dotazem na manifest jednotlivých adres:

- **Vyhledávání obsahu** — zapíná/vypíná addon **Luna: Search** (fulltextové hledání na WebShare podle názvu titulu). V Kodi doplňku tomu odpovídá přepínač *Hledat i fulltextem na WebShare* — ale to je jen žádost z klienta; pokud je tahle volba v Luně vypnutá, `/search/…` adresa nic nevrátí bez ohledu na nastavení v Kodi/HA.
- **Katalog** — zapíná/vypíná addon **Luna: Metadata** (TMDB katalogy typu Trendy, Populární, Podle žánru… a detail titulu). Bez něj Nokturno u zdroje Luna nedostane žádná metadata, jen streamy.
- **Jazyk katalogu** — jazyk, ve kterém **Luna: Metadata** vrací názvy, popisy a žánry (např. Čeština → `cs-CZ`). Přímo ovlivňuje, jestli budou popisy filmů z Luny česky, nebo anglicky.
- **Zobrazit vlajky místo kódů** — potvrzeno na živých datech: zapnuté posílá jazyk přímo jako vlaječku (`🇨🇿 5.1 · 🇬🇧 7.1`) místo textového kódu. Kodi doplněk i HA integrace si to samy převedou zpátky na `CZ`/`EN`, takže na výsledném zobrazení v Nokturnu tahle volba nic nemění.
- **Zobrazit skóre shody u streamů** — potvrzeno na živém příkladu: nejistá shoda (např. soubor s jinou stopáží, než čeká metadata) dostane u kvality viditelné procento, `🔎︎ 60%`; jistá shoda (stejná stopáž) žádné procento nemá.
- **Zobrazit originální audio stopu u streamů** — podle názvu má nabídnout i needitovanou/originální stopu tam, kde ji soubor má, ne jen tu vybranou podle priority jazyka. Tohle se mi nepodařilo ověřit na živých datech stejně jistě jako předchozí dvě — vyžadovalo by to přepnout volbu na produkčním serveru a riskovat dočasnou změnu chování pro Kodi i HA, které ho teď používají.
- **Nahradit Cinemeta** — týká se jen Stremia/Nuvia (nabídne Lunu jako náhradu vestavěného addonu Cinemeta); na Nokturno nemá vliv, to si metadata bere vždy přímo z `Luna: Metadata` bez ohledu na tenhle přepínač.

Po úpravě je potřeba potvrdit **Uložit konfiguraci** dole na stránce.

### 3. Ruční instalace — adresy pro Kodi/HA

![Ruční instalace](images/setup-rucni-instalace.png)

Tři adresy, každá jiná Stremio "podslužba" stejného serveru: **Luna: Metadata**, **Luna: Absolute Cinema**, **Luna: Search**. **Pro Kodi doplněk Nokturno i HA integraci je jedno, kterou z nich zkopíruješ** — všechny tři vedou na stejný server se stejným přístupovým tokenem, liší se jen tím, na kterou konkrétní část protokolu ukazují. Nokturno si z vložené adresy samo vytáhne jen token a adresu serveru, zbytek cesty ho nezajímá.

Doporučení: vezmi prostřední — **"Luna: Absolute Cinema"** (tlačítko **Kopírovat**) — a vlož ji celou do:

- **Kodi doplněk**: Nastavení → Luna → *Adresa doplňku nebo token ze setu* (viz [wiki Kodi doplňku](https://github.com/matata86/plugin.video.nokturno/wiki/Zdroje-a-nastaveni#luna-absolute-cinema)).
- **HA integrace**: Nastavení integrace → *Luna — adresa serveru* / *token* (viz [wiki HA integrace](https://github.com/matata86/nokturno-ha/wiki/Nastaveni#účty-a-zdroje)).

**Stremio v LAN** (mimo Kodi/HA) navíc vyžaduje HTTPS adresu z kroku 1, tvaru `https://192-168-x-y.my.local-ip.co:7127/…` — obyčejnou HTTP adresu odmítne.

## Bez Home Assistantu

Luna je jedna binárka, Home Assistant je jen pohodlný obal. Stejný soubor (nebo verze pro Windows/macOS z fóra) spustíš přímo na libovolném počítači, který běží nepřetržitě — NAS, Raspberry Pi, mini PC:

```bash
chmod +x luna-1_6_0-linux-amd64
./luna-1_6_0-linux-amd64 --https --no-update
```

Setup najdeš na `http://<IP-počítače>:7126/setup`, HTTPS pro Stremio na `https://<IP-s-pomlčkami>.my.local-ip.co:7127/setup`. Parametry `--port`, `--https-port`, `--https` viz `luna --help`.

**Aby běžela pořád (Linux, systemd):**

```ini
# /etc/systemd/system/luna.service
[Unit]
Description=Luna Absolute Cinema
After=network-online.target

[Service]
ExecStart=/opt/luna/luna --https --no-update
WorkingDirectory=/opt/luna
Restart=always

[Install]
WantedBy=multi-user.target
```

`sudo systemctl enable --now luna`

**Docker** (např. na NAS) — binárka je statická, stačí minimální image s host sítí:

```yaml
services:
  luna:
    image: alpine:3
    container_name: luna
    restart: unless-stopped
    network_mode: host      # Luna musí vidět skutečnou IP kvůli instalační adrese doplňku
    volumes:
      - ./luna:/luna:ro
      - ./data:/root
    command: /luna --https --no-update
```

Windows/macOS: stáhni zip pro svou platformu z fóra a spusť aplikaci — má stejné `/setup`.

Pokračuj na [Řešení problémů](Reseni-problemu), nebo zpět na [Domů](Home).

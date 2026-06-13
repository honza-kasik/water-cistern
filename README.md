# Měření hladiny vody v nádrži na dešťovku

ESPHome konfigurace v `esphome/destovka-hladina.yaml` je připravená pro desku Olimex ESP32-POE nebo ESP32-POE-ISO s ESP32 WROOM, napájenou přes PoE. Komunikace je pouze přes Ethernet a nativní ESPHome API pro Home Assistant.

## Co konfigurace vytváří

Po přidání do Home Assistantu budou dostupné hlavně tyto entity:

- `Napětí čidla` - filtrované napětí z analogového čidla na `GPIO35`
- `Hladina vody` - přepočet napětí na výšku vodního sloupce v metrech
- `Zaplnění nádrže` - přepočet na procenta `0-100 %` pro vodorovný válec
- restart tlačítko, uptime senzor, ESPHome verze a IP adresa

Výchozí kalibrační hodnoty jsou jen startovací příklad. Před ostrým používáním upravte `v_empty`, `v_full` a `tank_height_m` v souboru `esphome/destovka-hladina.yaml`. U vodorovné válcové nádrže nastavte `tank_height_m` na vnitřní průměr válce, tedy maximální svislou výšku vody.

Pro použitý výkres nádrže je hlavní rozměr válce `Ø2194 mm`, takže konfigurace používá:

```yaml
tank_height_m: "2.194"
```

Celková výška `2330 mm` zahrnuje horní hrdlo/nástavec a pro výpočet hladiny ve válci se nepoužívá.

## Zapojení

| Olimex ESP32-POE / ESP32-POE-ISO | Tlakové čidlo |
| --- | --- |
| `+5V` | `VCC` |
| `GND` | `GND` |
| `GPIO35` | `OUT` |

Výstup čidla musí být v rozsahu `0-3.3 V`. Na ADC vstup ESP32 nesmí přijít více než `3.3 V`, jinak hrozí poškození desky.

Doporučené doplnění vstupu:

- sériový odpor `1-4.7 kΩ` mezi `OUT` čidla a `GPIO35`
- kondenzátor `100 nF` z `GPIO35` na `GND`

Použitý ADC pin je `GPIO35` z ADC1. Nepoužívejte ADC2 piny, protože jsou na ESP32 problematické při současném použití rádia; tato konfigurace Wi-Fi vůbec nepoužívá. `GPIO35` je zvolený místo `GPIO36`, protože v tomto zapojení má `GPIO36` pull-up `2.2 kΩ`.

## Ethernet

Konfigurace používá PHY `LAN8720`:

- `MDC`: `GPIO23`
- `MDIO`: `GPIO18`
- `Clock`: `GPIO17_OUT`
- `phy_addr`: `0`
- `power_pin`: `GPIO12` s `ignore_strapping_warning`

## Použití přes lokální ESPHome CLI

Nainstalujte ESPHome podle dokumentace projektu, případně přes `pipx`:

```bash
pipx install esphome
```

Ověřte konfiguraci:

```bash
esphome config esphome/destovka-hladina.yaml
```

První nahrání proveďte typicky přes USB, protože zařízení ještě nemá firmware s OTA:

```bash
esphome run esphome/destovka-hladina.yaml
```

Po prvním nahrání připojte desku k PoE/Ethernet síti. Další aktualizace už půjdou přes Ethernet OTA stejným příkazem:

```bash
esphome run esphome/destovka-hladina.yaml
```

Pokud ESPHome nenajde zařízení přes `.local`, použijte IP adresu:

```bash
esphome run esphome/destovka-hladina.yaml --device 192.168.1.50
```

## Použití v Home Assistant ESPHome add-onu

1. Zkopírujte obsah `esphome/destovka-hladina.yaml` do nové konfigurace v ESPHome add-onu.
2. Ponechte vypnutou Wi-Fi; konfigurace používá pouze `ethernet`.
3. Připojte desku přes USB pro první nahrání, nebo nahrajte firmware lokálně přes ESPHome CLI.
4. Po startu na Ethernetu by se zařízení mělo objevit v Home Assistantu jako ESPHome zařízení.
5. Přidejte ho přes `Nastavení -> Zařízení a služby -> Přidat integraci -> ESPHome`, pokud se nenabídne automaticky.

Nativní ESPHome API je v konfiguraci zapnuté sekcí `api:`, takže není potřeba MQTT.

## Kalibrace

1. Nahrajte konfiguraci do ESP32.
2. Změřte hodnotu napětí při prázdné nádrži a nastavte substitution `v_empty`.
3. Změřte hodnotu napětí při plné nádrži a nastavte substitution `v_full`.
4. Nastavte substitution `tank_height_m` podle maximální výšky vodního sloupce v metrech. U vodorovného válce je to jeho vnitřní průměr.

Výpočet používá poměr:

```text
ratio = (voltage - v_empty) / (v_full - v_empty)
```

Poměr se omezí na rozsah `0..1`. Hladina vody v metrech se počítá lineárně:

```text
hladina_m = ratio * tank_height_m
```

Zaplnění nádrže v procentech se pro vodorovný válec nepočítá lineárně podle výšky. Konfigurace používá plochu kruhové úseče:

```text
zaplnění = (acos(1 - 2 * ratio) - (1 - 2 * ratio) * sqrt(4 * ratio * (1 - ratio))) / pi * 100
```

To znamená, že při poloviční výšce je nádrž na `50 %`, ale blízko dna a horní hrany se procenta mění pomaleji než výška.

Příklad upravených hodnot v konfiguraci:

```yaml
substitutions:
  v_empty: "0.42"
  v_full: "2.87"
  tank_height_m: "1.65"
```

Po změně kalibrace znovu nahrajte firmware přes ESPHome. Hodnota `Napětí čidla` pomůže najít reálné napětí pro prázdnou a plnou nádrž.

## Secrets

Soubor `secrets.example.yaml` je jen ukázka. Tato konfigurace ve výchozím stavu nepoužívá žádná hesla, tokeny ani API klíče.

Pokud později přidáte citlivé hodnoty, uložte je do vlastního `secrets.yaml` a nedávejte ho do Gitu.

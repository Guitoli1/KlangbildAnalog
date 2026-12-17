# Klangbild Analog

Analoges Eimerketten-Delay (BBD) wie die klassischen Bodentreter: warme, mit jeder Wiederholung dunkler werdende Echos,
leichte Modulation, Oszillation bei voll aufgedrehten Wiederholungen. Audio Unit für Logic Pro (außerdem VST3 und Standalone),
gebaut mit [JUCE](https://juce.com). Auch im **Klangbild Kanalzug** als Pedal-Steckplatz.

![Klangbild Analog](docs/screenshot.png)

## Bedienung

| Regler | Wirkung |
|---|---|
| **Zeit** | 20 – 900 ms; Änderungen gleiten wie beim echten Pedal (Tonhöhen-Ziehen) |
| **Wiederholungen** | 0 – 110 % Rückführung – ab 100 % kippt das Delay in die Oszillation (Dub) |
| **Notenwert** | im Songtempo (ZEIT: IM TAKT): 1/2 · 1/4 punktiert · 1/4 · 1/8 punktiert · 1/4 Triole · 1/8 · 1/16; zu lange Zeiten werden halbiert |
| **Ton** | dunkel ↔ hell; mit Eimerkette werden lange Zeiten automatisch dunkler (wie beim Original) |
| **Modulation / Mod.-Tempo** | Tonhöhenschwanken der Echos, 0,1 – 6 Hz |
| **Mix** | Delay-Pedal-Mischung: das trockene Signal bleibt bis 50 % voll erhalten |
| **Wiederholungen: Ping-Pong** | Echos springen zwischen links und rechts |
| **Charakter** | *WARM*: Eimerkette mit Sättigung und begrenzter Bandbreite · *KLAR*: sauberes Digital-Delay |
| **Ausgang** | ±12 dB |

### Presets
Standard · Slapback – Rockabilly & Blues · Blues-Solo – warmes Echo · Soul-Ballade – 1/4 im Takt · Rhythmus – 1/8 punktiert ·
Ping-Pong – breit · Gesang – dezentes Echo · Ambient – lang & moduliert · Dub – kippt in die Oszillation · Wobble – schwankende Kassette ·
Klar – ohne Eimerkette

## Installation in Logic Pro

Am einfachsten über den [Klangbild-Installer](https://github.com/Guitoli1/KlangbildInstaller):

```bash
curl -fsSL https://raw.githubusercontent.com/Guitoli1/KlangbildInstaller/main/install.sh | bash
```

## Selbst bauen

```bash
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

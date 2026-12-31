# Life is Good

<img src="pack.png" alt="Paketbild von Life is Good" width="160" align="right">

**Buchdesign 1.7.10 für Minecraft Java 26.4**

Ein gemeinsames Ressourcenpaket für den Server Life is Good. Es enthält die Menüs für Abenteurerbuch, Bank, Marktplatz, Gilde, Verzauberungen und Geisterwelt sowie Totems, die Pneuma-Blume und 18 MehrTrims-Sets.

**Nutzung ausschließlich auf dem Originalserver Life is Good.** Das Ressourcenpaket ist kein frei nutzbares oder Open-Source-Paket. Andere Serverbetreiber dürfen die eigenen geschützten Bestandteile ohne ausdrückliche Freigabe weder nutzen noch weitergeben oder in eigene Pakete übernehmen. Der öffentliche Download dient ausschließlich der Spielteilnahme auf Life is Good. [Nutzungsbedingungen](LICENSE-LIFE-IS-GOOD.txt) und [Herkunftsnachweis](HERKUNFT.txt).

[**Ressourcenpaket herunterladen · ZIP · 41,86 MB**](https://github.com/Lugnar/Life_is_Good/releases/download/v1.7.10/Life_is_Good-Buchdesign-1.7.10-26.4.zip)

Version 1.7.10 zeigt gesperrte Kategorien im Sammelalbum mit grauen Symbolen an. [Alle Änderungen](VERSION.md) · [Vorherige Version 1.7.7](https://github.com/Lugnar/Life_is_Good/releases/tag/v1.7.7)

## Für Spieler

Wenn der Server den Download anbietet, kannst du das Paket direkt in Minecraft annehmen. Zur manuellen Installation für den Originalserver Life is Good die ZIP ungeöffnet in den Ordner `resourcepacks` kopieren und unter **Optionen → Ressourcenpakete** aktivieren. Ältere Einzelpakete deaktivieren.

## Für den Originalserver (Betreiber)

Den Server stoppen und die vorhandenen Einstellungen sichern. In `server.properties` diese beiden Werte ersetzen. Jede Einstellung sollte nur einmal vorkommen.

```properties
resource-pack=https://github.com/Lugnar/Life_is_Good/releases/download/v1.7.10/Life_is_Good-Buchdesign-1.7.10-26.4.zip
resource-pack-sha1=96b22fbd3e4af5d9f3313eca181d0a9480a93068
```

Wenn `server.properties` das Paket verteilt, im bestehenden Abschnitt von `plugins/ExpBank/config.yml` das zweite Downloadangebot ausschalten.

```yaml
market-resource-pack:
  enabled: true
  offer-on-join: false
  local-by-default: true
```

Die Plugins bleiben auf dem Server. Prüfe bei einer Erkennung über die Prüfsumme auch die Einstellungen von BookSkin. Nach dem Neustart mit einem frisch verbundenen Spieler die Buchmenüs und die drei Verzauberungsbücher prüfen.

## Dateiprüfung

| Eigenschaft | Wert |
| --- | --- |
| Dateiname | `Life_is_Good-Buchdesign-1.7.10-26.4.zip` |
| Größe in Bytes | 41 862 630 |
| SHA-1 | `96b22fbd3e4af5d9f3313eca181d0a9480a93068` |
| SHA-256 | `27a6602bb0066342d97057db8505046e09ec5c197ad14210503b20d2e2a8d0f2` |

Verwende den Direktdownload oben. Die Schaltfläche **Code → Download ZIP** lädt das Repository mit einer anderen Ordnerstruktur und Prüfsumme.

Inoffizielles Minecraft-Ressourcenpaket. Keine Verbindung zu Mojang oder Microsoft.

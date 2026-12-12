# TeaDB

Shopware-6.7-Projekt für eine Tee-Datenbank. Produkte bekommen Angaben zur Zubereitung (Gefäßgröße, Menge, Temperatur, Ziehzeiten), die im Storefront auf der Detailseite und in den Produktkarten angezeigt werden.

## Voraussetzungen

- [DDEV](https://ddev.com) (Projekttyp `shopware6`, PHP 8.4, nginx-fpm)
- Shopware `6.7.17.0`

## Setup

```bash
ddev start
ddev composer install
ddev exec bin/console plugin:refresh
ddev exec bin/console plugin:install -a TeaDb TeaDbTheme
ddev exec bin/console theme:change TeaDbTheme --all
ddev exec bin/console cache:clear
```

## Plugins

Beide Plugins liegen als Static Plugins unter `custom/static-plugins/` und sind im `composer.json` per Path-Repository eingebunden. Sie werden nach `vendor/teadb/` verlinkt.

| Plugin       | Composer-Paket       | Aufgabe                               |
|--------------|----------------------|---------------------------------------|
| `TeaDb`      | `teadb/tea-db`       | Zusatzfelder für die Zubereitung      |
| `TeaDbTheme` | `teadb/tea-db-theme` | Storefront-Theme, Ausgabe der Felder  |

### TeaDb

Legt das Zusatzfeld-Set `teadb_brewing` (Zubereitung) für Produkte an:

| Technischer Name      | Typ  | Label (de-DE) | Label (en-GB) |
|-----------------------|------|---------------|---------------|
| `teadb_binding_size`  | text | Gefäßgröße    | Vessel size   |
| `teadb_amount_of_tea` | text | Menge         | Amount        |
| `teadb_temperature`   | int  | Temperatur    | Temperature   |
| `teadb_times`         | text | Ziehzeiten    | Brewing Times |

Definiert in `custom/static-plugins/TeaDb/src/Resources/config/custom-fields.xml`. Änderungen an der Datei werden mit `ddev exec bin/console plugin:update TeaDb` in die Datenbank übernommen. Felder, die nicht mehr in der XML stehen, werden dabei gelöscht. Werte, die bereits an Produkten gespeichert sind, werden bei einer Umbenennung nicht mitgeändert.

### TeaDbTheme

Storefront-Theme auf Basis von `@Storefront`. Die Zusatzfelder werden in diesen Templates ausgegeben:

| Template                                                                                                      | Ausgabe        |
|---------------------------------------------------------------------------------------------------------------|----------------|
| `custom/static-plugins/TeaDbTheme/src/Resources/views/storefront/component/product/description.html.twig`     | Detailseite    |
| `custom/static-plugins/TeaDbTheme/src/Resources/views/storefront/component/product/card/box-standard.html.twig` | Produktkarte |

Wird ein Feld umbenannt, müssen diese Templates mit angepasst werden.

Styles liegen unter `custom/static-plugins/TeaDbTheme/src/Resources/app/storefront/src/scss/`, Assets unter `.../src/assets/`.

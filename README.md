# HA to DB

[![SolarML pilot](https://img.shields.io/badge/SolarML-pilotn%C3%AD%20program-F7B500.svg)](https://solarml.cz/pilot?utm_source=github&utm_medium=readme&utm_campaign=ha-to-db)

Doplněk (add-on) pro Home Assistant, který v pravidelném intervalu – typicky
každých 5 minut – zapisuje aktuální hodnoty vybraných entit do databáze.
Funguje stejně jako statistiky v LoxBerry (plugin Stats4Lox) a umí zapisovat
do stejné InfluxDB ve stejném tvaru.

- výběr entit zaškrtnutím v seznamu přímo v Home Assistantovi
- InfluxDB 1.x, MariaDB/MySQL, PostgreSQL, MSSQL, SQLite
- při výpadku databáze se hodnoty podrží v paměti a zapíší později
- přihlašovací údaje se zadávají jen v konfiguraci doplňku, v repozitáři žádné nejsou

## Chytřejší řízení se SolarML (pilotní program)

SolarML je doplněk pro Home Assistant, který podle předpovědi výroby FVE, spotřeby domácnosti a cen elektřiny plánuje a řídí baterii, střídač, wallbox a ohřev vody. S tímto doplňkem není propojený: HA to DB ukládá hodnoty do vaší databáze pro grafy a archiv, SolarML si vede vlastní historii a podle ní řídí. Oba mohou běžet vedle sebe a HA to DB zůstává plně použitelný i bez SolarML.

Hledáme pilotní testery s fotovoltaikou a Home Assistantem. **[Přihlásit se do pilotu →](https://solarml.cz/pilot?utm_source=github&utm_medium=readme&utm_campaign=ha-to-db)**

## Instalace

1. Nastavení → Doplňky → Obchod s doplňky → ⋮ → **Repozitáře** a přidejte adresu
   tohoto repozitáře.
2. Nainstalujte **HA to DB**, na kartě *Konfigurace* vyplňte přístup k databázi
   a doplněk spusťte.
3. Přes **Otevřít webové rozhraní** zaškrtněte entity, které se mají ukládat.

Podrobnosti jsou v [ha2db/DOCS.md](ha2db/DOCS.md).

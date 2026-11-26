# Video Game Sales — Power BI Dashboard

**English** · [Español](#español)

An interactive Power BI dashboard on four decades of video game sales (1980–2015): which publishers, games, platforms, genres and regions drove the market. Built as a Power BI Project (PBIP) with HTML-rendered visuals written in DAX: a publisher wall, a rotating globe by region, a publisher detail panel and a "favorite games by era" strip.

![Video Game Sales dashboard](images/walkthrough/video_game_sales.png)

## Features
- **Publisher wall:** top 20 publishers by global units, each a clickable tile with its logo; selecting a tile drives the publisher panel.
- **Globe + region chips:** pick North America, Europe or Japan and the globe rotates to that region, while the KPI strip, favorite games and top 5 follow the selection.
- **Publisher panel:** total units, YoY change, average YoY growth (2006–2015), sales by year sparkline and favorite platforms by decade, following the selected region.
- **Favorite games over the years:** best-selling title of each era with cover art, region-aware.
- **Top 5 games**, **KPI strip** (total units, leading genre, average YoY growth) and a region tooltip page.
- **"See tutorial"** guided overlay built with bookmarks and a step selector.

## Model
- **PBIP / TMDL / PBIR**, import mode, Power Query M.
- Tables: `factGames`, `dimPublisher`, `dimYear`, `dimGame`, `Region`, `factRegionSales` (unpivoted NA / EU / JP / Other), `Globe View`, `Tutorial Step`, and a `Metrics` measures table with display folders.
- Parameters: `Data Folder`, `Top N Publishers` (15), `Last Full Year` (2015).
- Cleaning rules: publisher variants merged (e.g. Sony Computer Entertainment Europe / America → Sony Computer Entertainment; Square / SquareSoft → Square Enix); missing years kept as `Unknown`; 2016 is partial, so yearly totals count 1980–2015.
- Logo and cover columns are image URLs (Wikimedia / Wikipedia) used by the HTML measures.

## Exploratory analysis
A separate write-up with findings and charts is in [`docs/analysis.md`](docs/analysis.md).

| | |
|---|---|
| ![Global sales by year](images/analysis/01_global_sales_by_year.png) | ![Top publishers](images/analysis/02_top_publishers.png) |
| ![Genre share by region](images/analysis/03_genre_share_by_region.png) | ![Platforms over time](images/analysis/05_platforms_over_time.png) |

Key numbers (1980–2015): 8,749M units sold; North America 49% of units, Europe 27%, Japan 15%; Nintendo leads with ~1,781M units; global sales peaked in 2008 and fell 61% by 2015.

## Open it
1. Install the **HTML Content** custom visual if Power BI shows it as missing.
2. Open `VideoGameSales.pbip` in Power BI Desktop (enable the PBIP / TMDL preview features if asked).
3. Go to **Home › Transform data › Edit parameters** and set **Data Folder** to the full path of this repo's `data\` folder, **ending with a backslash** (the placeholder is `C:\Data\GamesSales\`).
4. **Refresh**.

## Data and credits
- Sales data: public **Video Game Sales** dataset compiled from VGChartz (16,598 platform-level records, units in millions). Included as `data/vgsales.csv`.
- Logos and cover art are loaded from Wikimedia / Wikipedia and belong to their respective owners. This is a non-commercial portfolio project.

**Author:** Josué Medina · [LinkedIn](https://www.linkedin.com/in/josuemed/) · [Portfolio](https://josmed18.github.io/JosueMedina.github.io/)

---

## Español

Dashboard interactivo de Power BI sobre cuatro décadas de ventas de videojuegos (1980–2015): qué editoras, juegos, plataformas, géneros y regiones movieron el mercado. Está construido como Power BI Project (PBIP) con visuales HTML generados en DAX: un muro de editoras, un globo que rota por región, un panel de detalle por editora y una franja de "juegos favoritos por época".

### Funcionalidades
- **Muro de editoras:** las 20 principales por unidades globales, cada una como mosaico con su logo; al seleccionarla se actualiza el panel de la editora.
- **Globo y chips de región:** al elegir Norteamérica, Europa o Japón el globo rota a esa región, y la franja de KPIs, los juegos favoritos y el top 5 siguen la selección.
- **Panel de editora:** unidades totales, variación interanual, crecimiento interanual promedio (2006–2015), ventas por año y plataformas favoritas por década, según la región elegida.
- **Juegos favoritos por época:** el título más vendido de cada época con su portada, según la región.
- **Top 5 de juegos**, **franja de KPIs** (unidades totales, género líder, crecimiento promedio) y página de tooltip por región.
- **Tutorial guiado** ("See tutorial") con marcadores y selector de pasos.

### Modelo
- **PBIP / TMDL / PBIR**, modo importación, Power Query M.
- Tablas de hechos y dimensiones (`factGames`, `dimPublisher`, `dimYear`, `dimGame`, `Region`, `factRegionSales`) y tabla de medidas `Metrics` con carpetas.
- Reglas de limpieza: unificación de variantes de editoras, años faltantes como `Unknown`, y 2016 excluido de los totales anuales por estar incompleto.

### Análisis exploratorio
El análisis con hallazgos y gráficos está en [`docs/analysis.md`](docs/analysis.md) (en inglés).

### Cómo abrirlo
1. Instala el visual personalizado **HTML Content** si Power BI lo muestra como faltante.
2. Abre `VideoGameSales.pbip` en Power BI Desktop.
3. Ve a **Inicio › Transformar datos › Editar parámetros** y cambia **Data Folder** a la ruta completa de la carpeta `data\` de este repositorio, **terminando en barra invertida** (el valor de ejemplo es `C:\Data\GamesSales\`).
4. **Actualiza** el modelo.

### Datos y créditos
- Datos de ventas: conjunto público **Video Game Sales** recopilado de VGChartz (16,598 registros por plataforma, unidades en millones), incluido como `data/vgsales.csv`.
- Logos y portadas se cargan desde Wikimedia / Wikipedia y pertenecen a sus respectivos dueños. Proyecto de portafolio sin fines comerciales.

**Autor:** Josué Medina · [LinkedIn](https://www.linkedin.com/in/josuemed/) · [Portafolio](https://josmed18.github.io/JosueMedina.github.io/)

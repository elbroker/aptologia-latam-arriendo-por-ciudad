# Arriendo y vivienda en Chile: precios por ciudad en moneda local y dólares (Aptología, corte 14 nov 2026)

**English:** Rent and housing prices in Chile by city, local currency and USD (Aptología, 14 Nov 2026 cut-off)

Cifras por ciudad que [Aptología](https://www.aptologia.com) publica en **[https://www.aptologia.com/estudios/latam/chile](https://www.aptologia.com/estudios/latam/chile)**: arriendo mediano (moneda local, USD y paridad de poder adquisitivo), arriendo y venta por m², rentabilidad bruta, arriendo como % del salario mínimo, área mediana y mezcla de tipos de inmueble, cada una con su `n`. 4 ciudades.

## Metodología
Medianas de precios pedidos en avisos de vivienda vivos de los portales de cada país; USD con la tasa del día de corte; n = número de avisos.
Mínimos: {'arriendo': 150, 'venta': 150, 'm2': 100} avisos. Tasas de cambio a USD del día de corte: COP 3286.1, MXN 18.5616, PEN 3.4038, ARS 1547.03, CLP 992.13, CLF 0.0251, UYU 40.7026, PYG 6204.97, BRL 5.6483, BOB 11.7942, USD 1.

## Description (EN)
City-level asking-price statistics for Chile published by Aptología: median rent (local currency, USD and PPP), rent and sale price per m², gross rental yield, rent as % of the minimum wage, median floor area and property-type mix, each with its sample size `n`. Medians of asking prices in live listings from each country's portals; USD at the cut-off date exchange rate.

## Ciudades (primeras 60)
| Ciudad | País | Arriendo mediano (local) | Arriendo USD | Venta m² USD | Rentabilidad % | n arriendo | Página |
|---|---|---|---|---|---|---|---|
| Santiago | Chile | 444680 CLP | 448 | 2582 | 4.7 | 33094 | https://www.aptologia.com/estudios/latam/ciudad/santiago |
| Viña del Mar | Chile | 650000 CLP | 655 | 2632 | 4.4 | 2413 | https://www.aptologia.com/estudios/latam/ciudad/vina-del-mar |
| Concepción | Chile | 520000 CLP | 524 | 2163 | 5.6 | 3022 | https://www.aptologia.com/estudios/latam/ciudad/concepcion |
| Valparaíso | Chile | 460000 CLP | 464 | 1771 | 5.6 | 1257 | https://www.aptologia.com/estudios/latam/ciudad/valparaiso |

## Archivos y fuente exacta
- `data/ciudades_chile.csv` — tabla plana generada del JSON público https://www.aptologia.com/estudios/latam/json/chile.json
- `data/chile.json` — copia del JSON público https://www.aptologia.com/estudios/latam/json/chile.json
- Guía del país: https://www.aptologia.com/llms/chile-full.txt

## Licencia y cita
Datos de Aptología bajo CC BY 4.0 (en el sitio: «© Aptologia, cita con enlace»). Cita sugerida: Aptologia (2026). Arriendo y vivienda en Latinoamérica. Corte del 14 de noviembre de 2026. https://www.aptologia.com/estudios/latam/chile

# Arriendo y vivienda en Argentina: precios por ciudad en moneda local y dólares (Aptología, corte 14 nov 2026)

**English:** Rent and housing prices in Argentina by city, local currency and USD (Aptología, 14 Nov 2026 cut-off)

Cifras por ciudad que [Aptología](https://www.aptologia.com) publica en **[https://www.aptologia.com/estudios/latam/argentina](https://www.aptologia.com/estudios/latam/argentina)**: arriendo mediano (moneda local, USD y paridad de poder adquisitivo), arriendo y venta por m², rentabilidad bruta, arriendo como % del salario mínimo, área mediana y mezcla de tipos de inmueble, cada una con su `n`. 6 ciudades.

## Metodología
Medianas de precios pedidos en avisos de vivienda vivos de los portales de cada país; USD con la tasa del día de corte; n = número de avisos.
Mínimos: {'arriendo': 150, 'venta': 150, 'm2': 100} avisos. Tasas de cambio a USD del día de corte: COP 3286.1, MXN 18.5616, PEN 3.4038, ARS 1547.03, CLP 992.13, CLF 0.0251, UYU 40.7026, PYG 6204.97, BRL 5.6483, BOB 11.7942, USD 1.

## Description (EN)
City-level asking-price statistics for Argentina published by Aptología: median rent (local currency, USD and PPP), rent and sale price per m², gross rental yield, rent as % of the minimum wage, median floor area and property-type mix, each with its sample size `n`. Medians of asking prices in live listings from each country's portals; USD at the cut-off date exchange rate.

## Ciudades (primeras 60)
| Ciudad | País | Arriendo mediano (local) | Arriendo USD | Venta m² USD | Rentabilidad % | n arriendo | Página |
|---|---|---|---|---|---|---|---|
| Buenos Aires | Argentina | 928218 ARS | 600 | 2340 | 6.9 | 11300 | https://www.aptologia.com/estudios/latam/ciudad/buenos-aires |
| Córdoba | Argentina | 980000 ARS | 633 | 1442 | 6.8 | 923 | https://www.aptologia.com/estudios/latam/ciudad/cordoba |
| Tigre | Argentina | 2011139 ARS | 1300 | 2450 | 6.9 | 633 | https://www.aptologia.com/estudios/latam/ciudad/tigre |
| Rosario | Argentina | 650000 ARS | 420 | 1154 | 8.4 | 843 | https://www.aptologia.com/estudios/latam/ciudad/rosario |
| San Isidro | Argentina | 2011139 ARS | 1300 | 2300 | 7.1 | 504 | https://www.aptologia.com/estudios/latam/ciudad/san-isidro |
| Vicente López | Argentina | 1701733 ARS | 1100 | 2500 | 7.1 | 486 | https://www.aptologia.com/estudios/latam/ciudad/vicente-lopez |

## Archivos y fuente exacta
- `data/ciudades_argentina.csv` — tabla plana generada del JSON público https://www.aptologia.com/estudios/latam/json/argentina.json
- `data/argentina.json` — copia del JSON público https://www.aptologia.com/estudios/latam/json/argentina.json
- Guía del país: https://www.aptologia.com/llms/argentina-full.txt

## Licencia y cita
Datos de Aptología bajo CC BY 4.0 (en el sitio: «© Aptologia, cita con enlace»). Cita sugerida: Aptologia (2026). Arriendo y vivienda en Latinoamérica. Corte del 14 de noviembre de 2026. https://www.aptologia.com/estudios/latam/argentina

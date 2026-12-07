<a href="https://arielgiamportone.github.io/en/projects/trawlkit/">
  <img src="assets/banner.webp" width="100%" alt="Trawl net model in Advanced Excel — design, sizing and optimisation of an FAO A-3 bottom trawl for 150–180 HP vessels in the Beagle Channel"/>
</a>

<p align="center">
  <a href="https://doi.org/10.13140/RG.2.2.32069.26080"><img src="https://img.shields.io/badge/Preprint-10.13140%2FRG.2.2.32069.26080-22d3ee?style=for-the-badge&labelColor=0b1120" alt="Preprint DOI"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC_BY_4.0-22d3ee?style=for-the-badge&labelColor=0b1120" alt="CC BY 4.0"/></a>
  <img src="https://img.shields.io/badge/Excel-13_sheets-22d3ee?style=for-the-badge&logo=microsoftexcel&logoColor=white&labelColor=0b1120" alt="Excel workbook, 13 sheets"/>
  <a href="https://github.com/arielgiamportone/trawl-design-lab"><img src="https://img.shields.io/badge/Evolved_into-trawlkit-22d3ee?style=for-the-badge&logo=python&logoColor=white&labelColor=0b1120" alt="Evolved into trawlkit"/></a>
</p>

<p align="center"><a href="#english"><b>English</b></a> · <a href="#español"><b>Español</b></a></p>

---

## English

A complete, spreadsheet-based design of a **bottom trawl from the FAO A-3 series**, sized for the **150–180 HP vessels of the Beagle Channel** (Tierra del Fuego, Argentina). The workbook chains every step of the calculation, from the target species and the power the vessel can spend on towing to the netting panels, rigging, doors, floats and ballast, warps and the resistance of the gear. The work started in 2014 as a fisheries engineering project at the UTN in Ushuaia and was published as a preprint in 2024.

> **It now lives on as software.** This model was rebuilt as [**trawlkit · Trawl Design Lab**](https://github.com/arielgiamportone/trawl-design-lab): a tested Python engine, a web app and a reproducible book that reproduce *and correct* this spreadsheet. Try the [interactive simulator](https://arielgiamportone.github.io/en/projects/trawlkit/).

### At a glance

| | |
|---|---|
| **Net** | FAO A-3 bottom trawl, two codends: standard (small fish) and modified (small crustaceans) |
| **Vessel** | 150–180 HP, artisanal and coastal fleet of the Beagle Channel |
| **Headrope / footrope** | 28.70 m / 33.30 m |
| **Total length** | 40.68–42.68 m (standard) · 41.68 m (modified) |
| **Netting** | Nylon (NY), meshes from 80 mm in the wings to 30–40 mm in the codend |
| **Doors** | Rectangular flat, 1.90 × 0.95 m (1.8 m²), 135 kg, angle of attack 32° |
| **Floats and ballast** | 12 floats Ø 200 mm (33 kg of buoyancy) · 42 kg of ballast |
| **Warps** | Steel wire Ø 12 mm, combined bridles Ø 14–18 mm |

### Net plans

The two versions share the body and wings and differ in the codend. Plans drawn in 2014 (Fisheries Engineering, UTN Ushuaia); the PDF originals are in [`modelo red/`](modelo%20red).

<p align="center">
  <a href="assets/plan-standard.webp"><img src="assets/plan-standard.webp" width="49%" alt="Plan of the FAO A-3 bottom trawl with standard codend for small fish: panel dimensions, mesh sizes, rigging, doors, floats and ballast"/></a>
  <a href="assets/plan-modified.webp"><img src="assets/plan-modified.webp" width="49%" alt="Plan of the FAO A-3 bottom trawl with modified codend for small crustaceans"/></a>
</p>
<p align="center"><sub>Left: standard codend for small fish · Right: modified codend for small crustaceans · Click a plan to open it full size</sub></p>

### Performance by towing speed

As towing speed grows the net spreads wider but flattens, and drag climbs steeply: about ten times more between 1 and 5 knots. Above about 3 knots the horizontal opening barely changes while the resistance keeps rising, so the study gives recommended ranges of vessel power and towing speed for each configuration.

<img src="assets/results.webp" width="100%" alt="Charts of horizontal and vertical opening and of towing resistance between 1 and 5 knots"/>

| Towing speed (knots) | 1.0 | 1.5 | 2.0 | 2.5 | 3.0 | 3.5 | 4.0 | 4.5 | 5.0 |
|---|---|---|---|---|---|---|---|---|---|
| Horizontal opening AH (m) | 8.9 | 11.2 | 12.5 | 12.9 | 13.3 | 13.2 | 13.3 | 13.5 | 13.6 |
| Vertical opening AV (m) | 6.0 | 3.5 | 2.4 | 1.8 | 1.4 | 1.2 | 1.0 | 1.3 | 1.6 |
| Door spread DP (m) | 28.5 | 40.9 | 46.6 | 49.3 | 51.4 | 51.6 | 52.3 | 53.2 | 53.4 |
| Towing resistance RA (kg) | 330.6 | 476.0 | 704.3 | 967.3 | 1,331.3 | 1,751.9 | 2,208.7 | 2,784.5 | 3,371.8 |

### What is in the workbook

[`Calculos Red FAO A3 Ariel Lujan Giamportone(Autoguardado).xlsx`](Calculos%20Red%20FAO%20A3%20Ariel%20Lujan%20Giamportone%28Autoguardado%29.xlsx) — one sheet per design step:

| # | Sheet | What it calculates |
|---|---|---|
| 1 | Especie Blanco | Target species and their size |
| 2 | Tipo de buques | Reference vessels of the fleet |
| 3–4 | Potencia disponible para arrastre | Power the vessel can spend on towing |
| 5 | Paños de red y cortes | Netting panels, mesh counts and cutting rates |
| 6 | Cables y cabullería | Ropes and cables of the net |
| 7 | Mecánica de la red | Hanging ratios and net mechanics |
| 8 | Dimensiones de la red | Overall dimensions and openings |
| 9 | Resistencia de la red | Hydrodynamic drag of netting and components |
| 10 | Portones y aparejamiento | Doors and rigging |
| 11 | Flotación y lastre | Floats and ballast |
| 12 | Cables de remolque | Warp length and diameter |
| 13 | Tablas de referencias | Reference tables used throughout |

`Resultados_FAO_A3_DynamiT.bmp` and `Resumen_FAO_A3_DynamiT.bmp` hold the original results tables.

### Read more

- Preprint: **Optimización y diseño avanzado de redes de arrastre** (2024) · DOI [10.13140/RG.2.2.32069.26080](https://doi.org/10.13140/RG.2.2.32069.26080)
- Software: [trawl-design-lab](https://github.com/arielgiamportone/trawl-design-lab) · [PyPI `trawlkit`](https://pypi.org/project/trawlkit/) · DOI [10.5281/zenodo.23657981](https://doi.org/10.5281/zenodo.23657981)
- Case study and simulator: [arielgiamportone.github.io](https://arielgiamportone.github.io/en/projects/trawlkit/)

### Cite and reuse

Shared under [CC BY 4.0](LICENSE): you can reuse and adapt it with attribution. Use **Cite this repository** (from [`CITATION.cff`](CITATION.cff)) or cite the preprint.

---

## Español

Diseño completo, en hoja de cálculo, de una **red de arrastre de fondo de la serie FAO A-3**, dimensionada para los **buques de 150–180 HP del Canal Beagle** (Tierra del Fuego, Argentina). El libro encadena cada paso del cálculo: de la especie objetivo y la potencia que el buque puede dedicar al arrastre a los paños de red, el aparejo, los portones, la flotación y el lastre, los cables de remolque y la resistencia del arte. El trabajo nació en 2014 como proyecto de Ingeniería Pesquera en la UTN de Ushuaia y se publicó como preprint en 2024.

> **Hoy sigue vivo como software.** El modelo se reconstruyó como [**trawlkit · Trawl Design Lab**](https://github.com/arielgiamportone/trawl-design-lab): un motor en Python con tests, una aplicación web y un libro reproducible que reproducen *y corrigen* esta hoja. Prueba el [simulador interactivo](https://arielgiamportone.github.io/proyectos/trawlkit/).

### En síntesis

| | |
|---|---|
| **Red** | Arrastre de fondo FAO A-3 con dos copos: estándar (peces pequeños) y modificado (crustáceos pequeños) |
| **Buque** | 150–180 HP, flota artesanal y costera del Canal Beagle |
| **Relinga superior / inferior** | 28,70 m / 33,30 m |
| **Largo total** | 40,68–42,68 m (estándar) · 41,68 m (modificada) |
| **Paños** | Nailon (NY), mallas de 80 mm en las alas a 30–40 mm en el copo |
| **Portones** | Rectangulares planos, 1,90 × 0,95 m (1,8 m²), 135 kg, ángulo de ataque 32° |
| **Flotación y lastre** | 12 boyas de Ø 200 mm (33 kg de flotación) · 42 kg de lastre |
| **Cables** | Acero de Ø 12 mm, malletas combinadas de Ø 14–18 mm |

### Planos de la red

Las dos versiones comparten cuerpo y alas y cambian el copo. Planos de 2014 (Ingeniería Pesquera, UTN Ushuaia); los PDF originales están en [`modelo red/`](modelo%20red).

<p align="center">
  <a href="assets/plan-standard.webp"><img src="assets/plan-standard.webp" width="49%" alt="Plano de la red de arrastre de fondo FAO A-3 con copo estándar para peces pequeños: dimensiones de los paños, mallas, aparejo, portones, flotación y lastre"/></a>
  <a href="assets/plan-modified.webp"><img src="assets/plan-modified.webp" width="49%" alt="Plano de la red de arrastre de fondo FAO A-3 con copo modificado para crustáceos pequeños"/></a>
</p>
<p align="center"><sub>Izquierda: copo estándar para peces pequeños · Derecha: copo modificado para crustáceos pequeños · Pulsa un plano para verlo a tamaño completo</sub></p>

### Rendimiento según la velocidad de arrastre

Al subir la velocidad la red se abre más en horizontal pero se aplana, y la resistencia crece con fuerza: unas diez veces entre 1 y 5 nudos. Por encima de unos 3 nudos la abertura horizontal apenas cambia mientras la resistencia sigue subiendo; por eso el estudio da rangos recomendados de potencia del buque y de velocidad de arrastre para cada configuración. Las gráficas de la sección en inglés muestran los mismos datos.

| Velocidad de arrastre (nudos) | 1,0 | 1,5 | 2,0 | 2,5 | 3,0 | 3,5 | 4,0 | 4,5 | 5,0 |
|---|---|---|---|---|---|---|---|---|---|
| Abertura horizontal AH (m) | 8,9 | 11,2 | 12,5 | 12,9 | 13,3 | 13,2 | 13,3 | 13,5 | 13,6 |
| Abertura vertical AV (m) | 6,0 | 3,5 | 2,4 | 1,8 | 1,4 | 1,2 | 1,0 | 1,3 | 1,6 |
| Distancia entre portones DP (m) | 28,5 | 40,9 | 46,6 | 49,3 | 51,4 | 51,6 | 52,3 | 53,2 | 53,4 |
| Resistencia al avance RA (kg) | 330,6 | 476,0 | 704,3 | 967,3 | 1.331,3 | 1.751,9 | 2.208,7 | 2.784,5 | 3.371,8 |

### Qué contiene el libro de Excel

[`Calculos Red FAO A3 Ariel Lujan Giamportone(Autoguardado).xlsx`](Calculos%20Red%20FAO%20A3%20Ariel%20Lujan%20Giamportone%28Autoguardado%29.xlsx) — una hoja por paso del diseño:

| # | Hoja | Qué calcula |
|---|---|---|
| 1 | Especie Blanco | Especie objetivo y su talla |
| 2 | Tipo de buques | Buques de referencia de la flota |
| 3–4 | Potencia disponible para arrastre | Potencia que el buque puede dedicar al arrastre |
| 5 | Paños de red y cortes | Paños, número de mallas y tasas de corte |
| 6 | Cables y cabullería | Cabos y cables de la red |
| 7 | Mecánica de la red | Coeficientes de armado y mecánica de la red |
| 8 | Dimensiones de la red | Dimensiones generales y aberturas |
| 9 | Resistencia de la red | Resistencia hidrodinámica de paños y componentes |
| 10 | Portones y aparejamiento | Portones y aparejo |
| 11 | Flotación y lastre | Boyas y lastre |
| 12 | Cables de remolque | Largo y diámetro de los cables |
| 13 | Tablas de referencias | Tablas de referencia usadas en todo el cálculo |

`Resultados_FAO_A3_DynamiT.bmp` y `Resumen_FAO_A3_DynamiT.bmp` guardan las tablas de resultados originales.

### Más información

- Preprint: **Optimización y diseño avanzado de redes de arrastre** (2024) · DOI [10.13140/RG.2.2.32069.26080](https://doi.org/10.13140/RG.2.2.32069.26080)
- Software: [trawl-design-lab](https://github.com/arielgiamportone/trawl-design-lab) · [PyPI `trawlkit`](https://pypi.org/project/trawlkit/) · DOI [10.5281/zenodo.23657981](https://doi.org/10.5281/zenodo.23657981)
- Caso de estudio y simulador: [arielgiamportone.github.io](https://arielgiamportone.github.io/proyectos/trawlkit/)

### Citar y reutilizar

Se comparte bajo [CC BY 4.0](LICENSE): puedes reutilizarlo y adaptarlo citando la autoría. Usa **Cite this repository** (desde [`CITATION.cff`](CITATION.cff)) o cita el preprint.

---

<p align="center"><sub>Ariel Luján Giamportone · <a href="https://arielgiamportone.github.io">arielgiamportone.github.io</a> · <a href="https://orcid.org/0009-0000-1607-9743">ORCID</a></sub></p>

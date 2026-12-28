# XAVI mapas

Ciudad y obra en un mismo mapa: eXploración, Arquitectura, Visor urbano e Ingeniería.

Visor 3D de 25 ciudades de Sinaloa de día y de noche, mapa del estado por municipio, indicadores urbanos, presión del agua, red eléctrica, reportes, paneles para arquitectos, constructores, estructuras, D.R.O. y valuadores, y carga de datos por Excel. Iniciativa académica independiente, gratuita y sin fines comerciales. No es un visor oficial y no sustituye la constancia de zonificación que expide el municipio.

- `index.html`: aplicación, versión 0.15.0
- `25/`: mapa del estado. `25001/` a `25018b/`: paquete de cada ciudad, con clave INEGI del municipio. Fuentes, fechas y licencias en `catalogo.json`
- `indice.json`: lista de paquetes
- `texturas/`: fotografías de materiales
- `piezas/`: modelos de cerca hechos en Blender, con texturas propias; se descargan solo al aproximarse. Geometría interpretada a partir de fotografías CC0 de Wikimedia Commons

## Fuentes y licencias

| Dato | Fuente | Licencia |
|---|---|---|
| Relieve a 5 m, arbolado y foto aérea de 1993 a 2005 | INEGI | Términos de libre uso de la información del INEGI |
| Edificios | Overture Maps, OpenStreetMap, Google, Microsoft | ODbL |
| Altura de edificios | Google Open Buildings 2.5D Temporal, 2023 | CC BY 4.0 u ODbL |
| Color del suelo, noviembre y diciembre de 2026 | Contiene datos modificados de Copernicus Sentinel 2026 | Uso libre con atribución |
| Expansión urbana y uso del suelo, 2000 a 2020 | Potapov et al. (2022), Universidad de Maryland, GLAD | CC BY 4.0 |
| Temperatura superficial | Landsat 8, USGS | Dominio público |
| Censo 2020, DENUE 2026, Censo Agropecuario 2022 y Censos Económicos 2024 | INEGI | Términos de libre uso de la información del INEGI |
| Precios unitarios de Culiacán, 2022 y 2024 | Congreso del Estado de Sinaloa, licitaciones públicas; actualizados con el INPP de INEGI | Información pública |
| Reglamentos y programas municipales | Mazatlán, Culiacán y Congreso del Estado de Sinaloa | Citados por artículo en la aplicación |
| Calles, líneas y subestaciones eléctricas | © colaboradores de OpenStreetMap | ODbL |
| Mapa base | OpenFreeMap, OpenMapTiles | Ver sus sitios |
| Tanques, cotas, demanda y suministro de agua | Coronado Toto, Y. C. (2023). *Evaluación de la demanda del servicio de agua potable en los fraccionamientos cerrados de la zona norte de Mazatlán, Sinaloa* [Tesis de maestría, UAS], Repositorio Buelna, con datos de JUMAPAM | CC BY-NC-SA 4.0 |
| Variación horaria y presiones de diseño | CONAGUA, Manual de Agua Potable, Alcantarillado y Saneamiento | Consulta pública |
| Texturas | Poly Haven | CC0 |

La presión del agua y la carga eléctrica por edificio son estimaciones calculadas, no mediciones de JUMAPAM ni de CFE. Los cálculos orientan; no sustituyen la memoria firmada, el avalúo ni la licencia.

## Capas de planeación (25/planea-1 y planeb-1)

Localidades rurales con servicios (Censo 2020), tiempos por carretera a hospitales y ciudades (Red Nacional de Caminos 2026 y DENUE 2026), terreno sujeto a inundación (Conjunto topográfico 1:50 000, 2026), laderas y costa baja (relieve 1:10 000), uso del suelo y vegetación serie VIII (2026), colonias (2026), agua, saneamiento y residuos (2025), todos del INEGI; áreas protegidas y ciclovías de OpenStreetMap vía Overture Maps (ODbL).

## Agregado en 0.11.0

- `<ciudad>/entorno.json`: ríos, lagos, puentes, parques, canchas, plazas y árboles de cada ciudad, de Overture Maps y OpenStreetMap (ODbL).
- `25/clima.json`: temperatura y sensación térmica mensual de enero de 2016 a diciembre de 2026 por municipio y ciudad. Contiene datos modificados del Servicio de Cambio Climático de Copernicus (ERA5).
- `25/inundaciones.json`: lugares que informes oficiales, un artículo académico y notas de prensa citan como inundados o en riesgo, con fecha y enlace. La posición es el centro aproximado de la colonia o localidad y no marca hasta dónde llegó el agua. Lo que viene de prensa no es dato oficial.

## Agregado en 0.15.0

- `idioma-en.json`, `idioma-fr.json`, `idioma-pt.json`: textos de la aplicación en inglés, francés y portugués. La aplicación los descarga solo al elegir idioma.

## Agregado en 0.14.1

- Paneles por perfil: la administración elige qué paneles ve cada perfil de cuenta.

## Agregado en 0.14.0

- `25/suelos-1.webp` y `25/calicatas.json`: suelos, geología, pendiente y 174 calicatas de los 18 municipios. INEGI, edafología serie III (2024), geología serie I y topografía 1:50 000.
- `25/ind-1.webp` a `ind-5.webp` e `industria.json`: malla de medio kilómetro con distancia a vías, energía, gas y puertos, pendiente, trabajo, agua tratada y radiación; parques industriales del CIT Sinaloa y polígono del Polo de Desarrollo de Topolobampo (DOF, 20 de marzo de 2026). Orienta; no certifica terreno disponible. Radiación: contiene datos modificados de Copernicus (ERA5).
- `piezas/catcul`: Catedral de Culiacán, modelada a partir de fotografías de Edgar (CC BY-SA 4.0) y David Boté Estrada (CC BY-SA 2.0) en Wikimedia Commons; esta pieza se comparte con licencia CC BY-SA 4.0. `piezas/mochis`: Sagrado Corazón de Los Mochis, a partir de una fotografía CC0.

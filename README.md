# Barlo Vigía · cartas

Las cartas que usa la app **Barlo Vigía** (alarma de fondeo para Android), por regiones. Cada región se baja una vez con WiFi y después anda sin internet.

**No reemplazan la carta náutica oficial.** Son datos de OpenStreetMap y OpenSeaMap: la costa no es oficial, tiene metros de error, está simplificada y no tiene en cuenta la marea.

## Las regiones

El Río de la Plata y Delta viene adentro de la app y también está acá (`rdlp.vigia`), para actualizarlo sin una versión nueva de la app: la app usa la más nueva de las dos. Las regiones están en [`regiones/`](regiones), una por archivo (`<región>.vigia`), y la lista en [`regiones.json`](regiones.json) (región, tamaño, fecha y límites). Cada archivo `.vigia` junta:

- `indice.json`: la región, sus límites, la cuadrícula de bloques, las fuentes y el aviso;
- `b_<lat>_<lon>.json.gz`: un bloque de ¼ de grado (tierra, costa, orillas, arroyos, señales, naufragios, rocas, obstrucciones, plataformas con luz, cables y caños submarinos, y nombres); la cuadrícula es la misma en todas las regiones, así se juntan donde se pisan;
- `general.json.gz`: la región entera, simplificada, para ver de lejos.

El formato del `.vigia`: la marca `VIGIA-CARTA1` y un salto de línea, y por cada archivo el largo del nombre (2 bytes, big-endian), el nombre, el largo de los datos (4 bytes, big-endian) y los datos.

## Fuentes y licencia

- **Datos:** © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) y [OpenSeaMap](https://www.openseamap.org/). La tierra, de las superficies de tierra de [osmdata.openstreetmap.de](https://osmdata.openstreetmap.de/), armadas con la costa de OpenStreetMap.
- **Licencia de las cartas:** [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), la misma de OpenStreetMap: se pueden usar, copiar y modificar con la atribución "© OpenStreetMap · OpenSeaMap", y lo que se derive se comparte con la misma licencia.

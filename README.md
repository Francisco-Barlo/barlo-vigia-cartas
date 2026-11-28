# Barlo Vigía · cartas

Las cartas que usa la app **Barlo Vigía** (alarma de fondeo para Android), por regiones. Cada región se baja una vez con WiFi y después anda sin internet.

**No reemplazan la carta náutica oficial.** Son datos de OpenStreetMap y OpenSeaMap: la costa no es oficial, tiene metros de error, está simplificada y no tiene en cuenta la marea.

## Las regiones

Cada región se publica como un archivo comprimido en las [versiones (releases)](../../releases) de este repositorio, con:

- `indice.json`: la región, sus límites, la cuadrícula de bloques, las fuentes y el aviso;
- `b_<lat>_<lon>.json.gz`: un bloque de la cuadrícula (tierra, costa, orillas, arroyos, señales y nombres);
- `general.json.gz`: la región entera, simplificada, para ver de lejos.

## Fuentes y licencia

- **Datos:** © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) y [OpenSeaMap](https://www.openseamap.org/). La tierra, de las superficies de tierra de [osmdata.openstreetmap.de](https://osmdata.openstreetmap.de/), armadas con la costa de OpenStreetMap.
- **Licencia de las cartas:** [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/), la misma de OpenStreetMap: se pueden usar, copiar y modificar con la atribución "© OpenStreetMap · OpenSeaMap", y lo que se derive se comparte con la misma licencia.

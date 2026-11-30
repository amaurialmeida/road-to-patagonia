# 🏔️ Road to Patagonia — Expedición Eléctrico vs. Combustión

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://road-to-patagonia.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | [Português](README.pt-BR.md) | Español — la app habla 10 idiomas (ver abajo).

**Investigación de campo independiente — estudio de caso aplicado de automoción y energía (2024–2026)**
Ruta: São Paulo (Mooca), Brasil → Ushuaia, Argentina → Puerto Williams, Chile
**Autor:** Amauri Almeida de Souza Junior · Actualizado en nov. 2026

---

## ❓ Pregunta de investigación

> "En un viaje por carretera real de unos 5.600 km desde São Paulo hasta el extremo sur de Sudamérica, ¿cómo se compara un auto 100 % eléctrico con uno de combustión en costo de energía, emisiones y logística?"

**Respuesta (precios de ago. 2026):** el auto eléctrico (Tesla Model 3 Long Range) queda en unos **US$ 196** de energía para toda la ruta, frente a unos **US$ 598** del auto de combustión (Hyundai Tucson), aproximadamente **3,1×** más, con unos **739 kg de CO₂** evitados. El resultado es sensible al tipo de cambio, precios locales, consumo, pérdidas de carga y disponibilidad de cargadores.

---

## 📍 Los 14 puntos mapeados

| # | Parada | País | km acumulados |
|---|---|---|---|
| 1 | São Paulo (Mooca) | 🇧🇷 | 0 |
| 2 | Curitiba | 🇧🇷 | 408 |
| 3 | Uruguaiana (frontera) | 🇧🇷 | 1.358 |
| 4 | Paso de los Libres (frontera) | 🇦🇷 | 1.450 |
| 5 | Buenos Aires | 🇦🇷 | 2.058 |
| 6 | Bahía Blanca | 🇦🇷 | 2.718 |
| 7 | Puerto Madryn | 🇦🇷 | 3.388 |
| 8 | Punta Tombo | 🇦🇷 | 3.748 |
| 9 | Comodoro Rivadavia | 🇦🇷 | 4.188 |
| 10 | Río Gallegos | 🇦🇷 | 4.968 |
| 11 | Punta Delgada (balsa del Estrecho de Magallanes) | 🇨🇱 | 5.138 |
| 12 | Río Grande | 🇦🇷 | 5.356 |
| 13 | **Ushuaia — Fin del Mundo n.º 1** | 🇦🇷 | 5.568 |
| 14 | **Puerto Williams — Fin del Mundo n.º 2** (por balsa/agua) | 🇨🇱 | 5.618 |

La ruta pasa por **3 países** (Brasil, Argentina, Chile), cruzando en Uruguaiana / Paso de los Libres. El último tramo, **Ushuaia → Puerto Williams** (≈ 50 km), se modela como travesía por agua, no como carretera.

---

## 🔵 Novedades (nov. 2026)

- **Dos "fines del mundo":** Ushuaia y Puerto Williams, con la travesía Ushuaia → Puerto Williams tratada como balsa/agua.
- **Ruta de 14 puntos** con animación de auto-drive (Tesla o Tucson) y dossier financiero por tramo (litros, kWh, precio local, moneda local, USD).
- **Barra lateral permanente** con 5 secciones: inicio, mapa, paradas, especificaciones, tecnología.
- **10 idiomas nativos** en botones en la parte superior de la app.

---

## 🔬 Metodología

```
Supuestos     →  Tesla 17,5 kWh/100 km con 10 % de pérdida de carga · Tucson 12,5 km/L
Precios       →  route_economics.json (snapshot del 10/ago/2026); la app intenta actualizar en línea una vez al día
                 y conserva el último valor válido si una fuente falla; cada tramo usa el precio del país de destino
Emisiones     →  CO₂ directo de la gasolina (2,348 kg/L) vs. CO₂ de la red por país (BR 0,10 · UY 0,20 · AR 0,35 · CL 0,25 kg/kWh)
Balsas        →  Primera Angostura (tarifa de vehículo) y Canal Beagle (tarifa de pasajero; el auto requiere cotización propia)
Mapa          →  Folium con trayecto animado y tarjetas de información por parada
```

---

## 🖥️ Resumen del tablero

Navegación por la barra lateral: **Inicio**, **Mapa** (ruta animada), **Paradas** (14 tarjetas con infraestructura), **Especificaciones** (vehículos, supuestos, comparación de costo y CO₂) y **Tecnología** (datos, fuentes, método).

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Diez botones de idioma (con banderas) en la parte superior de la app; la elección se guarda en la URL (`?lang=xx`). Todos los textos están en `translations.py`.

---

## ⚠️ Limitaciones conocidas / Transparencia

- **El precio del kWh es un supuesto sin fuente citada**, y la razón de 3,1× depende de él.
- **Precios:** solo la página de GlobalPetrolPrices se consulta en línea; los valores de ANP, ANCAP, Secretaría de Energía y CNE se ingresan a mano en el snapshot JSON.
- **Entradas editables:** los textos dicen que consumo, pérdidas y factores de la red "pueden editarse en la interfaz", pero la barra lateral solo edita el tipo de cambio; el resto se cambia en `route_economics.json`.
- **Balsa:** la travesía del Canal Beagle es tarifa de pasajero y no incluye el auto.
- **Versiones anteriores del README** describían una ruta por Uruguay (Chuí), 4 países y 13 puntos; los datos y la app usan Uruguaiana, 3 países y 14 puntos. Uruguay aparece solo como fila de precio/factor de red.
- **`requests`** se usa pero falta en `requirements.txt`.

---

## 🛠️ Tecnologías

Python 3.11 · Streamlit (`st.pills`, sidebar navigation) · Folium + AntPath · Plotly · Pandas · Requests (daily online price lookup)

---

## 📁 Estructura del repositorio

```
road-to-patagonia/
├── app.py                  # Streamlit app (sidebar navigation, 10 language buttons)
├── translations.py         # All texts in 10 languages
├── route_economics.json    # Prices, assumptions, ferries and sources (snapshot)
├── requirements.txt
├── tesla_front.png · tesla_back.png · tucson_front.png · tucson_back.png
└── README.md · README.pt-BR.md · README.es.md
```

---

## 🚀 Ejecutar localmente

```bash
git clone https://github.com/amaurialmeida/road-to-patagonia.git
cd road-to-patagonia
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App en vivo:** [road-to-patagonia.streamlit.app](https://road-to-patagonia.streamlit.app/)

---

## 📚 Referencias

- ANP · GlobalPetrolPrices · ANCAP · Secretaría de Energía (AR) · CNE (CL) · factores de emisión EPA/IPCC · tarifas de balsa TABSA. Ver `route_economics.json` (`sources`) para enlaces y fechas.

## 🔗 Enlaces académicos / profesionales

| Plataforma | Enlace |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portafolio ambiental

Parte del portafolio de investigación ambiental del autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Investigación de campo independiente · Proyecto de portafolio

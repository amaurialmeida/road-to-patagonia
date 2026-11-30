# 🏔️ Road to Patagonia — Electric vs. Combustion Expedition

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://road-to-patagonia.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Languages:** English | [Português](README.pt-BR.md) | [Español](README.es.md) — the app itself speaks 10 languages (see below).

**Independent Field Research — Applied Automotive & Energy Case Study (2024–2026)**
Route: São Paulo (Mooca), Brazil → Ushuaia, Argentina → Puerto Williams, Chile
**Author:** Amauri Almeida de Souza Junior · Updated Nov 2026

---

## ❓ Research Question

> "On a real road trip of about 5,600 km from São Paulo to the southern tip of South America, how does a 100 % electric car compare with an internal-combustion car in energy cost, emissions and logistics?"

**Answer (price snapshot of Aug 2026):** the electric car (Tesla Model 3 Long Range) comes out at about **US$ 196** of energy for the whole route, against about **US$ 598** for the combustion car (Hyundai Tucson), roughly **3.1×** more, with about **739 kg of CO₂** avoided. The result is sensitive to exchange rates, local prices, consumption, charging losses and charger availability.

---

## 📍 The 14 mapped points

| # | Stop | Country | Cumulative km |
|---|---|---|---|
| 1 | São Paulo (Mooca) | 🇧🇷 | 0 |
| 2 | Curitiba | 🇧🇷 | 408 |
| 3 | Uruguaiana (border) | 🇧🇷 | 1,358 |
| 4 | Paso de los Libres (border) | 🇦🇷 | 1,450 |
| 5 | Buenos Aires | 🇦🇷 | 2,058 |
| 6 | Bahía Blanca | 🇦🇷 | 2,718 |
| 7 | Puerto Madryn | 🇦🇷 | 3,388 |
| 8 | Punta Tombo | 🇦🇷 | 3,748 |
| 9 | Comodoro Rivadavia | 🇦🇷 | 4,188 |
| 10 | Río Gallegos | 🇦🇷 | 4,968 |
| 11 | Punta Delgada (Strait of Magellan ferry) | 🇨🇱 | 5,138 |
| 12 | Río Grande | 🇦🇷 | 5,356 |
| 13 | **Ushuaia — End of the World #1** | 🇦🇷 | 5,568 |
| 14 | **Puerto Williams — End of the World #2** (by ferry/water) | 🇨🇱 | 5,618 |

The route is **3 countries** (Brazil, Argentina, Chile), crossing at Uruguaiana / Paso de los Libres. The last leg, **Ushuaia → Puerto Williams** (≈ 50 km), is modeled as a water crossing, not a road.

---

## 🔵 What is new (Nov 2026)

- **Two "ends of the world":** Ushuaia and Puerto Williams, with the Ushuaia → Puerto Williams crossing treated as ferry/water.
- **14-point route** with auto-drive animation (Tesla or Tucson) and per-segment financial dossier (litres, kWh, local price, local currency, USD).
- **Permanent sidebar** with 5 sections: home, map, stops, specs, technology.
- **10 native languages** on buttons at the top of the app.

---

## 🔬 Methodology

```
Assumptions   →  Tesla 17.5 kWh/100 km with 10 % charging loss · Tucson 12.5 km/L
Prices        →  route_economics.json (snapshot 10 Aug 2026); the app tries to refresh online once a day
                 and keeps the last valid value when a source fails; each segment uses the destination country's price
Emissions     →  Direct gasoline CO₂ (2.348 kg/L) vs. grid CO₂ per country (BR 0.10 · UY 0.20 · AR 0.35 · CL 0.25 kg/kWh)
Ferries       →  Primera Angostura (vehicle fare) and Beagle Channel (passenger fare; a car needs its own quote)
Map           →  Folium with animated path and per-stop information cards
```

---

## 🖥️ Dashboard Overview

Sidebar navigation: **Home**, **Map** (animated route), **Stops** (14 cards with infrastructure), **Specs** (vehicles, assumptions, cost and CO₂ comparison) and **Technology** (data, sources, method).

---

## 🌐 10 native languages

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Ten language buttons (with flags) at the top of the app; the choice is kept in the URL (`?lang=xx`). All texts are in `translations.py`.

---

## ⚠️ Known Limitations / Transparency

- **The kWh price is an assumption without a cited source**, and the 3.1× ratio depends on it.
- **Prices:** only the GlobalPetrolPrices page is queried online; ANP, ANCAP, Secretaría de Energía and CNE values are entered manually in the JSON snapshot.
- **Editable inputs:** the texts say consumption, losses and grid factors "can be edited in the interface", but the sidebar only edits the exchange rate; the rest is changed in `route_economics.json`.
- **Ferry:** the Beagle Channel crossing is a passenger fare and does not include the car.
- **Earlier README versions** described a route through Uruguay (Chuí), 4 countries and 13 points; the data and the app use Uruguaiana, 3 countries and 14 points. Uruguay appears only as a price/grid-factor row.
- **`requests`** is used but is missing from `requirements.txt`.

---

## 🛠️ Tech Stack

Python 3.11 · Streamlit (`st.pills`, sidebar navigation) · Folium + AntPath · Plotly · Pandas · Requests (daily online price lookup)

---

## 📁 Repository Structure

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

## 🚀 Run Locally

```bash
git clone https://github.com/amaurialmeida/road-to-patagonia.git
cd road-to-patagonia
pip install -r requirements.txt
streamlit run app.py
```

🔗 **Live app:** [road-to-patagonia.streamlit.app](https://road-to-patagonia.streamlit.app/)

---

## 📚 References

- ANP · GlobalPetrolPrices · ANCAP · Secretaría de Energía (AR) · CNE (CL) · EPA/IPCC emission factors · TABSA ferry tariffs. See `route_economics.json` (`sources`) for links and dates.

## 🔗 Academic / Professional Links

| Platform | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Environmental Portfolio

Part of the author's environmental research portfolio: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Independent Field Research · Portfolio Project

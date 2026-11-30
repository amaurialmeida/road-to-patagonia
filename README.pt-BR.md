# 🏔️ Road to Patagonia — Expedição Elétrica vs. Combustão

[![Streamlit App](https://img.shields.io/badge/Streamlit-Live_App-FF4B4B?logo=streamlit&logoColor=white)](https://road-to-patagonia.streamlit.app/)
[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Languages](https://img.shields.io/badge/Languages-10-2ea44f)](#)
[![License: Academic](https://img.shields.io/badge/License-Academic-blue.svg)]()
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

🌐 **Idiomas:** [English](README.md) | Português | [Español](README.es.md) — o app em si fala 10 idiomas (veja abaixo).

**Pesquisa de campo independente — estudo de caso aplicado de automóvel e energia (2024–2026)**
Rota: São Paulo (Mooca), Brasil → Ushuaia, Argentina → Puerto Williams, Chile
**Autor:** Amauri Almeida de Souza Junior · Atualizado em nov/2026

---

## ❓ Pergunta de pesquisa

> "Em uma viagem rodoviária real de cerca de 5.600 km de São Paulo ao extremo sul da América do Sul, como um carro 100 % elétrico se compara a um carro a combustão em custo de energia, emissões e logística?"

**Resposta (snapshot de preços de ago/2026):** o carro elétrico (Tesla Model 3 Long Range) fica em cerca de **US$ 196** de energia para toda a rota, contra cerca de **US$ 598** do carro a combustão (Hyundai Tucson), aproximadamente **3,1×** mais, com cerca de **739 kg de CO₂** evitados. O resultado é sensível a câmbio, preços locais, consumo, perdas de recarga e disponibilidade de carregadores.

---

## 📍 Os 14 pontos mapeados

| # | Parada | País | km acumulados |
|---|---|---|---|
| 1 | São Paulo (Mooca) | 🇧🇷 | 0 |
| 2 | Curitiba | 🇧🇷 | 408 |
| 3 | Uruguaiana (fronteira) | 🇧🇷 | 1.358 |
| 4 | Paso de los Libres (fronteira) | 🇦🇷 | 1.450 |
| 5 | Buenos Aires | 🇦🇷 | 2.058 |
| 6 | Bahía Blanca | 🇦🇷 | 2.718 |
| 7 | Puerto Madryn | 🇦🇷 | 3.388 |
| 8 | Punta Tombo | 🇦🇷 | 3.748 |
| 9 | Comodoro Rivadavia | 🇦🇷 | 4.188 |
| 10 | Río Gallegos | 🇦🇷 | 4.968 |
| 11 | Punta Delgada (balsa do Estreito de Magalhães) | 🇨🇱 | 5.138 |
| 12 | Río Grande | 🇦🇷 | 5.356 |
| 13 | **Ushuaia — Fim do Mundo nº 1** | 🇦🇷 | 5.568 |
| 14 | **Puerto Williams — Fim do Mundo nº 2** (por balsa/água) | 🇨🇱 | 5.618 |

A rota passa por **3 países** (Brasil, Argentina, Chile), cruzando em Uruguaiana / Paso de los Libres. O último trecho, **Ushuaia → Puerto Williams** (≈ 50 km), é modelado como travessia por água, não como estrada.

---

## 🔵 O que há de novo (nov/2026)

- **Dois "fins do mundo":** Ushuaia e Puerto Williams, com a travessia Ushuaia → Puerto Williams tratada como balsa/água.
- **Rota de 14 pontos** com animação de auto-drive (Tesla ou Tucson) e dossiê financeiro por trecho (litros, kWh, preço local, moeda local, USD).
- **Barra lateral permanente** com 5 seções: início, mapa, paradas, especificações, tecnologia.
- **10 idiomas nativos** em botões no topo do app.

---

## 🔬 Metodologia

```
Hipóteses     →  Tesla 17,5 kWh/100 km com 10 % de perda de recarga · Tucson 12,5 km/L
Preços        →  route_economics.json (snapshot de 10/ago/2026); o app tenta atualizar online uma vez por dia
                 e mantém o último valor válido se uma fonte falhar; cada trecho usa o preço do país de destino
Emissões      →  CO₂ direto da gasolina (2,348 kg/L) vs. CO₂ da rede por país (BR 0,10 · UY 0,20 · AR 0,35 · CL 0,25 kg/kWh)
Balsas        →  Primera Angostura (tarifa de veículo) e Canal Beagle (tarifa de passageiro; o carro exige cotação própria)
Mapa          →  Folium com trajeto animado e cartões de informação por parada
```

---

## 🖥️ Visão geral do painel

Navegação pela barra lateral: **Início**, **Mapa** (rota animada), **Paradas** (14 cartões com infraestrutura), **Especificações** (veículos, hipóteses, comparação de custo e CO₂) e **Tecnologia** (dados, fontes, método).

---

## 🌐 10 idiomas nativos

Português (`pt`) · English (`en`) · Italiano (`it`) · Español (`es`) · Français (`fr`) · Deutsch (`de`) · 中文 (`zh`) · العربية (`ar`) · Ελληνικά (`el`) · Afrikaans (`af`)

Dez botões de idioma (com bandeiras) no topo do app; a escolha fica na URL (`?lang=xx`). Todos os textos estão em `translations.py`.

---

## ⚠️ Limitações conhecidas / Transparência

- **O preço do kWh é uma hipótese sem fonte citada**, e a razão de 3,1× depende dele.
- **Preços:** só a página do GlobalPetrolPrices é consultada online; os valores de ANP, ANCAP, Secretaría de Energía e CNE são digitados à mão no snapshot JSON.
- **Entradas editáveis:** os textos dizem que consumo, perdas e fatores da rede "podem ser editados na interface", mas a barra lateral só edita o câmbio; o restante se altera no `route_economics.json`.
- **Balsa:** a travessia do Canal Beagle é tarifa de passageiro e não inclui o carro.
- **Versões anteriores do README** descreviam uma rota por Uruguai (Chuí), 4 países e 13 pontos; os dados e o app usam Uruguaiana, 3 países e 14 pontos. O Uruguai aparece só como linha de preço/fator de rede.
- **`requests`** é usado mas não consta no `requirements.txt`.

---

## 🛠️ Tecnologias

Python 3.11 · Streamlit (`st.pills`, sidebar navigation) · Folium + AntPath · Plotly · Pandas · Requests (daily online price lookup)

---

## 📁 Estrutura do repositório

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

## 🚀 Executar localmente

```bash
git clone https://github.com/amaurialmeida/road-to-patagonia.git
cd road-to-patagonia
pip install -r requirements.txt
streamlit run app.py
```

🔗 **App ao vivo:** [road-to-patagonia.streamlit.app](https://road-to-patagonia.streamlit.app/)

---

## 📚 Referências

- ANP · GlobalPetrolPrices · ANCAP · Secretaría de Energía (AR) · CNE (CL) · fatores de emissão EPA/IPCC · tarifas de balsa TABSA. Veja `route_economics.json` (`sources`) para links e datas.

## 🔗 Links acadêmicos / profissionais

| Plataforma | Link |
|---|---|
| Lattes | http://lattes.cnpq.br/9545242042800090 |
| Escavador | https://www.escavador.com/sobre/8577779/amauri-almeida-de-souza-junior |

## 🌿 Portfólio ambiental

Parte do portfólio de pesquisa ambiental do autor: 🔗 [amaurialmeida.github.io/environmental-portfolio](https://amaurialmeida.github.io/environmental-portfolio)

---

© 2024–2026 · Amauri Almeida de Souza Junior · Pesquisa de campo independente · Projeto de portfólio

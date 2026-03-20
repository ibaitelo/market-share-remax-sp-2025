# Market Share RE/MAX SP Capital

Análise da participação de mercado da RE/MAX SP Capital no mercado imobiliário
residencial do município de São Paulo, por distrito municipal, com base nos dados
públicos de ITBI da Prefeitura de SP.

## Resultado

| Ano  | MS Total | Vendas RE/MAX | ITBI Residencial |
|------|----------|---------------|------------------|
| 2024 | 1,57%    | 1.995         | 127.338          |
| 2025 | 2,03%    | 2.380         | 117.443          |

Crescimento: +0,46pp (+29% relativo) em 1 ano, num mercado que contraiu 7,8%.

## Metodologia

**KPI:** Market Share = Vendas RE/MAX Residencial / ITBI Residencial Compra e Venda

- **Numerador:** vendas com status Vendido, tipologia residencial, SP Capital, Jan-Dez 2025
- **Denominador:** ITBI natureza compra e venda, uso residencial (IPTU), Jan-Dez 2025
- **Geo:** CEP -> lat/lon com fallback em cascata (5, 4 e 3 digitos). Cobertura: 100% ITBI
- **Unidade:** 96 distritos municipais de SP Capital

## Fontes

| Arquivo | Descricao | Fonte |
|---------|-----------|-------|
| CEPs_SP.xlsx | Tabela CEP -> lat/lon SP | Dados abertos |
| distritos-sp.geojson | Poligonos dos 96 distritos | GeoSampa / Prefeitura SP |
| ITBI (nao incluso) | Guias de ITBI pagas | Portal Dados Abertos Prefeitura SP |
| RE/MAX (nao incluso) | Dados de vendas internos | Sistema RE/MAX Brasil (confidencial) |

## Stack

Python · pandas · geopandas · folium · shapely

## Reproduzindo
```bash
pip install pandas geopandas folium shapely branca openpyxl
```

Voce precisara dos arquivos ITBI (download no portal da Prefeitura de SP) e dos dados
de vendas RE/MAX (acesso interno). Substitua os caminhos no inicio do script.

## Autor

Igor Baitelo — Economista e Cientista de Dados
# Resultados: análise de sinistralidade e perfil de risco

_Gerado automaticamente pelo notebook `notebooks/analise_sinistralidade.ipynb`. Valores monetários em unidades monetárias (u.m.) do dataset._

## Visão geral da carteira

| Indicador | Valor |
|---|---|
| Apólices | 678.013 |
| Exposição total (anos-apólice) | 358.360 |
| Sinistros (ClaimNb) | 36.056 |
| Frequência (sinistros por 100 anos-apólice) | 10,06 |
| Custo total dos sinistros (u.m.) | 59.909.216 |
| Severidade média (u.m. por sinistro) | 2.266 |
| Custo por ano-exposição (u.m.) | 167,2 |

## Principais conclusões

- **Idade do condutor:** a frequência é maior na faixa 18-24 (18,9 sinistros por 100 anos-apólice) e menor na faixa 55-64 (9,1), ou seja, 2,1x entre os extremos.
- **Bônus-malus:** a frequência vai de 8,0 (faixa “50 (máx. bônus)”) a 36,8 (faixa “101-125”) sinistros por 100 anos-apólice, 4,6x entre os extremos.
- **Idade do veículo:** o custo por ano-exposição é maior na faixa 11-15 anos (228 u.m.) e menor na faixa 16+ anos (114 u.m.).
- **Área:** o custo por ano-exposição é maior na área B (206 u.m.) e menor na área A (125 u.m.), contra 167 u.m. na carteira toda.
- **Região:** entre as regiões com pelo menos 1% da exposição, a de maior custo por ano-exposição é R82 (227 u.m.) e a de menor é R73 (77 u.m.).
- **Concentração do custo:** 1% dos sinistros (266 casos) respondem por 37,9% do custo total e 10% respondem por 60,0%. A mediana é 1.172 u.m. e a média é 2.279 u.m.; a média acima da mediana indica uma cauda de sinistros muito grandes.

## Gráficos

**Frequência por idade do condutor**

![Frequência por idade do condutor](images/frequencia_por_idade.png)

**Frequência por nível de bônus-malus**

![Frequência por nível de bônus-malus](images/frequencia_por_bonus_malus.png)

**Custo por ano-exposição por área**

![Custo por ano-exposição por área](images/custo_por_area.png)

**Custo por ano-exposição por idade do veículo**

![Custo por ano-exposição por idade do veículo](images/custo_por_idade_veiculo.png)

**Mapa de risco: idade do condutor x idade do veículo**

![Mapa de risco: idade do condutor x idade do veículo](images/mapa_risco_idade_veiculo.png)

**Distribuição do valor dos sinistros**

![Distribuição do valor dos sinistros](images/distribuicao_valor_sinistros.png)

## Tabelas por segmento

### Idade do condutor

| Idade do condutor | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| 18-24 | 30.198 | 12.489 | 3,5% | 18,9 | 5.839 | 940,1 |
| 25-34 | 140.947 | 64.573 | 18,0% | 9,9 | 2.002 | 154,2 |
| 35-44 | 170.578 | 87.350 | 24,4% | 9,3 | 1.984 | 140,6 |
| 45-54 | 164.034 | 89.814 | 25,1% | 10,5 | 1.848 | 140,0 |
| 55-64 | 99.094 | 56.157 | 15,7% | 9,1 | 1.859 | 119,3 |
| 65+ | 73.162 | 47.977 | 13,4% | 9,5 | 2.325 | 138,8 |

### Bônus-malus

| Bônus-malus | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| 50 (máx. bônus) | 384.156 | 225.153 | 62,8% | 8,0 | 1.922 | 99,0 |
| 51-75 | 175.012 | 84.830 | 23,7% | 11,3 | 1.997 | 184,4 |
| 76-99 | 91.521 | 38.566 | 10,8% | 13,9 | 2.079 | 239,5 |
| 100 (neutro) | 19.530 | 6.241 | 1,7% | 27,6 | 7.717 | 1.632,4 |
| 101-125 | 6.987 | 3.198 | 0,9% | 36,8 | 1.844 | 630,3 |
| 126-150 | 598 | 278 | 0,1% | 39,6 | 3.777 | 1.481,2 |
| 151+ | 209 | 95 | 0,0% | 56,8 | 2.457 | 1.394,7 |

### Idade do veículo

| Idade do veículo | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| 0 | 57.739 | 16.696 | 4,7% | 31,2 | 1.986 | 140,4 |
| 1-2 | 130.408 | 62.442 | 17,4% | 9,1 | 2.180 | 159,4 |
| 3-5 | 132.490 | 72.021 | 20,1% | 9,4 | 1.975 | 146,5 |
| 6-10 | 171.594 | 98.974 | 27,6% | 9,9 | 1.973 | 159,7 |
| 11-15 | 134.063 | 77.955 | 21,8% | 8,5 | 3.135 | 228,4 |
| 16+ | 51.719 | 30.272 | 8,4% | 6,5 | 2.069 | 113,7 |

### Densidade populacional (hab./km²)

| Densidade populacional (hab./km²) | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| até 100 | 179.589 | 105.044 | 29,3% | 8,4 | 2.767 | 158,2 |
| 101-500 | 191.804 | 104.365 | 29,1% | 9,5 | 2.061 | 140,0 |
| 501-2.000 | 151.499 | 77.040 | 21,5% | 10,9 | 2.244 | 188,0 |
| 2.001-5.000 | 105.737 | 49.653 | 13,9% | 12,1 | 2.069 | 196,9 |
| acima de 5.000 | 49.384 | 22.258 | 6,2% | 13,2 | 2.037 | 198,5 |

### Área

| Área | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| A | 103.957 | 61.957 | 17,3% | 8,2 | 2.301 | 124,9 |
| B | 75.459 | 43.002 | 12,0% | 8,8 | 3.370 | 206,4 |
| C | 191.880 | 104.403 | 29,1% | 9,5 | 2.060 | 140,0 |
| D | 151.596 | 77.088 | 21,5% | 10,9 | 2.243 | 187,9 |
| E | 137.167 | 63.786 | 17,8% | 12,2 | 2.126 | 204,1 |
| F | 17.954 | 8.125 | 2,3% | 13,9 | 1.524 | 145,2 |

### Combustível

| Combustível | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| Diesel | 332.136 | 170.588 | 47,6% | 9,8 | 2.052 | 161,8 |
| Regular | 345.877 | 187.773 | 52,4% | 10,3 | 2.487 | 172,1 |

### Marca do veículo

| Marca do veículo | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| B1 | 162.736 | 95.315 | 26,6% | 9,1 | 2.097 | 151,7 |
| B10 | 17.707 | 9.490 | 2,6% | 9,0 | 2.200 | 177,4 |
| B11 | 13.585 | 6.883 | 1,9% | 10,5 | 3.357 | 323,8 |
| B12 | 166.024 | 64.802 | 18,1% | 13,7 | 2.083 | 135,0 |
| B13 | 12.178 | 6.768 | 1,9% | 9,6 | 2.155 | 171,6 |
| B14 | 4.047 | 2.271 | 0,6% | 7,3 | 1.693 | 97,7 |
| B2 | 159.861 | 94.824 | 26,5% | 9,0 | 2.763 | 198,3 |
| B3 | 53.395 | 28.576 | 8,0% | 9,9 | 2.140 | 181,9 |
| B4 | 25.179 | 13.770 | 3,8% | 9,5 | 2.317 | 184,9 |
| B5 | 34.753 | 19.984 | 5,6% | 10,1 | 1.746 | 145,2 |
| B6 | 28.548 | 15.677 | 4,4% | 9,3 | 1.564 | 124,9 |

### Região

| Região | Apólices | Exposição (anos) | % da exposição | Frequência (por 100 anos-apólice) | Severidade média (u.m.) | Custo por ano-exposição (u.m.) |
|---|---|---|---|---|---|---|
| R11 | 69.791 | 30.198 | 8,4% | 13,2 | 1.761 | 151,1 |
| R21 | 3.026 | 1.204 | 0,3% | 13,3 | 6.250 | 399,6 |
| R22 | 7.994 | 3.573 | 1,0% | 12,3 | 2.190 | 192,5 |
| R23 | 8.784 | 3.177 | 0,9% | 9,5 | 1.489 | 103,1 |
| R24 | 160.601 | 102.706 | 28,7% | 9,0 | 2.946 | 185,7 |
| R25 | 10.893 | 6.653 | 1,9% | 9,5 | 2.057 | 139,8 |
| R26 | 10.492 | 5.023 | 1,4% | 10,2 | 1.844 | 126,7 |
| R31 | 27.285 | 11.488 | 3,2% | 10,2 | 1.732 | 142,3 |
| R41 | 12.990 | 8.112 | 2,3% | 7,5 | 2.210 | 127,5 |
| R42 | 2.200 | 1.209 | 0,3% | 11,0 | 1.320 | 100,5 |
| R43 | 1.326 | 564 | 0,2% | 10,1 | 2.014 | 135,8 |
| R52 | 38.751 | 21.930 | 6,1% | 9,2 | 1.631 | 117,2 |
| R53 | 42.122 | 27.753 | 7,7% | 9,7 | 2.085 | 140,6 |
| R54 | 19.046 | 11.163 | 3,1% | 8,7 | 1.631 | 116,9 |
| R72 | 31.329 | 14.316 | 4,0% | 9,4 | 1.816 | 133,8 |
| R73 | 17.141 | 7.014 | 2,0% | 9,8 | 1.462 | 76,9 |
| R74 | 4.567 | 2.396 | 0,7% | 10,8 | 1.423 | 117,0 |
| R82 | 84.752 | 45.333 | 12,7% | 11,1 | 2.428 | 226,7 |
| R83 | 5.287 | 2.322 | 0,6% | 8,1 | 1.305 | 79,2 |
| R91 | 35.805 | 14.711 | 4,1% | 10,3 | 1.902 | 138,1 |
| R93 | 79.315 | 35.749 | 10,0% | 10,9 | 2.301 | 192,2 |
| R94 | 4.516 | 1.766 | 0,5% | 14,0 | 3.520 | 263,1 |

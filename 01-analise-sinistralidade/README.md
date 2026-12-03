# Análise de sinistralidade e perfil de risco

> Status: ✅ análise exploratória concluída · próximo passo: modelagem de frequência e severidade

## Problema de negócio
Quais perfis de segurado, veículos e regiões concentram mais sinistros e maior custo? Como isso apoia decisões de precificação e de prevenção de risco?

## Dados
**freMTPL2** (*French Motor Third-Party Liability*), dataset público de seguro auto de responsabilidade civil, disponível no [OpenML](https://www.openml.org) (ids 41214 e 41215):

- `freMTPL2freq`: 678.013 apólices, com exposição (fração do ano), número de sinistros e características do condutor, do veículo e da região.
- `freMTPL2sev`: 26.639 sinistros, com o valor de cada um.

A base não traz o valor do prêmio, então não é possível calcular a sinistralidade clássica (sinistros ÷ prêmio). Uso o **custo por ano-exposição** (prêmio puro), que combina frequência e severidade.

## Metodologia
1. **Qualidade dos dados:** nulos, duplicados, intervalos de valores e consistência entre as duas tabelas.
2. **Limpeza e decisões documentadas:** exposição limitada a 1 ano, contagem de sinistros limitada a 4, valor somado por apólice e inconsistências entre tabelas contadas, não apagadas.
3. **Indicadores por perfil:** frequência, severidade e custo por ano-exposição por idade do condutor, bônus-malus, idade do veículo, densidade, área, combustível, marca e região. As razões são calculadas somando antes de dividir, para ponderar pela exposição.
4. **Visualizações:** barras por segmento, mapa de risco (idade do condutor × idade do veículo) e distribuição do valor dos sinistros.
5. **Conclusões em linguagem de negócio**, geradas a partir dos próprios dados.

## Principais resultados
As conclusões, os gráficos e as tabelas por segmento estão em **[resultados.md](resultados.md)**, gerado pelo notebook.

![Frequência por idade do condutor](images/frequencia_por_idade.png)

![Mapa de risco](images/mapa_risco_idade_veiculo.png)

![Distribuição do valor dos sinistros](images/distribuicao_valor_sinistros.png)

## Como rodar
```bash
git clone https://github.com/IsaPogetto/portfolio-dados-seguros.git
cd portfolio-dados-seguros
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cd 01-analise-sinistralidade/notebooks
jupyter notebook
```
Abra `analise_sinistralidade.ipynb` e execute todas as células (*Kernel → Restart & Run All*). Se os CSVs não estiverem em `data/`, o notebook os baixa do OpenML automaticamente (requer internet).

## Estrutura
```
01-analise-sinistralidade/
├── data/          # CSVs (não versionados)
├── images/        # gráficos gerados pelo notebook
├── notebooks/     # analise_sinistralidade.ipynb
├── resultados.md  # conclusões, gráficos e tabelas
└── README.md
```

## Limitações e próximos passos
- **Sem prêmio na base:** o custo por ano-exposição substitui a sinistralidade clássica.
- **Análise por uma variável por vez:** os perfis se misturam (o mapa de risco cruza apenas duas). Um modelo estatístico separaria melhor o efeito de cada variável.
- **Dados franceses de uma seguradora específica:** demonstram a metodologia, mas não representam o mercado brasileiro.
- **Próximos passos:** GLM Poisson (frequência) e Gamma (severidade), carga em PostgreSQL (projeto 2) e comparação com o Autoseg da SUSEP.

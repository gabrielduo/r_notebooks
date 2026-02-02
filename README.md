# Air & Weather Bulletin — Visualizações (MET, IQAR e OpenAir)

Este repositório reúne notebooks para gerar visualizações usadas em um boletim de ar e clima. A proposta é manter um fluxo direto: você ajusta as entradas necessárias no notebook e obtém figuras prontas para comunicação (relatório, boletim, apresentação).

## Estrutura do repositório

Os notebooks ficam em `notebooks/` e estão separados por abordagem/ferramenta:

- `notebooks/met/met.ipynb`
- `notebooks/iqar/iqar.ipynb`
- `notebooks/openair/openair.ipynb`

Cada um segue uma lógica própria, mas o objetivo final é o mesmo: transformar dados brutos (meteorologia e/ou qualidade do ar) em visualizações adaptadas para o boletim.

## Requisitos

- JupyterLab ou Jupyter Notebook
- Kernel de R configurado no Jupyter
- Pacotes de R utilizados pelos notebooks (instalar conforme indicado no próprio notebook)

## MET (`notebooks/met/met.ipynb`)

Bloco voltado para contexto meteorológico e variáveis que ajudam a interpretar o período (temperatura média e faixa mínima/máxima, pressão atmosférica, radiação solar, precipitação e umidade). 

![collage1](https://github.com/user-attachments/assets/c597467f-8691-4aaa-a779-ee98c5c22002)

## IQAR (`notebooks/iqar/iqar.ipynb`)

Bloco voltado para qualidade do ar: consolidações, indicadores e classificações por período/estação (séries temporais, distribuição por classes e visões comparativas).

![collage2](https://github.com/user-attachments/assets/d4d15fc4-3009-40ec-8991-d0991677f69d)

## OpenAir (`notebooks/openair/openair.ipynb`)

Bloco voltado para análises e gráficos usando o ecossistema OpenAir (R), com foco em padrões temporais e visualizações diagnósticas de qualidade do ar. Ideal para complementar a leitura do boletim com gráficos mais analíticos sem perder clareza.

<img width="5014" height="2301" alt="PAINEL_EAMA31_PM10_PM25_2025-12" src="https://github.com/user-attachments/assets/5b8035ba-ab1a-472a-b6a9-50ad38580fb3" />

# AlertaTB: Painel Preditivo e Monitoramento Epidemiológico da Tuberculose no Brasil

Projeto da equipe TechCare Analytics (Squad M2SV2) para o FMU TECH Inovação 2026.2, desafio ODS 3 (Saúde e Bem-Estar). Centro Universitário FMU | FIAM-FAAM, Escola TECH (FMU Level UP).

<p align="center">
  <img src="assets/identidade-visual/logo.svg" alt="AlertaTB" width="360">
</p>

<p align="center">
  <a href="https://mateusmellomaia12-cloud.github.io/alertatb/"><strong>Acessar o painel online</strong></a>
</p>

---

## Pitch

Mais de 110 mil pessoas são diagnosticadas com tuberculose por ano no Brasil. É uma doença que tem tratamento e cura, mas os casos voltaram a subir: foram 31,1% a mais entre 2013 e 2024. Os dados estão disponíveis no DATASUS, só que em tabelas que dão trabalho para analisar, e na prática o sistema de saúde acaba reagindo depois que o problema já cresceu.

O AlertaTB junta esses dados num painel que mostra onde a doença está crescendo mais rápido e quantos casos devem aparecer nos próximos dez anos. A ideia é que uma secretaria de saúde consiga se planejar antes (comprar testes e remédios, reforçar equipes, direcionar campanhas).

### Diferencial
- Além do histórico, o painel projeta os casos de 2025 a 2034 por região, estado e sexo. 
- Cada recorte recebe um selo de alerta (Crítico, Atenção ou Moderado) calculado pela velocidade e pela consistência do crescimento. 
- O R² e o erro do modelo ficam visíveis, para dar uma noção de quanto confiar em cada projeção. 
- Só usamos dados públicos e oficiais (DATASUS e IBGE), e todo o cálculo está em Python neste repositório. 
- A leitura é rápida, pensada para quem toma decisão e não necessariamente entende de estatística. 

---

## Sobre o projeto

### O problema
A tuberculose ainda é um problema sério de saúde pública no Brasil. De 2013 a 2024 os casos confirmados passaram de 86.212 para 113.012, um aumento de 31,1%. A única queda foi em 2020 (86.160 casos), por causa da subnotificação durante a pandemia.

Os dados são públicos (SINAN/DATASUS), mas ficam espalhados em tabelas estáticas, o que dificulta enxergar as tendências por região e por perfil. Em 2024, por exemplo, o Sudeste concentrou 44,9% dos casos (São Paulo 22,9% e Rio de Janeiro 15,1%), e os homens foram 70,3% das notificações.

### Público-alvo
- Gestores de secretarias de saúde municipais e estaduais (orçamento, compra de medicamentos e testes)
- Coordenadores de vigilância epidemiológica (monitoramento e busca ativa)
- Pesquisadores e quem formula políticas públicas

### A solução
O AlertaTB é um painel web que transforma a base do SINAN/DATASUS em gráficos interativos e usa regressão linear para projetar os casos de 2025 a 2034. Pela projeção, são cerca de 2.430 casos a mais por ano, chegando a 132.690 em 2034 se nada mudar. O ano de 2020 ficou fora do cálculo por ser atípico. O painel também tem filtros e alertas para as regiões que crescem mais rápido.

### ODS 3
O projeto se encaixa na meta 3.3 da ONU, que fala em acabar com epidemias de doenças transmissíveis como a tuberculose. A proposta é ajudar a antecipar aumentos regionais, direcionar campanhas e usar melhor os recursos do SUS.

---

## Base de dados

| Item | Descrição |
|---|---|
| Fonte | SINAN (Sistema de Informação de Agravos de Notificação), via DATASUS / Ministério da Saúde |
| Período | 2013 a 2024. Casos confirmados por ano de diagnóstico e local de notificação, consulta ao TABNET em 27/11/2026 |
| Recortes | Brasil, 5 regiões, 27 estados e sexo |
| População | IBGE, Projeções da População (revisão 2024), usada para a taxa por 100 mil habitantes |
| Mapa | Malha dos estados do IBGE, convertida em SVG por [`analysis/gerar_mapa.py`](analysis/gerar_mapa.py) |
| Fatores | TABNET (SINAN): desfecho do tratamento, abandono, HIV, situação de rua, drogas, alcoolismo, PPL e casos novos |

Arquivos em [`data/`](data/):
- [`data/raw/Analise_Tuberculose.xlsx`](data/raw/Analise_Tuberculose.xlsx): planilha original, com estatística descritiva, correlação, regressões e projeções.
- [`data/processed/tuberculose_2013_2024.csv`](data/processed/tuberculose_2013_2024.csv): série histórica usada no painel, montada a partir do TABNET (corrige alguns erros de digitação da planilha).
- [`data/raw/base_original_planilha_2013_2024.csv`](data/raw/base_original_planilha_2013_2024.csv): os números da planilha do Checkpoint 1, guardados para comparação.
- [`data/processed/projecao_2025_2034.csv`](data/processed/projecao_2025_2034.csv): projeção original da planilha.
- [`data/raw/ibge_populacao_2013_2034.csv`](data/raw/ibge_populacao_2013_2034.csv) e [`data/raw/tabnet/`](data/raw/tabnet/): baixados por [`analysis/baixar_dados_externos.py`](analysis/baixar_dados_externos.py).
- [`data/processed/dados_painel.json`](data/processed/dados_painel.json): gerado por [`analysis/regressao.py`](analysis/regressao.py) e lido pelo site.

### Taxa por 100 mil habitantes
A taxa do Brasil subiu 22,9% desde 2013, então o aumento não se explica só pelo crescimento da população.

| Recorte | Taxa 2013 | Taxa 2024 | Variação |
|---|---:|---:|---:|
| Brasil | 43,3 | 53,2 | +22,9% |
| Rio de Janeiro | 79,5 | 99,4 | +25,0% |
| Norte | 52,8 | 81,4 | +54,2% |
| Homens | 59,8 | 76,6 | +28,1% |

### Por que os casos estão crescendo (TABNET, 2013 a 2024)
- A cura caiu de 70,4% para 58,0% (a meta da OMS é 85%) e o abandono do tratamento subiu de 13,5% para 18,9% (o aceitável é até 5%).
- Os retornos após abandono cresceram 164%. Quem interrompe o tratamento continua transmitindo e acaba voltando depois.
- Cresceram mais que o total de casos: pessoas em situação de rua (+115%) e uso de drogas (+118%) desde 2015, alcoolismo (+72%), óbitos por TB (+64%) e coinfecção TB-HIV (+51%).
- A incidência de casos novos foi de 39,8 por 100 mil em 2024. A meta nacional é ficar abaixo de 10 até 2035, o que exigiria uma queda de uns 12% ao ano.

A avaliação completa da base, com os problemas que encontramos, está em [docs/avaliacao_da_base.md](docs/avaliacao_da_base.md).

### Principais indicadores

| Recorte | Casos 2024 | Crescimento/ano | R² | Projeção 2034 |
|---|---:|---:|---:|---:|
| Brasil | 113.012 | +2.430 | 0,84 | 132.690 |
| Norte | 15.199 | +568 | 0,94 | 19.983 |
| Nordeste | 28.126 | +531 | 0,81 | 32.975 |
| Centro-Oeste | 5.568 | +121 | 0,63 | 6.527 |
| Sul | 13.428 | +190 | 0,59 | 14.624 |
| Sudeste | 50.691 | +1.019 | 0,82 | 58.581 |
| São Paulo | 25.854 | +457 | 0,68 | 28.988 |
| Rio de Janeiro | 17.121 | +374 | 0,94 | 20.621 |
| Masculino | 79.395 | +1.906 | 0,88 | 95.784 |
| Feminino | 33.608 | +523 | 0,65 | 36.889 |

A regressão foi feita sem 2020. Com esse ano no cálculo, o R² do Brasil cai de 0,84 para 0,71 e a projeção fica mais baixa do que deveria.

---

## Tecnologias

| Parte | Tecnologias | Para quê |
|---|---|---|
| Tratamento e modelagem | Python (Pandas, NumPy, Scikit-learn) | Regressão por recorte, backtest, projeção 2025–2034 e selos de alerta ([`analysis/`](analysis/)) |
| Painel web | HTML, CSS, JavaScript e [Chart.js](https://www.chartjs.org/) | As 5 telas, com filtros, gráficos e ranking ([`web/`](web/)) |
| Hospedagem | GitHub Pages | Deixar o painel online |
| Versionamento e protótipo | Git, GitHub, Draw.io e Canva | Código, documentação e wireframes |
| Identidade visual | Poppins, Inter e paleta roxa | Guia em [`assets/identidade-visual/`](assets/identidade-visual/) |

Ferramentas de apoio: usamos assistente de IA para apoiar a programação e a revisão dos textos. As decisões do projeto, a escolha dos dados e a validação dos resultados foram feitas pela equipe.

Escolhemos Python porque é o padrão para análise de dados e deixa o cálculo reproduzível, sem número copiado à mão. O site é em HTML, CSS e JavaScript puro para abrir em qualquer navegador, sem instalar nada: quem for usar só precisa do link. O Chart.js é leve e gratuito, e o GitHub Pages hospeda o site de graça direto do repositório.

No começo pensamos em usar o Power BI, mas decidimos fazer tudo no painel web: o gestor abre por um link, sem licença nem conta, inclusive no celular, e o cálculo continua todo em Python, aberto e reproduzível.

Como os dados chegam ao painel:
```
data/processed/tuberculose_2013_2024.csv  (SINAN/DATASUS)
data/raw/ibge_populacao_2013_2034.csv     (IBGE)   <- python analysis/baixar_dados_externos.py
data/raw/tabnet/*.csv                     (TABNET) <-'
        |
        v  python analysis/regressao.py
data/processed/dados_painel.json  +  web/js/dados.js
        |
        v  lido pelo navegador
web/index.html: Visão Geral, Regiões e Perfil, Alertas, Motivo do crescimento, Modelagem
```

---

## Telas

O caminho principal é: abrir o painel, ver os números do Brasil, filtrar por região, estado ou sexo e acompanhar o gráfico mudar. Na tela de Alertas aparecem os lugares que precisam de mais atenção, e clicando em uma linha abre o gráfico daquele lugar.

### 1. Visão Geral
Filtro por recorte, 5 indicadores (casos em 2024, crescimento 2013–2024, casos a mais por ano, projeção para 2034 e taxa por 100 mil habitantes) e o gráfico do histórico com a projeção tracejada. Dá para alternar o gráfico entre número de casos e taxa por 100 mil.

![Tela 1 - Visão Geral](assets/prints/tela1-visao-geral.png)

### 2. Regiões e Perfil
Compara dois anos escolhidos (por exemplo 2013 e 2024) e mostra quanto cada região, estado e sexo cresceu, com uma frase de resumo no topo. Tem o mapa dos 27 estados (taxa, variação ou número de casos, com ranking e detalhes ao clicar), a variação por região comparada com o Brasil, a evolução das regiões, cartões comparativos, o perfil por sexo e a participação de cada região no total. De 2013 a 2024, por exemplo, o Norte cresceu 71,2%, quase 4 vezes mais que o Sul.

![Tela 2 - Regiões e Perfil](assets/prints/tela2-regioes-perfil.png)

### 3. Alertas
Alerta para as tendências críticas, ranking de risco com os selos (filtrável por regiões, estados e sexo), a regra usada no cálculo e a conferência da qualidade dos dados.

![Tela 3 - Alertas](assets/prints/tela3-alertas.png)

### 4. Motivo do crescimento
Mostra o que cresceu mais rápido que o total de casos (abandono, retorno após abandono, situação de rua, drogas, alcoolismo, óbitos, HIV e sistema prisional), a queda da cura e a alta do abandono em relação às metas da OMS, e a distância até a meta nacional de 2035 (menos de 10 casos novos por 100 mil).

![Tela 4 - Motivo do crescimento](assets/prints/tela4-motivo-do-crescimento.png)

### 5. Modelagem
Mostra como testamos os modelos:
- Modelo de risco de abandono do tratamento: regressão logística com sexo, idade, situação de rua, drogas, álcool e HIV. Treinamos com 369 mil pacientes de 2015 a 2019 e testamos com 242 mil de 2021 a 2023. Resultados: curva ROC com AUC de 0,69, KS de 27,7 (p < 0,001), matriz de confusão, razões de chance (estar em situação de rua quase quadruplica a chance de abandonar) e faixas de risco, que vão de 9,5% a 42% de abandono.
- Teste KS de normalidade, com a correção de Lilliefors, nos resíduos da regressão de projeção: 34 dos 35 recortes passaram.

![Tela 5 - Modelagem](assets/prints/tela5-modelagem.png)

---

## Como executar

### Online
É só acessar https://mateusmellomaia12-cloud.github.io/alertatb/. Não precisa instalar nada.

### No computador
```bash
git clone https://github.com/mateusmellomaia12-cloud/alertatb.git
cd alertatb
# depois é só abrir o arquivo web/index.html no navegador
# (precisa de internet para carregar as fontes e a biblioteca de gráficos)
```

### Recalcular os dados (Python 3.10 ou mais novo)
Só precisa se quiser atualizar os dados com uma consulta nova ao DATASUS e ao IBGE.
```bash
pip install -r analysis/requirements.txt
python analysis/baixar_dados_externos.py   # opcional: baixa de novo os dados do TABNET e do IBGE
python analysis/baixar_dados_abandono.py   # opcional: perfis de pacientes para o modelo de abandono
python analysis/regressao.py               # gera data/processed/dados_painel.json e web/js/dados.js
```

Slides da apresentação final: [PowerPoint](docs/checkpoint3/AlertaTB_apresentacao_final.pptx) e [PDF](docs/checkpoint3/AlertaTB_apresentacao_final.pdf).

Vídeo de demonstração: [assistir ou baixar (mp4)](https://github.com/mateusmellomaia12-cloud/alertatb/releases/download/checkpoint-2/alertatb-demonstracao-checkpoint2.mp4), também disponível no [release do Checkpoint 2](https://github.com/mateusmellomaia12-cloud/alertatb/releases/tag/checkpoint-2).

---

## Estrutura do repositório

```
├── analysis/          # scripts Python (dados, regressão e modelagem)
├── assets/
│   ├── identidade-visual/   # logo, cores e fontes
│   └── prints/              # prints das telas
├── data/
│   ├── raw/           # dados originais (DATASUS, IBGE, TABNET)
│   └── processed/     # dados tratados usados no painel
├── docs/
│   ├── edital/        # regulamento do FMU TECH Inovação
│   ├── checkpoint1/   # entrega do Checkpoint 1
│   ├── checkpoint2/   # checklist e roteiro do vídeo do Checkpoint 2
│   ├── checkpoint3/   # slides e roteiro da apresentação final
│   └── divisao_de_tarefas.md
├── web/               # o painel (index.html, css, js, img)
└── index.html         # redireciona o GitHub Pages para web/
```

---

## Cronograma

| Etapa | Período | Entregas | Status |
|---|---|---|---|
| Checkpoint 1: Ideação | 19/10 a 30/10 | Problema, base de dados, análise inicial, tecnologias e wireframes | Entregue |
| Checkpoint 2: Protótipo | 09/11 a 27/11 | Protótipo funcionando, README, prints e vídeo | Entregue |
| Apresentação final (Top 20) | 08/12/2026, 19h | Pitch de 5 min e demonstração ao vivo ([slides](docs/checkpoint3/)) | Selecionados |

---

## Equipe TechCare Analytics

Todo mundo participou de todas as etapas, e as decisões do projeto foram tomadas pelo grupo. A tabela mostra quem ficou à frente de cada parte. Os detalhes estão em [`docs/divisao_de_tarefas.md`](docs/divisao_de_tarefas.md).

| Integrante | Frente |
|---|---|
| Mateus Figueiró | Pesquisa e contexto |
| Mateus | Desenvolvimento, publicação e documentação |
| Sindclay | Identidade visual e slides |
| Vinicius Cotrim | Roteiro, vídeo e pitch |
| Vinicius Eiji | Análise e validação dos dados |

Para contribuir, veja o [CONTRIBUTING.md](CONTRIBUTING.md).

---

<sub>Dados: SINAN/DATASUS (Ministério da Saúde) e IBGE. Projeto acadêmico do FMU TECH Inovação 2026.2.</sub>

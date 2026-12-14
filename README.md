# El Niño: utilizando a Ciência de Dados para analisar o impacto do fenômeno na temperatura e precipitação do estado de São Paulo

Projeto Integrador desenvolvido no curso de **Ciência de Dados** da **Fatec Baixada Santista – Rubens Lara**, com foco na aplicação de técnicas de Ciência de Dados e **ETL** (**Excel** e **Power BI**) sobre dados meteorológicos do **INMET** entre **2008 e 2026** (abrangendo os eventos de El Niño no recorte de 2009 a 2026).

📄 **Artigo Técnico:** `artigo/artigo-el-nino-sp.pdf`

---

### Algumas Visualizações da Análise

#### Evolução Temporal do ONI e Anomalia da Temperatura Mínima (2008–2026)
Comparação entre a evolução do índice oceânico **ONI** (painel superior) e a **anomalia da temperatura mínima** (`Anomalia Tmin`) ao longo do tempo, colorida pelas fases do ENOS (*La Niña*, *Neutro* e *El Niño*).

![Evolução temporal do ONI e da anomalia de temperatura mínima](img/oni-e-anomalia-tmin-temporal.png)

#### Distribuição da Anomalia de Temperatura Mínima por Grupo Regional
Boxplots da anomalia mensal da temperatura mínima (°C) por fase do ENOS (*La Niña*, *Neutro* e *El Niño*) nos seis grupos regionais (G1 a G6), exibindo mediana, quartis e média.

![Boxplots da anomalia de temperatura mínima por grupo regional](img/boxplot-anomalia-tmin-grupos.png)

---

### Escopo e Metodologia

* **Fonte dos Dados:** Estações Meteorológicas Automáticas (EMAs) do **INMET** no estado de São Paulo, com classificação das fases do ENOS pelo **ONI** (*Oceanic Niño Index* — *El Niño*), associando cada trimestre móvel ao seu mês central.
* **Seleção das Estações:** Das 43 estações ativas no recorte, **31 estações** foram selecionadas e agrupadas em **6 regiões** (G1 Sul/Sudoeste, G2 Serra/Vale do Paraíba, G3 Metropolitana, G4 Centro/Centro-Leste, G5 Oeste/Noroeste e G6 Norte/Nordeste), com validação exploratória via agrupamento hierárquico de Ward e *k-means*.
* **Tratamento e Qualidade (ETL):** Agregação dos dados diários para mensais (exigindo ao menos 20 dias válidos para temperatura e 25 dias para precipitação), controle de qualidade para falhas de pluviômetro e cálculo de anomalias em relação ao comportamento médio do período (224 meses classificados entre janeiro de 2008 e setembro de 2026, com 60 meses de *El Niño*, 100 de *Neutro* e 64 de *La Niña*, excluindo setembro de 2026 sem classificação).

---

### Principais Resultados

* **Temperatura mínima com sinal mais consistente:** A diferença média entre as anomalias de *El Niño* e *La Niña* variou de **+0,92 °C** (G5) a **+0,98 °C** (G1), com média geral de **+0,95 °C**, repetindo-se nos seis grupos regionais.
* **Relação com a intensidade do ONI:** Observou-se associação positiva moderada ($r$ entre **0,40 e 0,43**) entre o índice ONI e as anomalias mensais de temperatura mínima, destacando-se episódios como 2014–2016 e 2023–2024, além de oscilações e registros preliminares de 2026.
* **Precipitação e sazonalidade:** A resposta pluviométrica apresentou maior heterogeneidade espacial e correlação mensal fraca com o ONI, com padrão positivo mais consistente entre os seis grupos na **primavera (SON)**, variando de cerca de **+22,8 mm** (G4) a **+43,6 mm** (G5) na diferença entre *El Niño* e *La Niña*.
* **Caráter exploratório:** Os achados expressam associações descritivas na série analisada, não permitindo inferir causalidade isolada nem generalizar sem considerar lacunas de estações, tendências de longo prazo e fatores locais/regionais.

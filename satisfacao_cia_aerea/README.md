# Análise de Satisfação de Clientes — Companhia Aérea (Projeto Fictício)

Este projeto apresenta uma análise completa de satisfação de passageiros de uma companhia aérea fictícia, estruturada com o método **Fato → Dimensão → Hipótese**, e um dashboard interativo desenvolvido no Power BI para comunicar os achados a um público de Coordenadores e Gerentes.

O objetivo não foi só descrever os dados, mas responder a uma pergunta de negócio concreta: **quais fatores mais aumentam a insatisfação dos clientes, e quais deles a companhia realmente consegue controlar?**

---

## 🎯 Contexto de Negócio

| Item | Definição |
|---|---|
| **Quem consome a análise** | Coordenadores e Gerentes |
| **Pergunta principal** | Quais fatores contribuem para a satisfação dos clientes? |
| **Decisão embasada** | Identificar os fatores que mais aumentam a insatisfação (ou reduzem a satisfação), para priorizar onde investir |

A premissa central do projeto: nem todo fator relevante é um fator **acionável**. Perfil do cliente (fidelidade, tipo de viagem, classe) ajuda a *segmentar* o problema, mas não é algo que a companhia decide por decreto. A recomendação final precisa separar os dois tipos de achado.

---

## 🗂️ Fonte dos Dados

Dataset presente na pasta 'dados' neste repositório.

Dataset público do Kaggle: **129.880 respostas de passageiros**, 22 colunas, cobrindo perfil do cliente, dados operacionais do voo e 13 avaliações de serviço (notas de 0 a 5 dadas pelo próprio passageiro).

- **Variável alvo (`satisfaction`)**: booleana, 56,6% insatisfeitos vs. 43,4% satisfeitos.
- **Nulos**: 393 valores (0,3%) na coluna de atraso na chegada — removidos por representarem uma fração irrelevante da base.
- **Viés da amostra**: 81,7% clientes fiéis, 69,1% em viagem a negócios, quase metade em Classe Executiva — a base é enviesada para esse perfil, o que limita a generalização das conclusões para o cliente eventual/lazer.
- **Tratamento das notas de serviço**: o valor "0" em 12 das 13 colunas de avaliação representa "não avaliado/não aplicável", não uma nota mínima — foi tratado como categoria separada em todos os cálculos, para não distorcer médias e taxas.

---

## 🧭 Método de Análise

### 1. Coluna Fato
`satisfaction` (True/False). Como é uma variável binária, todo o trabalho foi feito em **taxa de satisfação por grupo**, não em médias de métrica contínua.

### 2. Dimensões

| Dimensão | Colunas |
|---|---|
| **Cliente** | Gênero, Tipo de Cliente, Idade, Tipo de Viagem, Classe |
| **Operacional** | Distância do Voo, Atraso na Partida, Atraso na Chegada |
| **Serviço — Pré-voo** | Facilidade de Reserva Online, Embarque Online, Check-in, Localização do Portão, Conveniência do Horário |
| **Serviço — Em voo** | Wifi, Comida e Bebida, Conforto do Assento, Entretenimento, Serviço de Bordo, Espaço para Pernas, Despacho de Bagagem, Limpeza |

O bloco de Serviço foi dividido em Pré-voo e Em voo porque tratar as 13 colunas como um grupo único esconderia qual ponto de contato específico pesa mais — informação essencial para decidir onde investir.

### 3. Hipóteses e Validação

Cada hipótese foi formulada com lógica de negócio explícita, verificada com dados reais (Python/pandas), e recebeu um veredito — ✅ Válida, ❌ Inválida ou ⚠️ Parcial/Inconclusiva — antes de qualquer gráfico ser construído.

---

## 📋 Hipóteses Testadas

| # | Hipótese | Veredito | Achado principal |
|---|---|---|---|
| 1 | Clientes fiéis são mais satisfeitos que não-fiéis? | ✅ Válida | 47,8% vs. 24,0% — mas é variável de segmentação, não de ação direta |
| 2 | Viagem a negócio tem satisfação maior que viagem pessoal? | ✅ Válida | 58,4% vs. 10,1% — a maior diferença de grupo da análise. Persiste mesmo controlando por Classe |
| 3 | Classe Executiva tem satisfação muito maior que Econômica? | ✅ Válida | 69,4% vs. 18,8% — quase 4x maior |
| 4 | Atraso reduz a satisfação mesmo com bom serviço a bordo? | ⚠️ Parcial | Atraso reduz a satisfação em todos os níveis de serviço, mas o efeito é proporcional à qualidade: no grupo com serviço ruim, atraso severo reduz a satisfação em ~53% (relativo); no grupo com bom serviço, a queda é de apenas ~4% |
| 5 | Embarque Online e Facilidade de Reserva Online baixos reduzem a satisfação mais que outros itens de pré-voo? | ⚠️ Parcial | Embarque Online tem o maior gap de toda a base (≈60 p.p.); Facilidade de Reserva não se destaca dos demais. Dois itens (Localização do Portão e Conveniência do Horário) mostraram relação **invertida** com a satisfação |
| 6 | Despacho de Bagagem e Limpeza funcionam como fatores higiênicos? | ⚠️ Inconclusiva | Os dois itens têm padrões diferentes entre si — não podem ser tratados como um único tipo de fator |
| 7 | Qual item de experiência em voo tem a maior diferença de satisfação entre nota baixa e alta? | ✅ Válida | Wifi (46,3 p.p.) e Entretenimento (44,6 p.p.) lideram; Comida e Bebida (21,9 p.p.) e Despacho de Bagagem (24,1 p.p.) têm o menor impacto |
| 8 | Embarque Online baixo **e** Facilidade de Reserva Online baixa juntos → satisfação ainda menor? | ✅ Válida | Efeito de interação, não apenas soma: satisfação cai para **5,9%** quando os dois estão ruins, bem abaixo do que a soma dos efeitos isolados previa |

### Achado investigado à parte: a relação invertida em Localização do Portão e Conveniência do Horário

Dois itens de pré-voo mostraram, na análise agregada, uma relação contraintuitiva: nota alta associada a satisfação *menor*. Em vez de deixar isso como "pendência", a causa foi investigada cruzando com Tipo de Viagem:

- **Conveniência do Horário** — explicado. O padrão invertido era um efeito de composição (viés de confundimento clássico): o grupo "nota alta" tinha proporcionalmente muito mais passageiros de lazer, que já têm satisfação baixa por natureza, independente dessa nota. Controlando por Tipo de Viagem, a relação volta ao esperado (nota alta = mais satisfação).
- **Localização do Portão** — não explicado. Mesmo controlando por Tipo de Viagem e Classe, o padrão invertido persiste. Fica registrado como limitação da análise, não como conclusão forçada.

---

## 🔎 Causas Raiz Mais Prováveis

1. **Embarque Online** é o maior driver individual de satisfação em toda a base — maior até que qualquer item de experiência em voo.
2. **Wifi e Entretenimento a bordo** são os fatores de experiência em voo com maior poder de diferenciação entre satisfeitos e insatisfeitos.
3. **A combinação de processos digitais ruins (Embarque + Reserva Online)** tem um efeito multiplicativo, não aditivo — é o perfil de maior risco identificado.
4. **Atraso por si só tem impacto moderado**, mas se torna severo quando combinado com serviço mal avaliado.

## 👥 Perfis de Risco Identificados

| Perfil | % satisfeitos | Tamanho |
|---|---|---|
| Embarque Online ruim + Reserva Online ruim | **5,9%** | ~21% da base |
| Serviço em voo ruim + atraso severo | **8,0%** | — |
| Cliente de lazer (independente de classe) | **10,1%** | ~31% da base |

---

## ✅ Recomendações para o Negócio

**Priorizar (fatores acionáveis, maior retorno esperado):**
- Investir na experiência de Embarque Online — é o maior driver individual da base.
- Priorizar Wifi e Entretenimento a bordo entre os investimentos de experiência em voo.
- Monitorar como indicador de alerta precoce a combinação Embarque Online + Facilidade de Reserva Online — clientes com as duas notas baixas são o grupo de maior risco.
- Em cenários de atraso operacional inevitável, reforçar o padrão de serviço em voo — ele amortece boa parte do impacto do atraso na satisfação.

**Usar para segmentar, não para investir diretamente:**
- Classe, Tipo de Viagem e Tipo de Cliente explicam grande parte da variação de satisfação, mas não são alavancas operacionais diretas — servem para identificar *quem* está mais em risco, não *o que* consertar.

---

## ⚠️ Limitações e Próximos Passos

- Toda a análise é **correlacional**. Para afirmar causalidade (ex: "melhorar o Wifi aumenta a satisfação em X%"), seria necessário um experimento controlado (teste A/B).
- A base é enviesada para cliente fiel, corporativo e de Classe Executiva — as conclusões podem não generalizar bem para o cliente eventual ou de lazer.
- Próximo passo natural: um teste controlado isolando a melhoria de Embarque Online para validar o efeito causal antes de qualquer decisão de investimento em larga escala.

---

## 📊 Estrutura do Dashboard

O dashboard foi construído no Power BI em 5 páginas, cada uma respondendo a uma pergunta específica:

1. **Visão Geral** — satisfação por Classe, Tipo de Cliente e Tipo de Viagem.
2. **Serviços Pré-Voo** — ranking de impacto dos itens de pré-voo + achado sobre a relação invertida.
3. **Serviços em Voo** — ranking de impacto dos 8 itens de experiência em voo.
4. **Operacional** — efeito do atraso, isolado e cruzado com a qualidade do serviço.
5. **Perfis de Risco** — cruzamento de Embarque Online x Facilidade de Reserva Online.

---

## 🛠️ Ferramentas e Tecnologias Utilizadas

- **Python (pandas)** — validação estatística de cada hipótese antes da construção de qualquer visual
- **Power BI** — modelagem de dados, medidas e colunas DAX, dashboard interativo
- **Power Query (M)** — tratamento de dados, tradução de colunas para PT-BR, correção de localidade

---

## 📁 Arquivo

O arquivo `.pbix` com o dashboard completo está disponível neste repositório OU [Clique aqui para baixar o arquivo .pbix](./Satisfacao_Empresa_Aerea.pbix).

---

## 🧠 Conclusão

Este projeto demonstra minha capacidade de:

- Estruturar uma investigação de dados usando um método analítico repetível (Fato → Dimensão → Hipótese), com veredito explícito para cada hipótese antes de qualquer visualização
- Diferenciar correlação de causalidade, inclusive investigando achados contraintuitivos em vez de descartá-los como ruído
- Separar fatores acionáveis de fatores de segmentação na hora de recomendar ação de negócio
- Traduzir uma análise técnica em um dashboard visualmente coerente e acessível para um público não-técnico (Coordenadores e Gerentes)

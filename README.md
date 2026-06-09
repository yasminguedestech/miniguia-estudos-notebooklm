# Caderno Temático: Fundamentos de Investimentos com IA

> Projeto prático desenvolvido para o desafio da DIO — uso do NotebookLM como ferramenta de aprendizagem ativa.

---

## 1. Contexto e Objetivos

### Tema escolhido
**Introdução ao Mercado de Capitais e Investimentos para Iniciantes**

O mercado financeiro brasileiro oferece diversas opções de investimento — da renda fixa às ações — mas a ausência de educação financeira básica ainda é uma barreira para muitos brasileiros. Este caderno temático foi criado para sistematizar o aprendizado sobre esse assunto de forma estruturada, utilizando o NotebookLM como motor de síntese e curadoria do conhecimento.

### Objetivos de estudo
- Compreender os principais tipos de investimento disponíveis no Brasil (Tesouro Direto, CDB, LCI/LCA, FIIs, ações)
- Diferenciar renda fixa de renda variável e entender o conceito de risco × retorno
- Aprender os critérios básicos para montar uma carteira de investimentos alinhada ao perfil do investidor
- Conhecer os principais indicadores econômicos (Selic, CDI, IPCA) e como eles impactam os investimentos
- Criar um vocabulário técnico sólido para acompanhar notícias e relatórios do mercado financeiro

---

## 2. Curadoria de Fontes

As fontes abaixo foram selecionadas por serem abertas, confiáveis e adequadas para um aprendizado introdutório.

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | **Tesouro Nacional — Guia do Tesouro Direto** | PDF oficial | [tesouro.fazenda.gov.br](https://www.tesourodireto.com.br/data/files/B2/8E/75/87/24A7E61069CE8477982B7AA8/Guia_Tesouro_Direto.pdf) |
| 2 | **Banco Central do Brasil — Caderno de Educação Financeira** | PDF oficial | [bcb.gov.br](https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/caderno_cidadania_financeira.pdf) |
| 3 | **CVM — Guia do Investidor** | PDF regulatório | [investidor.gov.br](https://www.investidor.gov.br/portaldoinvestidor/export/sites/portaldoinvestidor/publicacao/GuiadoInvestidor.pdf) |
| 4 | **B3 — Como investir na bolsa de valores** | Texto/Web | [b3.com.br/educacional](https://www.b3.com.br/pt_br/market-data-e-indices/servicos-de-dados/market-data/historico/acoes/) |
| 5 | **ENEF — Estratégia Nacional de Educação Financeira** | PDF público | [vidaedinheiro.gov.br](http://www.vidaedinheiro.gov.br/wp-content/uploads/2017/08/Plano-Diretor-ENEF.pdf) |

> **Nota:** Todos os materiais foram obtidos de fontes públicas e governamentais — Tesouro Nacional, Banco Central, CVM e B3. Os PDFs foram carregados diretamente no NotebookLM para análise.

---

## 3. Engenharia de Prompts e "Cicatrizes"

### 3.1 Perguntas estratégicas elaboradas

#### Bloco 1 — Compreensão conceitual
```
P1: "Com base nas fontes carregadas, explique a diferença entre renda fixa
    e renda variável usando exemplos práticos do mercado brasileiro."

P2: "O que é o CDI e por que ele é usado como referência para tantos
    investimentos? Traga a explicação das fontes do Banco Central."

P3: "Quais são os principais riscos que um investidor iniciante deve
    conhecer antes de começar a investir?"
```

#### Bloco 2 — Aplicação prática
```
P4: "Se eu tenho R$ 1.000 para investir e sou conservador, quais seriam
    as opções mais indicadas segundo as fontes disponíveis?"

P5: "Como funciona o Imposto de Renda sobre investimentos? Há isenções
    para pessoas físicas? Baseie-se nas fontes da CVM e Tesouro Nacional."

P6: "Explique o que é perfil de investidor e como eu descubro o meu.
    Use como base o material da CVM."
```

#### Bloco 3 — Síntese e revisão
```
P7: "Crie um resumo comparativo entre Tesouro Selic, CDB e LCI/LCA
    destacando: liquidez, rentabilidade, risco e tributação."

P8: "Liste os 10 termos financeiros mais importantes presentes nas fontes
    e explique cada um em linguagem simples."

P9: "Gere 5 perguntas de revisão sobre os fundamentos de investimentos
    que eu possa usar para testar meu aprendizado."
```

---

### 3.2 Variações de prompts testadas e resultados

#### Prompt original vs. refinado — Exemplo 1

| Versão | Prompt | Problema encontrado |
|--------|--------|---------------------|
| v1 | `"Me fale sobre Tesouro Direto"` | Resposta genérica, sem ancorar nas fontes carregadas |
| v2 | `"Com base no Guia do Tesouro Direto (fonte 1), explique como funciona o Tesouro Selic para um iniciante"` | Resposta específica, com referência à página da fonte |
| v3 | `"Explique o Tesouro Selic em até 5 tópicos, usando linguagem de uma conversa entre amigos, com base no guia oficial"` | Melhor ainda — mais legível, mais didático |

**Aprendizado:** Quanto mais contexto e restrições de formato você dá, mais precisa e útil é a resposta.

---

#### Prompt original vs. refinado — Exemplo 2

| Versão | Prompt | Problema encontrado |
|--------|--------|---------------------|
| v1 | `"Qual o melhor investimento?"` | Resposta vaga, sem base nas fontes |
| v2 | `"Segundo o Guia do Investidor da CVM, quais critérios devo considerar para escolher um investimento alinhado ao meu perfil?"` | Melhor estrutura, mas ainda abstrata |
| v3 | `"Para um investidor com perfil conservador e horizonte de 2 anos, quais são as opções de renda fixa mencionadas nas fontes? Organize por: nome, risco, liquidez e rentabilidade esperada."` | Excelente — estruturado, comparável, acionável |

**Aprendizado:** Especificar perfil, prazo e formato de saída transforma uma pergunta vaga em uma consulta poderosa.

---

### 3.3 Dificuldades encontradas (troubleshooting)

| Situação | Problema | Solução aplicada |
|----------|----------|-----------------|
| PDFs do governo têm layout complexo | O NotebookLM às vezes não conseguia extrair tabelas corretamente | Pedir uma síntese em texto corrido, não em tabela; depois reformatar manualmente |
| Perguntas abertas demais | Respostas longas e sem foco | Adicionar `"em até X tópicos"` ou `"em formato de tabela com colunas A, B, C"` |
| Termos técnicos sem definição nas fontes | IA gerava definição genérica sem ancorar no material | Perguntar especificamente: `"Este termo aparece nas fontes? Onde?"` |
| Conflito entre fontes (datas diferentes) | Material do BACEN de 2013 x CVM de 2022 tinham dados divergentes | Especificar a fonte: `"com base apenas no material da CVM de 2022"` |
| Geração de perguntas de revisão rasas | IA gerava questões óbvias demais | Adicionar: `"crie perguntas de nível intermediário que exijam comparação entre conceitos"` |

---

## 4. Miniguia de Estudo — Entrega Final

### 4.1 Resumos Estruturados

---

#### Módulo 1 — O que são investimentos?

Investir é colocar dinheiro para trabalhar por você. Em vez de deixar o dinheiro parado ou apenas na poupança, você empresta ou aplica seu capital em produtos financeiros que oferecem uma remuneração (juros, dividendos ou valorização).

**Os dois grandes grupos:**

- **Renda Fixa:** você sabe (ou consegue prever) quanto vai receber. Ex: Tesouro Direto, CDB, LCI, LCA, poupança.
- **Renda Variável:** o retorno oscila conforme o mercado. Ex: ações, FIIs (Fundos Imobiliários), ETFs.

**Regra de ouro:** Maior retorno esperado = maior risco assumido.

---

#### Módulo 2 — Indicadores que todo investidor precisa conhecer

| Indicador | O que é | Por que importa |
|-----------|---------|-----------------|
| **Selic** | Taxa básica de juros da economia, definida pelo COPOM | Referência para rendimento do Tesouro Selic e custo do crédito |
| **CDI** | Taxa interbancária, quase igual à Selic | Benchmark para CDBs e fundos DI |
| **IPCA** | Inflação oficial do Brasil (IBGE) | Mede o poder de compra; investimentos devem bater o IPCA |
| **IGP-M** | Índice de inflação usado em contratos de aluguel | Impacta FIIs e contratos de longo prazo |

---

#### Módulo 3 — Principais produtos de Renda Fixa

| Produto | Emissor | Garantia | Tributação | Liquidez |
|---------|---------|----------|------------|----------|
| Tesouro Selic | Governo Federal | Soberana | IR tabela regressiva | Diária (D+1) |
| Tesouro IPCA+ | Governo Federal | Soberana | IR tabela regressiva | Diária (D+1) |
| CDB | Banco privado | FGC até R$ 250k | IR tabela regressiva | Depende do prazo |
| LCI / LCA | Banco (crédito imobiliário/agro) | FGC até R$ 250k | **Isento de IR para PF** | Geralmente com carência |
| Poupança | Banco | FGC até R$ 250k | **Isenta de IR** | Diária |

> **FGC** = Fundo Garantidor de Créditos — protege até R$ 250.000 por CPF por instituição.

---

#### Módulo 4 — Introdução à Renda Variável

**Ações:** representam uma fração do capital de uma empresa. O investidor lucra via valorização das cotas ou pelo recebimento de **dividendos**.

**FIIs (Fundos de Investimento Imobiliário):** fundos que investem em imóveis ou títulos imobiliários. Distribuem rendimentos mensais (geralmente isentos de IR para PF).

**ETFs:** fundos que replicam índices como o Ibovespa. Permitem diversificação com custo baixo.

**Risco principal:** volatilidade. O preço pode cair no curto prazo mesmo que o ativo seja de qualidade.

---

#### Módulo 5 — Perfil do Investidor e Montagem de Carteira

O perfil do investidor é determinado por 3 fatores:

1. **Tolerância ao risco** (quanto você aguenta ver seu patrimônio oscilar?)
2. **Horizonte de tempo** (você vai precisar do dinheiro em quanto tempo?)
3. **Objetivo** (reserva de emergência, aposentadoria, compra de imóvel?)

| Perfil | Característica | Sugestão de alocação |
|--------|---------------|----------------------|
| Conservador | Baixa tolerância ao risco | 80–100% renda fixa |
| Moderado | Aceita alguma oscilação | 60% renda fixa / 40% variável |
| Arrojado | Alta tolerância ao risco | 30% renda fixa / 70% variável |

> **Regra da reserva de emergência:** antes de qualquer investimento, tenha 3 a 6 meses de gastos em Tesouro Selic ou CDB com liquidez diária.

---

### 4.2 Glossário de Conceitos

| Termo | Definição simplificada |
|-------|----------------------|
| **Aporte** | Valor aplicado em um investimento |
| **Benchmark** | Referência de comparação de desempenho (ex: CDI, Ibovespa) |
| **Carteira** | Conjunto de todos os seus investimentos |
| **CDI** | Certificado de Depósito Interbancário — taxa de referência do mercado financeiro |
| **CDB** | Certificado de Depósito Bancário — você empresta dinheiro para o banco e recebe juros |
| **COPOM** | Comitê de Política Monetária — define a Selic a cada 45 dias |
| **Cota** | Unidade de participação em um fundo ou FII |
| **Custódia** | Guarda dos seus títulos e ações em uma corretora |
| **Dividendo** | Parte do lucro de uma empresa distribuída aos acionistas |
| **Duration** | Prazo médio de um título de renda fixa — quanto maior, maior a sensibilidade à taxa de juros |
| **FGC** | Fundo Garantidor de Créditos — garante até R$ 250k por CPF por instituição |
| **FII** | Fundo de Investimento Imobiliário |
| **IPCA** | Índice Nacional de Preços ao Consumidor Amplo — inflação oficial |
| **Ibovespa** | Principal índice da bolsa brasileira (B3) |
| **IR Tabela Regressiva** | Imposto de renda que diminui com o tempo: 22,5% (até 6 meses) a 15% (acima de 2 anos) |
| **Liquidez** | Facilidade e velocidade para resgatar um investimento |
| **LCI / LCA** | Letras de Crédito Imobiliário / do Agronegócio — isentas de IR para pessoa física |
| **Marcação a mercado** | Atualização diária do preço de um ativo com base no mercado |
| **Rentabilidade** | Quanto um investimento rendeu em um período |
| **Risco** | Possibilidade de perda ou variação negativa de um investimento |
| **Selic** | Taxa básica de juros da economia brasileira |
| **Tesouro Direto** | Programa do governo para compra de títulos públicos por pessoas físicas |
| **Volatilidade** | Intensidade das oscilações de preço de um ativo |
| **Yield** | Rendimento de um ativo em relação ao seu preço atual |

---

### 4.3 Prompts Reutilizáveis para Futuras Revisões

Salve estes prompts para usar sempre que quiser revisar ou aprofundar o tema no NotebookLM:

```
// REVISÃO RÁPIDA
"Faça um teste de 5 perguntas de múltipla escolha sobre [TEMA] com
gabarito comentado, baseado nas fontes carregadas."

// COMPARAÇÃO DE PRODUTOS
"Compare [PRODUTO A] e [PRODUTO B] em uma tabela com as colunas:
risco, liquidez, tributação, rentabilidade esperada e perfil ideal."

// DÚVIDA PONTUAL
"Explique [CONCEITO] em 3 bullet points simples. Depois, dê um exemplo
prático com números para um investidor com R$ 5.000."

// GLOSSÁRIO TEMÁTICO
"Liste todos os termos técnicos relacionados a [SUBTEMA] que aparecem
nas fontes. Para cada um, dê uma definição de até 2 linhas."

// ESTUDO DE CASO
"Com base nas fontes, como [PERFIL DE INVESTIDOR — ex: jovem de 25 anos
com R$ 500/mês para investir] deveria montar sua carteira? Justifique."

// MAPA MENTAL
"Crie um mapa mental em formato texto (com hierarquia por tópicos e
subtópicos) sobre [TEMA CENTRAL] usando o conteúdo das fontes."

// CHECKLIST PRÉ-INVESTIMENTO
"Gere um checklist de 10 itens que uma pessoa deve verificar antes
de fazer seu primeiro investimento, com base nas orientações da CVM."

// REVISÃO POR FLASHCARDS
"Crie 10 flashcards no formato PERGUNTA → RESPOSTA sobre [TEMA]
para eu memorizar os conceitos principais."

// CONEXÃO ENTRE CONCEITOS
"Explique como [CONCEITO A] e [CONCEITO B] estão relacionados.
Use exemplos práticos e cite onde essa relação aparece nas fontes."

// ATUALIZAÇÃO DE CONTEXTO
"Os dados desta fonte são de [ANO]. O que pode ter mudado desde então
em relação a [TEMA ESPECÍFICO]? Indique onde buscar informações atualizadas."
```

---

## Reflexão Final

Este projeto demonstrou que o NotebookLM é muito mais do que um resumidor de textos — ele funciona como um **tutor personalizado** quando as perguntas são bem elaboradas. As principais lições aprendidas:

1. **Fontes qualificadas = respostas qualificadas.** Material oficial do Tesouro, BACEN e CVM gerou respostas muito mais precisas do que fontes genéricas.

2. **Prompt vago = resposta vaga.** A engenharia de prompts é uma habilidade que se aprende na prática, iterando e refinando.

3. **Registrar os erros é tão valioso quanto registrar os acertos.** A seção de troubleshooting foi a parte mais útil para melhorar a qualidade das interações.

4. **IA não substitui o pensamento crítico.** Ela acelera o aprendizado, mas cabe ao estudante validar, questionar e conectar o conhecimento.

---

## Tecnologias e Ferramentas Utilizadas

- [NotebookLM](https://notebooklm.google.com/) — Google (IA para curadoria e síntese)
- Fontes públicas: Tesouro Nacional, Banco Central, CVM, B3
- Markdown para documentação
- GitHub para versionamento e compartilhamento

---

*Projeto desenvolvido por [Yasmin Guedes](https://github.com/yasmingtech) como parte do desafio prático da DIO.*

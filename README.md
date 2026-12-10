# 📊 Capi Invest — Simulador e Alocador de Carteira de Investimentos

Bem-vindo à documentação do **Capi Invest**, uma ferramenta desenvolvida em Excel para auxiliar investidores na projeção de patrimônio a longo prazo e na sugestão de alocação de ativos de acordo com o seu perfil de risco.

---

## 1. Perguntas que a ferramenta responde e onde encontrar cada resposta

A planilha foi estruturada para responder às principais dúvidas de quem está planejando sua independência financeira ou metas de médio/longo prazo:

| Pergunta | Onde a resposta aparece na planilha |
| :--- | :--- |
| **Qual será o meu patrimônio acumulado ao final do período?** | Na aba **Simulador** (ou painel principal), no cartão/célula de destaque **"Valor Futuro Total"** (ou **"Patrimônio Acumulado"**). |
| **Quanto desse valor veio do meu bolso e quanto foi rendimento?** | No quadro de **Resumo da Simulação** e no **Gráfico de Evolução Patrimonial**, divididos entre *Total Investido (Aportes)* e *Juros Acumulados*. |
| **Como devo dividir meus investimentos hoje?** | Na tabela de **Alocação Recomendada**, que exibe os percentuais e os valores exatos em Reais ($R\$$) para cada classe de ativo conforme o perfil escolhido. |
| **Qual é a rentabilidade esperada para o meu perfil?** | Na seção de **Parâmetros do Perfil**, calculada automaticamente a partir da média ponderada das taxas de retorno de cada classe de ativo. |
| **Quanto renderá cada classe de ativo separadamente?** | Na tabela detalhada de **Projeção por Classe de Ativo**, mostrando o valor final individual de Renda Fixa, Fundos Imobiliários, Ações, etc. |

---

## 2. Como as funções `VF` e `PROCV` entram nos cálculos

A inteligência da planilha apoia-se em duas funções fundamentais do Excel para automatizar as buscas e as projeções financeiras:

### 🔹 Função `PROCV` (Busca Dinâmica de Perfil)
* **Onde atua:** Nas células que definem os percentuais de alocação e as taxas de rentabilidade esperada com base no perfil selecionado pelo usuário (ex.: *Conservador*, *Moderado* ou *Arrojado*).
* **Como funciona:** Quando você altera o perfil na lista suspensa, o `PROCV` consulta a tabela matriz de perfis (geralmente localizada na aba de *Parâmetros* ou *Base de Dados*) e traz automaticamente os pesos correspondentes a cada classe de ativo (ex.: 70% Renda Fixa, 20% FIIs, 10% Ações), evitando a necessidade de digitação manual.

### 🔹 Função `VF` (Valor Futuro)
* **Onde atua:** Nos cálculos de projeção patrimonial (tanto no consolidado quanto por classe de ativo).
* **Como funciona:** Calcula o montante final considerando a taxa de juros composta mensal, o prazo total em meses, os aportes mensais regulares e o valor inicial já investido. A estrutura lógica utilizada segue o padrão:
  $$\text{VF}(\text{taxa\_mensal}; \text{num\_periodos}; -\text{aporte\_mensal}; -\text{valor\_inicial})$$
  *(Nota: Os sinais negativos nos aportes e no valor inicial garantem que o Excel retorne o saldo futuro como um valor positivo).*

---

## 3. Intervalos Nomeados Criados

Para tornar as fórmulas mais legíveis, fáceis de auditar e menos propensas a erros de referência (`#REF!`), foram criados os seguintes intervalos nomeados na pasta de trabalho:

* **`Perfil_Selecionado`**: Célula onde o usuário escolhe seu perfil de investidor via validação de dados.
* **`Tabela_Perfis`**: Matriz completa que cruza os perfis de risco com os percentuais de alocação de cada classe de ativo.
* **`Aporte_Inicial`**: Célula destinada ao capital que o investidor já possui disponível para começar.
* **`Aporte_Mensal`**: Célula referente ao valor que será investido todos os meses.
* **`Prazo_Meses`** (ou **`Prazo_Anos`**): Período total de duração do investimento.
* **`Taxas_Retorno`**: Intervalo contendo as estimativas de rentabilidade anual/mensal de cada classe de ativo.

---

## 4. Percentuais de cada perfil e sua origem

A distribuição sugerida para cada perfil reflete práticas clássicas de **Alocação de Ativos (*Asset Allocation*)** alinhadas às diretrizes da **ANBIMA** (Associação Brasileira das Entidades dos Mercados Financeiro e de Capitais) e às carteiras recomendadas das principais corretoras do mercado brasileiro:

* **🛡️ Perfil Conservador:**
  * **Composição típica:** Predominância em **Renda Fixa Pós-fixada / Inflação** (ex.: 80% a 90%) e uma pequena parcela em **Fundos Imobiliários ou Multimercados** (10% a 20%).
  * **Objetivo:** Preservação de capital e alta liquidez, minimizando a volatilidade.
* **⚖️ Perfil Moderado:**
  * **Composição típica:** Equilíbrio entre segurança e crescimento, dividindo-se entre **Renda Fixa** (ex.: 50% a 60%), **Fundos Imobiliários** (20% a 25%) e **Ações / Internacional** (20% a 25%).
  * **Objetivo:** Superar a inflação com conforto, aceitando oscilações pontuais no curto prazo.
* **🚀 Perfil Arrojado:**
  * **Composição típica:** Foco em multiplicação patrimonial no longo prazo, com maior exposição em **Ações e Investimentos no Exterior** (ex.: 50% a 60%), **Fundos Imobiliários** (20% a 25%) e **Renda Fixa** apenas para caixa e oportunidade (20% a 25%).
  * **Objetivo:** Maximizar o retorno esperado no longo prazo, suportando maior volatilidade.

---

## 5. O que mudou em relação à ferramenta original do Expert

A versão **Capi Invest** trouxe melhorias visuais, estruturais e funcionais em comparação ao modelo original utilizado como base:

1. **Identidade Visual e Branding:**
   * Substituição da identidade original pela marca **Capi Invest** (incluindo o cabeçalho personalizado com a capivara e paleta de cores em tons de verde-petróleo e verde-menta).
2. **Experiência do Usuário (UX) e Organização:**
   * Reestruturação do layout em formato de *Dashboard*, destacando os indicadores-chave (KPIs) no topo e separando claramente os campos de entrada (inputs) dos resultados calculados (outputs).
3. **Automatização e Robustez das Fórmulas:**
   * Implementação e padronização de **Intervalos Nomeados**, eliminando referências soltas de células e facilitando a manutenção da planilha.
   * Refinamento no uso combinado de `PROCV` e `VF` para que a mudança de perfil atualize instantaneamente não apenas os percentuais, mas também a projeção individual de cada classe de ativo.
4. **Calibragem das Premissas:**
   * Ajuste nos percentuais de alocação e nas taxas de retorno esperadas para refletirem um cenário mais realista e aderente ao mercado financeiro atual.

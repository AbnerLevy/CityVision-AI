# 🏙️ CityVision-AI: Sistema Multiagentes de Planejamento Urbano Sustentável

O **CityVision AI** é um sistema de consultoria autônomo em planejamento urbano sustentável baseado em **Arquitetura Multiagente Iterativa**, orquestrado via **n8n**, executando modelos de linguagem locais via **LM Studio** e integrado a dados web em tempo real. Desenvolvido como projeto prático para o curso de **Engenharia de Prompt** da **Residência Tecnológica Accenture + Porto Digital**.

O objetivo da ferramenta é apoiar gestores públicos, urbanistas e comunidades no diagnóstico socioambiental e no planejamento de intervenções urbanas sustentáveis, integrando dados locais e inteligência artificial generativa.

---

## 🚀 Arquitetura do Sistema

O sistema foi desenhado para simular uma mesa de reuniões multidisciplinar real, onde agentes especializados em estrutura em pilares inteligentes e autônomos, debatem, entram em conflito técnico-financeiro, recebem correções de um Orquestrador e chegam a um **Consenso Final** em um ciclo de 3 rodadas iterativas. 

1. **Filtro Web Inteligente (Tavily + Pesquisador):** 
   Utiliza a API de busca web integrada a um agente dedicado que lê os resultados brutos da internet. Caso encontre dados irrelevantes ou de outras cidades, ele emite o gatilho de rejeição (`DADOS_INUTEIS`), evitando alucinações e garantindo que o sistema foque no caso real (como os desafios da Rua Imperial, em Recife).
2. **Arquitetura Multiagente em Paralelo (3 Rodadas Iterativas):** 
   Uma equipe composta por 6 especialistas (**Urbanista, Engenheiro, Mobilidade, Sustentabilidade, Sociólogo e Economista**) que analisam o problema em paralelo, debatendo ativamente, confrontando ideias e ajeitando divergências de silo ao longo de três ciclos de reuniões.
3. **Orquestrador Crítico:** 
   O gestor de IA que atua entre as rodadas com rigor diretivo. Ele corrige rumos, veta propostas utópicas, cobra estimativas reais de Capex/Opex, saneamento básico e parâmetros técnicos objetivos da equipe.
4. **Agente Apresentador Executivo:** 
   O comunicador oficial do sistema que lê o consenso final aprovado e sintetiza todo o processo em um **Relatório Executivo limpo, sem placeholders e pronto para uso institucional** (apresentações para gestores públicos e bancas acadêmicas).

**workflow:**  

[Front-end Web (Validação)] ──► [Webhook Assíncrono + Data Table (jobId)] ──► [Agente Guardrail (Anti-Injection)] ──► [Tavily Search API] ──► [Agente Pesquisador ("DADOS_INUTEIS")] ──► [Rodada 1: 6 Especialistas] ──► [Orquestrador 1 (Ata Diretiva)] ──► [Rodada 2: 6 Especialistas] ──► [Orquestrador 2 (Validação)] ──► [Rodada 3: 6 Especialistas] ──► [Orquestrador 3 (Consenso Final)] ──► [Agente Apresentador (Relatório Executivo)] ──► [Data Table (done) ──► Front-end (Polling)]

---

## 👥 A Equipe de Agentes Especialistas

Cada agente possui um prompt especializado ("System Message") com restrições rígidas de escopo, tom técnico e uma **trava temporal contra alucinações**:

1. **Urbanista:** Focado em zoneamento misto, cidade de 15 minutos e escala humana.
2. **Engenheiro de Infraestrutura:** Focado em viabilidade construtiva, macrodrenagem, saneamento e Capex.
3. **Especialista em Mobilidade:** Focado em ciclomobilidade, transporte ativo e desenho universal.
4. **Ambientalista:** Defensor de Soluções Baseadas na Natureza (NBS) e mitigação de ilhas de calor.
5. **Sociólogo Urbano:** Focado em habitação de interesse social (HIS) e mitigação de gentrificação.
6. **Economista Urbano:** O guardião do orçamento, avaliando ROI, teto orçamentário e fontes de financiamento (PPPs).
7. **Orquestrador-Chefe:** O gestor que analisa os conflitos de silo entre os especialistas e dita ordens corretivas a cada rodada.
8. **Agente Apresentador:** Sintetiza todo o processo em um **Relatório Executivo final** pronto para gestores públicos.

---

## 🛡️ Principais Diferenciais Técnicos

* **Execução 100% Local (Privacy & Cost-Effective):** Roda modelos open-source otimizados (`google/gemma-3-4b`) através do LM Studio com aceleração de hardware local.
* **Filtro Inteligente de Pesquisa Web:** O Agente Pesquisador analisa criticamente os resultados do Tavily. Caso venham dados irrelevantes de outras cidades, ele emite um gatilho de rejeição (`DADOS_INUTEIS`), evitando alucinações na base de dados dos especialistas.
* **Ciclo de Auto-Correção (3 Rodadas):** Os agentes não geram apenas uma resposta estática; eles debatem, erram, recebem críticas severas do Orquestrador e convergem para um plano viável.
* **Blindagem Temporal:** Instruções rígidas impedem que os modelos insiram anos específicos (como 2023 ou 2026) em diagnósticos urbanos.

---

## 📊 Exemplos de Output Real (Estudos de Caso)

### 1. Recife - Rua Imperial
O sistema foi testado para requalificação de vazios urbanos e problemas de drenagem, gerando automaticamente um plano diretor orçado em R$ 42.500.000,00, integrando engenharia de macrodrenagem, ciclovias, áreas verdes (NBS) e conselhos comunitários participativos.

👉 **[Clique aqui para ler o Relatório Executivo Completo](./docs/teste_output_1.md)**

### 2. Olinda - Sítio Histórico e Encostas
O sistema foi testado para a contenção de encostas e revitalização urbana, gerando automaticamente um plano diretor orçado em R$ 150.000.000,00, integrando engenharia geotécnica, drenagem de ladeiras e preservação patrimonial.

👉 **[Clique aqui para ler o Relatório Executivo Completo](./docs/teste_output_2.md)**

### 3. Recife - Bairro de Santo Antônio (v2.0)
O sistema foi testado na versão **v2.0** para a revitalização de um centro urbano com alta vacância imobiliária (41,15%), gerando um plano diretor com **rigor orçamentário e controle de alucinações**. Em vez de projetar obras bilionárias sem base empírica, o modelo vetou um teto inicial excessivo (R$ 1 bilhão) e priorizou ações de impacto imediato e baixo custo — como estudo geotécnico simplificado (R$ 500 mil) e análise preliminar de fluxo (R$ 100 mil) — integrando Soluções Baseadas na Natureza (biovaletas e jardins de chuva), mobilidade ativa e habitação de interesse social.

👉 **[Clique aqui para ler o Relatório Executivo Completo](./docs/teste_output_3.md)**

---

## 🧪 Documentação e Log de Testes

Para acompanhar o histórico de execuções, validações de prompts, comportamento dos agentes e métricas de resposta do sistema em diferentes cenários, acesse o registro completo de testes:

👉 **[Clique aqui para acessar o Documento de Testes Realizados](./docs/testes_realizados.md)**  

---

## Como importar e rodar no seu n8n

### 1. Importar os workflows (nesta ordem)
1. No seu n8n (Cloud ou local), importe primeiro os **6 sub-workflows** da pasta `workflows/` (`AGENTE_URBANISTA`, `AGENTE_Engenheiro de Infraestrutura`, `AGENTE_Especialista em Mobilidade`, `AGENTE_Ambientalista`, `AGENTE_Sociólogo Urbano` e `AGENTE_Economista Urbano`).
2. Por último, importe o workflow principal (`CITYVISION_ORQUESTRADOR`).

### 2. Configurar suas credenciais e modelos de IA
Os arquivos JSON não incluem chaves de API. Crie suas credenciais em **Credentials**:
* **API de IA (OpenAI / OpenRouter / Local):**
  * Nos nós `OpenAI Chat Model` (tanto do Orquestrador quanto dos 6 agentes), selecione sua credencial e o modelo desejado.
  * *Dica (OpenRouter):* crie uma credencial do tipo **OpenAI**, cole sua chave do OpenRouter e defina a **Base URL** como `https://openrouter.ai/api/v1`. Modelos recomendados pelo custo-benefício: `google/gemini-2.5-flash-lite` ou `google/gemini-2.5-flash`.
* **Tavily (Pesquisa Web):**
  * Crie uma credencial **Tavily API** e conecte no nó `Search the web`.

### 3. Reconectar os sub-workflows e publicar
1. Abra cada um dos **6 sub-workflows** dos agentes, vincule sua credencial de IA e clique em **Publish** (ou ative-os).
2. No workflow principal (`CITYVISION_ORQUESTRADOR`), abra os nós `Call 'AGENTE_...'` das 3 rodadas e re-selecione os sub-workflows correspondentes (os IDs mudam após a importação).
3. Clique em **Publish** no workflow principal.

### 4. Conectar o Front-end (Opcional)
Para usar a interface web assíncrona (`index.html` na branch `gh-pages`), copie as duas **Production URLs** dos nós `Webhook` (`cityvision-iniciar` e `cityvision-status`) e substitua nas constantes `URL_INICIAR` e `URL_STATUS` do arquivo HTML.

---

## 🛠️ Tech Stack
* **Orquestração:** n8n (Self-hosted)
* **Runtime / Backend:** Node.js
* **LLM Engine:** LM Studio (`google/gemma-3-4b`)
* **Busca Web:** Tavily AI API
* **Linguagem de Lógica:** JavaScript Expressions & Markdown

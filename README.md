# 🤖 Sr. AA — Agente de IA Multicanal

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-AI_Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-3.5_%7C_3.1_Flash_Lite-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Buffer_%26_Memory-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Meta_Cloud_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![License](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue?style=for-the-badge)

Agente de Inteligência Artificial conversacional construído no **n8n** para atendimento automatizado 24/7, qualificação de leads e gestão de CRM em tempo real. O fluxo unifica **WhatsApp (Meta Cloud API)** e **Telegram** em um único pipeline cognitivo, contando com transcrição nativa de áudio, buffer anti-fragmentação de mensagens no Redis, contingência automática de modelos LLM (*Fallback*) e envio humanizado em blocos cadenciados.

---

## 🖼️ Visão Geral do Fluxo

![Arquitetura do Fluxo Sr. AA no n8n](./assets/fluxo-agent.png)

---

## ✨ Principais Diferenciais da Arquitetura

- **🌐 Entrada e Saída Multicanal Unificadas:** Processa mensagens vindas simultaneamente do **Telegram** (`Telegram Trigger`) e do **WhatsApp Oficial** (`Webhook POST /sr-aa`), normalizando os payloads em um contrato único de sessão.
- **🎙️ Atendimento Multimodal (Texto e Áudio):** Identifica automaticamente mensagens de voz/áudio em ambos os canais, realiza o download autenticado da mídia binária e transcreve o conteúdo com o **Google Gemini (`Gemini 3.1 Flash Lite`)**.
- **⏳ Buffer Inteligente Anti-Fragmentação (Debounce no Redis):** Agrupa mensagens enviadas de forma picada pelo usuário em uma janela de **15 segundos** antes de acionar o agente, reduzindo custos de tokens e evitando múltiplas respostas simultâneas.
- **🛡️ Alta Disponibilidade com LLM Fallback:** Opera com dois modelos conectados ao nó `AI Agent` (`needsFallback: true`) — **Gemini 3.5 Flash Lite** como modelo principal e **Gemini 3.1 Flash Lite** como contingência automática.
- **🧠 Memória Conversacional Isolada por Canal:** Utiliza **Redis Chat Memory** com chave composta (`{{channel}}:{{session_id}}`), `TTL` de **2 horas (`7200s`)** e janela de contexto para até **100 mensagens**.
- **📊 CRM em Tempo Real via Tool Calling (`$fromAI`):** O agente decide autonomamente quando consultar (`BUSCAR`), cadastrar (`CRIAR`) ou atualizar (`ATUALIZAR`) leads e notas de satisfação em uma planilha do **Google Sheets**.
- **💬 Resposta Humanizada e Cadenciada:** Divide respostas longas em parágrafos naturais, adapta a sintaxe de negrito para cada plataforma (`**texto**` no Telegram vs. `*texto*` no WhatsApp) e envia cada bloco com pausa de **2 segundos** para simular digitação humana.

---

## 🏗️ Fluxo Lógico de Execução

```mermaid
flowchart LR
    subgraph Entrada["1. Entrada Multicanal"]
        TG["Telegram Trigger"] --> NORM["Normalizar Entrada (JS)"]
        WA["Webhook POST /sr-aa (WhatsApp)"] --> NORM
    end

    subgraph Midia["2. Roteamento & Transcrição"]
        NORM --> IF_TXT{"É texto?"}
        IF_TXT -- "Sim" --> SET_TXT["Edit Fields"]
        IF_TXT -- "Não (Áudio)" --> SW_AUD{"Canal do Áudio"}
        SW_AUD -- "Telegram" --> TG_FILE["Get a file"] --> GEM_AUD["Transcribe (Gemini)"]
        SW_AUD -- "WhatsApp" --> WA_MED["Download media"] --> HTTP_BIN["HTTP Request"] --> GEM_AUD
        GEM_AUD --> SET_AUD["Edit Fields1"]
    end

    subgraph Buffer["3. Buffer Debounce (Redis)"]
        SET_TXT --> R_PUSH["Lista (Push)"]
        SET_AUD --> R_PUSH
        R_PUSH --> R_GET1["Busca Lista"] --> WAIT15["Wait (15s)"] --> R_GET2["Lista Atualizada"]
        R_GET2 --> IF_BUF{"Parou de digitar?"}
        IF_BUF -- "Sim" --> R_DEL["Deletar Lista"] --> JOIN["Edit Fields3 (Join)"]
    end

    subgraph Core["4. Núcleo Cognitivo (LangChain)"]
        JOIN --> AGENT["AI Agent1"]
        LLM1["Gemini 3.5 Flash Lite"] -. "Primário" .-> AGENT
        LLM2["Gemini 3.1 Flash Lite"] -. "Fallback" .-> AGENT
        MEM["Redis Memory (TTL 2h)"] -. "Contexto" .-> AGENT
        TOOLS["Google Sheets Tools (BUSCAR | CRIAR | ATUALIZAR)"] -. "CRM" .-> AGENT
    end

    subgraph Saida["5. Saída Humanizada"]
        AGENT --> SPLIT["Dividir Texto (JS)"] --> LOOP["Loop Over Items"]
        LOOP --> SW_OUT{"Canal de Destino"}
        SW_OUT -- "Telegram" --> OUT_TG["Saida Telegram"] --> WAIT2["Wait2 (2s)"]
        SW_OUT -- "WhatsApp" --> OUT_WA["Saida Whatsapp"] --> WAIT2
        WAIT2 --> LOOP
    end
```

---

## 🧩 Detalhamento Técnico por Etapa

### 1. Ingestão e Normalização (`Telegram Trigger`, `Webhook1`, `Normalizar Entrada`)
- **`Webhook1` (`POST /sr-aa`):** Recebe eventos da Meta Cloud API (`whatsapp_business_account`) e ignora automaticamente webhooks de confirmação de leitura/entrega (`sent`, `delivered`, `read`).
- **`Telegram Trigger`:** Escuta eventos de novas mensagens (`message`) diretamente na API do Telegram.
- **`Normalizar Entrada` (Code Node):** Unifica ambos os canais gerando um objeto padronizado:
  ```json
  {
    "channel": "whatsapp | telegram",
    "session_id": "id_do_chat_ou_telefone",
    "user_name": "Nome do Contato",
    "message_type": "text | audio | other",
    "text": "Conteúdo textual",
    "media_id": "id_do_arquivo_de_audio_ou_null"
  }
  ```

### 2. Processamento Multimodal de Áudio (`If`, `Switch`, `Transcribe a recording`)
- Caso `message_type` seja `text`, o texto segue diretamente para o buffer.
- Caso seja `audio`, o nó `Switch` separa o protocolo de download:
  - **Telegram:** Nó `Get a file` obtém o binário diretamente pelo `file_id`.
  - **WhatsApp:** Nó `Download media` obtém a URL temporária da mídia na Meta e o `HTTP Request` baixa o arquivo binário autenticado.
- **`Transcribe a recording`:** Envia o binário ao **Google Gemini (`models/gemini-3.1-flash-lite`)** com retry automático ativado, convertendo a fala do cliente em texto limpo.

### 3. Buffer de Mensagens com Redis (`Lista`, `Busca Lista`, `Wait`, `Lista Atualizada`, `If2`, `Deletar Lista`)
1. Cada mensagem recebida é empilhada (`RPUSH`) na chave `{{channel}}:{{session_id}}-buffer-mensagem`.
2. O fluxo lê o estado atual da lista (`Busca Lista`) e aguarda **15 segundos** (`Wait`).
3. Após a pausa, lê novamente a lista (`Lista Atualizada`) e compara o comprimento no nó `If2` (`lengthEquals`).
   - Se novas mensagens entraram durante os 15 segundos, a execução anterior é descartada silenciosamente.
   - Quando o tamanho permanece igual (usuário concluiu o raciocínio), o buffer é limpo (`Deletar Lista`) e todas as mensagens são unidas com quebras de linha (`Edit Fields3`) em um único prompt coeso.

### 4. Agente de IA, Memória e CRM (`AI Agent1`)
- **Orquestrador:** `@n8n/n8n-nodes-langchain.agent` (v3.1).
- **Modelos LLM:** `Chat Model One` (`gemini-3.5-flash-lite`, `temperature: 0.8`) + `Chat Model Two` (`gemini-3.1-flash-lite`, `temperature: 0.8`) para resiliência contra instabilidades ou limites de taxa (*rate limits*).
- **Memória:** `Redis Memory` mantendo o histórico recente da conversa por 2 horas.
- **Tools de CRM (Google Sheets):**
  | Tool | Operação | Função no Atendimento |
  | :--- | :--- | :--- |
  | **`BUSCAR`** | `Read / Lookup` | Consulta a planilha pela coluna `Email` para identificar leads recorrentes e personalizar a abordagem. |
  | **`CRIAR`** | `Append` | Registra uma nova interação qualificada com os dados extraídos via `$fromAI()`. |
  | **`ATUALIZAR`** | `Update` | Atualiza um registro existente (chave `Email`) com informações complementares, como `Temperatura` e nota de `Satisfação`. |

### 5. Pós-Processamento e Envio Cadenciado (`Dividir Texto`, `Loop Over Items`, `Switch1`, `Wait2`)
- **`Dividir Texto` (Code Node):** Separa a resposta do modelo em parágrafos (`\n\n+`) e gera duas variantes de formatação (`mensagem_telegram` e `mensagem_whatsapp`, convertendo `**` para `*`).
- **`Loop Over Items` + `Switch1` + `Wait2`:** Despacha um parágrafo por vez pelo canal correspondente (`Saida Telegram` ou `Saida Whatsapp`), aguardando **2 segundos** entre cada envio.

---

## 📋 Estrutura Esperada no Google Sheets (CRM)

Para utilizar as ferramentas `BUSCAR`, `CRIAR` e `ATUALIZAR`, configure uma planilha no Google Sheets contendo o seguinte cabeçalho na aba selecionada:

| Coluna | Tipo | Descrição |
| :--- | :--- | :--- |
| `Nome` | Texto | Nome completo ou primeiro nome informado pelo lead |
| `Email` | Texto | E-mail do lead (utilizado como chave de busca e atualização) |
| `Telefone` | Texto | Número de contato do cliente |
| `Assunto` | Texto | Resumo objetivo da demanda ou serviço de interesse |
| `Data` | Texto / Data | Carimbo de data/hora gerado automaticamente via Luxon (`$now`) |
| `Temperatura` | Texto | Classificação de qualificação inferida pelo agente |
| `Satisfação` | Texto / Número | Nota de avaliação do atendimento (0 a 10) fornecida ao final |

---

## ⚙️ Pré-requisitos e Instalação

### Pré-requisitos
- Instância do **n8n** (Self-hosted ou Cloud) com suporte aos nós `@n8n/n8n-nodes-langchain`.
- Servidor **Redis** acessível pelo n8n.
- Credenciais configuradas no painel do n8n:
  1. **Telegram API** (Bot Token gerado via `@BotFather`)
  2. **WhatsApp Business Cloud API** (Meta for Developers — App, System User Token e Webhook apontando para `/webhook/sr-aa`)
  3. **Google Gemini (PaLM) API** (API Key do Google AI Studio)
  4. **Redis Account** (Host, Porta, Senha/TLS)
  5. **Google Sheets OAuth2 API** (Acesso à planilha de CRM)

### Passo a Passo para Importação
1. Clone este repositório ou baixe o arquivo [`Sr AA - Bot.json`](./Sr%20AA%20-%20Bot.json).
2. No seu painel do **n8n**, clique em **Create Workflow** → menu **`...`** (canto superior direito) → **Import from File...** e selecione `Sr AA - Bot.json`.
3. Vincule suas próprias credenciais nos nós do **Telegram**, **WhatsApp**, **Google Gemini**, **Redis** e **Google Sheets**.
4. Nos nós `BUSCAR`, `CRIAR` e `ATUALIZAR`, selecione o **Document** e a **Sheet** correspondentes à sua planilha de CRM.
5. **Configure o seu System Prompt:**
   > ⚠️ **Nota de Segurança:** Por motivos de confidencialidade e propriedade intelectual da regra de negócios, o **System Prompt** original foi removido do arquivo JSON público.
   >
   > Abra o nó **`AI Agent1`** → em **Options** → **System Message**, substitua o texto de placeholder pelas diretrizes da sua empresa, persona do agente e regras de acionamento das tools `BUSCAR`, `CRIAR` e `ATUALIZAR`.
6. Ative o workflow (**Publish / Active**) para colocar os gatilhos em produção.

---

## 📂 Estrutura do Repositório

```text
.
├── assets/
│   └── fluxo-agent.png     # Captura visual da arquitetura completa no n8n
├── Sr AA - Bot.json        # Workflow exportado do n8n (System Prompt sanitizado)
├── README.md               # Documentação técnica do projeto
└── LICENCE                 # Licença de uso (MIT)
```

---

## 📄 Licença

Este projeto está distribuído sob a licença **MIT**. Consulte o arquivo [`LICENCE`](./LICENCE) para mais detalhes.

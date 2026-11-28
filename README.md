# Barbearia.77 — atendimento e agendamento via WhatsApp

Projeto com os fluxos do n8n usados no atendimento da barbearia.77 pelo WhatsApp:

- `workflows/Texto simples OpenAI.json` — webhook de texto protegido por token, usa OpenAI para responder perguntas em português do Brasil.
- `workflows/WhatsApp barbearia.77 v2.json` — recebe mensagens do WhatsApp, entende pedidos de agendamento, grava na tabela do n8n e envia a confirmação.

> **Segurança:** os JSONs publicados aqui estão sem tokens reais. Onde estiver `SUBSTITUA_PELO_TOKEN_DA_META` e `SUBSTITUA_PELO_TOKEN_DO_WEBHOOK_DE_TEXTO`, coloque os valores somente na sua instância do n8n. Nunca commite tokens.

## Pré-requisitos

- Instância n8n (Cloud ou self-hosted).
- App Meta com WhatsApp Business API e número de telefone cadastrado.
- Credencial OpenAI criada no n8n (no projeto original: `OpenAI account`, modelo `GPT-6-LUNA` / `gpt-6-luna`).
- Credencial **Header Auth** no n8n para proteger o webhook `/webhook/texto` (cabeçalho `X-Webhook-Token`).
- Data table no n8n chamada `Agendamentos barbearia.77`.

## Como importar

1. No n8n, abra **Workflows → importar** e escolha `workflows/Texto simples OpenAI.json`.
2. Importe também `workflows/WhatsApp barbearia.77 v2.json`.
3. No fluxo **Texto simples OpenAI**:
   - Selecione a credencial OpenAI e a credencial Header Auth da sua instância.
   - Confira o modelo em `Message a model`.
   - Publique o fluxo. O webhook fica em `https://SEU-N8N/webhook/texto`.
4. No fluxo **WhatsApp barbearia.77 v2**:
   - Abra o nó `Processar mensagem` e substitua os dois placeholders pelos seus tokens.
   - Ajuste `phoneId` com o Phone Number ID do seu número da Meta.
   - No nó `Insert row`, selecione a sua data table. Se a sua tabela não tiver a coluna `Observacoes`, remova esse mapeamento.
   - Publique o fluxo.
5. No painel da Meta, configure o webhook:
   - Callback URL: `https://SEU-N8N/webhook/whatsapp`
   - Campo assinado: `messages`
   - Token de verificação: o mesmo valor usado no seu cadastro da Meta.
   - O fluxo usa dois nós no mesmo caminho `whatsapp`: `GET` para verificação e `POST` para mensagens.

## Formato aceito para agendamento

O cliente envia **tudo em uma única mensagem**:

```text
Joao, corte e barba, amanhã, 10h
Maria, barba, 29/11, 14:30
Ana, corte, hoje, as 9h
```

Campos reconhecidos:

- **Serviço:** `corte`, `barba`, `corte e barba`.
- **Data:** `hoje`, `amanhã` ou `dd/mm`.
- **Horário:** `10h`, `14:30`, `às 9h`.
- **Nome:** primeiro trecho antes da vírgula.

Se faltar algum dado, o bot responde pedindo nome, serviço, data e horário. A palavra `cancelar` reinicia a conversa. Outras mensagens são enviadas para o fluxo de texto com OpenAI.

## Tabela de agendamentos

Colunas usadas em `Agendamentos barbearia.77`:

| Coluna | Exemplo |
| --- | --- |
| Telefone | 5511976551718 |
| Nome | Joao |
| Servico | Corte e barba |
| Data | 28/11/2026 |
| Horario | 10:00 |
| Status | Confirmado |
| Observacoes | Agendado pelo bot WhatsApp (opcional) |

## Situação conhecida

O envio de mensagens pelo número de teste americano da Meta estava bloqueado para o Brasil com o erro `130497` (*Business account is restricted from messaging users in this country*). Um ticket foi aberto no Direct Support da Meta. O recebimento e a gravação dos agendamentos funcionam; para enviar confirmações é necessário um número comercial habilitado para o país ou a liberação pela Meta.

# 📧 Automação de Extração de Dados de Emails — n8n

Automação construída com **n8n** que monitora uma caixa de Gmail, extrai dados de emails de pedidos/orçamentos usando **Google Gemini (IA)** e alimenta automaticamente uma planilha no **Google Sheets**.

Desenvolvida para uso corporativo B2B, com foco em eliminar o trabalho manual de registrar aprovações de pedidos.

---

## 🎯 O que faz

- Monitora o Gmail automaticamente (segunda a sexta, 8h às 18h)
- Detecta emails de pedidos/orçamentos pela palavra-chave configurada
- Usa IA (Google Gemini) para extrair os dados do corpo do email:
  - Nome do cliente / empresa
  - Status do pedido (aprovado / recusado / pendente)
  - Nome do vendedor/cotador
  - Data do pedido
  - Número do pedido
- Salva os dados automaticamente no Google Sheets
- Evita duplicatas usando o `thread_id` único do Gmail
- Atualiza registros "pendentes" automaticamente quando chegam respostas
- Normaliza todos os dados: minúsculo, sem acentos, valores padrão quando ausentes

---

## 🛠️ Tecnologias utilizadas

| Ferramenta | Função |
|---|---|
| n8n | Orquestração da automação |
| Gmail API (OAuth2) | Leitura dos emails |
| Google Gemini (PaLM API) | Extração de dados com IA |
| Google Sheets API | Armazenamento dos dados |
| JavaScript (nó Code) | Normalização e parsing dos dados |

---

## 🔄 Arquitetura do fluxo

```
Schedule Trigger (a cada 30 min, seg-sex 8h-18h)
    ↓
Gmail — busca emails novos com palavra-chave "Pedido"
    ↓
IF — verifica horário comercial
    ↓
Loop Over Items — processa um email por vez
    ↓
Google Sheets — verifica se thread_id já existe
    ↓
IF — é novo ou está pendente?
    ↓
Google Gemini — extrai dados do email via IA
    ↓
Code (Parse e Normaliza) — limpa e estrutura os dados
    ↓
IF — atualizar linha existente ou inserir nova?
    ↓
Google Sheets — salva ou atualiza os dados
```

---

## 📊 Estrutura da planilha (Google Sheets)

| data | empresa/cliente | cotador/vendedor | aprovado | numero do pedido | thread_id |
|---|---|---|---|---|---|
| 08/06/2026 | tech solutions ltda | carlos mendes | sim | #1042 | 19eac... |

---

## ⚙️ Como importar e usar

### Pré-requisitos
- [n8n](https://n8n.io) instalado (`npx n8n`)
- Conta Google com acesso ao Gmail e Google Sheets
- API Key do [Google AI Studio](https://aistudio.google.com) (gratuita)

### Passo a passo

1. Baixe o arquivo `extraction_automate_v2.json`
2. No n8n: **Workflows → Add workflow → Import from file**
3. Reconecte as credenciais em cada nó:
   - **Get many messages** → Gmail OAuth2
   - **Get row(s) in sheet**, **Atualizar linha existente**, **Append row in sheet** → Google Sheets OAuth2
   - **Google Gemini Chat Model** → Google Gemini API Key
4. Crie a planilha no Google Sheets com os cabeçalhos acima (incluindo a coluna `thread_id`)
5. Ajuste a palavra-chave de busca no nó Gmail conforme seus emails
6. Clique em **Publish** para ativar

---

## 🔒 Segurança

O arquivo JSON do workflow **não contém credenciais**. O n8n remove automaticamente tokens e API keys ao exportar. Você precisará reconectar suas próprias credenciais ao importar.

---

## 📈 Próximos passos

- Conectar a planilha ao **Power BI** para dashboard de vendas
- Adicionar notificação por email/Slack quando um pedido for aprovado
- Expandir para múltiplas caixas de email

---

*Desenvolvido como solução de automação para empresa B2B de soluções corporativas.*

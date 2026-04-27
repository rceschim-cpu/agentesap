# SAP Natural Language Interface
**Protótipo · PoC — Positivo Tecnologia**

Interface conversacional em português para consultas e lançamentos no SAP, sem necessidade de conhecimento técnico do sistema. O conceito é simples: o usuário descreve o que precisa em linguagem natural, a IA interpreta, faz perguntas de clarificação quando necessário, e entrega o resultado ou executa a transação.

---

## O problema

Usuários sem treinamento em SAP dependem de analistas para extrair informações básicas do sistema — relatórios de estoque, pedidos em aberto, saldos financeiros. Isso gera gargalo, retrabalho e custo operacional desnecessário.

## A solução

Uma interface tipo "Google para o SAP": o usuário digita o que quer em português. A IA interpreta a intenção, identifica o módulo SAP correspondente, faz perguntas quando a solicitação é ambígua, e retorna o resultado formatado — ou solicita confirmação antes de executar lançamentos.

---

## Fluxo de funcionamento

```
Usuário digita → IA interpreta → [clarificação se necessário] → chamada SAP (OData/RFC) → resultado formatado
```

A IA é instruída a perguntar antes de executar qualquer ação irreversível (lançamentos, criações de documento). Para consultas simples com intenção clara, responde diretamente.

---

## Status do projeto

| Item | Status |
|---|---|
| Protótipo visual (browser-only) | ✅ Concluído |
| Fluxo de clarificação conversacional | ✅ Concluído |
| Integração API Claude | 🔄 Próximo passo |
| Acesso OData/RFC SAP | ⏳ Aguardando TI |
| Deploy produção | ⏳ Pendente |

**Fase atual:** PoC  
**Prazo alvo:** 2025-08-31  
**Responsável:** Rafael Ceschim — TI / Custos  

---

## Demonstração

O arquivo `index.html` é um protótipo funcional que roda diretamente no navegador, sem servidor ou dependências externas. Inclui simulação dos seguintes fluxos:

- **Consulta de estoque** com clarificação (produto, tipo de resultado, depósito)
- **Lançamento de entrada de mercadoria** com clarificação e confirmação antes de executar
- **Pedidos de compra em aberto** — consulta direta (intenção clara)
- **Relatório de faturamento mensal** — consulta direta

---

## Como rodar localmente

Baixe o `index.html` e abra no navegador. Não requer instalação.

---

## Arquitetura da versão real (planejada)

```
[Frontend HTML]
      ↓
[Backend Python/Node — ~100 linhas]
      ↓                    ↓
[API Claude]         [SAP OData/RFC]
      ↓                    ↓
          [Resposta formatada]
```

O backend recebe o texto do usuário, envia para o Claude junto com um "manual" das APIs SAP disponíveis, executa a chamada gerada e devolve o resultado formatado ao frontend.

**Dependências da versão real:**
- Chave de API Anthropic (Claude)
- Credenciais SAP OData ou acesso RFC — a ser liberado pelo TI

---

## Módulos SAP previstos

| Módulo | Escopo |
|---|---|
| MM | Estoque, pedidos de compra, entrada de mercadoria |
| FI | Saldos contábeis, extratos por centro de custo |
| SD | Faturamento, pedidos de venda |
| PM | Ordens de manutenção |

---

*Iniciativa de IA — Positivo Tecnologia · 2025*

# NexusAI — Copiloto de IA para Comunicação Corporativa

> Automação inteligente de e-mails corporativos com Google Gemini AI e técnicas avançadas de Prompt Engineering.

**Autor:** Diego Colombari Rapichan  
**Stack:** Make.com · Google Gemini 2.5 Flash-Lite · Gmail · Prompt Engineering  
**Status:** ✅ Em produção (fluxo Make.com público disponível)

---

## 🔗 Links do Projeto

| Recurso | Link |
|---|---|
| 🎬 Vídeo Pitch (Loom) | https://www.loom.com/share/eac99dbe35044111bc515194bdf5da87 |
| ☁️ Cenário Make.com (público) | https://us2.make.com/public/shared-scenario/SiMGJjhQHm8/fundamentos-de-ia-generativa-com-foco-em |

---

## 📋 Sobre o Projeto

A **NexusAI** é um sistema de automação inteligente que responde e-mails corporativos automaticamente usando IA Generativa.

O fluxo lê o e-mail recebido, **identifica o público-alvo e o tipo de mensagem** antes de gerar a resposta — uma implementação de **Chain-of-Thought** que garante consistência de tom e formato em cada comunicação.

### Problema resolvido

Times de atendimento corporativo gastam horas respondendo e-mails repetitivos com variações de tom inconsistentes. A NexusAI automatiza esse processo mantendo a identidade organizacional da empresa em 100% das respostas.

---

## 🏗️ Arquitetura do Fluxo

```
Gmail (Watch Emails)
      │
      │ fullTextBody
      ▼
Google Gemini AI (Generate Response)
      │   System Instructions → contexto NexusAI + idioma PT-BR
      │   User Prompt → Chain-of-Thought (público > tipo > resposta)
      │
      │ result (texto gerado)
      ▼
Gmail (Reply to Email)
      │
      ▼
Resposta automática enviada na thread original
```

**Ferramentas:**
- **Make.com** — orquestração do fluxo no-code
- **Google Gemini 2.5 Flash-Lite** — modelo LLM (escolhido por velocidade e baixo custo/token, ideal para automações de alto volume)
- **Gmail** — canal de captura e envio

---

## 🧠 Técnicas de Prompt Engineering Aplicadas

| Técnica | Onde foi aplicada | Por que importa |
|---|---|---|
| **Contextual Grounding** | System Instructions — contexto da NexusAI | Define "quem é" a IA antes de qualquer interação |
| **Context Stuffing** | Injeção do manual corporativo no prompt | A IA age como colaboradora informada, não robô genérico |
| **Chain-of-Thought** | User Prompt — raciocínio em etapas | Reduz drasticamente erros de tom ao forçar classificação antes da resposta |
| **Idioma de Saída Explícito** | System Instructions — PT-BR obrigatório | Garante consistência independente do idioma do e-mail recebido |

### Por que Chain-of-Thought faz diferença aqui

Sem Chain-of-Thought, o modelo gera a resposta diretamente — com risco de tom inadequado (ex: responder candidato com linguagem de cliente corporativo).

Com Chain-of-Thought, o modelo **pensa antes de falar**:
1. Identifica o público → candidato, cliente, parceiro ou colaborador
2. Identifica o tipo → e-mail formal, resumo, WhatsApp, aviso
3. Só então gera a resposta com tom e formato corretos

---

## 📁 Estrutura do Repositório

```
nexusai-gemini-automation/
├── README.md                          ← você está aqui
├── prompts/
│   ├── system_instructions.md         ← contexto e identidade da NexusAI
│   └── user_prompt.md                 ← Chain-of-Thought + injeção do e-mail
└── docs/
    └── NexusAI_Manual_Contexto.pdf    ← manual completo de comunicação corporativa
```

---

## 🚀 Como Reproduzir

### Pré-requisitos

- Conta no [Make.com](https://make.com) (plano gratuito suficiente)
- Conta Gmail dedicada ao projeto
- Chave de API do Google Gemini em [aistudio.google.com](https://aistudio.google.com)

### Passo a Passo

1. Criar novo cenário no Make.com
2. Adicionar **Gmail → Watch Emails**
   - Filter Type: Simple Filter
   - Folder: INBOX
   - Limit: 1 / From Now On
3. Adicionar **Google Gemini AI → Generate a Response**
   - Modelo: `gemini-2.5-flash-lite`
   - System Instructions: conteúdo de `prompts/system_instructions.md`
   - User Prompt: conteúdo de `prompts/user_prompt.md` com `{{1.fullTextBody}}` ao final
4. Adicionar **Gmail → Reply to an Email**
   - Thread ID: `{{1.threadId}}`
   - Body: resultado do Gemini
5. Salvar e executar **Run Once**
6. Enviar e-mail de teste e verificar resposta automática

> 💡 **Dica:** Para suprimir a classificação visível na resposta final (modo produção), ver instrução no arquivo `prompts/user_prompt.md`.

---

## 🔒 Considerações Éticas e LGPD

- **Stateless:** dados não são armazenados após o processamento
- **Dados sensíveis:** CPF, senhas e dados bancários não devem ser incluídos nos e-mails processados
- **Revisão humana:** em produção, toda resposta gerada por IA deve ser revisada antes do envio oficial
- **Auditoria:** logs devem ser mantidos por no mínimo 6 meses
- **DPO:** dúvidas sobre o que pode ser compartilhado → dpo@nexusai.com.br

---

## 💡 Decisão Técnica: Por que Gemini 2.5 Flash-Lite?

Para automações de e-mail em alto volume, dois fatores são críticos:
- **Velocidade de resposta** — o usuário não pode esperar 10+ segundos por uma resposta automática
- **Custo por token** — modelos mais potentes como GPT-4o ou Gemini Pro teriam custo proibitivo em escala

O Gemini 2.5 Flash-Lite entrega qualidade suficiente para comunicação corporativa padronizada com latência e custo otimizados — escolha estratégica, não limitação técnica.

---

## 👨‍💻 Autor

**Diego Rapichan** — Desenvolvedor Full Stack  
[linkedin.com/in/diego-rapichan](https://linkedin.com/in/diego-rapichan) · [github.com/DiegoRapichan](https://github.com/DiegoRapichan)

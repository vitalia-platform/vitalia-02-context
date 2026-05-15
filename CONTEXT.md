# CONTEXT.md — Agent Server Workspace (Vitalia)

> Arquivo de contexto de sessão. Atualizado automaticamente via `/session-end`.

---

## 📍 Projeto

**Nome:** Agent Server Workspace (Vitalia)
**Objetivo:** Migrar e orquestrar o Vitalia Agent Kit em um ambiente local distribuído (Notebook MX450 + Servidor GTX 1060) usando AutoGen, OpenHands e FastAPI.
**Status:** 🏗️ Setup Inicial — Estrutura de diretórios validada, plano mestre definido.
**Branch:** `main`
**Última atualização:** 2026-05-15

---

## 🏗️ Topologia

| Nó | Hardware | Papel | Restrições |
|----|----------|-------|------------|
| **Servidor** | i7-6700, 32GB, GTX 1060 6GB (Pascal CC 6.1) | Motor de inferência (`qwen2.5-coder:7b`) | `OLLAMA_FLASH_ATTENTION=0`, VRAM 6GB, ctx 8192 |
| **Notebook** | i7-11390H, 32GB, MX450 2GB (Turing) | Orquestrador (OpenHands, AutoGen, pgvector) | VRAM 2GB |

---

## ✅ Concluído

- [x] Estrutura de diretórios e submódulos configurados (`kit/`, `.agent/session/`)
- [x] `ARCHITECTURE_PLAN.md` — Topologia e fluxo completos definidos
- [x] Symlinks do kit validados (agents, rules, skills, workflows, templates)
- [x] Contexto inicial de sessão criado

---

## 🎯 Próximo Passo (P0)

**Construção da Infraestrutura Base (AutoGen + FastAPI)**
- Converter agentes do `vitalia-agent-kit` para padrão AutoGen/Python
- Implementar webhook FastAPI no Servidor (Zero-Trust, Token Bouncer, Auth Shield)
- Configurar compressão de contexto (`TransformMessages` / `MessageHistoryLimiter`)
- Integrar pgvector no Notebook para RAG local

---

## 📌 Backlog

- P1: Implementar Watchdog Bidirecional (Sandbox ↔ Local)
- P1: Smart Routing semântico via `nomic-embed-text`
- P2: Dossiê de Conflito Git com resolução semântica
- P2: HITL Gatekeeper para tools críticas

---

## ⚠️ Constraints Ativos

- **Hardware Pascal (Servidor):** `OLLAMA_FLASH_ATTENTION=0` OBRIGATÓRIO
- **Token Budget:** Teto rígido de 7500 tokens antes de truncamento de emergência
- **HITL Médico:** Qualquer feature de saúde requer aprovação humana antes de produção
- **Sem SSH:** Integração Cross-Nó via Docker Remote API ou Agent Webhook (FastAPI)
- **Contexto AutoGen:** `TransformMessages` + sumarização cascata obrigatórios ao atingir ~6000 tokens

---

## 🗂️ Arquivos Chave

| Arquivo | Descrição |
|---------|-----------|
| `ARCHITECTURE_PLAN.md` | Plano mestre de arquitetura e topologia |
| `README.md` | Instruções de setup e diagnóstico |
| `docker-compose.yml` | Stack Docker (OpenHands + serviços) |
| `kit/` | Submódulo vitalia-agent-kit (agents, skills, workflows) |
| `.agent/session/` | Nested Git — memória e contexto dos agentes |

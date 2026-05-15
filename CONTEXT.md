# CONTEXT.md — Agent Server Workspace (Vitalia)

> Arquivo de contexto de sessão. Atualizado automaticamente via `/session-end`.

---

## 📍 Projeto

**Nome:** Agent Server Workspace (Vitalia)
**Objetivo:** Migrar e orquestrar o Vitalia Agent Kit em um ambiente local distribuído (Notebook MX450 + Servidor GTX 1060) usando AutoGen, OpenHands e FastAPI.
**Status:** 🏃 Em Andamento — Fase 1 (Workspace) e Fase 2 (Servidor) concluídas.
**Branch:** `main`
**Última atualização:** 2026-05-15T17:50:00-04:00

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
- [x] Regra always-on `context-datetime-stamp` e utilitário `datetime_utils.py`
- [x] Fase 1: Scaffold do Workspace, pyproject.toml (Python 3.12), config YAMLs, Dockerfile.app
- [x] Fase 2: Inference Gateway no Servidor (FastAPI, TokenBouncer, SemanticFirewall, HashLock)

---

## 🎯 Próximo Passo (P0)

**Construção da Infraestrutura Core (Notebook) — Fase 3**
- Implementar `vitalia/agents/loader.py` para parsear personas Markdown do kit
- Implementar classe base `VitaliaAgent` conectada aos middlewares locais
- Configurar RAG via pgvector (`embedder.py`, `store.py`, `indexer.py`)
- Configurar compressão de contexto (`TransformMessages` e summarizer `0.5b`)
- Implementar Smart Router semântico e `domain_enforcer.py`

---

## 📌 Backlog

- P1: Converter personas (Dev, Meta, Science com HITL) para AutoGen — Fase 4
- P1: Interface Web FastAPI + React/Vite com WebSocket — Fase 5
- P2: Watchdog Bidirecional (Sandbox ↔ Local) — Fase 6
- P2: HITL Gatekeeper para tools críticas — Fase 6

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

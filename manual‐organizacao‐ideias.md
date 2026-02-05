# 📘 Manual de Organização de Ideias - Classy.co

Este manual serve para padronizar como novas ferramentas e projetos são anotados no GitHub antes de virarem código real.

## 📁 Estrutura de Pastas e Arquivos

Sempre que tiver uma ideia, crie uma pasta dentro de `/ideias` seguindo este padrão:

- `/ideias/nome-do-projeto/`
    - `README.md` (Obrigatório: O que é a ideia?)
    - `BRIEFING.md` (Opcional: Sessão descarrego/detalhes)
    - `PRD.md` (Criar apenas quando decidir que vai começar a programar)
    - `DESIGN_SYSTEM.md` (Criar apenas se o projeto tiver interface única)

---

## 📝 O que criar em cada fase?

### Fase 1: "Tive uma ideia" (Anotação Rápida)
**Ação:** Crie apenas a pasta e o `README.md`.
**Conteúdo:** Escreva de forma natural: "O problema que quero resolver é X, e imaginei um app que faz Y". Não se preocupe com termos técnicos aqui.

### Fase 2: "Quero amadurecer a ideia" (Refino)
**Ação:** Crie o `BRIEFING.md`.
**Conteúdo:** Comece a detalhar: Quem usaria? Quais os botões principais? Ele se integra com o GHL? Aqui você usa a IA para te ajudar a "puxar" mais detalhes da sua cabeça.

### Fase 3: "Vou começar a programar com o Claude Code" (Execução)
**Ação:** Crie o `PRD.md`.
**Conteúdo:** Aqui é o "contrato" com a IA. Use o Claude para transformar seu Briefing em um documento técnico com as tabelas do Supabase (em inglês) e as regras de negócio.

---

## 🗂️ Outros Repositórios

- **`gems-labs-agents`**: Aqui não moram projetos, moram "cérebros". Cada pasta deve conter o `prompt_do_agente.txt` e um `README.md` explicando para que ele serve.
- **`central-de-docs` (Wiki)**: Manuais fixos (Markdown, Dicionário de Termos).

---

## 💡 Dica de Ouro: Como criar pastas rápido no GitHub
Para criar uma pasta nova, clique em "Add file" -> "Create new file" e digite:
`ideias/meu-novo-app/README.md` (A barra `/` cria a pasta automaticamente).
# 🏷️ Taxonomia de Projetos - Classy.co

Este documento define os tipos de soluções que criamos e como identificá-las.

---

## 🎯 Categorias de Projetos

### 🧩 Gem (Prompt Especializado)
**O que é:** Um "cérebro" configurado no Google AI Studio com instruções específicas.

**Características:**
- Apenas texto (System Instructions + conversação)
- Não executa código
- Não acessa ferramentas externas
- Vive no `gems-labs-agents`

**Exemplos:**
- Arquiteto de Ofertas Irresistíveis
- CEO "Tallis Gomes" Mode

**Quando usar:** Para consultoria, análise, redação, coaching.

---

### 🤖 Agente (Gem com Ferramentas)
**O que é:** Um Gem evoluído que pode executar ações no mundo real.

**Características:**
- Usa extensões do Gemini (Google Search, Code Execution)
- Pode acessar outros sistemas via API
- Mais autônomo que um Gem simples
- Ainda vive no `gems-labs-agents`

**Exemplos:**
- Criador de POP (lê outros chats, identifica padrões)
- Gerador de Análise Express (cruza múltiplas fontes)

**Quando usar:** Para automação de tarefas complexas.

---

### 📱 App Simples (Interface + Backend Básico)
**O que é:** Uma aplicação com tela e backend, criada com Claude Code.

**Características:**
- Tem interface (web ou mobile)
- Banco de dados simples (Supabase, Firebase)
- Pode ter autenticação
- Repositório próprio fora do `roadmap-classy`

**Exemplos:**
- Diário Inteligente (transcrição + organização)
- Galeria de Fotos Familiar

**Quando usar:** Para resolver problemas seus ou criar MVPs.

---

### 🏗️ Sistema Complexo (Múltiplas Integrações)
**O que é:** Uma solução empresarial com várias partes conectadas.

**Características:**
- Integração com múltiplos serviços (GHL, Supabase, APIs externas)
- Fluxos de automação
- Dashboard administrativo
- Pode ter vários módulos

**Exemplos:**
- RH de Capacidade Cognitiva (integra testes + análise + recomendação)
- Gerador de Análise Express (múltiplas fontes de dados)

**Quando usar:** Para problemas empresariais complexos ou produtos SaaS.

---

## 🏷️ Sistema de Tags (Badges)

Usamos badges do [Shields.io](https://shields.io) para identificar projetos rapidamente.

### Tags Disponíveis:

**Por Tipo:**
- ![Gem](https://img.shields.io/badge/tipo-gem-9B59B6?style=for-the-badge)
- ![Agente](https://img.shields.io/badge/tipo-agente-3498DB?style=for-the-badge)
- ![App](https://img.shields.io/badge/tipo-app-2ECC71?style=for-the-badge)
- ![Sistema](https://img.shields.io/badge/tipo-sistema-E74C3C?style=for-the-badge)

**Por Status:**
- ![Ideia](https://img.shields.io/badge/status-ideia-95A5A6?style=for-the-badge)
- ![Briefing](https://img.shields.io/badge/status-briefing-F39C12?style=for-the-badge)
- ![Em Desenvolvimento](https://img.shields.io/badge/status-em_desenvolvimento-27AE60?style=for-the-badge)
- ![Pausado](https://img.shields.io/badge/status-pausado-E67E22?style=for-the-badge)
- ![Concluído](https://img.shields.io/badge/status-concluído-16A085?style=for-the-badge)

**Por Uso:**
- ![Uso Pessoal](https://img.shields.io/badge/uso-pessoal-8E44AD?style=for-the-badge)
- ![Cliente](https://img.shields.io/badge/uso-cliente-C0392B?style=for-the-badge)
- ![SaaS Potencial](https://img.shields.io/badge/uso-SaaS_potencial-D35400?style=for-the-badge)

---

## 📝 Como Usar as Tags nos README

Cole este código no topo do seu README.md:
```markdown
![Gem](https://img.shields.io/badge/tipo-gem-9B59B6?style=for-the-badge)
![Ideia](https://img.shields.io/badge/status-ideia-95A5A6?style=for-the-badge)
![Uso Pessoal](https://img.shields.io/badge/uso-pessoal-8E44AD?style=for-the-badge)
```

**Resultado visual:**

![Gem](https://img.shields.io/badge/tipo-gem-9B59B6?style=for-the-badge)
![Ideia](https://img.shields.io/badge/status-ideia-95A5A6?style=for-the-badge)
![Uso Pessoal](https://img.shields.io/badge/uso-pessoal-8E44AD?style=for-the-badge)

---

## 🔄 Evolução de um Projeto

Típico ciclo de vida:

1. **Ideia (README.md)** - Anotação rápida no `/ideias`
2. **Briefing (BRIEFING.md)** - Amadurecimento com IA
3. **PRD (PRD.md)** - Especificação técnica
4. **Desenvolvimento** - Repositório próprio + Claude Code
5. **Deploy** - Vercel, Netlify, ou servidor

---

*Última atualização: Fevereiro 2026*
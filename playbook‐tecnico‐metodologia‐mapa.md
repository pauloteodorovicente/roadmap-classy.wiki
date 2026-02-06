# 📘 Metodologia MAPA - Classy.co

Este manual define o fluxo de trabalho "AI-First" da Classy.co, focado em alta produtividade, economia de tokens e zero débito técnico.

---

## 🎯 O Princípio Central

> "Afia o machado antes de cortar a árvore."  
> 90% do sucesso de um projeto está em planejar ANTES de abrir o Claude Code.

A IA amplifica suas decisões, mas **não toma decisões estratégicas por você**.

---

## 🚀 O Método MAPA (Fluxo de Execução)
````mermaid
graph LR
    A[1. Mapear<br/>90% Humano] --> B[2. Atomizar<br/>20% Humano]
    B --> C[3. Programar<br/>5% Humano]
    C --> D[4. Ativar<br/>5% Humano]
    
    style A fill:#3498db
    style B fill:#9b59b6
    style C fill:#2ecc71
    style D fill:#e74c3c
````

---

### 1. 🗺️ Mapear (90% Humano / 10% IA)

**Objetivo:** Definir o destino com clareza absoluta ANTES de tocar em código.

**Documento:** `BRIEFING.md`

**O que incluir:**
- 🎯 **Problema Real:** Qual dor você está resolvendo? (Seja específico)
- 👤 **ICP (Cliente Ideal):** Quem vai usar? (Persona detalhada)
- ✨ **Funcionalidades Essenciais:** Top 3 features do MVP (não liste 50)
- ✅ **Critério de Sucesso:** Como você vai saber que funcionou?

**Exemplo prático:**
````markdown
## Problema
Famílias perdem 30min/dia procurando fotos antigas espalhadas em 5 plataformas diferentes.

## ICP
Pais de 30-45 anos, com 2+ filhos, que tiram 50+ fotos/semana e querem memórias organizadas.

## Funcionalidades MVP
1. Upload automático do celular
2. Reconhecimento facial (agrupamento por pessoa)
3. Compartilhamento de álbuns privados

## Critério de Sucesso
Usuário consegue achar uma foto de 2 anos atrás em menos de 10 segundos.
````

**Regra de Ouro:** Se você não consegue explicar o projeto em 2 minutos para um amigo leigo, **ainda não está pronto para a IA**.

---

### 2. 🧪 Atomizar (20% Humano / 80% IA)

**Objetivo:** Quebrar o projeto em blocos pequenos e independentes.

**Documento:** `PRD.md` (Product Requirements Document)

**O que incluir:**
- 📊 **Arquitetura de Dados:** Tabelas do Supabase (100% em inglês)
- 📝 **Stories (Tarefas Atômicas):** "Como [persona], eu quero [ação] para [benefício]"
- 🔗 **Integrações:** APIs externas necessárias

**Dica de produtividade:**  
Use **Gemini 2.0 Flash** ou **DeepSeek** para processar documentos longos e criar o planejamento inicial. Reserve o Claude Opus/Sonnet apenas para programar.

**Exemplo de Story:**
````markdown
### Story 1: Upload de Fotos
**Como** pai de família  
**Eu quero** fazer upload de 100 fotos de uma vez  
**Para** não perder tempo fazendo uma por uma

**Critérios de Aceitação:**
- [ ] Suporta upload de até 100 arquivos simultâneos
- [ ] Barra de progresso mostra % de conclusão
- [ ] Fotos duplicadas são detectadas automaticamente
````

---

### 3. 💻 Programar (5% Humano / 95% IA)

**Objetivo:** Execução via IA com supervisão humana estratégica.

**Ferramentas:**
- **Claude Code** → Projetos full-stack complexos (recomendado)
- **Cursor** → Edição rápida de arquivos existentes
- **Windsurf/Antigravity** → Alternativas (testar performance)

**Configuração Obrigatória (`CLAUDE.md`):**
````markdown
# Regras de Execução

## Configuração
- Desativar `auto-compact` para liberar tokens
- Usar apenas dados reais, NUNCA fakes/mocks

## Proibições
- ❌ Não deletar tabelas do banco de dados
- ❌ Não usar `any` em TypeScript
- ❌ Não criar arquivos com nomes genéricos (ex: `utils.js`)

## Nomenclatura
- Variáveis: camelCase em inglês (ex: `userProfile`)
- Componentes: PascalCase (ex: `PhotoGallery`)
- Tabelas: snake_case (ex: `user_photos`)
````

**Interação Eficiente:**  
Prefira comandos curtos como `1`, `2`, `3` ou `A`, `B`, `C` para acelerar o feedback.

**Exemplo:**
````
Você: "Preciso de 3 opções para o botão de upload"
Claude: [Apresenta A, B, C]
Você: "B"
Claude: [Implementa B]
````

---

### 4. ⚡ Ativar (5% Humano / 95% IA)

**Objetivo:** Deploy e auditoria final antes de lançar.

**Checklist de Deploy:**
- [ ] **Segurança:** Variáveis sensíveis no `.env` (nunca no código)
- [ ] **Performance:** Lighthouse Score > 90
- [ ] **LGPD:** Coleta de dados tem consentimento explícito
- [ ] **Backup:** Git commit + push antes do deploy
- [ ] **Limpeza:** Remover `console.log`, comentários de debug

**Ferramentas:**
- **Railway** → Deploy de backend
- **Vercel** → Deploy de frontend
- **Supabase** → Banco de dados + auth

**Comando Final:**
````bash
# Auditoria automática
npx claude-code audit --remove-redundancy

# Deploy
git push origin main
vercel --prod
````

---

## 🛠️ Regras de Ouro da Classy.co

### 1. Contexto Modular
❌ **Errado:** Um arquivo gigante com 50 ideias misturadas  
✅ **Certo:** Uma pasta por projeto, com `README.md` + `BRIEFING.md` + `PRD.md`

### 2. Workflow sobre Chat
❌ **Errado:** Ficar "batendo papo" com a IA sem direção  
✅ **Certo:** Criar checklists automáticos que a IA segue

### 3. Consolidação Mensal de Débito
📅 **Todo dia 1º do mês:**  
Peça à IA para auditar o código e remover:
- Funções duplicadas
- Imports não utilizados
- Comentários obsoletos

### 4. Versionamento Inteligente
❌ **Errado:** `projeto_v2_final_final_AGORA_VAI.zip`  
✅ **Certo:** Git commits semânticos
````bash
git commit -m "feat: Adiciona reconhecimento facial"
git commit -m "fix: Corrige upload de fotos grandes"
git commit -m "docs: Atualiza README com novas features"
````

---

## 📚 Estrutura da Wiki (Conhecimento Central)

Mantenha estes documentos sempre atualizados na **Wiki** do seu repositório principal:

| Documento | Finalidade |
|-----------|-----------|
| `guia-de-markdown` | Como formatar documentação |
| `taxonomia-de-projetos` | Diferença entre Gem, App, Sistema |
| `dicionario-tecnico` | Glossário de termos |
| `playbook-tecnico-metodologia-mapa` | Este documento (workflow) |
| `configuracao-ambiente` | Instalação de Node, Claude Code, etc |

---

## 🎬 Caso de Uso Completo (Exemplo Real)

**Projeto:** App de Diário Inteligente

### Mapear (1 dia)
- Problema: Perco insights ao não anotar meu dia
- ICP: Eu mesmo (profissional ocupado)
- MVP: Transcrever áudio → gerar bullets

### Atomizar (2 horas)
- Criar PRD com 5 stories
- Definir tabela `diary_entries` no Supabase

### Programar (1 dia)
- Claude Code cria frontend + backend
- Integra Whisper API para transcrição

### Ativar (1 hora)
- Deploy no Vercel
- Teste com 5 dias de uso real

**Resultado:** App funcional em 2,5 dias ao invés de 2 semanas.

---

*Última atualização: Fevereiro 2026*
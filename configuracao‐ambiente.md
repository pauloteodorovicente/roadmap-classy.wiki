# ⚙️ Configuração do Ambiente de Desenvolvimento - Classy.co

Este guia contém as instruções para configurar todas as ferramentas necessárias para desenvolver projetos usando a metodologia MAPA.

---

## 📋 Pré-requisitos

Antes de começar, você precisa ter instalado:

- **Sistema Operacional:** Windows 10/11, macOS 10.15+, ou Linux (Ubuntu 20.04+)
- **Acesso à internet:** Para download de pacotes e APIs
- **Conta GitHub:** [Criar conta gratuita](https://github.com/signup)

---

## 🛠️ Instalações Essenciais

### 1. Node.js (Ambiente JavaScript)

**O que é:** Permite executar JavaScript fora do navegador (necessário para React, Next.js, etc).

**Como instalar:**

**Windows/Mac:**
1. Acesse [nodejs.org](https://nodejs.org/)
2. Baixe a versão **LTS** (Long Term Support)
3. Execute o instalador
4. Confirme a instalação:
```bash
node --version
npm --version
```

**Linux (Ubuntu/Debian):**
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

**Versão recomendada:** 18.x ou superior

---

### 2. Git (Controle de Versão)

**O que é:** Sistema que rastreia mudanças no código.

**Como instalar:**

**Windows:**
1. Baixe em [git-scm.com](https://git-scm.com/)
2. Execute o instalador (aceite as opções padrão)

**Mac:**
```bash
brew install git
```
(Se não tiver Homebrew, instale em [brew.sh](https://brew.sh/))

**Linux:**
```bash
sudo apt-get install git
```

**Configuração inicial:**
```bash
git config --global user.name "Seu Nome"
git config --global user.email "seu@email.com"
```

---

### 3. Claude Code (Ferramenta de IA para Programação)

**O que é:** CLI que permite delegar tarefas de código para o Claude.

**Pré-requisito:** Node.js instalado

**Como instalar:**
```bash
npm install -g @anthropic-ai/claude-code
```

**Verificar instalação:**
```bash
claude-code --version
```

**Primeira configuração:**
```bash
claude-code init
```

O sistema pedirá:
- API Key da Anthropic (conseguir em [console.anthropic.com](https://console.anthropic.com/))
- Modelo preferido (recomendado: `claude-sonnet-4-5`)

**Arquivo de configuração:** `~/.claude-code/config.json`

**Configurações importantes:**
```json
{
  "auto_compact": false,
  "model": "claude-sonnet-4-5-20250929",
  "max_tokens": 100000
}
```

---

### 4. Editor de Código (IDE)

**Opção 1: VSCode (Recomendado)**

1. Baixe em [code.visualstudio.com](https://code.visualstudio.com/)
2. Instale as extensões:
   - `Prettier` (formatação automática)
   - `ESLint` (análise de código JavaScript)
   - `GitLens` (visualização avançada do Git)

**Opção 2: Cursor (Alternativa com IA nativa)**

1. Baixe em [cursor.sh](https://cursor.sh/)
2. Baseado no VSCode, mas com Claude integrado

---

### 5. Supabase CLI (Opcional, mas recomendado)

**O que é:** Ferramenta para gerenciar banco de dados localmente.

**Como instalar:**

**Mac/Linux:**
```bash
brew install supabase/tap/supabase
```

**Windows:**
```bash
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase
```

**Verificar:**
```bash
supabase --version
```

---

## 🔑 Configuração de Variáveis de Ambiente

**O que são:** Informações sensíveis (senhas, chaves de API) que nunca devem ir para o Git.

**Como criar arquivo `.env`:**

1. Na raiz do projeto, crie um arquivo chamado `.env`
2. Adicione suas credenciais:
```bash
# Supabase
SUPABASE_URL=https://seuprojetoid.supabase.co
SUPABASE_ANON_KEY=sua_chave_aqui

# Anthropic (Claude)
ANTHROPIC_API_KEY=sk-ant-api03-xxxxx

# Outros serviços
VERCEL_TOKEN=seu_token_aqui
```

3. **IMPORTANTE:** Adicione `.env` ao `.gitignore`:
```bash
echo ".env" >> .gitignore
```

---

## 🚀 Workflow Completo (Primeiro Projeto)

### Passo 1: Clonar o Repositório
```bash
git clone https://github.com/seu-usuario/seu-projeto.git
cd seu-projeto
```

### Passo 2: Instalar Dependências
```bash
npm install
```

### Passo 3: Configurar Variáveis
```bash
cp .env.example .env
# Edite o .env com suas credenciais
```

### Passo 4: Iniciar Ambiente Local
```bash
npm run dev
```

O projeto estará rodando em `http://localhost:3000`

### Passo 5: Usar Claude Code
```bash
claude-code "Crie um botão de login com Google"
```

---

## 📦 Pacotes Essenciais (Stack Classy.co)

Sempre que criar um novo projeto Next.js, instale:
```bash
# Framework
npx create-next-app@latest meu-projeto

# Supabase (banco de dados + auth)
npm install @supabase/supabase-js

# Componentes UI (opcional)
npm install @shadcn/ui

# Gerenciamento de estado
npm install zustand
```

---

## 🐛 Troubleshooting (Problemas Comuns)

### Erro: "command not found: npm"
**Solução:** Node.js não foi instalado corretamente. Reinstale seguindo o passo 1.

### Erro: "Permission denied" ao instalar pacotes globais
**Solução (Mac/Linux):**
```bash
sudo npm install -g nome-do-pacote
```

### Claude Code não encontra a API Key
**Solução:** Verifique se o arquivo `~/.claude-code/config.json` existe e tem a chave correta.

### Projeto não atualiza ao editar arquivos
**Solução:** Reinicie o servidor de desenvolvimento (`Ctrl+C` e `npm run dev` novamente).

---

## 🔄 Manutenção e Atualizações

### Atualizar Node.js
```bash
# Verificar versão atual
node --version

# Baixar nova versão em nodejs.org e reinstalar
```

### Atualizar Claude Code
```bash
npm update -g @anthropic-ai/claude-code
```

### Limpar cache do npm (se algo estiver quebrado)
```bash
npm cache clean --force
```

---

## 📚 Recursos Adicionais

- [Documentação oficial do Node.js](https://nodejs.org/docs/)
- [Guia de Git](https://git-scm.com/book/pt-br/v2)
- [Docs do Claude Code](https://docs.anthropic.com/claude-code)
- [Supabase Quickstart](https://supabase.com/docs/guides/getting-started)

---

*Última atualização: Fevereiro 2026*
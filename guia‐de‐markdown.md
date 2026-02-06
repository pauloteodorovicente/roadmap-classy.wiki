# ✍️ Guia Mestre de Markdown Classy.co

Este documento contém todos os padrões de formatação suportados pelo GitHub (GFM), garantindo que nossa documentação seja profissional e legível.

---

## 📑 Índice Rápido

- [Básico](#básico) - Títulos, ênfase, listas
- [Código](#código) - Inline e blocos
- [Links & Mídia](#links-e-mídia) - URLs, imagens, tabelas
- [Elementos Especiais](#elementos-especiais) - Citações, divisores, rodapés
- [Avançado](#avançado) - Alertas, diagramas, mapas, seções recolhidas

---

## 🔤 Básico

### 1. Títulos (Headers)
Use de 1 a 6 sustenidos (#) para definir a hierarquia.
````markdown
# Título Nível 1 (Nome do Projeto)
## Título Nível 2 (Seções Principais)
### Título Nível 3 (Sub-tópicos)
#### Título Nível 4 (Detalhes)
##### Título Nível 5 (Raramente usado)
###### Título Nível 6 (Quase nunca usado)
````

**Quando usar:** H1 para o título do documento, H2 para seções principais, H3+ para sub-divisões.

---

### 2. Ênfase e Estilo
````markdown
**Negrito** para termos críticos ou palavras-chave
*Itálico* para notas ou termos estrangeiros
~~Tachado~~ para indicar conteúdo obsoleto
**_Negrito e Itálico_** para ênfase extrema (use com moderação)
````

**Quando usar:** 
- Negrito → Conceitos importantes que o leitor deve memorizar
- Itálico → Observações secundárias ou termos técnicos
- Tachado → Funcionalidades descontinuadas

---

### 3. Listas

#### Listas Não Ordenadas (Bullets)
````markdown
* Item A
* Item B
    * Sub-item B1 (use 4 espaços ou 1 tab)
    * Sub-item B2
````

**Quando usar:** Para listar itens sem ordem de prioridade.

#### Listas Ordenadas (Numeradas)
````markdown
1. Primeiro passo
2. Segundo passo
3. Terceiro passo
````

**Quando usar:** Para instruções sequenciais ou rankings.

#### Listas de Tarefas (Checklists)
````markdown
- [x] Tarefa concluída
- [ ] Tarefa pendente
- [ ] Outra tarefa
````

**Quando usar:** Para acompanhar progresso de projetos ou reuniões.

---

## 💻 Código

### Código em Linha
Use para termos técnicos no meio de frases: `npm install` ou `function()`.
````markdown
Execute o comando `npm start` para iniciar o servidor.
````

**Quando usar:** Para comandos, variáveis, ou nomes de arquivos mencionados no texto.

---

### Blocos de Código (Com Syntax Highlighting)
Sempre indique a linguagem após as três crases iniciais para ativar as cores.

**JavaScript:**
````javascript
function saudacao(nome) {
  console.log(`Olá, ${nome}!`);
}
````

**Bash/Terminal:**
````bash
npm install
git commit -m "Adiciona feature X"
````

**JSON:**
````json
{
  "nome": "Classy.co",
  "versao": "1.0.0"
}
````

**Quando usar:** Para mostrar exemplos de código, comandos de terminal, ou configurações.

---

## 🔗 Links e Mídia

### Links
````markdown
[Texto do link](https://google.com) - Link externo
[Manual](MANUAL_DE_ORGANIZACAO.md) - Link para arquivo no repo
[Ir para seção](#código) - Link para seção dentro do documento
````

### Imagens
````markdown
![Texto alternativo](URL_DA_IMAGEM)
![Logo Classy](https://exemplo.com/logo.png)
````

**Dica:** O "texto alternativo" aparece quando a imagem não carrega, e é importante para acessibilidade.

---

### Tabelas
````markdown
| Coluna 1 | Coluna 2 | Coluna 3 |
| :------- | :------: | -------: |
| Esquerda | Centro   | Direita  |
| Auth     | 100%     | Pronto   |
````

**Alinhamento:**
- `:---` = Esquerda
- `:---:` = Centro
- `---:` = Direita

**Quando usar:** Para comparações, especificações técnicas, ou roadmaps.

---

## 🎨 Elementos Especiais

### Citações (Blockquotes)
````markdown
> "A IA não substitui o humano, ela o amplifica."
> 
> — Metodologia Classy
````

**Quando usar:** Para destacar frases importantes, princípios da empresa, ou citações de referências.

---

### Linha Horizontal (Divisor)
````markdown
---
````

**Quando usar:** Para separar seções grandes ou marcar mudanças de contexto.

---

### Notas de Rodapé
````markdown
Este é um conceito importante[^1] que precisa de explicação adicional.

[^1]: Aqui está a explicação detalhada que aparece no fim da página.
````

**Quando usar:** Para referências, definições técnicas, ou notas que quebrariam o fluxo do texto.

---

### Menções e Emojis
````markdown
Mencionar usuário: @pauloteodorovicente
Emojis: :rocket: → 🚀 | :bulb: → 💡 | :fire: → 🔥
````

**Lista de emojis:** [Cheat Sheet Completo](https://github.com/ikatyang/emoji-cheat-sheet)

---

## 🐙 Avançado

### Alertas (GitHub-Specific)
Use para destacar informações críticas com cores e ícones.
````markdown
> [!NOTE]
> Informação útil que o leitor deve saber.

> [!TIP]
> Dica para fazer algo melhor ou mais rápido.

> [!IMPORTANT]
> Informação chave para atingir o objetivo.

> [!WARNING]
> Atenção urgente para evitar problemas.

> [!CAUTION]
> Alerta sobre riscos ou consequências negativas.
````

**Quando usar:**
- `NOTE` → Contexto adicional
- `TIP` → Melhores práticas
- `IMPORTANT` → Requisitos obrigatórios
- `WARNING` → Erros comuns
- `CAUTION` → Riscos de segurança/dados

---

### Seções Recolhidas (Collapsible Sections)
Útil para detalhes técnicos longos que nem todos precisam ler.
````markdown
<details>
<summary>Clique para expandir: Detalhes da Configuração</summary>

### Passos de Instalação

1. Instale o Node.js
2. Execute `npm install`
3. Configure as variáveis de ambiente
```bash
DATABASE_URL=sua_url_aqui
```

</details>
````

**Quando usar:** Para logs de erro, configurações opcionais, ou FAQs extensas.

---

### Diagramas com Mermaid
Crie fluxogramas, diagramas de sequência e mais usando sintaxe de texto.

**Fluxograma:**
````mermaid
graph TD;
    A[Ideia] --> B[Briefing];
    B --> C[PRD];
    C --> D[Desenvolvimento];
    D --> E[Deploy];
````

**Diagrama de Sequência:**
````mermaid
sequenceDiagram
    User->>API: Faz login
    API->>Database: Valida credenciais
    Database-->>API: Retorna token
    API-->>User: Acesso liberado
````

**Quando usar:** Para documentar arquitetura, fluxos de trabalho, ou processos complexos.

[Documentação completa do Mermaid](https://mermaid.js.org/)

---

### Mapas Interativos (GeoJSON)
Visualize dados geográficos diretamente no GitHub.
````geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "name": "Escritório Classy.co"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [-49.2731, -25.4284]
      }
    }
  ]
}
````

**Quando usar:** Para projetos com componente geográfico (entregas, lojas, eventos).

---

## 🎯 Regras de Ouro

1. **Use H1 apenas uma vez** (título do documento)
2. **Evite emojis em excesso** (2-3 por seção é suficiente)
3. **Prefira listas a parágrafos longos** (facilita escaneamento)
4. **Sempre indique a linguagem nos blocos de código** (ativa syntax highlighting)
5. **Teste seus links** antes de fazer commit

---

*Última atualização: Fevereiro 2026*
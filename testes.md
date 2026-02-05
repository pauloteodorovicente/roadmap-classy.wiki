# ✍️ Guia Mestre de Markdown Classy.co

Este documento contém todos os padrões de formatação suportados pelo GitHub (GFM), garantindo que nossa documentação seja profissional e legível.

## 1. Títulos (Headers)
Use de 1 a 6 sustenidos (#) para definir a hierarquia.
# Título Nível 1
## Título Nível 2
### Título Nível 3

## 2. Ênfase e Estilo
* **Negrito:** `**texto**` ou `__texto__`
* *Itálico:* `*texto*` ou `_texto_`
* ~~Tachado:~~ `~~texto~~`
* **_Negrito e Itálico:_** `**_texto_**`

## 3. Listas
### Não Ordenadas
* Item A
* Item B
    * Sub-item B1 (use 4 espaços de recuo)

### Ordenadas
1. Primeiro item
2. Segundo item

### Listas de Tarefas (Checklists)
- [x] Tarefa concluída
- [ ] Tarefa pendente

## 4. Blocos de Código e Sintaxe
### Código em linha
Use para termos técnicos no meio de frases: `npm install`.

### Blocos de Código (com realce de cor)
Sempre indique a linguagem após as três crases iniciais:

```
```javascript
function saudacao() {
  console.log("Olá, Classy!");
}

```

## 5. Links e Imagens
* **Link Externo:** [Texto do link](https://google.com)
* **Link para Arquivo Interno:** [Manual](MANUAL_DE_ORGANIZACAO.md)
* **Imagem:** `![Descrição da imagem](URL_DA_IMAGEM)`

## 6. Tabelas
Use barras verticais e hífens para alinhar. O `:` define o alinhamento.

| Recurso | Descrição | Status |
| :--- | :----: | ---: |
| Auth | Login via Google | 100% |
| Database | Supabase | 50% |

## 7. Citações (Blockquotes)
> "A IA não substitui o humano, ela o amplifica."

## 8. Linha Horizontal (Divisor)
Use três hífens ou asteriscos para separar seções:
---

## 9. Notas de Rodapé
Aqui está uma frase com nota.[^1]

[^1]: Esta é a explicação da nota de rodapé que aparecerá no fim da página.

## 10. Menções e Emojis
* **Mencionar Usuário:** @pauloteodorovicente
* **Emojis:** Utilize códigos como `:rocket:` para 🚀 ou `:bulb:` para 💡.
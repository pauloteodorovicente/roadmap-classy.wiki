# ✍️ Guia Mestre de Markdown Classyco

Este documento contém todos os padrões de formatação suportados pelo GitHub (GFM), garantindo que nossa documentação seja profissional e legível.

## 1. Títulos (Headers)
Use de 1 a 6 sustenidos (#) para definir a hierarquia.
# Título Nível 1
## Título Nível 2
### Título Nível 3
#### Título Nível 4
##### Título Nível 5
###### Título Nível 6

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

# 🐙 Formatações avançadas

## Alertas

Alertas são uma extensão Markdown baseada na sintaxe blockquote que você pode usar para enfatizar informações críticas. Eles são exibidos com cores e ícones distintos para indicar a importância do conteúdo.

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

## Seção recolhida

Você pode recolher temporariamente seções do seu Markdown criando uma seção expandida que o leitor pode optar por expandir. Por exemplo, quando você deseja incluir detalhes técnicos em um comentário do problema que pode não ser relevante ou interessante para todos os leitores, você pode colocar esses detalhes em uma seção recolhida.

Qualquer Markdown dentro do bloco `<details>` estará recolhido até que o leitor clique em para expandir os detalhes.

No bloco `<details>`, use a marca `<summary>` para que os leitores saibam o que está dentro dele. O rótulo aparece à direita de .

<details>

<summary>Tips for collapsed sections</summary>

### You can add a header

You can add text within a collapsed section.

You can add an image or a code block, too.

```ruby
   puts "Hello World"
```

</details>

## Diagramas do Mermaid

O Mermaid é uma ferramenta inspirada em Markdown que transforma texto em diagramas. Por exemplo, o Mermaid pode interpretar gráficos de fluxo, diagramas de sequência, gráficos de pizza e muito mais.

Para criar um diagrama do Mermaid, adicione a sintaxe do Mermaid dentro de um bloco de código isolado com o identificador de linguagem mermaid. 

Por exemplo, você pode criar um fluxograma especificando valores e setas.

Here is a simple flow chart:

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

## Mapas

É possível usar a sintaxe GeoJSON ou TopoJSON para criar mapas interativos. Para criar um mapa, adicione GeoJSON ou TopoJSON em um bloco de código protegido com o identificador de sintaxe geojson ou topojson. 

```geojson
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "id": 1,
      "properties": {
        "ID": 0
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [
              -90,
              35
            ],
            [
              -90,
              30
            ],
            [
              -85,
              30
            ],
            [
              -85,
              35
            ],
            [
              -90,
              35
            ]
          ]
        ]
      }
    }
  ]
}
```
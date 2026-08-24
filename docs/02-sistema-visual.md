# 02 — Sistema visual

## Princípio

Reconhecimento não será produzido apenas por cor. A assinatura Emanuel é a repetição coordenada de seis ativos:

1. tipografia;
2. composição;
3. assinatura `ES/`;
4. moldura aberta;
5. ritmo de movimento;
6. linguagem verbal.

A cor do produto é variável. Esses seis ativos são permanentes.

## Paleta da marca principal

| Nome | Valor | Função |
|---|---:|---|
| Noite | `#07111F` | Fundo escuro e texto principal |
| Profundo | `#164A8A` | Azul institucional e texto forte |
| Azul Emanuel | `#2166C9` | Ações e identificação principal |
| Pulso | `#2F7DE1` | Luz, movimento e grandes destaques |
| Camisa | `#B9D8F2` | Superfícies suaves e fotografia |
| Névoa | `#F7FAFC` | Fundo claro |
| Branco | `#FFFFFF` | Conteúdo sobre fundos escuros |

### Regra de acessibilidade

- `Azul Emanuel` pode receber texto branco e pode ser usado como texto sobre branco.
- `Pulso` é preferencialmente decorativo, para texto grande ou sobre `Noite`.
- `Camisa` sempre recebe texto `Noite`.
- Cor nunca é o único sinal de estado; usar também ícone, texto ou forma.

## Contrato de cor dos produtos

Todo produto define apenas estes papéis:

```css
--es-product-primary;
--es-product-primary-strong;
--es-product-primary-soft;
--es-product-on-primary;
--es-product-accent;
--es-product-on-accent;
```

O produto pode usar azul, laranja, verde, violeta ou uma paleta neutra. Ele não altera a estrutura tipográfica, o grid, a assinatura, o ritmo de movimento ou a forma de endosso.

## Tipografia

### Display — Space Grotesk

Usada em títulos, números editoriais e frases de posição.

- pesos: 500, 600 e 700;
- tracking entre `-0.02em` e `-0.045em`;
- títulos em caixa normal; caixa alta apenas para palavras curtas;
- largura de leitura recomendada: até 14 caracteres médios em títulos muito grandes.

### Corpo e interface — Inter

- pesos: 400, 500 e 600;
- corpo entre `16px` e `20px`;
- altura de linha entre `1.45` e `1.65`;
- largura máxima de parágrafo: `68ch`.

### Informação técnica — JetBrains Mono

Restrita a códigos, datas, versões, etiquetas e assinatura de sistema.

Exemplos: `ES/01`, `PRODUTO/ATIVO`, `VERSÃO 0.1`.

## Escala tipográfica

| Token | Desktop | Mobile | Uso |
|---|---:|---:|---|
| Display XL | `clamp(4rem, 8vw, 7.5rem)` | fluido | Hero e manifesto |
| Display L | `clamp(3rem, 6vw, 5.5rem)` | fluido | Abertura de seção |
| H2 | `clamp(2.25rem, 4vw, 4rem)` | fluido | Seções principais |
| H3 | `clamp(1.5rem, 2vw, 2rem)` | fluido | Cards e grupos |
| Body L | `1.125rem` | `1.0625rem` | Introduções |
| Body | `1rem` | `1rem` | Conteúdo e UI |
| Micro | `0.75rem` | `0.75rem` | Etiquetas |

## Composição

### Grid

- unidade base: `4px`;
- espaçamento predominante: múltiplos de `8px`;
- grid visual recorrente: `48px`;
- conteúdo: até `1280px`, com respiro lateral mínimo de `24px`;
- seções editoriais usam alinhamentos fortes e áreas vazias deliberadas.

### Moldura aberta

A moldura aberta é o principal gesto gráfico da marca. Ela representa uma ideia estruturada, mas ainda capaz de evoluir.

- formada por dois cantos opostos;
- linha de `1px`;
- pode enquadrar foto, card, número ou frase;
- não usar em todos os elementos da mesma tela;
- máximo recomendado: três ocorrências visíveis por viewport.

### Destaque editorial

- uma frase ou palavra recebe a cor do produto;
- nunca aplicar gradiente em todo o título;
- evitar mais de um destaque por bloco;
- manter o restante do título em alto contraste.

## Formas

| Elemento | Raio |
|---|---:|
| Campos e controles | `12px` |
| Cards | `20px` |
| Blocos editoriais grandes | `28px` |
| Tags e avatares | `999px` |

Pílulas são reservadas para status, filtros e metadados. Botões principais não precisam parecer pílulas em todos os produtos.

## Movimento

O movimento representa construção, não decoração.

- entrada rápida: `120ms`;
- interação padrão: `240ms`;
- montagem editorial: `480ms`;
- easing principal: `cubic-bezier(0.2, 0.8, 0.2, 1)`;
- elementos entram por opacidade e deslocamento de no máximo `16px`;
- evitar flutuação infinita, parallax excessivo e cursores que prejudiquem uso;
- respeitar `prefers-reduced-motion`.

## Fotografia

### Direção

- fundo preto, azul-noite ou ambiente real organizado;
- luz principal fria e pele preservada em tons naturais;
- contraste alto, sem esmagar detalhes do rosto;
- olhar direto para peças de autoridade;
- expressão leve para páginas de história e comunidade;
- azul físico em roupa ou luz como elo com a marca.

### Proporções

- `4:5`: retrato principal e cards editoriais;
- `16:9`: hero e manifestos;
- `1:1`: avatar e autoria;
- preservar espaço negativo para texto.

### Não usar

- marcas d’água;
- rostos gerados inconsistentes entre páginas;
- overlays de bancos de imagem;
- fundos com marcas concorrentes em peças institucionais;
- filtros azuis que alterem o tom natural da pele.

## Assinatura

### Marca principal

Usar `Emanuel Santos` por extenso. Evitar `.dev` como identidade principal porque limita o campo de atuação.

### Assinatura compacta provisória

`ES/`

### Endosso de produto

Preferência textual:

- `Criado por Emanuel Santos`;
- `Uma iniciativa de Emanuel Santos`;
- `Produto ES/02` em contextos técnicos.

O endosso deve aparecer no rodapé, na página Sobre e em materiais de lançamento. Não precisa competir com o logotipo do produto no hero.

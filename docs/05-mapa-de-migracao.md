# 05 — Mapa de migração

Este documento transforma o sistema de marca em uma sequência segura de aplicação. Nenhum projeto deve ser visualmente refeito antes de sua função no ecossistema estar clara.

## Fase 1 — Portfólio `ES/01`

### Objetivo

Transformar o portfólio no hub da marca e na principal porta de entrada para os produtos.

### Mudanças estruturais

- substituir a abertura centrada em cargo e tecnologias por visão e proposta;
- inserir `Produtos` como primeira seção de trabalho;
- separar produtos contínuos de projetos e cases fechados;
- criar o método `Entender → Estruturar → Construir → Continuar`;
- reduzir a trajetória para os marcos que explicam a evolução;
- usar fotografia autoral como principal ativo humano;
- substituir `Emanuel.dev` por `Emanuel Santos` e assinatura `ES/00` ou `ES/01`;
- preservar tecnologias como evidência dentro dos cases, não como identidade.

### Migração visual

| Atual | Novo padrão |
|---|---|
| Fonte de sistema | Space Grotesk + Inter |
| Gradiente azul-vermelho | Uma cor de produto por bloco |
| Cards uniformes para tudo | Produto, case e evidência com hierarquias diferentes |
| Raio e espaçamento utilitários | Tokens Emanuel |
| Ícones sociais isolados | Contato e autoria dentro da narrativa |
| Animação genérica de entrada | Movimento de montagem do sistema |

### Produtos iniciais

1. Creative Lab — card principal e case completo.
2. Aegon — card secundário identificado como operação em revisão.
3. Próximo produto — espaço de continuidade, nunca um card fictício.

## Fase 2 — Creative Lab `ES/02`

### Objetivo

Separar a marca do produto da identidade permanente da FATEC e preparar uma arquitetura multi-instituição.

### Preservar

- Space Grotesk + Inter;
- qualidade editorial atual;
- grid de 48px;
- páginas de origem, pessoas e instituições;
- proposta de preservar e dar visibilidade aos trabalhos.

### Alterar

- mover `FATEC` do lockup principal para selo de origem ou instituição parceira;
- substituir tokens institucionais por tokens semânticos de produto;
- revisar a cor do produto sem alterar a estrutura Emanuel;
- adotar moldura aberta e assinatura de endosso;
- tornar a mensagem central específica: projetos não terminam na apresentação;
- preparar rotas e conteúdo para múltiplas instituições;
- revisar imagens geradas ou com marca d’água antes da publicação institucional.

### Contrato de tema

O Creative Lab poderá escolher sua própria paleta preenchendo os seis tokens `--es-product-*`. O restante virá do sistema principal.

## Fase 3 — Aegon `ES/03`

### Condição de entrada

Somente iniciar o rebrand depois de decidir:

- se a operação continuará usando o nome Aegon;
- se é agência, estúdio, produto ou marca comercial;
- qual relação deve manter com Emanuel Santos.

### Preservar

- presença cinematográfica;
- contraste alto;
- ambição e escala;
- conteúdo orientado a propósito.

### Rever

- Poppins e peso 900 como linguagem dominante;
- custom cursor obrigatório;
- círculos decorativos sem significado;
- frases genéricas de agência;
- uso do azul apenas como estética tecnológica;
- ausência de endosso e conexão visível com o ecossistema Emanuel.

## Critérios de pronto por projeto

- [ ] Papel no ecossistema definido.
- [ ] Conteúdo principal revisado.
- [ ] Tokens do sistema importados.
- [ ] Tema de produto isolado em seis variáveis.
- [ ] Tipografia aplicada.
- [ ] Assinatura e endosso aplicados.
- [ ] Acessibilidade verificada.
- [ ] Movimento reduzido verificado.
- [ ] Layout verificado em desktop e mobile.
- [ ] Origem, autoria e próximo marco publicados.

## Sequência recomendada

```text
Brand System 0.1
      ↓
Portfólio ES/01
      ↓
Creative Lab ES/02
      ↓
Naming e papel da Aegon
      ↓
Aegon ou nova marca ES/03
      ↓
Pacote compartilhado de componentes
```

O pacote React compartilhado deve nascer depois das duas primeiras aplicações. Assim, os componentes serão extraídos de padrões comprovados e não de hipóteses.

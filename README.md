# Projeto de PICO — Editor de diálogos ramificados

Ferramenta web para **criar, organizar e visualizar diálogos ramificados de jogos digitais**. O roteiro é escrito
em uma linguagem de texto simples, compilado para um **grafo visual de nós e ligações** e exportado em **JSON, XML
ou YAML** para uso na engine do jogo.

Protótipo de alta fidelidade desenvolvido na disciplina de PICO (Projeto Integrador) do curso de Bacharelado em
Ciência da Computação do IFSP, Campus Salto, e apresentado na X Feira de Ciência, Mostra Tecnológica e
Empreendedorismo de Salto (IFCiência 2026).

**Equipe:** Gabriel Siqueira, Gabriel Monteiro, Harper Mascarenhas, Pedro Barbosa e Claudio Yamamoto.

---

## Sumário

1. [Contexto e problema](#1-contexto-e-problema)
2. [Funcionalidades](#2-funcionalidades)
3. [Como executar](#3-como-executar)
4. [Estrutura de pastas](#4-estrutura-de-pastas)
5. [Linguagem do roteiro](#5-linguagem-do-roteiro)
6. [Formatos de exportação e importação](#6-formatos-de-exportação-e-importação)
7. [Arquitetura](#7-arquitetura)
8. [Detalhes de implementação](#8-detalhes-de-implementação)
9. [Persistência](#9-persistência)
10. [Compatibilidade](#10-compatibilidade)
11. [Convenções de código](#11-convenções-de-código)
12. [Testes](#12-testes)
13. [Limitações conhecidas](#13-limitações-conhecidas)
14. [Próximos passos](#14-próximos-passos)
15. [Solução de problemas](#15-solução-de-problemas)

---

## 1. Contexto e problema

Jogos digitais costumam usar diálogos ramificados para que as escolhas da jogadora ou do jogador influenciem a
história. Conforme surgem ramificações e caminhos que convergem, o roteiro fica difícil de acompanhar. A pesquisa
exploratória do projeto, feita com duas desenvolvedoras de jogos, apontou o uso de ferramentas de propósito geral
(Google Docs e Google Sheets) e dificuldades com:

- organizar estruturas com múltiplas ramificações;
- entender o fluxo de escolhas quando caminhos diferentes levam ao mesmo final;
- passar o roteiro para a implementação no jogo.

O projeto responde com uma representação visual em nós, no estilo de um fluxograma, ligada a um roteiro em texto
que pode ser exportado para formatos de dados.

### User stories atendidas

| User story | Onde está no protótipo |
|---|---|
| Roteirista escreve o roteiro em uma linguagem de script simples e o programa faz o parse | Painel **Roteiro** e `parseScript` |
| Roteirista nomeia e visualiza os nós em um gráfico | Canvas, com cor por interlocutor e legenda |
| Roteirista interliga nós para definir o fluxo das escolhas | Arrastar do conector de saída até outro nó |
| Roteirista informa quem fala em cada linha | Campo **Interlocutor** |
| Programador referencia cada linha de texto com um UUID | UUID gerado por nó, exportado em todos os formatos |
| Desenvolvedor adiciona arquivos de áudio às linhas de diálogo | Campo **Áudio** no inspetor |
| Desenvolvedor exporta para JSON, XML ou YAML para usar na engine | Botão **Exportar** |

---

## 2. Funcionalidades

- **Projeto com várias cenas**, em uma tela inicial com miniatura do grafo de cada uma. Criar, duplicar, excluir e
  renomear o projeto.
- **Roteiro em texto** compilado para o grafo, com sincronização nos dois sentidos: editar o grafo reescreve o
  roteiro.
- **Editor de grafo:** nós arrastáveis, ligações em curvas de Bézier, remoção de ligações por clique, organização
  automática em colunas, deslocamento do canvas arrastando o fundo.
- **Dois tipos de nó:** *fala* (interlocutor, pose, texto, áudio) e *escolha* (texto da opção e condição).
- **UUID por nó**, preservado entre compilações quando o id do nó não muda.
- **Configurações da cena:** nome e cenário.
- **Exportação** em JSON, XML e YAML, com cópia para a área de transferência e download.
- **Importação** de JSON, XML e YAML como nova cena, com validação.
- **Painéis laterais recolhíveis e redimensionáveis**, com atalhos de teclado e estado salvo.
- **Salvamento automático** no navegador.
- **Tutorial** completo em `tutorial.html`.
- **Avisos** com Toastlet Notify e confirmações com SweetAlert2.

---

## 3. Como executar

O projeto é **HTML, CSS e JavaScript puro**: não há `npm`, bundler, transpilador nem etapa de build.

1. Coloque todos os arquivos em uma pasta (veja a [estrutura](#4-estrutura-de-pastas)).
2. Abra a pasta no VSCode e inicie o **Live Server** (ou qualquer servidor estático) em `index.html`.
3. Use sempre o **mesmo endereço**. O `localStorage` é separado por origem, então `localhost` e `127.0.0.1`, ou
   portas diferentes, enxergam projetos diferentes.

### Dependências

| Biblioteca | Uso | Como é carregada |
|---|---|---|
| [SweetAlert2](https://sweetalert2.github.io/) | Confirmações e pergunta do nome da cena (caixas modais) | Arquivo local: `sweetalert2.all.min.js` na raiz |
| [Toastlet Notify](https://github.com/pedrohrigolin/toastlet-notify) | Avisos de sucesso, erro e informação | CDN (jsDelivr) no `index.html` |

Ordem dos scripts no `index.html`: SweetAlert2, Toastlet Notify e, por último, `app.js`.

Nenhuma das duas é obrigatória para o app funcionar. Os avisos usam esta cadeia de reserva:

```
Toastlet Notify  ->  SweetAlert2  ->  alert() nativo
```

Para uso **offline**, baixe `toastletNotify.min.js` para a pasta e troque o `src` do `<script>` correspondente.
Se a URL da CDN responder 404, confira o nome atual do repositório (o README do Toastlet ainda cita o nome
antigo `Toastlet-Notify-JS`).

---

## 4. Estrutura de pastas

```
.
├── index.html               Página principal: tela inicial, editor e diálogo de exportação
├── style.css                Estilos da aplicação
├── app.js                   Toda a lógica
├── tutorial.html            Tutorial de uso (página separada)
├── tutorial.css             Estilos do tutorial (complementa o style.css)
├── sweetalert2.all.min.js   SweetAlert2 (local)
├── exemplos/
│   ├── cena_farol.json | .xml | .yaml    Cena de suspense, 17 nós
│   ├── cena_feira.json | .xml | .yaml    Metacena sobre a apresentação, 14 nós
│   └── invalido.json                      Arquivo sem a lista "nos", para testar o erro de importação
└── README.md
```

---

## 5. Linguagem do roteiro

Uma instrução por linha. A compilação é feita por `parseScript` e a operação inversa por `buildScript`.

| Linha | Significado |
|---|---|
| `# Cena: Nome` | Nome da cena. Sem ela, o nome fica "Sem título". |
| `# Cenário: Texto` | Descrição de onde e quando a cena acontece. |
| `# qualquer outra coisa` | Comentário, ignorado. |
| `[id] Quem (pose): texto` | Fala. Interlocutor e pose são opcionais. |
| `* texto -> destino` | Escolha ligada à fala acima, levando ao `destino`. |
| `* [condição] texto -> destino` | Escolha com condição. |
| `-> destino` | Liga a fala acima direto a outra fala. |

### Exemplo

```
# Cena: Encontro na taverna
# Cenário: Taverna do Corvo, noite de chuva
[inicio] Mara (neutra): Então você é a viajante de quem todos falam?
  * Aceitar a missão -> aceitar
  * Recusar com educação -> recusar
  * [moedas >= 50] Comprar informações -> aceitar
[aceitar] Mara (feliz): Ótimo. Partimos ao amanhecer.
  -> fim
[recusar] Mara (triste): Pena. A porta fica aberta.
  -> fim
[fim] Narrador: A noite cai sobre a taverna.
```

### Gramática (expressões regulares usadas)

Todas ficam declaradas como constantes no topo do `app.js` e são testadas **nesta ordem**:

| Constante | Expressão | Função |
|---|---|---|
| `scene_title_regex` | `^#\s*cena:\s*(.+)` | Nome da cena |
| `scene_setting_regex` | `^#\s*cen[aá]rio:\s*(.+)` | Cenário |
| `comment_regex` | `^#` | Comentário |
| `dialogue_line_regex` | `^\[([^\]]+)\]\s*(?:([^:(]{1,30}?)\s*(?:\(([^)]*)\))?\s*:)?\s*(.*)$` | Fala: id, interlocutor, pose, texto |
| `choice_line_regex` | `^\*\s*(?:\[([^\]]*)\]\s*)?(.*?)\s*->\s*(\S+)$` | Escolha: condição, texto, destino |
| `link_line_regex` | `^->\s*(\S+)` | Ligação direta |

### Regras de interpretação

- Linhas `*` e `->` pertencem à **última fala** lida. Antes da primeira fala, são ignoradas.
- Cada escolha vira um nó de tipo `escolha` com id `<id da fala>_op<N>`, numerado pela ordem no roteiro. Ela cria
  duas ligações: fala → escolha e escolha → destino.
- Destinos inexistentes e ligações repetidas são descartados.
- O destino é lido com `\S+`, então **ids usados como destino não podem conter espaços**.
- O interlocutor tem no máximo 30 caracteres e não pode conter `:` nem `(`.
- Uma fala sem ligação de saída é tratada como **final** (marcada no canvas).

### Preservação entre compilações

`parseScript` mantém um dicionário dos nós anteriores, por id. Se um id continua existindo, o novo nó herda
`uuid`, `audio`, `url` e posição (`x`, `y`). Renomear um id, ou reordenar escolhas (o que muda o `_opN`), faz o
nó ser tratado como novo e receber outro UUID.

`buildScript` não escreve escolhas sem destino. Elas desaparecem na próxima compilação.

---

## 6. Formatos de exportação e importação

A exportação é da **cena aberta**. Os três formatos partem do mesmo modelo neutro, montado por `buildExportModel`:

| Campo | Conteúdo |
|---|---|
| `cena`, `cenario` | Nome e descrição da cena (`cenario` é `null` quando vazio) |
| `nos[].id` | Id do nó, igual ao do roteiro |
| `nos[].uuid` | UUID do nó |
| `nos[].tipo` | `fala` ou `escolha` |
| `nos[].interlocutor`, `pose` | Só nas falas, `null` quando vazios |
| `nos[].texto` | Fala ou texto da opção |
| `nos[].condicao` | Só nas escolhas, `null` quando vazia. **Não é avaliada pelo editor.** |
| `nos[].audio` | Nome do arquivo de áudio, ou `null` |
| `nos[].proximos` | Lista de ids de destino. Vazia indica final. |

### JSON

```json
{
  "cena": "Encontro na taverna",
  "cenario": "Taverna do Corvo, noite de chuva",
  "nos": [
    {
      "id": "inicio",
      "uuid": "3f0c9b1e-0000-4000-8000-000000000000",
      "tipo": "fala",
      "interlocutor": "Mara",
      "pose": "neutra",
      "texto": "Então você é a viajante de quem todos falam?",
      "condicao": null,
      "audio": null,
      "proximos": ["inicio_op1", "inicio_op2"]
    }
  ]
}
```

### XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<cena nome="Encontro na taverna">
  <cenario>Taverna do Corvo, noite de chuva</cenario>
  <no id="inicio" uuid="..." tipo="fala">
    <interlocutor>Mara</interlocutor>
    <pose>neutra</pose>
    <texto>Então você é a viajante de quem todos falam?</texto>
    <condicao></condicao>
    <audio></audio>
    <proximo ref="inicio_op1"/>
  </no>
</cena>
```

### YAML

```yaml
cena: "Encontro na taverna"
cenario: "Taverna do Corvo, noite de chuva"
nos:
  - id: "inicio"
    uuid: 3f0c9b1e-0000-4000-8000-000000000000
    tipo: fala
    interlocutor: "Mara"
    pose: "neutra"
    texto: "Então você é a viajante de quem todos falam?"
    condicao: null
    audio: null
    proximos: ["inicio_op1", "inicio_op2"]
```

### Importação

`handleImportFile` lê o arquivo com `File.text()`, descobre o formato (`detectImportFormat`: pela extensão e, na
falta dela, pelo primeiro caractere), converte para o modelo neutro e entrega a `importSceneData`, que valida e
cria a cena.

| Formato | Parser | Observações |
|---|---|---|
| JSON | `JSON.parse` | Erro de sintaxe vira mensagem de "JSON inválido". |
| XML | `DOMParser` (`parseXmlToModel`) | Exige o elemento raiz `<cena>` e rejeita XML malformado. |
| YAML | `parseYamlToModel` (próprio) | Subconjunto: veja abaixo. |

**Parser de YAML.** É um parser enxuto, sem biblioteca. Cobre o formato exportado e variações simples escritas à
mão: itens `- chave: valor`, textos com aspas duplas, aspas simples ou sem aspas, `null` e `~`, `proximos` em linha
(`[a, b]`) ou em lista com hífens. **Não suporta** âncoras, textos em várias linhas, comentários no fim da linha
e outras construções avançadas. Para YAML completo, a substituição natural é a biblioteca `js-yaml`, mantendo o
parser atual como reserva.

**Validação em `importSceneData`:**

- Sem a lista `nos`, ou lista vazia: erro.
- Ids repetidos: erro.
- UUID já usado em outra cena do projeto: substituído por um novo (os UUIDs permanecem únicos no projeto).
- Ligação para id inexistente: descartada.
- Posições não existem nos arquivos; `layoutNodes` organiza o grafo.

---

## 7. Arquitetura

Aplicação de página única, sem framework, com **três visões** alternadas por uma classe no `<body>`:

| Visão | Como aparece |
|---|---|
| Tela inicial | `body.on-home` (esconde o editor via CSS) |
| Editor | `body` sem classe |
| Tutorial | Página separada, `tutorial.html`, aberta pelo botão da tela inicial |

### Organização do `app.js`

O arquivo é dividido em seções comentadas, nesta ordem:

1. **Constantes:** configurações, regex, entidades XML, ajustes dos painéis.
2. **Estado:** `project`, `scene`, `panOffset`, `dragState`, `nodeElements`, `panelState` e o objeto `dom`.
3. **Construtores de elemento:** `createElement`, `createSvgElement`, `clearElement`, `createField`,
   `createDatalist` e `applyStyles`.
4. **Utilitários:** busca de nó, listagem de saídas, cor por interlocutor, escape de XML.
5. **Diálogos e avisos:** SweetAlert2 e Toastlet, com reserva.
6. **Persistência:** `saveProject`, `loadProject`, `createScene`.
7. **Roteiro ↔ grafo:** `parseScript`, `buildScript`.
8. **Layout automático:** `layoutNodes`.
9. **Renderização:** nós, ligações, legenda.
10. **Inspetor:** configurações da cena e do nó.
11. **Edição do grafo** e **interação no canvas**.
12. **Tela inicial:** cards, miniaturas, abrir, duplicar, excluir.
13. **Importação e exportação.**
14. **Painéis laterais.**
15. **Inicialização:** `cacheElements`, `bindEvents`, `init`.

### Ciclo de dados

```
roteiro (texto) --parseScript--> cena (nós + ligações) --renderScene--> DOM
      ^                               |
      +-------- buildScript <---------+   (qualquer alteração no grafo chama syncScriptAndSave)
```

A **cena em memória é a fonte da verdade**. O roteiro em texto e o DOM são derivados dela.

---

## 8. Detalhes de implementação

### Modelo de dados

```
Projeto: { name, scenes[] }
Cena:    { id, scene (nome), cenario, nodes[], edges[], sel }
Nó:      { id, uuid, type, speaker, pose, cond, text, audio, x, y, url }
Ligação: { a (origem), b (destino) }
```

`url` (endereço temporário do áudio) e `sel` (nó selecionado) são campos transitórios e não são persistidos.
Os nomes dos campos persistidos foram mantidos para não invalidar projetos já salvos.

### Renderização

- Os **nós** são `<div>` absolutos dentro de `#nodes`. Os conectores são `<i>` nas bordas.
- As **ligações** são `<path>` dentro de um `<svg>` no mesmo contêiner (`#world`). Cada ligação tem **dois**
  caminhos: um visível (2 px) e um invisível e largo (14 px, `pointer-events: stroke`) que facilita o clique.
- O deslocamento do canvas é um `transform: translate()` em `#world`, então nós e ligações andam juntos.
- Cada nó recebe a cor por uma variável CSS `--c`, definida via `applyStyles`.
- Nenhum HTML é montado por string: todo o DOM sai de `createElement` e `createSvgElement`.

### Curvas

`buildCurvePath(from, to)` gera uma curva de Bézier cúbica com pontos de controle deslocados horizontalmente em
`max(50, |dx| / 2)`. A mesma função serve para as ligações, para a ligação temporária durante o arraste e para
as miniaturas.

### Interação (`dragState`)

Os eventos de ponteiro do canvas alternam entre três modos, definidos no `pointerdown`:

| Modo | Início | Efeito |
|---|---|---|
| `pan` | Clique no fundo | Move `panOffset` |
| `move` | Clique em um nó | Move o nó e redesenha só as ligações |
| `link` | Clique no conector de saída | Desenha a ligação temporária (`#tmp`) |

`setPointerCapture` mantém o arraste mesmo com o ponteiro fora do canvas. Como o evento de soltar fica
capturado, o nó de destino de uma ligação é descoberto com `document.elementFromPoint`.

### Layout automático

`layoutNodes` calcula a coluna de cada nó com **relaxamento**: começa em 0 para nós sem entradas e, por até
`N` passes, empurra cada destino para `nível_da_origem + 1`. O limite de passes protege contra ciclos. Depois
distribui os nós de cada coluna em linhas (`x = 40 + nível × 280`, `y = 40 + linha × 125`). Com `repositionAll`
falso, só posiciona nós que ainda não têm coordenadas (usado na compilação, para não desfazer o que você arrumou).

### Painéis laterais

- Um objeto `panel_settings` guarda os limites e `panelState` guarda largura e estado de cada lado, em
  `left` e `right`.
- As mesmas funções (`togglePanel`, `applyPanelState`, `bindPanelEvents`) servem aos dois lados, recebendo o lado
  como parâmetro.
- Recolher um painel adiciona `left-collapsed` ou `right-collapsed` ao `<main>`. O CSS esconde o painel e a alça
  e mostra a faixa lateral (`.panel-rail`).
- Atalhos: `Ctrl+B` (roteiro) e `Ctrl+Alt+B` (propriedades). O código usa `event.code === 'KeyB'` (tecla física)
  para funcionar também em teclados em que o `Alt` vira AltGr. `Cmd` equivale a `Ctrl` no macOS.
- Com as propriedades recolhidas, a faixa mostra um ponto na cor do nó quando há seleção (`has-selection`).

### Acesso ao DOM

Nenhuma referência a elementos existe no escopo do arquivo. `cacheElements()` só roda dentro de `init()`, que
aguarda `DOMContentLoaded` quando o documento ainda está carregando. As referências ficam no objeto `dom`
(um nome do projeto, não uma API do navegador).

---

## 9. Persistência

| Chave do `localStorage` | Conteúdo |
|---|---|
| `projeto-pico-v1` | O projeto inteiro (JSON), sem os campos transitórios |
| `projeto-pico-panels` | Largura e estado dos dois painéis |

- O salvamento acontece a cada alteração (`syncScriptAndSave`) e ao soltar um nó arrastado.
- Se a leitura falhar ou o conteúdo for inválido, o app recria o projeto com a cena de exemplo.
- **Áudio:** só o nome do arquivo é salvo. O objeto temporário usado pelo player não sobrevive ao recarregamento.
- Para restaurar o estado inicial, apague as chaves acima em *DevTools → Application → Local Storage*.

---

## 10. Compatibilidade

Alvo: navegadores lançados até o **começo de 2023**. Recursos que definem esse piso:

| Recurso | Uso | Suporte |
|---|---|---|
| `crypto.randomUUID()` | UUID dos nós | Chrome 92, Firefox 95, Safari 15.4 |
| `<dialog>` e `showModal()` | Janela de exportação | Chrome 37, Firefox 98, Safari 15.4 |
| `color-mix()` | Destaque do nó selecionado | Chrome 111, Safari 16.2, Firefox 113 |
| `File.text()` | Importação | Chrome 76, Firefox 69, Safari 14 |
| Eventos de ponteiro | Canvas | Todos os navegadores atuais |

Se algum deles for problema, a substituição é local: UUID por `crypto.getRandomValues`, `<dialog>` por um
contêiner com `hidden` e `color-mix` por uma cor sólida.

---

## 11. Convenções de código

- **Funções em constantes** no topo do arquivo, sem `function` avulsa, para não criar propriedades em `window`.
- **Sem IIFE e sem `'use strict'`.**
- Strings em **template literals**; indentação de **4 espaços**; `if( condição )` com espaço interno; `else` e
  `catch` em linha própria.
- **Laços clássicos** (`for` e `while`). Sem `reduce`, `replace`, `map`, `filter` ou `forEach`. O `while( i-- )`
  reverso é usado onde a ordem não importa (ex.: `applyStyles`).
- **Sem `innerHTML`:** o DOM é construído com `createElement` e `createSvgElement`.
- **Eventos só com `addEventListener`.**
- **`getElementById`, `getElementsByClassName` e `getElementsByTagName`** para buscar elementos. `closest` fica
  restrito à delegação de eventos no canvas.
- **Expressões regulares sempre em constantes** no topo (`snake_case`, sufixo `_regex`).
- **Estilos aplicados em lote** com `applyStyles(elemento, [[propriedade, valor], ...])`.
- Constantes globais em `snake_case`; funções e variáveis em `camelCase`; nomes completos, sem abreviações.
- JSDoc nas funções, com os detalhes de comportamento quando não são óbvios.

---

## 12. Testes

Não há suíte automatizada. A verificação foi dividida em duas partes:

- **Lógica (Node):** o `app.js` é carregado em um contexto `vm` com `document`, `crypto` e `localStorage`
  simulados. Como as funções são `const` de nível superior, ficam acessíveis a scripts executados no mesmo
  contexto. Isso permitiu testar o parser, o `buildScript`, o layout, as exportações, o parser de YAML (ida e
  volta com as cenas de exemplo) e o estado dos painéis.

  ```javascript
  const vm = require('vm');
  const fs = require('fs');

  const context = {
      document: { readyState: 'loading', addEventListener() {} },
      crypto: require('crypto').webcrypto,
      window: {},
      localStorage: {}
  };

  vm.createContext(context);
  vm.runInContext(fs.readFileSync('app.js', 'utf8'), context);

  vm.runInContext(`
      project = { name: 'teste', scenes: [] };
      createScene(sample_script);
      buildScript();
  `, context);
  ```

- **Interface (manual, no navegador):** arrastar e ligar nós, painéis, diálogos, exportar e importar os três
  formatos, recarregar a página.

O `DOMParser` não existe no Node, então `parseXmlToModel` só é exercitado no navegador.

---

## 13. Limitações conhecidas

- O **áudio não é armazenado**: só o nome do arquivo.
- Não há **desfazer/refazer** nem **zoom** no canvas.
- A **condição** das escolhas é texto livre e não é avaliada ou validada.
- O **parser de YAML** cobre apenas um subconjunto.
- A exportação é **por cena**, não do projeto inteiro. Não há backup do projeto em um único arquivo.
- A edição do roteiro em texto não é automaticamente mesclada com o grafo: é preciso compilar, e uma alteração
  no grafo reescreve o painel do roteiro.
- **Acessibilidade:** o grafo depende de mouse ou toque, e a navegação por teclado entre nós não foi
  implementada. Os campos têm rótulos e foco visível, mas os botões só de ícone dependem de `title`.
- O armazenamento é por navegador e por endereço. Não há conta, sincronização nem colaboração.

---

## 14. Próximos passos

- Avaliação com o público-alvo (desenvolvedoras de jogos), como previsto na metodologia.
- Navegação por teclado no grafo e `aria-label` nos botões de ícone.
- Desfazer/refazer, zoom e seleção múltipla de nós.
- Exportar e importar o **projeto inteiro**.
- Edição de **tradução e localização** usando os UUIDs como chave.
- Exportação para formatos de motores existentes, como o YarnSpinner.
- Armazenar áudio de verdade (IndexedDB ou arquivos).
- Versão **PWA** (manifesto e service worker) ou desktop (Tauri ou Electron), com acesso ao sistema de arquivos.
- Parser de YAML completo (`js-yaml`).

---

## 15. Solução de problemas

| Sintoma | Causa provável e solução |
|---|---|
| `Cannot read properties of null (reading 'addEventListener')` | O `app.js` está rodando com um `index.html` antigo, sem algum id esperado. Substitua o HTML e recarregue sem cache (`Ctrl+Shift+R`). |
| O projeto "sumiu" | Endereço ou porta diferente do usado antes, ou dados do navegador limpos. Veja a seção 9. |
| Avisos com aparência simples | Toastlet não carregou (CDN fora do ar ou sem internet). O app usa o SweetAlert2 como reserva. |
| Caixas de diálogo nativas e feias | O `sweetalert2.all.min.js` não foi encontrado. Confira o caminho no `index.html`. |
| Uma seta não aparece depois de compilar | O destino no roteiro não existe ou tem espaço no id. |
| Uma escolha sumiu | Ela não tinha destino, e `buildScript` não escreve escolhas sem destino. |
| Nós sobrepostos | Use **Organizar**. |
| `Ctrl+B` abre a barra de favoritos | Conflito do navegador (ex.: Firefox). Use o botão de ocultar no cabeçalho do painel. |
| Importação recusada | Leia a mensagem. Causas comuns: JSON inválido, XML sem `<cena>`, ids repetidos. |

---

## Créditos

- [SweetAlert2](https://sweetalert2.github.io/), para as caixas de diálogo modais.
- [Toastlet Notify](https://github.com/pedrohrigolin/toastlet-notify), para as notificações.
- Ícones do [Font Awesome Free](https://fontawesome.com/license/free), com a atribuição mantida nos SVGs.
- Embasamento do projeto: Green, Hargood e Charles (2018), *Define "Authoring Tool": A Survey of Interactive
  Narrative Authoring Tools*; Engström, Brusk e Erlandsson (2018), *Prototyping Tools for Game Writers*.

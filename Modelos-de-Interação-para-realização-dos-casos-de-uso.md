# 📐 Find-Me — Diagramas de Sequência

> Documentação dos principais fluxos de interação do sistema Find-Me, mapeando a comunicação entre atores, controllers, services e repositórios para cada caso de uso central da plataforma.

---

## Sumário

- [Visão Geral da Arquitetura](#visão-geral-da-arquitetura)
- [Legenda de Componentes](#legenda-de-componentes)
- [Diagrama 1 — Reportar Objeto Perdido](#diagrama-1--reportar-objeto-perdido)
- [Diagrama 2 — Cadastrar Objeto Encontrado](#diagrama-2--cadastrar-objeto-encontrado)
- [Diagrama 3 — Registrar Custódia](#diagrama-3--registrar-custódia)
- [Diagrama 4 — Comprovar Titularidade](#diagrama-4--comprovar-titularidade)

---

## Visão Geral da Arquitetura

O sistema Find-Me segue uma arquitetura em camadas bem definida, com separação clara de responsabilidades entre **Interface**, **Controllers**, **Services** e **Repositories**. Os diagramas abaixo cobrem os quatro fluxos críticos da plataforma, que juntos formam o ciclo de vida completo de um objeto perdido:

```
Reportar Perda → Cadastrar Achado → Comprovar Titularidade → Registrar Custódia
```

Cada diagrama expõe não apenas a sequência de chamadas, mas também a criação de entidades em tempo de execução (`<<create>>`), os padrões de loop e os blocos condicionais (`alt`) que governam os caminhos alternativos do sistema.

---

## Legenda de Componentes

| Cor | Tipo | Exemplos |
|-----|------|---------|
| 🔵 Azul claro | Interface / Service de catálogo | `Interface Mobile`, `CatalogoService` |
| 🟣 Roxo | Controllers | `BuscaController`, `OcorrenciaController`, `TitularidadeController`, `MatchController` |
| 🟢 Verde | Services de domínio | `OcorrenciaService`, `TitularidadeService`, `MatchService`, `PontoGuardaService` |
| 🔴 Vermelho | Repositories | `ObjetoRepository`, `OcorrenciaRepository`, `TokenRepository` |
| 🟠 Laranja | Controllers / Services especializados | `CustodiaController`, `ComprovacaoPorQuiz` |
| 🟡 Amarelo | Entidades criadas em runtime | `Objeto`, `Ocorrência` |
| ⚪ Cinza | Utilitários | `TokenService` |

**Convenções de seta:**
- `→` sólida: chamada / requisição
- `⤍` tracejada: retorno / resposta
- `loop [condição]`: iteração sobre coleções
- `alt [condição]`: bifurcação condicional

---

## Diagrama 1 — Reportar Objeto Perdido

![Diagrama 1 — Reportar Objeto Perdido](./01-reportar-objeto-perdido.svg)

### Descrição

Este fluxo é iniciado pelo **Dono** do objeto que acessa a plataforma para registrar a perda. É o ponto de entrada do ciclo de vida de uma ocorrência de perda e o gatilho do motor de auto-match.

### Participantes

`Dono` · `Interface Mobile` · `OcorrenciaController` · `OcorrenciaService` · `ObjetoRepository` · `OcorrenciaRepository` · `CatalogoService` · `MatchController` · `MatchService` · `BuscaController` · `CorrespondenciaRepo`

### Fluxo Principal

**1. Registro da perda**

O usuário preenche o formulário com as informações do objeto perdido e confirma. A Interface aciona o `OcorrenciaController`, que delega ao `OcorrenciaService`. O service cria as entidades `Objeto` (type: `perdido`) e `Ocorrência` em sequência, persiste ambas nos respectivos repositórios e as vincula via `setObject(objetoId)`. Por fim, chama `atualizarCaches()` no `CatalogoService` para manter a consistência dos dados em memória.

**2. Auto-match imediato**

Logo após o registro bem-sucedido, o sistema dispara automaticamente `getMatches(objetoId)` direcionado ao `MatchController`, sem qualquer interação adicional do usuário. O `MatchService` obtém todos os detalhes do objeto recém-criado e, para cada detalhe cadastrado, consulta o `BuscaController` buscando objetos achados com atributos correspondentes.

O algoritmo de match opera em dois loops aninhados:
- **Loop externo:** itera sobre cada detalhe (atributo) do objeto perdido
- **Loop interno:** para cada atributo, varre todos os objetos achados cadastrados, aplicando `verifyFilter()` e consultando `getDetail()` para determinar o `matchStatus` por atributo

Após consolidar os candidatos, o `MatchService` executa `calcularSimilaridades()` para rankear os resultados por grau de correspondência e persiste os possíveis matches via `CorrespondenciaRepo`.

**3. Apresentação do resultado**

O resultado retorna em cascata até a Interface. O bloco `alt` determina a tela exibida:
- **`[Encontrou Matches]`** → exibe grid de itens correspondentes
- **`[Lista Vazia]`** → exibe a opção "Registrar alerta" para notificação futura

### Destaques de Design

> **Auto-match síncrono ao cadastro:** a decisão de disparar o processo de correspondência imediatamente após o registro — sem ação do usuário — garante que o dono já veja candidatos na mesma sessão, reduzindo a fricção e aumentando a taxa de recuperação.

> **Dois loops aninhados controlados:** a separação entre o loop de atributos e o loop de objetos cadastrados permite que o algoritmo de similaridade seja granular por característica, viabilizando scores ponderados no futuro.

> **`CorrespondenciaRepo` dedicado:** a persistência dos matches em repositório próprio (separado de `OcorrenciaRepository`) é uma escolha arquitetural que isola o modelo de correspondência e facilita a evolução independente do algoritmo de match.

---

## Diagrama 2 — Cadastrar Objeto Encontrado

![Diagrama 2 — Cadastrar Objeto Encontrado](./02-cadastrar-objeto-encontrado.svg)

### Descrição

Fluxo executado pelo **Finder** (pessoa que encontrou o objeto) ao registrar um achado na plataforma. Além de persistir o objeto, o fluxo já direciona o item a um **Ponto de Guarda** disponível com base na localização em tempo real.

### Participantes

`Finder` · `Interface Mobile` · `OcorrenciaController` · `OcorrenciaService` · `ObjetoRepository` · `OcorrenciaRepository` · `CatalogoService` · `CustodiaController` · `PontoGuardaService`

### Fluxo Principal

**1. Cadastro do achado**

O Finder preenche as características do objeto encontrado. O `OcorrenciaController` delega ao `OcorrenciaService`, que cria as entidades `Objeto` (type: `achado`) e `Ocorrência`, persiste ambas e as vincula. O `CatalogoService` tem seus caches atualizados logo em seguida.

**2. Atribuição automática ao Ponto de Guarda**

Imediatamente após o registro, o sistema aciona `buscarPontoDeGuarda(localizacaoTempoReal[])` no `CustodiaController`, que delega ao `PontoGuardaService`. Este retorna o ponto disponível mais próximo baseado na localização atual do Finder. O status do objeto é então alterado para `AGUARDANDO_ENTREGA` via `CatalogoService → ObjetoRepository`, e a confirmação percorre a cadeia de volta até a Interface, que exibe uma mensagem de sucesso com as instruções de entrega.

### Destaques de Design

> **Localização em tempo real como critério de roteamento:** o uso de `localizacaoTempoReal[]` como parâmetro de busca do ponto de guarda elimina a necessidade de o Finder escolher manualmente onde entregar o objeto, tornando o processo mais fluido e reduzindo erros de endereço.

> **Status `AGUARDANDO_ENTREGA` como estado intermediário explícito:** a máquina de estados do objeto tem um estado dedicado para o período entre o cadastro do achado e a entrega física ao ponto de guarda, o que permite rastreamento preciso e notificações relevantes para o Dono.

> **Simetria com o fluxo de perda:** a estrutura de criar `Objeto + Ocorrência` e atualizar caches é idêntica ao fluxo de reportar perda, evidenciando um padrão unificado de cadastro independente do tipo — uma decisão que facilita manutenção e extensibilidade.

---

## Diagrama 3 — Registrar Custódia

![Diagrama 3 — Registrar Custódia](./03-registrar-custodia.svg)

### Descrição

Fluxo executado pelo operador do **Ponto de Achados e Perdidos** ao confirmar o recebimento físico do objeto. Representa a transferência de responsabilidade do Finder para a custódia formal do sistema.

### Participantes

`Achados e Perdidos` · `Interface Mobile` · `BuscaController` · `OcorrenciaController` · `CustodiaController` · `CatalogoService` · `ObjetoRepository` · `OcorrenciaService` · `OcorrenciaRepository`

### Fluxo Principal

**1. Busca e seleção do objeto**

O operador utiliza a barra de pesquisa com filtros para localizar o objeto a ser recebido. O `BuscaController` aciona `getAllAchadosFiltered()` no `CatalogoService`, que itera sobre todos os objetos do tipo `achado` no `ObjetoRepository`, aplicando `verifyFilter()` para cada um. A lista filtrada retorna até a Interface, que exibe os achados correspondentes.

Ao selecionar o objeto, `buscarObjeto(objetoId)` busca os detalhes completos via `CatalogoService → ObjetoRepository`, e a tela de detalhes é exibida.

**2. Confirmação da entrega**

O operador seleciona "Confirmar Entrega" e preenche o formulário com os detalhes da custódia. O fluxo aciona `setCustodiaDetalhes(ocorrenciaId, detalhes[])` via `OcorrenciaController → OcorrenciaService → OcorrenciaRepository`, persistindo os dados da custódia.

**3. Registro formal e atualização de status**

Com os detalhes salvos, `registrarCustodia(pontoDeGuardaId, objetoId, ocorrenciaId)` é chamado no `CustodiaController`, que altera o status do objeto para `EM_CUSTODIA` via `CatalogoService → ObjetoRepository`. A confirmação retorna em cascata até a Interface.

### Destaques de Design

> **Separação entre `setCustodiaDetalhes` e `registrarCustodia`:** o fluxo persiste os detalhes da custódia em dois passos — primeiro salva as informações textuais/documentais, depois executa o registro formal com alteração de status. Isso permite que uma falha na segunda etapa não comprometa os dados já registrados.

> **`OcorrenciaService` como orquestrador de custódia:** a decisão de passar a lógica de detalhes pelo `OcorrenciaService` (e não diretamente pelo `CustodiaController`) reforça que a custódia é parte da ocorrência, mantendo coesão do domínio.

> **Estado `EM_CUSTODIA` explícito na máquina de estados:** junto com `AGUARDANDO_ENTREGA`, o estado `EM_CUSTODIA` compõe uma trilha de rastreabilidade clara do ciclo físico do objeto, fundamental para auditorias e disputas de titularidade.

---

## Diagrama 4 — Comprovar Titularidade

![Diagrama 4 — Comprovar Titularidade](./04-comprovar-titularidade.svg)

### Descrição

O fluxo mais complexo do sistema. O **Dono** busca o objeto no catálogo, identifica o item como seu e precisa comprovar a titularidade respondendo a um quiz gerado a partir dos **detalhes sensíveis** cadastrados pelo Finder — informações que apenas o verdadeiro dono conheceria.

### Participantes

`Dono` · `Interface Mobile` · `BuscaController` · `CatalogoService` · `ObjetoRepository` · `TitularidadeController` · `TitularidadeService` · `ComprovacaoPorQuiz` · `TokenService` · `TokenRepository`

### Fluxo Principal

**1. Busca e visualização do objeto**

Idêntico ao início do fluxo de Registrar Custódia: o Dono pesquisa com filtros, o `CatalogoService` itera e filtra os achados, e ao selecionar um item, `getDetalhes(objetoId)` recupera as informações públicas do objeto para exibição.

**2. Iniciando a comprovação**

O Dono seleciona "O item é meu". A Interface aciona `listarTiposComprovacao()` no `TitularidadeController`, que consulta o `TitularidadeService` para retornar os métodos disponíveis (`metodosDisponiveis[]`). O Dono escolhe "Completar Quiz".

**3. Geração do questionário**

`gerarQuiz(objetoId)` → `TitularidadeController` → `TitularidadeService` → `ComprovacaoPorQuiz`. O módulo `ComprovacaoPorQuiz` busca os `detalhesSensiveis` do objeto diretamente no `ObjetoRepository` (campo separado dos detalhes públicos), executa `gerarPerguntas()` internamente e retorna o `questionario[]` em cascata até a Interface.

**4. Resposta e verificação**

O Dono preenche o questionário. `responderQuiz(respostas[])` aciona novamente o `TitularidadeService → ComprovacaoPorQuiz`, que busca os `detalhesSensiveis` uma segunda vez e executa `compararRespostas()` internamente. O resultado percorre a cadeia de retorno.

**5. Caso resultado positivo — geração do token de retirada**

Se aprovado, o fluxo entra no bloco `[Caso resultado positivo]`:
- `TitularidadeController` aciona `TokenService.gerarToken()`
- O token (senha) é persistido no `TokenRepository`
- O status do objeto é alterado para `RESERVADO` via `CatalogoService → ObjetoRepository`
- A Interface exibe a aprovação junto com a senha de retirada

### Destaques de Design

> **`detalhesSensiveis` como campo separado dos detalhes públicos:** a arquitetura distingue explicitamente entre as informações visíveis a qualquer usuário e as informações usadas para comprovação. Isso garante que o quiz não possa ser "enganado" por dados que o próprio catálogo expõe.

> **`ComprovacaoPorQuiz` como módulo isolado:** a comprovação por quiz é encapsulada em seu próprio componente, desacoplado do `TitularidadeService`. Isso deixa aberta a extensão para outros métodos de comprovação (ex: `ComprovacaoPorFoto`, `ComprovacaoPorNFe`) sem modificar o fluxo principal.

> **Token como mecanismo de retirada:** o token/senha gerado após a aprovação funciona como um "voucher físico" para a retirada no ponto de guarda. Isso desacopla a comprovação digital da entrega física, permitindo que ocorram em momentos diferentes.

> **Status `RESERVADO` antes de `EM_CUSTODIA`:** o objeto aprovado entra em estado `RESERVADO`, sinalizando que já tem um dono confirmado mas ainda aguarda a retirada — uma distinção importante para a operação dos pontos de guarda.

---

## Notas Gerais de Arquitetura

**Máquina de estados do objeto**

Os diagramas revelam implicitamente a seguinte progressão de estados de um `Objeto`:

```
(criado) → AGUARDANDO_ENTREGA → EM_CUSTODIA → RESERVADO → (retirado)
```

**Padrão de criação de entidades**

Em todos os fluxos de cadastro, o sistema sempre cria `Objeto` antes de `Ocorrência` e os vincula em seguida com `setObject()`. Esse padrão consistente facilita rollback em caso de falha parcial.

**Caches como cidadãos de primeira classe**

A chamada `atualizarCaches()` no `CatalogoService` aparece em todo fluxo de escrita, evidenciando que o sistema tem uma camada de cache ativa para consultas de catálogo — uma decisão que explica a performance das buscas com filtros.

**Separação de leitura vs. escrita**

Controllers de busca (`BuscaController`) são distintos dos controllers de operação (`OcorrenciaController`, `CustodiaController`, `TitularidadeController`), um indicativo de separação de responsabilidades próxima ao padrão CQRS.






<svg width="100%" height="auto" viewBox="0 0 1550 2150" xmlns="http://www.w3.org/2000/svg">
    <defs>
        <marker id="arrowhead" markerWidth="10" markerHeight="7" refX="10" refY="3.5" orient="auto">
            <polygon points="0 0, 10 3.5, 0 7" fill="#333" />
        </marker>
        <style>
            .lifeline { stroke: #ccc; stroke-dasharray: 4; }
            .arrow { stroke: #333; fill: none; stroke-width: 1.2; marker-end: url(#arrowhead); }
            .arrow-dashed { stroke: #333; fill: none; stroke-width: 1; stroke-dasharray: 3; marker-end: url(#arrowhead); }
            .actor-text { font-family: Arial; font-size: 12px; font-weight: bold; text-anchor: middle; }
            .box-text { font-family: Arial; font-size: 11px; font-weight: bold; text-anchor: middle; }
            .label-text { font-family: Arial; font-size: 10px; }
            .box-rect { stroke-width: 1.5; rx: 3; ry: 3; }
            .group-box { fill: none; stroke: #333; stroke-width: 1; stroke-dasharray: 4; }
        </style>
    </defs>
    <line x1="60" y1="100" x2="60" y2="2100" class="lifeline"/><line x1="220" y1="100" x2="220" y2="2100" class="lifeline"/><line x1="380" y1="100" x2="380" y2="2100" class="lifeline"/><line x1="540" y1="100" x2="540" y2="2100" class="lifeline"/><line x1="700" y1="100" x2="700" y2="2100" class="lifeline"/><line x1="860" y1="100" x2="860" y2="2100" class="lifeline"/><line x1="1020" y1="100" x2="1020" y2="2100" class="lifeline"/><line x1="1180" y1="100" x2="1180" y2="2100" class="lifeline"/><line x1="1340" y1="100" x2="1340" y2="2100" class="lifeline"/><line x1="1480" y1="100" x2="1480" y2="2100" class="lifeline"/>
    <g transform="translate(60,80)"><circle cx="0" cy="0" r="8" fill="none" stroke="black"/><line x1="0" y1="8" x2="0" y2="25" stroke="black"/><line x1="-10" y1="15" x2="10" y2="15" stroke="black"/><line x1="0" y1="25" x2="-8" y2="40" stroke="black"/><line x1="0" y1="25" x2="8" y2="40" stroke="black"/><text x="0" y="55" class="actor-text">Dono</text></g>
    <g transform="translate(220,110)"><rect x="-60" y="0" width="120" height="30" fill="#E1F5FE" stroke="#00AEEF" class="box-rect"/><text y="19" class="box-text" fill="#00AEEF">Interface Mobile</text></g>
    <g transform="translate(380,110)"><rect x="-60" y="0" width="120" height="30" fill="#F3E5F5" stroke="#A64D79" class="box-rect"/><text y="19" class="box-text" fill="#A64D79">BuscaController</text></g>
    <g transform="translate(540,110)"><rect x="-60" y="0" width="120" height="30" fill="#E1F5FE" stroke="#00AEEF" class="box-rect"/><text y="19" class="box-text" fill="#00AEEF">CatalogoService</text></g>
    <g transform="translate(700,110)"><rect x="-60" y="0" width="120" height="30" fill="#FFE0E0" stroke="#FF5252" class="box-rect"/><text y="19" class="box-text" fill="#FF5252">ObjetoRepository</text></g>
    <g transform="translate(860,110)"><rect x="-75" y="0" width="150" height="30" fill="#F3E5F5" stroke="#A64D79" class="box-rect"/><text y="19" class="box-text" fill="#A64D79">TitularidadeController</text></g>
    <g transform="translate(1020,110)"><rect x="-70" y="0" width="140" height="30" fill="#E8F5E9" stroke="#6AA84F" class="box-rect"/><text y="19" class="box-text" fill="#6AA84F">TitularidadeService</text></g>
    <g transform="translate(1180,110)"><rect x="-75" y="0" width="150" height="30" fill="#FFF3E0" stroke="#FF8C00" class="box-rect"/><text y="19" class="box-text" fill="#FF8C00">ComprovacaoPorQuiz</text></g>
    <g transform="translate(1340,110)"><rect x="-55" y="0" width="110" height="30" fill="#F5F5F5" stroke="#9E9E9E" class="box-rect"/><text y="19" class="box-text" fill="#9E9E9E">TokenService</text></g>
    <g transform="translate(1480,110)"><rect x="-55" y="0" width="110" height="30" fill="#FFE0E0" stroke="#FF5252" class="box-rect"/><text y="19" class="box-text" fill="#FF5252">TokenRepository</text></g>
    <path d="M 60 190 L 220 190" class="arrow"/><text x="140" y="185" class="label-text" text-anchor="middle">Seleciona barra de pesquisa</text>
    <path d="M 220 220 L 60 220" class="arrow-dashed"/><text x="140" y="215" class="label-text" text-anchor="middle">Exibe campo e filtros</text>
    <path d="M 60 250 L 220 250" class="arrow"/><text x="140" y="245" class="label-text" text-anchor="middle">Insere chaves de busca</text>
    <path d="M 220 280 L 380 280" class="arrow"/><text x="300" y="275" class="label-text" text-anchor="middle">listarObjetos(filtros[])</text>
    <path d="M 380 310 L 540 310" class="arrow"/><text x="460" y="305" class="label-text" text-anchor="middle">getAllAchadosFiltered(filtros[])</text>
    <rect x="440" y="330" width="360" height="150" class="group-box" stroke="#666"/>
    <text x="445" y="345" font-weight="bold" font-size="10">loop [cada objeto cadastrado]</text>
    <path d="M 540 370 L 700 370" class="arrow"/><text x="620" y="365" class="label-text" text-anchor="middle">getByType(type: achado)</text>
    <path d="M 700 400 L 540 400" class="arrow-dashed"/><text x="620" y="395" class="label-text" text-anchor="middle">ObjetoAchado</text>
    <path d="M 540 430 L 570 430 L 570 460 L 540 460" class="arrow"/><text x="580" y="450" class="label-text">verifyFilter(ObjetoAchado, filtros[])</text>
    <path d="M 540 510 L 380 510" class="arrow-dashed"/><text x="460" y="505" class="label-text" text-anchor="middle">result[]</text>
    <path d="M 380 540 L 220 540" class="arrow-dashed"/><text x="300" y="535" class="label-text" text-anchor="middle">listaFiltrada[]</text>
    <path d="M 220 570 L 60 570" class="arrow-dashed"/><text x="140" y="565" class="label-text" text-anchor="middle">Exibe achados correspondentes</text>
    <path d="M 60 620 L 220 620" class="arrow"/><text x="140" y="615" class="label-text" text-anchor="middle">Seleciona Objeto</text>
    <path d="M 220 650 L 380 650" class="arrow"/><text x="300" y="645" class="label-text" text-anchor="middle">buscarObjeto(objetoId)</text>
    <path d="M 380 680 L 540 680" class="arrow"/><text x="460" y="675" class="label-text" text-anchor="middle">getDetalhes(objetoId)</text>
    <path d="M 540 710 L 700 710" class="arrow"/><text x="620" y="705" class="label-text" text-anchor="middle">getById(objetoId)</text>
    <path d="M 700 740 L 540 740" class="arrow-dashed"/><text x="620" y="735" class="label-text" text-anchor="middle">ObjetoAchado.detalhes[]</text>
    <path d="M 540 770 L 380 770" class="arrow-dashed"/><text x="460" y="765" class="label-text" text-anchor="middle">detalhesAchado[]</text>
    <path d="M 380 785 L 220 785" class="arrow-dashed"/><text x="300" y="780" class="label-text" text-anchor="middle">detalhesAchado[]</text>
    <path d="M 220 800 L 60 800" class="arrow-dashed"/><text x="140" y="795" class="label-text" text-anchor="middle">Exibir detalhes</text>
    <path d="M 60 850 L 220 850" class="arrow"/><text x="140" y="845" class="label-text" text-anchor="middle">Seleciona "O item é meu"</text>
    <path d="M 220 880 L 860 880" class="arrow"/><text x="540" y="875" class="label-text" text-anchor="middle">listarTiposComprovacao()</text>
    <path d="M 860 910 L 1020 910" class="arrow"/><text x="940" y="905" class="label-text" text-anchor="middle">listarMetodosComprovar()</text>
    <path d="M 1020 940 L 860 940" class="arrow-dashed"/><text x="940" y="935" class="label-text" text-anchor="middle">metodosDisponiveis[]</text>
    <path d="M 860 970 L 220 970" class="arrow-dashed"/><text x="540" y="955" class="label-text" text-anchor="middle">metodosDisponiveis[]</text>
    <path d="M 60 1020 L 220 1020" class="arrow"/><text x="140" y="1015" class="label-text" text-anchor="middle">Seleciona "Completar Quiz"</text>
    <path d="M 220 1050 L 860 1050" class="arrow"/><text x="540" y="1045" class="label-text" text-anchor="middle">gerarQuiz(objetoId)</text>
    <path d="M 860 1080 L 1020 1080" class="arrow"/><text x="940" y="1075" class="label-text" text-anchor="middle">gerarComprovacaoQuiz(objetoId)</text>
    <path d="M 1020 1110 L 1180 1110" class="arrow"/><text x="1100" y="1105" class="label-text" text-anchor="middle">gerarQuestionario(objetoId)</text>
    <path d="M 1180 1140 L 540 1140" class="arrow"/><text x="860" y="1135" class="label-text" text-anchor="middle">getDetalhesSensiveis(objetoId)</text>
    <path d="M 540 1170 L 700 1170" class="arrow"/><text x="620" y="1165" class="label-text" text-anchor="middle">getById(objetoId)</text>
    <path d="M 700 1200 L 540 1200" class="arrow-dashed"/><text x="620" y="1195" class="label-text" text-anchor="middle">ObjetoAchado.detalhesSensiveis[]</text>
    <path d="M 540 1230 L 1180 1230" class="arrow-dashed"/><text x="860" y="1225" class="label-text" text-anchor="middle">detalhesSensiveisAchado[]</text>
    <path d="M 1180 1260 L 1210 1260 L 1210 1290 L 1180 1290" class="arrow"/><text x="1220" y="1280" class="label-text">gerarPerguntas()</text>
    <path d="M 1180 1315 L 1020 1315" class="arrow-dashed"/><text x="1100" y="1310" class="label-text" text-anchor="middle">questionario[]</text>
    <path d="M 1020 1335 L 860 1335" class="arrow-dashed"/><text x="940" y="1330" class="label-text" text-anchor="middle">questionario[]</text>
    <path d="M 860 1355 L 220 1355" class="arrow-dashed"/><text x="540" y="1350" class="label-text" text-anchor="middle">questionario[]</text>
    <path d="M 60 1380 L 220 1380" class="arrow"/><text x="140" y="1375" class="label-text" text-anchor="middle">Preenche Questionário</text>
    <path d="M 220 1410 L 860 1410" class="arrow"/><text x="540" y="1405" class="label-text" text-anchor="middle">responderQuiz(respostas[])</text>
    <path d="M 860 1440 L 1020 1440" class="arrow"/><text x="940" y="1435" class="label-text" text-anchor="middle">comprovar(respostas[])</text>
    <path d="M 1020 1470 L 540 1470" class="arrow"/><text x="780" y="1465" class="label-text" text-anchor="middle">getDetalhesSensiveis(objetoId)</text>
    <path d="M 540 1500 L 1180 1500" class="arrow-dashed"/><text x="860" y="1495" class="label-text" text-anchor="middle">detalhesSensiveisAchado[]</text>
    <path d="M 1180 1530 L 1210 1530 L 1210 1560 L 1180 1560" class="arrow"/><text x="1220" y="1550" class="label-text">compararRespostas()</text>
    <path d="M 1180 1590 L 1020 1590" class="arrow-dashed"/><text x="1100" y="1585" class="label-text" text-anchor="middle">resultado</text>
    <path d="M 1020 1610 L 860 1610" class="arrow-dashed"/><text x="940" y="1605" class="label-text" text-anchor="middle">resultado</text>
    <path d="M 860 1630 L 220 1630" class="arrow-dashed"/><text x="540" y="1625" class="label-text" text-anchor="middle">resultado</text>
    <rect x="40" y="1640" width="1490" height="420" class="group-box" stroke="#333"/>
    <text x="50" y="1660" font-weight="bold" fill="#000">[Caso resultado positivo]</text>
    <path d="M 220 1690 L 860 1690" class="arrow"/><text x="540" y="1685" class="label-text" text-anchor="middle">gerarToken()</text>
    <path d="M 860 1720 L 1340 1720" class="arrow"/><text x="1100" y="1715" class="label-text" text-anchor="middle">gerarToken()</text>
    <path d="M 1340 1750 L 1480 1750" class="arrow"/><text x="1410" y="1745" class="label-text" text-anchor="middle">salvar(senha)</text>
    <path d="M 1480 1780 L 1340 1780" class="arrow-dashed"/><text x="1410" y="1775" class="label-text" text-anchor="middle">Senha salva!</text>
    <path d="M 1340 1810 L 860 1810" class="arrow-dashed"/><text x="1100" y="1805" class="label-text" text-anchor="middle">senha</text>
    <path d="M 860 1850 L 540 1850" class="arrow"/><text x="700" y="1845" class="label-text" text-anchor="middle">setStatus(objetoId, RESERVADO)</text>
    <path d="M 540 1880 L 700 1880" class="arrow"/><text x="620" y="1875" class="label-text" text-anchor="middle">setStatus(objetoId, RESERVADO)</text>
    <path d="M 700 1910 L 540 1910" class="arrow-dashed"/><text x="620" y="1905" class="label-text" text-anchor="middle">Status alterado</text>
    <path d="M 540 1950 L 860 1950" class="arrow-dashed"/><text x="700" y="1945" class="label-text" text-anchor="middle">Sucesso</text>
    <path d="M 860 1990 L 220 1990" class="arrow-dashed"/><text x="540" y="1985" class="label-text" text-anchor="middle">senha</text>
    <path d="M 220 2040 L 60 2040" class="arrow-dashed"/><text x="140" y="2035" class="label-text" text-anchor="middle">Exibe aprovação e senha</text>
</svg>





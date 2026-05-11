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

<img alt="01-reportar-objeto-perdido" src="https://github.com/user-attachments/assets/6d855ac0-6fa3-43e2-a29d-3180cd4f67eb" />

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

<img alt="02-cadastrar-objeto-encontrado" src="https://github.com/user-attachments/assets/89c1a091-2ff8-494f-b8f6-c722773b0987" />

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

<img alt="03-registrar-custodia" src="https://github.com/user-attachments/assets/f3f9bde2-97cf-408b-8197-d7b82a936f1c" />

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

<img alt="04-comprovar-titularidade" src="https://github.com/user-attachments/assets/5f74b697-6fdd-4909-8d79-367bab9ee217" />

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


![Match de Objetos](https://render.githubusercontent.com/render/svg?render=true&data=PHN2ZyB3aWR0aD0iODAwIiBoZWlnaHQ9ImF1dG8iIHZpZXdCb3g9IjAgMCAxNTUwIDIxNTAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGRlZnM+PG1hcmtlciBpZD0iYSIgbWFya2VyV2lkdGg9IjEwIiBtYXJrZXJIZWlnaHQ9IjciIGV4dGVuZD0iYXV0byIgcmVmWD0iMTAiIHJlZlk9IjMuNSIgb3JpZW50PSJhdXRvIj48cG9seWdvbiBwb2ludHM9IjAgMCwxMCAzLjUsMCA3IiBmaWxsPSIjMzMzIi8+PC9tYXJrZXI+PHN0eWxlPi5sIHtzdHJva2U6I2NjYztzdHJva2UtZGFzaGFycmF5OjR9LmEge3N0cm9rZTojMzMzO2ZpbGw6bm9uZTttYXJrZXItZW5kOnVybCgjYSl9LnQge2ZvbnQtZmFtaWx5OkFyaWFsO2ZvbnQtc2l6ZToxMnB4O2ZvbnQtd2VpZ2h0OmJvbGQ7dGV4dC1hbmNob3I6bWlkZGxlfTwvc3R5bGU+PC9kZWZzPjwhLS0gQ29udGV1ZG8gc2ltcGxpZmljYWRvIC0tPjwvc3ZnPg==)


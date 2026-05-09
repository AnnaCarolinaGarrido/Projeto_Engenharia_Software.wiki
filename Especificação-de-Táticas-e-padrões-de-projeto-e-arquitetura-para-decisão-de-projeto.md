# 4 Especificação de Táticas e Padrões de Projeto e Arquitetura

## 4.1 Decisão Arquitetural

O Find-Me adota uma **Arquitetura em Camadas baseada em MVC server-side com camada de Services**, organizada como **monólito modular pensada para evolução horizontal**. A escolha foi orientada por três fatores: o escopo, o ciclo de vida do projeto e a necessidade de atender requisitos não funcionais críticos de forma simples.

## 4.2 Estrutura em Camadas

O sistema é organizado em quatro camadas principais, com fluxo de dependência unidirecional, ou seja camadas superiores conhecem as inferiores, nunca o contrário:

- **Controller**: recebe requisições HTTP, valida entrada, delega para services e retorna respostas. 
- **Service**: concentra regras de negócio e orquestração. São classes injetáveis e reutilizáveis entre múltiplos controllers. Inclui o `MatchService` (já presente no diagrama) e os demais services derivados das operações do diagrama: `OcorrenciaService`, `TitularidadeService`, `NotificacaoService`, `CustodiaService`, `TokenService` e `AuthService`.
- **Repository**: abstrai persistência e consultas ao banco, dando acesso às entidades `Usuario`, `Ocorrencia`, `Correspondencia`, `ComprovadorDeTitularidade` e `Notificacao`.
- **Model**: entidades de domínio, value objects e enums. Inclui `Usuario` (abstrata), `UsuarioPadrão`, `PontoDeGuarda`, `Ocorrencia`, `Objeto`, `Correspondencia`, `Notificacao`, `ComprovadorDeTitularidade`, além dos enums `StatusBusca`, `OcorrenciaType` e `TipoNotificacao`.

A camada de Services é o coração da arquitetura: cada service é uma classe gerenciada pelo ❗️container de injeção de dependências❗️ reutilizada em todos os controllers que dela dependem. Isso garante que ajustes em qualquer regra de negócio (por exemplo, alterar o TTL do token de retirada de 72h para 48h) se propaguem automaticamente a todos os controllers que utilizam aquele service, atendendo ao princípio de manutenibilidade centralizada.

## 4.3 Padrões de Projeto Adotados

- **State**: aplicado à classe `Ocorrencia` para encapsular as transições do enum `StatusBusca` (ATIVA, RECUPERADO, ENCERRADA), evitando condicionais espalhadas no método `alterarStatus()`.
- **Strategy**: aplicado ao `TitularidadeService` para representar as três formas de comprovação de titularidade: envio de detalhes, envio de foto e quiz. Assim, permitindo adicionar novos métodos de validação sem modificar o serviço principal.
- **Observer**: implementado por meio de eventos internos da aplicação, materializa as três relações tracejadas "gera notificação" do diagrama. Os eventos `MatchEncontrado`, `TokenGerado` e `CustodiaRegistrada` são publicados pelos respectivos services e consumidos por listeners do `NotificacaoService`, mantendo desacoplamento entre origem e destino.
- **Factory**: concentrado em uma `NotificacaoFactory`, encapsula a criação de objetos `Notificacao` específicos para cada `tipo de notificação (MATCH, CUSTODIA, GERACAO_TOKEN).`

## 4.4 Reuso de Services entre Controllers

A arquitetura privilegia explicitamente o reuso de services. Os principais pontos de compartilhamento são:

- `TokenService`: utilizado por AuthController, TitularidadeController e CustodiaController.
- `NotificacaoService`: utilizado por OcorrenciaController, TitularidadeController, CustodiaController e MatchController.
- `OcorrenciaService`: utilizado por OcorrenciaController e BuscaController.
- `MatchService`: utilizado por OcorrenciaController e BuscaController.

Esse compartilhamento é viabilizado por injeção de dependência via construtor, mantendo os services testáveis e permitindo trocar implementações concretas sem impacto nos controllers.
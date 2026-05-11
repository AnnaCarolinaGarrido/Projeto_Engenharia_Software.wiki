# 4 Especificação de Táticas e Padrões de Projeto e Arquitetura

## 4.1 Decisão Arquitetural

O Find-Me foi construído sobre uma **Arquitetura em Camadas baseada em MVC com uma camada de Services**, montada como um **monólito modular pronto para crescer aos poucos**. Essa escolha levou em conta três coisas: o tamanho do sistema, o tempo que temos para entregá-lo e a necessidade de atender aos requisitos não funcionais sem complicar o projeto.

### Por que essa arquitetura?

- **Cada camada tem seu papel bem definido**: dividir o sistema em quatro partes (Controllers, Services, Repository e Modelo) faz com que cada uma cuide do que é dela. Se a tela mudar, as regras de negócio não são afetadas. Se o banco mudar, os controllers continuam iguais.

- **Mudanças ficam fáceis graças à camada de Services**: como cada service é usado por todos os controllers que precisam dele, basta corrigir uma regra em um único lugar para que a correção apareça em todo o sistema. Isso evita código repetido e diminui a chance de partes do sistema se contradizerem.

- **Mudanças previsíveis ficam isoladas pelos padrões de projeto**: o Strategy lida com as diferentes formas de comprovar titularidade, e o Factory cuida da criação das notificações. Quando surgir uma nova forma de comprovação ou um novo tipo de notificação, é só adicionar — sem mexer no que já funciona.

## 4.2 Estrutura em Camadas

O sistema está dividido em quatro camadas, e a regra é simples: as camadas de cima conhecem as de baixo, mas nunca o contrário.

- **Camada de Controladores**: recebe as requisições, confere se os dados estão certos e passa o trabalho para os services.
- **Camada de Serviços**: é onde moram as regras de negócio. Cada service pode ser usado por vários controllers.
- **Camada de Repository**: cuida da conversa com o banco de dados, escondendo os detalhes da persistência.
- **Camada de Modelo (Domínio)**: guarda as entidades do sistema, que já foram apresentadas anteriormente.

## 4.3 Padrões de Projeto

### 4.3.1 Strategy

**Aplicado em:** `TitularidadeService`

Quando alguém precisa provar que um objeto é seu, há três caminhos: enviar uma foto, enviar detalhes ou responder a um quiz. Para não amarrar o `TitularidadeService` a essas três formas, usamos o padrão Strategy: criamos a interface `ComprovacaoStrategy` com o método `comprovar()`, e três classes implementam essa interface — `ComprovacaoPorFoto`, `ComprovacaoPorDetalhes` e `ComprovacaoPorQuiz`.

**Problema resolvido:** assim, evitamos um monte de `if tipo == foto / detalhes / quiz` dentro do service, que só iria crescer se aparecesse uma nova forma de comprovação no futuro.

### 4.3.2 Factory

**Aplicado em:** `NotificacaoFactory`, usada pelo `NotificacaoService`.

A factory tem o método `criarNotificacao(NotificationType)` e é a responsável por montar os objetos `Notificacao` de cada tipo do enum `TipoNotificacao` (`MATCH`, `CUSTODIA`, `GERACAO_TOKEN`).

**Problema resolvido:** sem ela, a lógica de montar a notificação (cabeçalho, mensagem, formato) ficaria espalhada em todos os lugares que disparam notificações.

**Benefício:** quando precisarmos de um novo tipo de notificação, é só adicionar em um único lugar.

## 4.4 Táticas para Atributos de Qualidade

### Segurança

- **Hash de senha**: o atributo `senhaHash` em `Usuario` mostra que a senha nunca é guardada como texto puro. O `AuthService` trata isso internamente pelo `getHashSenha()`.
- **Autenticação por token**: o `TokenService` cria, valida (`validarToken`) e expira tokens em até 72 horas, conforme pede o RNF03.
- **Máscara nas imagens**: o `OcorreciaService` aplica um filtro de contorno antes de mostrar a foto publicamente, exibindo só a silhueta do objeto.

### Escalabilidade

- **Monólito modular com fronteiras claras entre services**: se um dia o sistema precisar escalar, qualquer service pode ser separado em um componente próprio sem precisar reescrever o domínio.
- **Repository como porta única para o banco**: trocar o banco ou adicionar cache fica restrito a um único lugar.

### Privacidade (RNF08, RNF11, RNF12 — LGPD)

- **Máscara nas imagens**: o `OcorreciaService` aplica um filtro de contorno antes da publicação pública, mostrando apenas a silhueta do objeto.

### Manutenibilidade

- **Services injetáveis e reutilizáveis**: quando uma regra de negócio muda, o impacto fica contido no service correspondente.
- **Strategy e Factory** mantêm os pontos do sistema que podem variar isolados do resto.
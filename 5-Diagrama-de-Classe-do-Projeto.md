
<img width="1400" height="713" alt="Novo  Projeto de Eng  Software - Diagrama de Classe de Projeto" src="https://github.com/user-attachments/assets/91db60fb-3bc3-48b1-b4c2-07d84ac4ad85" />

# 5 Especificação dos Métodos do Diagrama de Classes de Projeto

## 5.1 Camada de Controladores

### 5.1.1 AuthController

**cadastrar(user: UsuarioPadrão)**
Recebe os dados de uma pessoa querendo criar conta e passa pro AuthService cuidar disso. Antes de tudo, dá uma olhada se o email tá no formato certo e se os campos obrigatórios foram preenchidos.

**login(email: str, senha: str)**
Verifica se o email e senha batem com algum usuário cadastrado. Se bater, pede pro TokenService um token de sessão pra pessoa começar a usar o sistema.

**logout()**
Encerra a sessão da pessoa, invalidando o token que ela tava usando.

### 5.1.2 OcorreciaController

**cadastrarPerdido(Ocorrencia)**
Registra que alguém perdeu um item. Depois de salvar, o sistema já procura automaticamente se tem algum item achado parecido (um possível match).

**cadastrarAchado(Ocorrencia)**
Registra que alguém achou um item. Igual ao de cima, mas no sentido contrário: já procura se algum item perdido bate com o achado.

**alterarStatus(OcorrenciaType)**
Muda o status de uma ocorrência (ATIVA, RECUPERADO ou ENCERRADA). Existem regras que controlam quais mudanças são permitidas (por exemplo, uma ocorrência encerrada não volta a ser ativa).

### 5.1.3 BuscaController

**listarOcorrencias()**
Mostra todas as ocorrências ativas, com paginação pra não carregar tudo de uma vez. É o que aparece nas telas de "itens perdidos" e "itens achados".

**filtrarOcorrencia(filtros: [str])**
Aplica filtros na listagem (por tipo, cor, lugar, data, palavra-chave). Quanto mais filtros a pessoa marca, mais específica fica a busca.

**listarMatches()**
Mostra os matches (correspondências) que o usuário tem, ordenados pelos mais prováveis de serem o item dele.

**filtrarMatches(filtros: [str])**
Filtra a lista de matches (por status, data, etc.).

### 5.1.4 TitularidadeController

**enviarFoto(foto)**
Recebe uma foto enviada pela pessoa pra provar que o item é dela. Passa pro TitularidadeService comparar com a foto original.

**responderQuiz(respostas: [str])**
Recebe as respostas do quiz que a pessoa fez. O quiz é montado a partir dos detalhes que o dono original registrou, então só quem realmente perdeu o item consegue responder direito.

**enviarDetalhes(detalhes: [str])**
Recebe descrições escritas do item ("era azul, tinha um adesivo no canto, faltava um botão"). O sistema compara com o que o dono cadastrou.

**gerarToken()**
Depois que a pessoa prova que o item é dela, gera um código único que ela vai usar pra retirar o objeto no ponto de guarda.

**getUserTokens(id: int)**
Mostra pra pessoa quais tokens ela tem ativos no momento, ou seja, quais retiradas estão pendentes.

### 5.1.5 CustodiaController

**registrarCustodia(PontoDeGuarda)**
Marca que um item foi entregue no ponto de guarda. A partir daí, ele tá "guardado" e esperando o dono buscar.

**validarToken(token: Token, userID: int)**
Quando a pessoa chega no ponto de guarda pra retirar o item, esse método confere se o token dela é válido, se não expirou e se é mesmo dela.

**notificarCustodia(ocorrencialD: int)**
Avisa o dono do item que ele já está disponível pra retirada no ponto de guarda.

**finalizarOcorrencia(tokenID: int)**
Depois que a pessoa retira o objeto, fecha a ocorrência (marca como RECUPERADO ou ENCERRADA) e invalida o token que foi usado.

### 5.1.6 MatchController

**getMatches()**
Retorna todos os matches do usuário, sejam eles confirmados, pendentes ou rejeitados.

**notificarNovoMatch()**
Sempre que o sistema encontra um match novo automaticamente, dispara uma notificação pra avisar o usuário.

**verificarMatch(oc1: Ocorrencia, oc2: Ocorrencia)**
Calcula a similaridade entre duas ocorrências específicas. Serve pra checar manualmente se duas coisas podem ser o mesmo item.

---

## 5.2 Camada de Serviços

### 5.2.1 AuthService

**cadastrar(user: UsuarioPadrão)**
Cria a conta de um novo usuário. Confere se o email já não tá em uso, transforma a senha em hash (pra não guardar ela legível no banco) e salva tudo.

**login(email: str, senha: str)**
Procura o usuário pelo email e compara a senha digitada com o hash salvo. Se bater, libera o login.

**getHashSenha()**
Função interna que transforma a senha em um hash usando bcrypt. É usada tanto na hora de cadastrar quanto na hora de validar login.

### 5.2.2 OcorreciaService

**cadastrar(oc: Ocorrencia)**
Salva uma ocorrência nova no banco, já marcando ela como ATIVA, registrando a data atual e disparando a busca automática por matches.

**alternarStatus(oc: Ocorrencia, status: StatusBusca)**
Muda o status da ocorrência respeitando as regras de transição (por exemplo, não dá pra reativar uma ocorrência já encerrada).

**getAll()**
Devolve todas as ocorrências do banco.

**getByID(id: int)**
Busca uma ocorrência específica pelo número de identificação.

**getByTokenID(tkID: int)**
Devolve a ocorrência ligada a um token de retirada específico. Útil na hora de validar a retirada do objeto.

**setCustodiaOcorrenciaStatus(oc: Ocorrencia, st: CustodiaStatus)**
Marca se a ocorrência está com o item já guardado (CUSTODIADO) ou ainda não (SEM_CUSTODIA).

### 5.2.3 TokenService

**gerarToken()**
Cria um código único e seguro pra retirada de objeto. O token vale por 72 horas e depois expira automaticamente.

**validarToken(token: Token, userID: int)**
Confere se o token é verdadeiro, se não expirou e se realmente pertence ao usuário que tá tentando usar.

**getUserTokens(usr: User)**
Lista todos os tokens ativos do usuário.

### 5.2.4 TitularidadeService

**comprovar(foto)**
Usa a estratégia de comparação por foto pra ver se a imagem enviada bate com a do item original.

**comprovar(respostas: [str])**
Usa a estratégia do quiz pra ver se as respostas batem com o que o dono original cadastrou.

**comprovar(detalhes: [str])**
Usa a estratégia de comparação por texto pra ver se a descrição dada combina com os detalhes do item.

### 5.2.5 MatchService

**buscarAllMatchs()**
Devolve todos os matches do sistema.

**buscarMatchPorOcorrencia(id: int)**
Devolve só os matches ligados a uma ocorrência específica, do mais provável pro menos provável.

**calcularSimilaridade()**
Função interna que faz o cálculo de quão parecidas duas ocorrências são. Considera tipo, cor, local, data, descrição e gera uma nota entre 0 e 1.

**verificarMatch(oc1: Ocorrencia, oc2: Ocorrencia)**
Calcula a similaridade entre duas ocorrências e, se ela for alta o suficiente, gera uma correspondência (match).

### 5.2.6 NotificacaoService

**gerarNotificacao(NotificationType)**
Pede pra NotificacaoFactory criar uma notificação do tipo certo (de match, de custódia, de geração de token).

**enviarNotificacao()**
Envia a notificação pro usuário (por push, email ou os dois) e guarda no histórico.

**getAllNotificacao()**
Lista todas as notificações cadastradas.

**getNotificacaoByID(id: int)**
Busca uma notificação específica pelo ID.

### 5.2.7 NotificacaoFactory

**criarNotificacao(NotificationType)**
Monta uma notificação já com o conteúdo certo dependendo do tipo. Por exemplo, uma notificação de MATCH vem com dados da correspondência, uma de CUSTODIA vem com instruções de retirada.

---

## 5.3 Camada de Repository

### 5.3.1 UsuarioRepository

**salvar(user: UsuarioPadrão)**
Salva um usuário novo ou atualiza um que já existe.

**getUserByEmail(email: str)**
Busca um usuário pelo email. Muito usado na hora do login.

**getUserByID(id: int)**
Busca um usuário pelo ID.

### 5.3.2 OcorrenciaRepository

**salvar(oc: Ocorrencia)**
Salva uma ocorrência nova ou atualiza uma existente.

**getByID(id: int)**
Busca uma ocorrência pelo ID.

**getByTokenID(tkID: int)**
Busca a ocorrência ligada a um token específico.

**getAll()**
Devolve todas as ocorrências do banco.

### 5.3.3 TokenRepository

**salvar(tk: Token)**
Salva um token novo no Redis, já com tempo de expiração configurado.

**buscarPorIDOcorrencia(ocID: int)**
Devolve os tokens ligados a uma ocorrência específica.

**buscaPorValor(value: str)**
Procura um token pelo código em si (útil pra validar na hora da retirada).

### 5.3.4 CorrespondenciaRepository

**salvar(co: Correspondencia)**
Salva uma correspondência (match) nova.

**getByOcorrencia(oc: Ocorrencia)**
Devolve todos os matches de uma ocorrência específica.

**getCorrespondencias()**
Lista todas as correspondências cadastradas.

### 5.3.5 NotificacaoRepository

**salvar()**
Salva uma notificação nova.

**getAllNotificacao()**
Lista todas as notificações do banco.

**getNotificacaoByID(id: int)**
Busca uma notificação pelo ID.

---

## 5.4 Padrão Strategy: ComprovacaoStrategy

Como existem três formas diferentes da pessoa provar que um item é dela (foto, detalhes ou quiz), a gente usa o padrão Strategy pra deixar cada forma em uma classe separada. Assim, dá pra adicionar novos tipos de comprovação no futuro sem precisar mexer no que já existe.

### 5.4.1 Interface ComprovacaoStrategy

**comprovar()**
É o método que toda estratégia de comprovação tem que implementar. Devolve verdadeiro se a comprovação foi aprovada, ou falso se foi rejeitada.

### 5.4.2 ComprovacaoPorFoto

**comprovar(foto1, foto2)**
Compara a foto enviada pela pessoa que tá querendo o item com a foto original cadastrada pelo dono. Se forem parecidas o suficiente, aprova.

**compararFotos(foto1, foto2)**
Função interna que faz a comparação de imagens em si, usando técnicas de visão computacional.

### 5.4.3 ComprovacaoPorDetalhes

**comprovar(detalhes1: [str], detalhes2: [str])**
Compara as descrições escritas pela pessoa com os detalhes que o dono cadastrou. Se baterem o suficiente, aprova.

**validarDetalhes(detalhes1: [str], detalhes2: [str])**
Função interna que faz a comparação dos textos, considerando sinônimos, variações de escrita e palavras-chave.

### 5.4.4 ComprovacaoPorQuiz

**comprovar(gabarito: [str], respostas: [str])**
Compara as respostas do quiz com o gabarito gerado a partir dos detalhes do dono. Se a pessoa acertar o suficiente, aprova.

**avaliarRespostas(gabarito: [str], respostas: [str])**
Função interna que calcula a nota do quiz, dando peso diferente pra cada pergunta dependendo da relevância.

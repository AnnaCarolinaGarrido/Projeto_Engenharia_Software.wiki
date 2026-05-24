---
👤 Personas
* **Finder**: quem encontrou o objeto perdido
* **Dono**: quem perdeu o objeto
* **Achados e Perdidos/Ponto de guarda**: Responsável por armazenar o item até a retirada

---

## 3.1 Diagrama de Casos de Uso
![Diagrama_CasodeUso](https://github.com/user-attachments/assets/245bf403-3692-4c28-9142-ccc3a794d178)

> ⚠️ **Observação**  
> O caso de uso *Completar quiz de características* é modelado como uma **extensão** de *Comprovar Titularidade*. 
> * **Não é obrigatório:** O fluxo de validação de titularidade pode ser resolvido via foto (quando for um documento por foto por exemplo) ou outros métodos.
> * **Validação Manual:** Existe a possibilidade de enviar características específicas (não listadas no cadastro) para análise direta do **Achados e Perdidos**.

## 3.2 Especificação do Cenário de Caso de Uso
📄 UC2: Cadastrar Objeto Encontrado

| Campo | Descrição |
| :--- | :--- |
| **Ator** | Finder (usuário que encontrou o objeto) |
| **Pré-condições** | Finder autenticado na plataforma <br> Objeto encontrado está sob posse do Finder |
| **Fluxo básico** | 1. [Ator] Finder acessa a funcionalidade "Cadastrar Achado" <br> 2. [Sistema] Verifica disponibilidade do serviço de cadastrar objeto perdido <br> 3. [Sistema] Exibe formulário de cadastro <br> 4. [Ator] Finder preenche os dados do objeto: tipo, descrição, cor, local onde foi encontrado, anexa uma foto e clica no botão de "Cadastrar" <br> 5. [Sistema] Verifica preenchimento de todas as informações obrigatórias e valida formatação dos campos preenchidos <br> 6. [Sistema] Envia requisição de POST no banco de dados para registro de cadastro <br> 7. [Sistema] Valida alteração no banco, aguarda mensagem de retorno de confirmação do serviço <br> 8. [Sistema] Recebe retorno de sucesso do banco de dados referente ao cadastro de objeto <br> 9. [Sistema] Altera status do objeto perdido para "CADASTRADO" <br> 10. [Sistema] Exibe mensagem de sucesso no cadastro para usuário <br> 11. [Ator] Finder clica no botão "Procurar achados e perdidos" <br> 12. [Sistema] Verifica se possui acesso a localização em tempo real do dispositivo <br> 13. [Sistema] Acessa localização atual do dispositivo do Finder <br> 14. [Sistema] Consulta achados e perdidos disponíveis na API utilizando a localização atual como parâmetro (a resposta da requisição já retorna o local mais próximo disponível) <br> 15. [Sistema] Exibe local de achados e perdidos disponível mais próximo ao usuário <br> 16. [Ator] Confirma local de achado e perdidos exibido para entrega do objeto <br> 17. [Sistema] Altera status do objeto perdido para "AGUARDANDO_ENTREGA" |
| **Fluxo alternativo 1** (Serviço Indisponível) | 3. [Sistema] Identifica indisponibilidade no serviço de cadastro de objetos perdidos (falta de resposta do servidor ou resposta negativa) <br> 4. [Sistema] Exibe mensagem de erro para o usuário, solicitando para que ele tente novamente mais tarde <br> 5. [Ator] Finder clica em "Voltar a Tela Inicial" e encerra a tentativa |
| **Fluxo alternativo 2** (Preenchimento Incorreto no formulário de cadastro) | 6. [Sistema] Identifica campo obrigatório não preenchido ou formatação incorreta de um campo preenchido <br> 7. [Sistema] Exibe feedbacks de erro para o usuário indicando o campo e o motivo de recusa <br> 8. [Ator] Finder ajusta as informações necessárias e clica novamente no botão de cadastrar <br> (Retorna para a etapa 5 do Fluxo Básico, para uma nova verificação) |
| **Fluxo alternativo 3** (Falha no cadastro junto ao banco de dados) | 8. [Sistema] Recebe retorno de falha no cadastro do banco de dados com descrição do erro ou timeout por falta de resposta <br> 9. [Sistema] Exibe mensagem de erro para o usuário, solicitando para que ele tente novamente mais tarde <br> 10. [Ator] Finder clica em "Voltar a Tela Inicial" e encerra a tentativa |
| **Fluxo alternativo 4** (Find-me não possui acesso a localização do dispositivo) | 13. [Sistema] Identifica falta de permissão para acesso de localização <br> 14. [Sistema] Exibe para usuário solicitação de acesso a localização do dispositivo em tempo real <br> 15. [Finder] Concede permissão de localização ao sistema <br> (Retorna a etapa 13 do Fluxo básico) |
| **Fluxo alternativo 5** (API de achados e perdidos próximos indisponível) | 14. [Sistema] Identifica que a API para consulta de achados e perdidos próximos está indisponível (retorno de erro ou timeout) <br> 15. [Sistema] Exibe mensagem de erro para o usuário, solicitando para que ele tente novamente mais tarde <br> 10. [Ator] Finder clica em "Voltar a Tela Inicial" e encerra a tentativa |
| **Pós-condições** | O objeto é registrado no sistema com todas as suas características <br> O objeto é publicado na plataforma para busca <br> O status do objeto será: <br> AGUARDANDO_ENTREGA, se houver ponto de guarda disponível <br> POSSE_FINDER, caso contrário |

📄 UC4: Registrar Custódia

| Campo | Descrição |
| :--- | :--- |
| **Ator** | Achados e Perdidos (responsável pelo ponto de guarda) |
| **Pré-condições** | Achados e Perdidos autenticado na plataforma como ponto de guarda <br> Objeto foi entregue fisicamente pelo Finder |
| **Fluxo básico** | 1. [Ator] Achados e Perdidos acessa a funcionalidade de busca <br> 2. [Ator] Achados e Perdidos preenche os filtros para busca, como nome do objeto ou até o id (informado pelo finder) para facilitar busca e clica no botão "Pesquisar" <br> 3. [Sistema] Exibe uma animação de loading indicando para o usuário aguardar <br> 4. [Sistema] Utiliza os filtros preenchidos para realizar a consulta no banco de dados, utilizando a requisição GET <br> 5. [Sistema] Aguarda retorno do banco de dados com a lista de objetos perdidos correspondente <br> 6. [Sistema] Exibe os itens correspondentes de acordo com o retorno para o usuário <br> 7. [Ator] Achados e Perdidos encontra o objeto recebido e o seleciona na lista exibida <br> 8. [Sistema] Realiza uma nova requisição ao banco de dados através do item selecionado para capturar os detalhes do cadastro <br> 9. [Sistema] Aguarda retorno do banco de dados com os detalhes do objeto perdido requisitado <br> 10. [Sistema] Expande o cadastro do item selecionado, exibindo informações de detalhes do objeto perdido para o usuário <br> 11. [Ator] Achados e Perdidos seleciona a opção de "Confirmar entrega" na tela de detalhes do objeto perdido <br> 12. [Sistema] Redireciona o usuário para a tela de Registrar Custódia, exibindo os campos de preenchimento relacionado as informações de custódia <br> 13. [Ator] Achados e Perdidos preenche os dados de custódia: data de entrega, foto do item, prédio, responsável e entre outras informações. Em seguida clica no botão de "Salvar" <br> 14. [Sistema] Verifica preenchimento de todas as informações obrigatórias e valida formatação dos campos preenchidos <br> 15. [Sistema] Envia requisição de POST no banco de dados para registro informações de custódia complementares ao cadastro <br> 16. [Sistema] Valida alteração no banco, aguarda mensagem de retorno de confirmação do serviço <br> 17. [Sistema] Recebe retorno de sucesso do banco de dados referente ao cadastro de objeto <br> 18. [Sistema] Altera status do objeto perdido para "EM_CUSTÓDIA" <br> 19. [Sistema] Exibe mensagem de sucesso no registro de custódia do objeto perdido |
| **Fluxo alternativo 1** (Erro na consulta do banco de dados na busca de itens) | 6. [Sistema] Recebe retorno de falha na consulta do banco de dados com descrição do erro ou timeout por falta de resposta <br> 7. [Sistema] Exibe mensagem de erro para o usuário, solicitando para que ele tente novamente mais tarde <br> 8. [Ator] Achados e Perdidos clica em "Voltar a Tela Inicial" e encerra a tentativa |
| **Fluxo alternativo 2** (Objeto não cadastrado) | 6. [Sistema] Exibe outros itens correspondentes a busca de acordo com o retorno do banco ou exibe um feedback de "Sem correspondências" <br> 7. [Ator] Achados e Perdidos não encontra o item desejado <br> 8. [Ator] Achados e Perdidos acessa a funcionalidade "Cadastrar Achado", já que o finder ainda não cadastrou objeto perdido <br> 9. [Sistema] Redireciona para percorrer por todas as etapas do caso de uso Cadastrar Objeto Encontrado <br> (Retorna para etapa 12, para confirmar informações de custódia, após cadastro do objeto) |
| **Fluxo alternativo 3** (Filtros Incorretos) | 7. [Ator] Achados e Perdidos não encontra item desejado a partir dos filtros que selecionou <br> 8. [Ator] Achados e Perdidos seleciona novamente o botão de "Filtros" localizado no canto superior direito ou seleciona a barra horizontal de pesquisa para modificar o texto, também no menu superior <br> 9. [Ator] Achados e Perdidos altera os filtros conforme necessário para realizar uma nova tentativa de busca e clica no botão "Pesquisar" <br> (Retorna para a etapa 3 do Fluxo básico) |
| **Fluxo alternativo 4** (Erro na consulta do banco de dados na busca de detalhes) | 9. [Sistema] Recebe retorno de falha na consulta do banco de dados com descrição do erro ou timeout por falta de resposta <br> 10. [Sistema] Exibe mensagem de erro para o usuário, solicitando para que ele tente novamente mais tarde <br> 11. [Ator] Achados e Perdidos clica em "Voltar a Tela Inicial" e encerra a tentativa |
| **Fluxo alternativo 5** (Preenchimento Incorreto no formulário de cadastro) | 15. [Sistema] Identifica campo obrigatório não preenchido ou formatação incorreta de um campo preenchido <br> 16. [Sistema] Exibe feedbacks de erro para o usuário indicando o campo e o motivo de recusa <br> 17. [Ator] Achados e Perdidos ajusta as informações necessárias e clica novamente no botão de cadastrar <br> (Retorna para a etapa 14 do Fluxo Básico, para uma nova verificação) |
| **Fluxo alternativo 6** (Falha no cadastro junto ao banco de dados) | 17. [Sistema] Recebe retorno de falha no cadastro do banco de dados com descrição do erro ou timeout por falta de resposta <br> 18. [Sistema] Exibe mensagem de erro para o usuário, solicitando para que ele tente novamente mais tarde <br> 19. [Ator] Achados e Perdidos clica em "Voltar a Tela Inicial" e encerra a tentativa |
| **Pós-condições** | O objeto está registrado no sistema <br> O objeto está associado a um ponto de guarda <br> As informações de armazenamento foram registradas <br> O status do objeto é EM_CUSTÓDIA |

> ⚠️ **Observação**  
> O fluxo de cadastro de objeto encontrado não faz parte do fluxo básico do caso de uso *Registrar Custódia*, sendo executado apenas no fluxo alternativo [FA1], quando o objeto ainda não possui registro prévio no sistema.

🧾 UC1 – Afiliar-se

**Eu**, como Dono/Finder de um objeto perdido, ou o próprio Achados e Perdidos  
**Preciso** realizar meu cadastro na plataforma Find-me  
**Para** conseguir acessar o aplicativo e utilizar suas funcionalidades de busca e entrega de itens perdidos  

**▪ Considero esta história atendida se:**
- for possível criar uma nova conta, através do preenchimento de campos obrigatórios (nome, e-mail institucional, tipo de perfil) para registro de usuário no onboarding do aplicativo  
- for possível selecionar o "Tipo de Perfil" (Estudante/Funcionário ou Responsável por Ponto de Achados e Perdidos) no momento do cadastro  
- for possível criar uma senha para permitir o login no mesmo perfil após o encerramento de sessão  
- for possível validar a criação de senha (ex: mínimo de 8 caracteres, incluindo números/caracteres especiais) para garantir a segurança no login

🧾 UC3 – Buscar Objeto Perdido

**Eu**, como Dono de um objeto perdido  
**Preciso** buscar o meu item entre os itens cadastrados através dos filtros de busca  
**Para** saber se já foi encontrado e sua localização atual  

**▪ Considero esta história atendida se:**
- for possível visualizar os itens perdidos na plataforma  
- for possível realizar uma busca por nome do objeto  
- for possível filtrar um item perdido por:
  - tipo  
  - cor  
  - local encontrado  
  - data do registro  
- for possível visualizar os detalhes de um item, contendo todas as informações cadastradas e sua localização atual (caso já tenha sido coletado)  

🧾 UC5 – Comprovar Titularidade

**Eu**, como Dono de um objeto perdido  
**Preciso** comprovar que o item é meu  
**Para** conseguir a senha para recuperá-lo no ponto de guarda (achados e perdidos)  

**▪ Considero esta história atendida se:**
- for possível clicar na opção **"É meu"** e ser redirecionado para o fluxo de comprovação  
- for possível visualizar e acessar as opções de comprovação:
  - envio de detalhes do item  
  - envio de foto  
  - realização de quiz  
- for retornada uma senha ao final do fluxo, em caso de sucesso  

> ⚠️ **Observação**  
> O caso de uso *"Completar quiz"* foi modelado como uma extensão e não possui uma história de usuário independente, pois não representa valor isolado ao usuário, sendo apenas uma variação do processo de comprovação de titularidade.

 
## UC: Cadastrar Objeto Perdido
 
| Campo | Descrição |
|---|---|
| **Ator** | Dono (usuário que perdeu o objeto) |
| **Pré-condições** | Dono autenticado na plataforma; serviço de cadastro disponível |
| **Fluxo básico** | 1. [Ator] Dono acessa a funcionalidade "Cadastrar Objeto Perdido"<br>2. [Sistema] Exibe formulário de cadastro<br>3. [Ator] Dono preenche os dados do objeto: tipo, descrição, cor, local provável da perda, data e anexa uma foto, e clica no botão "Cadastrar"<br>4. [Sistema] Verifica preenchimento de todas as informações obrigatórias e valida formatação dos campos preenchidos<br>5. [Sistema] Registra o objeto no banco de dados com status "PERDIDO_CADASTRADO"<br>6. [Sistema] Executa verificação automática de correspondência com objetos cadastrados como encontrados<br>7. [Sistema] Identifica correspondência entre o objeto perdido e um objeto encontrado<br>8. [Sistema] Notifica o Dono informando que o item foi encontrado e está no Achados e Perdidos<br>9. [Sistema] Exibe detalhes da localização do objeto encontrado |
| **Fluxo alternativo 1 (FA1)** — Sem correspondência no momento do cadastro | 7. [Sistema] Não encontra objeto compatível na base de objetos encontrados<br>8. [Sistema] Exibe mensagem informando que o objeto foi cadastrado e o Dono será notificado quando houver correspondência<br>9. [Sistema] Mantém monitoramento ativo: quando um objeto encontrado compatível for cadastrado (via UC2 - Cadastrar Objeto Encontrado), o Dono será notificado automaticamente |
| **Pós-condições** | O objeto é registrado no sistema com status "PERDIDO_CADASTRADO"<br>O Dono é notificado imediatamente, caso haja correspondência<br>O sistema monitora futuras correspondências, caso não haja match imediato |
## 3.3 Diagrama de Estados do **Objeto Perdido**

![Diagrama_Estados](https://github.com/user-attachments/assets/8fd1fb2f-92f9-4942-bb73-fed7098facc4)

## 3.4 Protótipo

📦 Fluxo do Finder
![Prototipo_Finder](https://github.com/user-attachments/assets/80fc1c85-eb7b-428c-8ac6-449fff6f2ccf)

🔍 Fluxo do Dono
(imagem ou parte)
![Prototipo_Dono_p1](https://github.com/user-attachments/assets/44330b34-ba47-42db-b0af-2f17690273e2)
![Prototipo_Dono_p2](https://github.com/user-attachments/assets/d882f67f-64fa-4f1c-af8b-d98e80f7b0bd)

🏢 Fluxo do Achados e perdidos
![Prototipo_Secretaria_p1](https://github.com/user-attachments/assets/82c600b7-e594-4233-a1c8-5841cf16e81b)
![Prototipo_Secretaria_p2](https://github.com/user-attachments/assets/ff766fa0-459b-4408-97e4-a556cd105de9)

🔗 Link do Fluxo Completo (Miro): https://miro.com/app/board/uXjVGyAFXNs=/?share_link_id=420912659468

## 📌 3.5 Requisitos Funcionais

| ID | Descrição |
|----|----------|
| **RF01** | O sistema deve permitir o cadastro de usuários nos perfis: Aluno/Funcionário (Usuário Padrão) e Achados e perdidos/Ponto de Guarda. O usuário padrão pode atuar como Finder ou Dono. |
| **RF02** | O Finder deve poder cadastrar um objeto encontrado com: tipo, marca, cor, local (GPS ou endereço), detalhes adicionais e foto. <br> O sistema deve publicar o objeto encontrado na plataforma e torná-lo pesquisável pelos demais usuários. |
| **RF03** | O sistema deve permitir a visualização dos objetos cadastrados na plataforma. |
| **RF04** | Os usuários devem poder buscar objetos por palavras-chave, categoria, data e localização. |
| **RF05** | O sistema deve ser capaz de localizar o Ponto de Guarda mais próximo disponível e retornar essa informação ao Finder após o cadastro. |
| **RF06** | O Ponto de Guarda deve ser capaz de confirmar o recebimento do item e registrar informações de armazenamento (registrar custódia). |
| **RF07** | O Dono deve ser capaz de comprovar sua titularidade por meio de quiz ou envio de informações adicionais. |
| **RF08** | O sistema deve aplicar o quiz com base nas informações previamente cadastradas do objeto. |
| **RF09** | O sistema deve gerar uma senha única e intransferível após validação bem-sucedida, válida por até 72 horas. |
| **RF10** | O sistema deve permitir a retirada de um item com status reservado da plataforma até a expiração da senha. |
| **RF11** | O Ponto de Guarda deve ser capaz de validar a senha apresentada pelo Dono para liberar o item. |
| **RF12** | O sistema deve manter histórico de objetos perdidos, encontrados e devolvidos por usuário. |
| **RF13** | O sistema deve sinalizar objetos não reclamados após 90 dias para o Ponto de Guarda e retirá-los da plataforma. |

### 🗺️ Mapeamento: Casos de Uso x Requisitos Funcionais

<table>
  <thead>
    <tr>
      <th>Caso de Uso</th>
      <th>ID RF</th>
      <th>Descrição do Requisito Funcional</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="1"><strong>UC1: Afiliar-se</strong></td>
      <td>RF01</td>
      <td>O sistema deve permitir o cadastro de usuários nos perfis: Aluno/Funcionário (Usuário Padrão) e  Achados e perdidos/Ponto de Guarda. O usuário padrão pode atuar como Finder ou Dono.</td>
    </tr>
    <tr>
      <td rowspan="3"><strong>UC2: Cadastrar objeto encontrado</strong></td>
      <td>RF02</td>
      <td>O Finder deve poder cadastrar um objeto encontrado com: tipo, marca, cor, local (GPS ou endereço), detalhes adicionais e foto.</td>
    </tr>
    <tr>
      <td>RF03</td>
      <td>O sistema deve publicar o objeto encontrado na plataforma e torná-lo pesquisável pelos demais usuários.</td>
    </tr>
    <tr>
      <td>RF05</td>
      <td>O sistema deve ser capaz de localizar o Ponto de Guarda mais próximo disponível e retornar essa informação ao Finder após o cadastro.</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>UC3: Buscar o objeto perdido</strong></td>
      <td>RF03</td>
      <td>O sistema deve publicar o objeto encontrado na plataforma e torná-lo pesquisável pelos demais usuários.</td>
    </tr>
    <tr>
      <td>RF04</td>
      <td>Os usuários devem poder buscar objetos por palavras-chave, categoria, data e localização.</td>
    </tr>
    <tr>
      <td rowspan="1"><strong>UC4: Registrar Custódia</strong></td>
      <td>RF06</td>
      <td>O Ponto de Guarda deve ser capaz de confirmar o recebimento do item e registrar informações de armazenamento (registrar custódia).</td>
    </tr>
    <tr>
      <td rowspan="5"><strong>UC5: Comprovar titularidade</strong></td>
      <td>RF07</td>
      <td>O Dono deve ser capaz de comprovar sua titularidade por meio de quiz ou envio de informações adicionais.</td>
    </tr>
    <tr>
      <td>RF08</td>
      <td>O sistema deve aplicar o quiz com base nas informações previamente cadastradas do objeto.</td>
    </tr>
    <tr>
      <td>RF09</td>
      <td>O sistema deve gerar uma senha única e intransferível após validação bem-sucedida, válida por até 72 horas.</td>
    </tr>
    <tr>
      <td>RF10</td>
      <td>O sistema deve ser capaz de retirar um item com status reservado da plataforma, até expirar a senha.</td>
    </tr>
    <tr>
      <td>RF11</td>
      <td>O Ponto de Guarda deve ser capaz de validar a senha apresentada pelo Dono para liberar o item.</td>
    </tr>
  </tbody>
</table>

> ⚠️ **Observação** 
> Os requisitos RF12 e RF13 não foram incluídos no mapeamento, pois pertencem ao caso de uso *Gerenciar Objetos* (pertencente ao Achados e Perdidos). Este caso de uso não foi referenciado, pois não integra os quatro fluxos principais do projeto *Find-Me* e, portanto, não consta no diagrama de casos de uso, conforme as instruções do projeto.


## ⚙️ 3.6 Requisitos Não Funcionais

| ID | Descrição | Classificação |
|----|----------|--------------|
| **RNF01** | O sistema deve responder às buscas em até 2 segundos para consultas simples. | Desempenho |
| **RNF02** | A plataforma deve estar disponível 99,5% do tempo, exceto em janelas de manutenção programadas. | Disponibilidade |
| **RNF03** | As senhas e tokens de retirada devem expirar em até 72 horas. | Segurança |
| **RNF04** | O sistema deve ser desenvolvido utilizando arquitetura de microsserviços para permitir escalabilidade horizontal. | Arquitetura |
| **RNF05** | O sistema deve garantir autenticação e autorização de usuários. | Segurança |
| **RNF06** | O sistema deve manter um log de auditoria de todas as entregas de itens realizadas para evitar fraudes. | Confiabilidade / Segurança |
| **RNF07** | O sistema deve suportar até 500 usuários simultâneos durante períodos de pico (ex: início de semestre). | Escalabilidade |
| **RNF08** | O sistema deve gerar e exibir apenas o contorno (masking) do objeto na listagem pública para proteger a privacidade do dono. | Segurança / Privacidade |
| **RNF09** | O sistema deve aplicar filtros de pré-processamento para garantir que o contorno gerado seja reconhecível, mesmo com fundos complexos. | Usabilidade |
| **RNF10** | Em caso de falha crítica, o tempo de recuperação do sistema (RTO) não deve ultrapassar 4 horas. | Resiliência |
| **RNF11** | O sistema deve implementar uma política de descarte de dados pessoais (ex: exclusão ou anonimização de dados de usuários inativos após 3 meses) em conformidade com a LGPD. | Privacidade |
| **RNF12** | O sistema deve exibir um termo de aceite explícito para coleta e processamento de dados (fotos e atividades) no primeiro acesso. | Privacidade |

### 🗺️ Mapeamento: Casos de Uso x Requisitos Não Funcionais

<table>
  <thead>
    <tr>
      <th>Caso de Uso</th>
      <th>ID RNF</th>
      <th>Descrição do Requisito Não Funcional</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4"><strong>Todos (UC1, UC2, UC3, UC4 e UC5)</strong></td>
      <td>RNF02</td>
      <td>A plataforma deve estar disponível 99,5% do tempo, exceto em janelas de manutenção programadas.</td>
    </tr>
    <tr>
      <td>RNF04</td>
      <td>O sistema deve ser desenvolvido utilizando arquitetura de microsserviços para permitir escalabilidade horizontal.</td>
    </tr>
    <tr>
      <td>RNF07</td>
      <td>O sistema deve suportar até 500 usuários simultâneos durante períodos de pico (ex: início de semestre).</td>
    </tr>
    <tr>
      <td>RNF10</td>
      <td>Em caso de falha crítica, o tempo de recuperação do sistema (RTO) não deve ultrapassar 4 horas.</td>
    </tr>
    <tr>
      <td rowspan="3"><strong>UC1: Afiliar-se</strong></td>
      <td>RNF05</td>
      <td>O sistema deve garantir autenticação e autorização de usuários.</td>
    </tr>
    <tr>
      <td>RNF11</td>
      <td>O sistema deve implementar uma política de descarte de dados pessoais (ex: exclusão ou anonimização de dados de usuários inativos após 3 meses) em conformidade com a LGPD.</td>
    </tr>
    <tr>
      <td>RNF12</td>
      <td>O sistema deve exibir um termo de aceite explícito para coleta e processamento de dados (fotos e atividades) no primeiro acesso.</td>
    </tr>
    <tr>
      <td rowspan="3"><strong>UC2: Cadastrar objeto encontrado</strong></td>
      <td>RNF01</td>
      <td>O sistema deve responder às buscas em até 2 segundos para consultas simples.</td>
    </tr>
    <tr>
      <td>RNF08</td>
      <td>O sistema deve gerar e exibir apenas o contorno (masking) do objeto na listagem pública para proteger a privacidade do dono.</td>
    </tr>
    <tr>
      <td>RNF09</td>
      <td>O sistema deve aplicar filtros de pré-processamento para garantir que o contorno gerado seja reconhecível, mesmo com fundos complexos.</td>
    </tr>
    <tr>
      <td rowspan="2"><strong>UC3: Buscar o objeto perdido</strong></td>
      <td>RNF08</td>
      <td>O sistema deve gerar e exibir apenas o contorno (masking) do objeto na listagem pública para proteger a privacidade do dono.</td>
    </tr>
    <tr>
      <td>RNF09</td>
      <td>O sistema deve aplicar filtros de pré-processamento para garantir que o contorno gerado seja reconhecível, mesmo com fundos complexos.</td>
    </tr>
    <tr>
      <td rowspan="1"><strong>UC5: Comprovar titularidade</strong></td>
      <td>RNF03</td>
      <td>As senhas e tokens de retirada devem expirar em até 72 horas.</td>
    </tr>
  </tbody>
</table>

> ⚠️ **Observação** 
> O RNF06 não foi incluído no mapeamento pois faz parte de outro caso de uso não abordado (*Gerenciar Objetos* pertencente ao Achados e Perdidos). Este caso de uso não foi referenciado pois não faz parte dos 4 casos de uso principais do fluxo do Find-Me e, portanto, não está presente no diagrama de caso de uso, conforme instruções do projeto.


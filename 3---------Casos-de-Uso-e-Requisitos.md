---
👤 Personas
* **Finder**: quem encontrou o objeto perdido
* **Dono**: quem perdeu o objeto
* **Ponto de guarda/Secretaria**: Responsável por armazenar o item até a retirada

---

## 3.1 Diagrama de Casos de Uso
![Diagrama_CasodeUso](https://github.com/user-attachments/assets/245bf403-3692-4c28-9142-ccc3a794d178)

> **💡 Nota:** O caso de uso *Completar quiz de características* é modelado como uma **extensão** de *Comprovar Titularidade*. 
> 
> O caso de uso *Completar quiz de características* é uma extensão de *Comprovar Titularidade*. Ele representa uma das formas de validar a posse do objeto, mas não é obrigatório; o sistema também suporta validações por foto ou análise manual da Secretaria. Isso permite que o usuário envie características específicas (não listadas no cadastro original, como um detalhe de desgaste específico), garantindo flexibilidade para casos onde o objeto apresenta detalhes únicos..

## 3.2 Especificação do Cenário de Caso de Uso
📄 UC1: Cadastrar Objeto Encontrado

| Campo | Descrição |
|------|----------|
| **Ator** | Finder (usuário que encontrou o objeto) |
| **Pré-condições** | - Finder autenticado na plataforma <br> - Objeto encontrado está sob posse do Finder |
| **Fluxo Básico** | 1. O Finder acessa a funcionalidade "Cadastrar Achado" <br> 2. O Finder informa os dados do objeto (tipo, descrição, cor, local e foto) <br> 3. O sistema valida e armazena as informações <br> 4. O sistema identifica e retorna um ponto de coleta disponível <br> 5. O sistema publica o objeto com status **AGUARDANDO_ENTREGA** |
| **Fluxo Alternativo** | **[FA1] – Ponto de guarda indisponível** <br> 4. O sistema não encontra ponto de guarda disponível <br> 5. O sistema define o status como **POSSE_FINDER** <br> 6. O Finder permanece com o objeto |
| **Pós-condições** | - Objeto registrado no sistema <br> - Objeto disponível para busca <br> - Status: <br> • **AGUARDANDO_ENTREGA** (com ponto de guarda) <br> • **POSSE_FINDER** (sem ponto de guarda) |

📄 UC2: Registrar Custódia

| Campo | Descrição |
|------|----------|
| **Ator** | Secretaria (responsável pelo ponto de guarda) |
| **Pré-condições** | - Secretaria autenticada na plataforma como ponto de guarda <br> - Objeto foi entregue fisicamente pelo Finder |
| **Fluxo Básico** | 1. A Secretaria acessa o registro do objeto no sistema (por meio do ID informado pelo Finder) <br> 2. A Secretaria confirma o recebimento físico do objeto <br> 3. A Secretaria registra informações de armazenamento interno (ex.: localização, responsável, observações) <br> 4. O sistema atualiza o cadastro do objeto com as informações fornecidas e altera o status para **EM_CUSTÓDIA** |
| **Fluxo Alternativo** | **[FA1] – Objeto não cadastrado previamente** <br> 1. O sistema não localiza o registro do objeto <br> 2. A Secretaria acessa a funcionalidade "Cadastrar Achado" <br> 3. A Secretaria informa os dados do objeto (tipo, descrição, cor, local e foto) <br> 4. O sistema valida e cria o registro do objeto <br> 5. O sistema registra as informações de custódia e define o status como **EM_CUSTÓDIA** |
| **Pós-condições** | - O objeto está registrado no sistema <br> - O objeto está associado a um ponto de guarda <br> - As informações de armazenamento foram registradas <br> - O status do objeto é **EM_CUSTÓDIA** |

> ⚠️ **Observação**  
> O fluxo de cadastro de objeto encontrado não faz parte do fluxo básico do caso de uso *Registrar Custódia*, sendo executado apenas no fluxo alternativo [FA1], quando o objeto ainda não possui registro prévio no sistema.

🧾 US1 – Buscar Objeto Perdido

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

🧾 US2 – Comprovar Titularidade

**Eu**, como Dono de um objeto perdido  
**Preciso** comprovar que o item é meu  
**Para** conseguir a senha para recuperá-lo no ponto de guarda (secretaria)  

**▪ Considero esta história atendida se:**
- for possível clicar na opção **"É meu"** e ser redirecionado para o fluxo de comprovação  
- for possível visualizar e acessar as opções de comprovação:
  - envio de detalhes do item  
  - envio de foto  
  - realização de quiz  
- for retornada uma senha ao final do fluxo, em caso de sucesso  

> ⚠️ **Observação**  
> O caso de uso *"Completar quiz"* foi modelado como uma extensão e não possui uma história de usuário independente, pois não representa valor isolado ao usuário, sendo apenas uma variação do processo de comprovação de titularidade.

## 3.3 Diagrama de Estados 
![Diagrama_Estados](https://github.com/user-attachments/assets/8fd1fb2f-92f9-4942-bb73-fed7098facc4)

## 3.4 Protótipo

📦 Fluxo do Finder
![Prototipo_Finder](https://github.com/user-attachments/assets/80fc1c85-eb7b-428c-8ac6-449fff6f2ccf)

🔍 Fluxo do Dono
(imagem ou parte)
![Prototipo_Dono_p1](https://github.com/user-attachments/assets/44330b34-ba47-42db-b0af-2f17690273e2)
![Prototipo_Dono_p2](https://github.com/user-attachments/assets/d882f67f-64fa-4f1c-af8b-d98e80f7b0bd)

🏢 Fluxo da Secretaria
![Prototipo_Secretaria_p1](https://github.com/user-attachments/assets/82c600b7-e594-4233-a1c8-5841cf16e81b)
![Prototipo_Secretaria_p2](https://github.com/user-attachments/assets/ff766fa0-459b-4408-97e4-a556cd105de9)

🔗 Link do Fluxo Completo (Miro): https://miro.com/app/board/uXjVGyAFXNs=/?share_link_id=420912659468

## 📌 3.5 Requisitos Funcionais

| ID | Descrição |
|----|----------|
| **RF01** | O sistema deve permitir o cadastro de usuários nos perfis: Aluno/Funcionário (Usuário Padrão) e Secretaria. O usuário padrão pode atuar como Finder ou Dono. |
| **RF02** | O Finder deve poder cadastrar um objeto encontrado com: tipo, marca, cor, local (GPS ou endereço), detalhes adicionais e foto. <br> O sistema deve publicar o objeto encontrado na plataforma e torná-lo pesquisável pelos demais usuários. |
| **RF03** | O sistema deve permitir a visualização dos objetos cadastrados na plataforma. |
| **RF04** | Os usuários devem poder buscar objetos por palavras-chave, categoria, data e localização. |
| **RF05** | O sistema deve ser capaz de localizar o Ponto de Guarda (Secretaria) mais próximo disponível e retornar essa informação ao Finder após o cadastro. |
| **RF06** | A Secretaria deve ser capaz de confirmar o recebimento do item e registrar informações de armazenamento (registrar custódia). |
| **RF07** | O Dono deve ser capaz de comprovar sua titularidade por meio de quiz ou envio de informações adicionais. |
| **RF08** | O sistema deve aplicar o quiz com base nas informações previamente cadastradas do objeto. |
| **RF09** | O sistema deve gerar uma senha única e intransferível após validação bem-sucedida, válida por até 72 horas. |
| **RF10** | O sistema deve permitir a retirada de um item com status reservado da plataforma até a expiração da senha. |
| **RF11** | A Secretaria deve ser capaz de validar a senha apresentada pelo Dono para liberar o item. |
| **RF12** | O sistema deve manter histórico de objetos perdidos, encontrados e devolvidos por usuário. |
| **RF13** | O sistema deve sinalizar objetos não reclamados após 90 dias para a Secretaria e retirá-los da plataforma. |

## ⚙️ 3.6 Requisitos Não Funcionais

| ID | Descrição | Classificação |
|----|----------|--------------|
| **RNF01** | O sistema deve responder às buscas em até 2 segundos para consultas simples. | Desempenho |
| **RNF02** | A plataforma deve estar disponível 99,5% do tempo, exceto em janelas de manutenção programadas. | Disponibilidade |
| **RNF03** | As senhas e tokens de retirada devem expirar em até 72 horas. | Segurança |
| **RNF04** | O sistema deve ser desenvolvido utilizando arquitetura de microsserviços para permitir escalabilidade horizontal. | Arquitetura |
| **RNF05** | O sistema deve garantir autenticação e autorização de usuários. | Segurança |
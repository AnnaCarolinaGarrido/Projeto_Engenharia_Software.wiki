## 3.1 Diagrama de Casos de Uso
![Diagrama_CasodeUso](https://github.com/user-attachments/assets/16e000c9-df9d-48b4-af23-f2e0322f5edd)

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

## 3.3 Diagrama de Estados 
## 3.4 Protótipo
## 3.5 Requisitos Funcionais
## 3.6 Requisitos Não Funcionais
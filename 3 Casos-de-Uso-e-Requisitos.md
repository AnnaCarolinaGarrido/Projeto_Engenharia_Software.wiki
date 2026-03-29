## 3.1 Diagrama de Casos de Uso
![Diagrama_CasodeUso](https://github.com/user-attachments/assets/16e000c9-df9d-48b4-af23-f2e0322f5edd)

## 3.2 Especificação do Cenário de Caso de Uso
📄 Caso de Uso: Cadastrar Objeto Encontrado

| Campo | Descrição |
|------|----------|
| **Ator** | Finder (usuário que encontrou o objeto) |
| **Pré-condições** | - Finder autenticado na plataforma <br> - Objeto encontrado está sob posse do Finder |
| **Fluxo Básico** | 1. O Finder acessa a funcionalidade "Cadastrar Achado" <br> 2. O Finder informa os dados do objeto (tipo, descrição, cor, local e foto) <br> 3. O sistema valida e armazena as informações <br> 4. O sistema identifica e retorna um ponto de coleta disponível <br> 5. O sistema publica o objeto com status **AGUARDANDO_ENTREGA** |
| **Fluxo Alternativo** | **[FA1] – Ponto de guarda indisponível** <br> 4. O sistema não encontra ponto de guarda disponível <br> 5. O sistema define o status como **POSSE_FINDER** <br> 6. O Finder permanece com o objeto |
| **Pós-condições** | - Objeto registrado no sistema <br> - Objeto disponível para busca <br> - Status: <br> • **AGUARDANDO_ENTREGA** (com ponto de guarda) <br> • **POSSE_FINDER** (sem ponto de guarda) |

## 3.3 Diagrama de Estados 
## 3.4 Protótipo
## 3.5 Requisitos Funcionais
## 3.6 Requisitos Não Funcionais
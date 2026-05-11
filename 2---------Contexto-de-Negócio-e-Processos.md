O FIND-ME atua no contexto de serviços de utilidade pública digital, conectando três perfis de usuário: o Dono (quem perdeu o objeto), o Finder (quem o encontrou) e a Secretaria/Ponto de Guarda (quem custodia o item). A plataforma funciona como intermediadora, garantindo privacidade, rastreabilidade e segurança na devolução.

## 2.1        Modelo de Negócio Proposto  (To Be). 
<img width="1406" height="530" alt="bpmnToBe" src="https://github.com/user-attachments/assets/cb37ec7c-697a-4fd1-9004-134b445da27a" />

 
## 2.2        Diagrama de Classes de Domínio. 
<img width="1500" height="1500" alt="Novo  Projeto de Eng  Software - Diagrama de Classe de Dominio" src="https://github.com/user-attachments/assets/11e55ae8-d5e2-431e-81a3-543cf546d004" />


| Classe | Descrição | Atributos | Observações |
|---|---|---|---|
| **Usuario** | Pessoa que interage com o sistema, podendo registrar tanto uma perca quanto um achado | `id`, `nome`, `email` | Um mesmo usuário pode assumir o papel de Dono ou Finder dependendo do contexto |
| **OcorrenciaDePerca** | Registro formal feito pelo usuário quando perde um objeto | `id`, `dataHora`, `local` | Criada junto com seu Objeto. Multiplicidade `0..*` — um usuário pode ter várias |
| **OcorrenciaDeAchado** | Registro formal feito pelo usuário quando encontra um objeto | `id`, `dataHora`, `local` | Criada junto com seu Objeto. Entregue fisicamente a um PontoDeGuarda |
| **Objeto** | Representa o item físico descrito em uma ocorrência | `id`, `status`, `tipo` | Não existe sem uma ocorrência. Cada ocorrência tem exatamente um objeto |
| **Características** | Atributos flexíveis que descrevem um objeto (cor, marca, tamanho, etc.) | `chave`, `valor` | Modelo chave-valor permite descrever qualquer tipo de objeto sem estrutura fixa |
| **PontoDeGuarda** | Local físico onde objetos encontrados são entregues e custodiados | `id`, `nome`, `endereco` | Um ponto pode custodiar várias ocorrências de achado |
| **ControladorDeOcorrencias** | Responsável por verificar correspondências entre Ocorrências | `id` |  |
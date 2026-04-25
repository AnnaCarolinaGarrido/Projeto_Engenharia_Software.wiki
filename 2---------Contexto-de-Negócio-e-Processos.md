O FIND-ME atua no contexto de serviços de utilidade pública digital, conectando três perfis de usuário: o Dono (quem perdeu o objeto), o Finder (quem o encontrou) e a Secretaria/Ponto de Guarda (quem custodia o item). A plataforma funciona como intermediadora, garantindo privacidade, rastreabilidade e segurança na devolução.

## 2.1        Modelo de Negócio Proposto  (To Be). 
<img width="2812" height="1185" alt="bpmnToBe" src="https://github.com/user-attachments/assets/cb37ec7c-697a-4fd1-9004-134b445da27a" />

 
## 2.2        Diagrama de Classes de Domínio. 
<img width="2320" height="1723" alt="UML Class Diagram - Frame 1" src="https://github.com/user-attachments/assets/a37d9a2d-70b0-414f-ae5e-0d0bdbc38f53" />


| Classes | Descrição |
|---|---|
| Usuário | Representa qualquer pessoa cadastrada no sistema. Pode assumir um dos três papéis: Dono (quem perdeu o objeto), Finder (quem encontrou) ou Secretária (responsável pelo ponto de guarda). |
| Objeto | Item físico perdido ou encontrado. Armazena as características do item (tipo, descrição, cor, foto e valor estimado) e seu status atual no ciclo de vida do processo. |
| Ocorrencia | Registro formal de um evento de perda ou achado. Vincula um Usuário a um Objeto em uma data, horário e local específicos, sendo o ponto central do fluxo do sistema. |
| QuizCaracteristicas | Questionário conduzido presencialmente pela Secretária para verificar se o Dono é o legítimo proprietário do objeto. Registra as respostas e o resultado da avaliação. |
| Senha | Token único e temporário gerado pela Secretária após a aprovação no quiz. É apresentado pelo Dono no ato da retirada do objeto e expira em 24 horas. |
| Recompensa | Registro do valor acordado entre Dono e Finder pela devolução do objeto. O valor é limitado a 7% do valor declarado pelo Dono e só é gerado após a devolução confirmada. |
| PontoDeGuarda | Local físico responsável por receber e custodiar o objeto encontrado até que o Dono legítimo o retire. Gerenciado pela Secretária. |
<img width="1560" height="400" alt="diagrama_pacotes" src="https://github.com/user-attachments/assets/73d12d28-b4e8-4b12-b489-4ec0a9b21c05" />
---
## 🛠️ Explicação Detalhada das Relações

### 1. O Bloco de Entrada e Auditoria (`Dono`, `Finder` e `Ocorrencias`)

* **`Dono` e `Finder` ── «use» ──> `Ocorrencias`**
  * **O que significa:** Quando um estudante usa a tela do sistema para registrar que perdeu uma garrafa Stanley (Interface T2) ou que achou um objeto pelo campus Mackenzie, o sistema precisa criar e salvar esse histórico imediatamente. 
  * **Por que a seta é assim:** Os pacotes que controlam as telas do Dono e do Finder precisam conhecer a estrutura de uma "Ocorrência" para conseguir criá-la e preenchê-la com os dados do formulário.

* **`Finder` ── «use» ──> `Catalogo de Achados`**
  * **O que significa:** Quem encontra um objeto interage diretamente com a vitrine pública do sistema para cadastrar o item novo ali dentro, deixando-o visível para buscas.

---

### 2. O Motor de Cruzamento (`Matches`)

O pacote `Matches` é o cérebro processual do Find-Me. É ele quem faz a mágica acontecer na tela T3 ("Buscando correspondências").

* **`Matches` ── «use» ──> `Ocorrencias`**
  * **Por que a seta aponta para Ocorrências?** Embora seja o salvamento do formulário de perda que "chama" a tela de busca, no nível de código a dependência é inversa. O algoritmo de Matching precisa olhar para a ocorrência criada, ler seus atributos (Cor: Amarela, Marca: Stanley) e usar esses dados como critério de busca. Se a estrutura da ocorrência mudar, o algoritmo de busca quebra. Portanto, `Matches` depende de `Ocorrencias`.

* **`Matches` ── «import» ──> `Catalogo de Achados`**
  * **Por que usamos `«import»` aqui?** O motor de matching precisa varrer exaustivamente e a todo momento os itens do catálogo para tentar encontrar semelhanças. Para o código ficar mais limpo e rápido, o `Matches` "importa" o espaço de nomes do catálogo. Isso permite que o algoritmo acesse as classes do catálogo diretamente pelo nome, sem precisar fazer chamadas longas e repetitivas.

* **`Matches` ── «use» ──> `Titularidade`**
  * **O que significa:** Na tela T4 (Resultado do Matching), quando o usuário bate o olho em uma garrafa amarela e clica no botão "O item é meu", o pacote de buscas invoca o fluxo de segurança do pacote de `Titularidade` para iniciar a comprovação de que o objeto realmente pertence a ele.

---

### 3. O Fluxo de Devolução e Core (`Titularidade`, `Custódia` e `Achados e Perdidos`)

* **`Titularidade` ── «use» ──> `Custódia`**
  * **O que significa:** Depois que o sistema ou o operador valida que a foto/descrição do dono bate com o item, o processo de `Titularidade` dá o veredito positivo e "da o gatilho" no pacote de `Custódia` para autorizar a liberação do objeto.

* **`Custódia` ── «access» ──> `Achados e Perdidos`**
  * **O que significa:** O pacote de `Custódia` cuida do controle físico (em qual armário ou gaveta do campus o item está guardado). Ele faz um acesso privado (`«access»`) ao core do sistema (`Achados e Perdidos`) para vincular o espaço físico da gaveta ao registro único do item no banco de dados, sem expor essa relação para fora.

* **`Achados e Perdidos` ── «use» ──> `Catalogo de Achados`**
  * **O que significa:** O pacote `Achados e Perdidos` é o coração do estoque permanente. Quando um item muda de status (por exemplo, quando sai da custódia e é entregue), ele avisa o `Catalogo de Achados` para que aquela garrafa suma da vitrine pública de buscas de forma automática.

---
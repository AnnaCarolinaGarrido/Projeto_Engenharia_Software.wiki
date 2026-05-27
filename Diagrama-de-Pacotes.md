<img width="1560" height="400" alt="diagrama_pacotes" src="https://github.com/user-attachments/assets/73d12d28-b4e8-4b12-b489-4ec0a9b21c05" />

## 🛠️ Explicação Detalhada das Relações

### 1. O Bloco de Entrada e Base de Dados (`Dono`, `Finder` e `Ocorrencias`)

* **`Ocorrencias` (O Coração dos Dados do Processo)**
  * Este pacote é a peça-chave para o funcionamento do Find-Me. Mais do que gerar um histórico ou log de auditoria, ele é o responsável por permitir que o acontecimento (a perda ou o achado de um objeto) seja formalmente registrado. Esse registro consolida os dados estruturados que servirão como a base indispensável para todas as etapas subsequentes do processo.

* **`Dono` e `Finder` ── «use» ──> `Ocorrencias`**
  * **O que significa:** Quando um usuário preenche um formulário para relatar um item perdido ou encontrado, o sistema precisa materializar esse fato. Os pacotes que controlam as telas e fluxos do Dono e do Finder dependem diretamente de `Ocorrencias` para abrir, estruturar e salvar esse registro inicial.

* **`Finder` ── «use» ──> `Catalogo de Achados`**
  * **O que significa:** Quem encontra um objeto interage diretamente com a vitrine pública do sistema para cadastrar o item novo ali dentro, deixando-o visível para buscas.

---

### 2. O Motor de Cruzamento (`Matches`)

O pacote `Matches` é o cérebro processual do Find-Me. É ele quem faz a mágica acontecer na tela de busca e cruzamento de dados.

* **`Matches` ── «use» ──> `Ocorrencias`**
  * **Por que a seta aponta para Ocorrências?** Para que o algoritmo de busca consiga cruzar informações, ele precisa ler o que foi registrado no sistema. O pacote `Matches` depende obrigatoriamente de `Ocorrencias` para extrair as características do objeto e usá-las como critério de comparação. Se a estrutura do registro de ocorrência mudar, o motor de busca quebra. Portanto, `Matches` conhece e depende de `Ocorrencias`.

* **`Matches` ── «import» ──> `Catalogo de Achados`**
  * **Por que usamos `«import»` aqui?** O motor de matching precisa varrer exaustivamente e a todo momento os itens do catálogo para tentar encontrar semelhanças. Para o código ficar mais limpo e rápido, o `Matches` "importa" o espaço de nomes do catálogo. Isso permite que o algoritmo acesse as classes do catálogo diretamente pelo nome, otimizando as consultas recorrentes.

* **`Matches` ── «use» ──> `Titularidade`**
  * **O que significa:** No momento em que o sistema apresenta os resultados e o usuário indica que um dos itens exibidos pertence a ele, o pacote de buscas invoca o fluxo de segurança do pacote de `Titularidade` para dar início à validação de posse.

---

### 3. O Fluxo de Devolução e Core (`Titularidade`, `Custódia` e `Achados e Perdidos`)

* **`Titularidade` ── «use» ──> `Custódia`**
  * **O que significa:** Depois que os critérios de segurança validam que as informações e descrições fornecidas pelo usuário são legítimas, o processo de `Titularidade` dá o veredito positivo e aciona o pacote de `Custódia` para autorizar a liberação do objeto.

* **`Custódia` ── «access» ──> `Achados e Perdidos`**
  * **O que significa:** O pacote de `Custódia` cuida do controle físico (em qual armário ou gaveta do campus o item está guardado). Ele faz um acesso privado (`«access»`) ao core do sistema (`Achados e Perdidos`) para vincular o espaço físico de armazenamento ao registro único do item no banco de dados, mantendo essa relação protegida.

* **`Achados e Perdidos` ── «use» ──> `Catalogo de Achados`**
  * **O que significa:** O pacote `Achados e Perdidos` é o coração do estoque permanente. Quando um item muda de status (por exemplo, quando sai da custódia e é entregue), ele atualiza o `Catalogo de Achados` para que aquele objeto deixe de aparecer na vitrine pública de buscas de forma automática.

---
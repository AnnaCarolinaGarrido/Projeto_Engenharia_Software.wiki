<img width="1560" height="400" alt="diagrama_pacotes" src="https://github.com/user-attachments/assets/73d12d28-b4e8-4b12-b489-4ec0a9b21c05" />
---

## 2. Justificativa das Relações e Dependências

### 2.1. Subsistema de Entrada e Logs (`Dono`, `Finder` e `Ocorrencias`)
* **`Dono` e `Finder` «use» `Ocorrencias`**: 
  Quando um usuário registra a perda de um objeto (Interface T2) ou reporta um item encontrado, o sistema instancia ativamente um registro no histórico. Como as classes de interface e controle destes atores precisam instanciar e conhecer as propriedades de uma ocorrência, existe uma relação de dependência direta direcionada a `Ocorrencias`.
* **`Finder` «use» `Catalogo de Achados`**:
  O localizador interage com o catálogo para alimentar a listagem visual e mapear a entrada de novos itens no sistema de achados.

### 2.2. O Motor de Inteligência (`Matches`)
* **`Matches` «use» `Ocorrencias`**:
  **Defesa Arquitetural:** Embora o fluxo de execução do sistema dê o "gatilho" para o algoritmo de busca a partir do salvamento de uma ocorrência de perda, a dependência em nível de compilação é inversa. O pacote `Matches` precisa obrigatoriamente conhecer a estrutura do formulário de perda (atributos como tipo, cor, marca e características únicas) para varrer as propriedades e realizar as comparações. Portanto, o pacote `Matches` depende de `Ocorrencias`.
* **`Matches` «import» `Catalogo de Achados`**:
  **Justificativa de Performance/Código:** O motor de matching executa varreduras exaustivas e frequentes nas coleções de itens cadastrados no catálogo para apresentar as correspondências (Interface T3 e T4). A relação de `«import»` foi adotada para trazer o espaço de nomes (*namespace*) do catálogo para dentro do escopo do `Matches`, simplificando a escrita do código e otimizando o acesso direto aos elementos sem a necessidade de chamadas totalmente qualificadas a cada ciclo do algoritmo.
* **`Matches` «use» `Titularidade`**:
  Assim que a interface de resultados de correspondências (Interface T4) disponibiliza a opção "O item é meu", a confirmação do usuário invoca o microsserviço ou rotina responsável por iniciar o processo de auditoria e validação de posse legítima.

### 2.3. O Fluxo de Baixa e Core Business (`Titularidade`, `Custódia` e `Achados e Perdidos`)
* **`Titularidade` «use» `Custódia`**:
  Uma vez que os critérios de segurança e validação do pacote `Titularidade` dão o veredito positivo de propriedade, o fluxo de controle aciona o pacote `Custódia` para autorizar a abertura do compartimento físico/armário de segurança e liberar o objeto para o dono.
* **`Custódia` «access» `Achados e Perdidos`**:
  O controle físico de armazenamento realiza uma importação privada (`«access»`) do núcleo do sistema (`Achados e Perdidos`) para atrelar a numeração da gaveta ou chave de custódia ao identificador global exclusivo (ID) do item registrado.
* **`Achados e Perdidos` «use» `Catalogo de Achados`**:
  Como o núcleo do sistema centraliza o estado bruto e persistido dos objetos, ele repassa informações de transição de status (ex: de "armazenado" para "retirado") para que o `Catalogo de Achados` reflita em tempo real o inventário atualizado na vitrine pública para os usuários.

---

## 3. Padrões de Grafia Adotados
Para total conformidade com a especificação da Infraestrutura UML, o diagrama adota estritamente:
1. **Estereótipos no Singular:** Uso exclusivo de `«use»` em substituição ao termo arcaico ou incorreto *«uses»*.
2. **Grafia Padrão:** Uso de `«access»` em concordância com a sintaxe internacional das ferramentas de modelagem CASE, eliminando erros comuns de digitação de escopo.
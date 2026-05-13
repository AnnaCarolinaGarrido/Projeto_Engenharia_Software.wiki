
# 🏗️ Diagrama de Componentes

<img width="1165" height="857" alt="Diagrama de Classe de Projeto" src="https://github.com/user-attachments/assets/0eb2dcf5-b445-4326-a898-9a0aa591c386" />

Esta documentação detalha a estrutura de componentes e a lógica de fluxos do sistema **Find-Me**, desenvolvido para a gestão de achados e perdidos no campus Mackenzie.

## 1. Visão Geral das Camadas
O sistema utiliza uma arquitetura baseada em camadas para garantir a separação de preocupações e facilitar a manutenção[cite: 1]:

- **Interface Mobile:** Camada de apresentação que interage diretamente com o usuário[cite: 1].
- **Camada de Controladores (Controllers):** Recebe as requisições da interface e orquestra a execução das regras de negócio[cite: 1].
- **Camada de Serviços (Services):** Contém a lógica de domínio, como o motor de busca e validação de titularidade[cite: 1].
- **Camada de Repository:** Responsável pela persistência e recuperação de dados[cite: 1].

---

## 2. Componentes e Responsabilidades

### 👤 User & Auth (Gestão de Identidade)
Este é o componente base de toda a aplicação. Ele não apenas cuida do login, mas provê o contexto necessário para que o sistema funcione com segurança[cite: 1].
- **AuthService:** Gerencia o fluxo de autenticação e geração de tokens[cite: 1].
- **UserRepository:** A "Fonte da Verdade". Armazena perfis (Aluno, Professor, Funcionário) e permissões[cite: 1].
- **Papel Central:** Todos os outros serviços dependem do `UserRepository` para validar quem está realizando uma ação. Sem um usuário válido e autenticado, nenhuma ocorrência pode ser criada ou reivindicada[cite: 1].

### 📅 Events (Catálogo e Ocorrências)
Agrupa as funcionalidades de registro e visualização de itens perdidos e achados[cite: 1].
- **Classes Integradas:** `OcorrenciaController`, `BuscaController`, `CatalogoService`[cite: 1].
- **Lógica:** Gerencia o ciclo de vida de um item, desde o reporte inicial até a listagem para busca[cite: 1].

### 🛡️ Ownership (Titularidade e Inteligência)
Focado no processo de "Match" e comprovação de posse através de dados sensíveis[cite: 1].
- **Match Engine:** Calcula a similaridade entre itens reportados para sugerir possíveis conexões[cite: 1].
- **Quiz de Comprovação:** Gera questionários dinâmicos baseados em detalhes que apenas o proprietário legítimo saberia, garantindo a segurança na devolução[cite: 1].

### 📍 Locate (Custódia e Localização)
Gerencia a localização física e a guarda dos objetos no campus[cite: 1].
- **Custódia:** Controla o status de armazenamento e os pontos de entrega oficiais (Secretarias/DA)[cite: 1].

---

## 3. Por que todos os Services dependem do UserRepository?
Uma decisão crítica de design no Find-Me é a conexão de **todos os serviços** ao `UserRepository`. Isso foi implementado para garantir[cite: 1]:

*   **Segurança e Permissões:** O sistema valida em tempo real se o usuário tem o perfil adequado (ex: apenas a Secretaria pode alterar o status de custódia de um item)[cite: 1].
*   **Rastreabilidade Total:** Toda ação (cadastrar item, responder quiz, mover para custódia) fica vinculada a um ID de usuário, impedindo fraudes no processo de recuperação[cite: 1].
*   **Notificações Inteligentes:** O `NotificationService` utiliza os dados de contato (e-mail/push) centralizados no repositório de usuários para alertar os envolvidos sobre novos matches[cite: 1].
*   **Auditoria:** Permite que o Mackenzie saiba exatamente quem entregou e quem retirou cada objeto[cite: 1].

---

## 4. Matriz de Rastreabilidade (Sequência x Componente)

| Operação | Componente | Classe/Serviço | Método Principal |
| :--- | :--- | :--- | :--- |
| **Login/Validar** | User/Auth | AuthService | `login()` / `validarToken()` |
| **Reportar Perda** | Events | OcorrenciaService | `cadastrarPerdido()` |
| **Comprovar Dono** | Ownership | TitularidadeService | `gerarComprovacaoQuiz()` |
| **Verificar Match** | Ownership | MatchService | `calcularSimilaridade()` |
| **Registrar Guarda** | Locate | CustodiaController | `registrarCustodia()` |

---
*Documentação técnica v1.0 - Projeto Find-Me - Mackenzie (2026).*
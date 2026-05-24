# Plano de Testes, UC: Cadastrar Objeto Perdido
 
---
 
# 1. ESTRATÉGIA DE TESTE DEFINIDA
  
## 1.1 Objetivo da Estratégia
 
Validar que a funcionalidade **Cadastrar Objeto Perdido** permite ao Dono registrar a perda de um objeto e garante que o sistema execute corretamente a verificação de correspondência com objetos já cadastrados como encontrados, notificando o Dono em caso de match imediato ou futuro.
 
## 1.2 Tipo de Estratégia Adotada
 
**A estratégia adotada é de teste funcional de caixa-preta, onde os casos de teste são criados a partir dos fluxos descritos no caso de uso.**
 
Essa estratégia foi escolhida porque:
 
- Permite rastreabilidade direta entre cada cenário do UC e seus casos de teste
- Foca no comportamento observável pelo usuário, alinhado com a perspectiva do Dono
 
## 1.3 Níveis de Teste
 
| Nível | Aplicação |
|---|---|
| **Teste de Sistema** (foco principal) | Valida o fluxo completo do UC do ponto de vista do Dono |
| **Teste de Integração** | Verifica integração entre módulo de cadastro, módulo de matching e serviço de notificação |
| **Teste de Aceitação** | Validação com stakeholders (Dono e Achados e Perdidos) |
 
## 1.4 Critérios de pré e pós-requisitos
 
| Pré-requisitos do teste | Pós-requisitos do teste |
|---|---|
| Especificação do UC aprovada | 100% dos casos do fluxo básico executados com sucesso |
| Ambiente de homologação configurado | Casos do fluxo alternativo (FA1) executados com sucesso |
| Base populada com objetos encontrados | Zero defeitos de severidade Alta/Crítica em aberto |
| Dono autenticado disponível |  |
 
 
# 2. ESPECIFICAÇÃO DOS CASOS DE TESTE GERADOS A PARTIR DO CASO DE USO
  
## 2.1 Especificação do Caso de Uso 

**Ator:** Dono (usuário que perdeu o objeto)
 
**Pré-condições:**
- Dono autenticado na plataforma
- Serviço de cadastro disponível

**Fluxo básico:**
1. [Ator] Dono acessa a funcionalidade "Cadastrar Objeto Perdido"
2. [Sistema] Exibe formulário de cadastro
3. [Ator] Dono preenche os dados do objeto: tipo, descrição, cor, local provável da perda, data e anexa uma foto, e clica no botão "Cadastrar"
4. [Sistema] Verifica preenchimento de todas as informações obrigatórias e valida formatação dos campos preenchidos
5. [Sistema] Registra o objeto no banco de dados com status "PERDIDO_CADASTRADO"
6. [Sistema] Executa verificação automática de correspondência com objetos cadastrados como encontrados
7. [Sistema] Identifica correspondência entre o objeto perdido e um objeto encontrado
8. [Sistema] Notifica o Dono informando que o item foi encontrado e está no Achados e Perdidos
9. [Sistema] Exibe detalhes da localização do objeto encontrado

**Fluxo alternativo 1 (FA1) — Sem correspondência no momento do cadastro:**
7. [Sistema] Não encontra objeto compatível na base de objetos encontrados
8. [Sistema] Exibe mensagem informando que o objeto foi cadastrado e o Dono será notificado quando houver correspondência
9. [Sistema] Mantém monitoramento ativo: quando um objeto encontrado compatível for cadastrado (via UC2 - Cadastrar Objeto Encontrado), o Dono será notificado automaticamente

**Pós-condições:**
- O objeto é registrado no sistema
- O Dono é notificado imediatamente, caso haja correspondência
- O sistema monitora futuras correspondências, caso não haja match imediato
 
---
 
## 2.2 Mapeamento: Fluxo do UC → Caso de Teste Gerado
 
| Cenário no UC | Caminho percorrido | Caso de Teste Gerado |
|---|---|---|
| **Fluxo Básico** (passos 1-9, com correspondência identificada no passo 7) | Cadastro → matching → **match encontrado** → notificação imediata | **CT01** |
| **Fluxo Alternativo 1 — parte 1** (passos 1-8 do FA1, sem correspondência) | Cadastro → matching → **sem match** → mensagem de monitoramento | **CT02** |
| **Fluxo Alternativo 1 — parte 2** (passo 9 do FA1, notificação futura) | Objeto compatível cadastrado depois → matching reverso → **notificação futura** | **CT03** |
 
---
 
## 2.3 Casos de Teste Especificados
 
### CT01 — Cadastro com correspondência imediata 
- **ID:** CT01
- **Cenário do UC coberto:** Fluxo Básico (passos 1–9)
- **Objetivo:** Validar que o Dono consegue cadastrar um objeto perdido e é notificado quando há objeto encontrado correspondente
- **Pré-condições:** Dono autenticado; existe objeto encontrado compatível na base ("Garrafa térmica preta, encontrada no Bloco A")
- **Entrada:** Tipo: Garrafa térmica; Descrição: "Garrafa preta com adesivos"; Cor: Preta; Local: Bloco A; Data: 20/05/2026; Foto: garrafa.jpg
- **Passos:**
    1. Acessar "Cadastrar Objeto Perdido"
    2. Preencher todos os campos
    3. Anexar foto
    4. Clicar em "Cadastrar"
- **Resultado esperado:** Sistema exibe mensagem de sucesso e notifica o Dono informando que o item foi encontrado e está no Achados e Perdidos, com detalhes da localização. Status do objeto: "PERDIDO_CADASTRADO" com flag de correspondência
- **Pós-condição validada:** Objeto cadastrado + Dono notificado imediatamente
- **Prioridade:** Alta
---
 
### CT02 — Cadastro sem correspondência imediata
- **ID:** CT02
- **Cenário do UC coberto:** Fluxo Alternativo 1 — sem correspondência no momento do cadastro
- **Objetivo:** Validar que o objeto é cadastrado mesmo sem correspondência imediata e o Dono é informado do monitoramento ativo
- **Pré-condições:** Dono autenticado; **não** existe objeto encontrado compatível na base
- **Entrada:** Tipo: Mochila; Descrição: "Mochila azul Nike com chaveiro"; Cor: Azul; Local: Biblioteca; Data: 22/05/2026; Foto: mochila.jpg
- **Passos:**
    1. Acessar "Cadastrar Objeto Perdido"
    2. Preencher todos os campos
    3. Clicar em "Cadastrar"
- **Resultado esperado:** Sistema cadastra o objeto e exibe mensagem: "Objeto cadastrado. Você será notificado quando um objeto compatível for encontrado." Status: "PERDIDO_CADASTRADO"
- **Pós-condição validada:** Objeto cadastrado + monitoramento ativo (sem notificação imediata)
- **Prioridade:** Alta
---
 
### CT03 — Notificação futura ao cadastrar objeto compatível
- **ID:** CT03
- **Cenário do UC coberto:** Fluxo Alternativo 1 — notificação futura
- **Objetivo:** Validar que o Dono é notificado quando um Finder cadastra um objeto compatível **após** o cadastro da perda
- **Pré-condições:** Existe objeto perdido cadastrado pelo Dono (resultado de CT02); Finder autenticado
- **Entrada:** Finder cadastra objeto encontrado compatível: Tipo: Mochila; Cor: Azul; Descrição: "Mochila Nike azul com chaveiro"
- **Passos:**
    1. Finder executa fluxo do UC2 (Cadastrar Objeto Encontrado) com dados compatíveis
    2. Sistema executa matching reverso com objetos perdidos
    3. Sistema identifica correspondência
- **Resultado esperado:** Dono recebe notificação informando que objeto compatível foi cadastrado e está no Achados e Perdidos, com detalhes do local
- **Pós-condição validada:** Notificação futura entregue ao Dono
- **Prioridade:** Alta
 
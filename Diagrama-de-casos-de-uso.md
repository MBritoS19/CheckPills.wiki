# 1 DIAGRAMA DE CASOS DE USO

Os casos de uso descrevem o comportamento básico do sistema. A figura abaixo exibe o diagrama de casos de uso do sistema.

![WhatsApp Image 2025-09-17 at 19 46 26](https://github.com/user-attachments/assets/85f6015e-5db2-448c-bcaf-70e4e81b272e)

O único ator neste sistema é o próprio usuário, que utiliza o sistema de forma irrestrita para gerenciar seus medicamentos pessoais. O usuário é qualquer pessoa que necessite controlar a administração de medicamentos, podendo ser um paciente, cuidador ou profissional de saúde responsável pelo acompanhamento terapêutico.

## 1.1 Atores

**Usuário:** Pessoa responsável por gerenciar medicamentos através da aplicação móvel. Pode cadastrar, visualizar, editar e excluir medicamentos de sua lista pessoal. Também pode criar e gerenciar múltiplos perfis para diferentes pessoas (familiares, pacientes), mantendo os dados de medicamentos separados por perfil. Não possui restrições de acesso dentro do sistema.

## 1.2 Casos de Uso

### **1. Exibir lista de medicamentos**
O usuário visualiza todos os medicamentos cadastrados na tela inicial do aplicativo.

Este caso de uso ocorre quando o usuário abre o aplicativo ou navega para a tela inicial, necessitando visualizar seus medicamentos cadastrados com informações de horários e dosagens.

**Autores:** Usuário

**Pré-condição:** O aplicativo deve estar instalado e iniciado, com acesso ao banco de dados SQLite local.

**Pós-condição:** O sistema exibe a lista de medicamentos ordenada por horário da próxima dose, ou apresenta estado vazio caso não existam medicamentos cadastrados.

**2. Cadastrar novo medicamento**
O usuário informa os dados de um novo medicamento para ser adicionado ao sistema.

Este caso de uso ocorre quando o usuário deseja registrar um novo medicamento em seu tratamento, fornecendo informações sobre nome, tipo, dosagem, estoque, horários e duração.

**Autores:** Usuário

**Pré-condição:** O usuário deve estar na tela inicial e ter acesso de escrita ao banco de dados local.

**Pós-condição:** O sistema persiste o novo medicamento no banco SQLite e atualiza a lista na tela inicial com o novo registro.

**3. Excluir medicamento**
O usuário remove um medicamento específico de sua lista.

Este caso de uso ocorre quando o usuário não precisa mais de um medicamento cadastrado e deseja removê-lo permanentemente do sistema.

**Autores:** Usuário

**Pré-condição:** Deve existir ao menos um medicamento cadastrado na lista.

**Pós-condição:** O medicamento é removido do banco de dados e a lista é atualizada na interface.

**4. Editar medicamento**
O usuário modifica as informações de um medicamento já cadastrado.

Este caso de uso ocorre quando o usuário precisa alterar dados como dosagem, horários ou duração do tratamento de um medicamento existente.

**Autores:** Usuário

**Pré-condição:** Deve existir ao menos um medicamento cadastrado na lista.

**Pós-condição:** As informações do medicamento são atualizadas no banco de dados e refletidas na interface.

**5. Gerenciar perfis**
O usuário cria, edita e remove perfis para diferentes pessoas que utilizam medicamentos.

Este caso de uso ocorre quando o usuário precisa gerenciar medicamentos para múltiplas pessoas (família, pacientes), mantendo os dados separados por perfil.

**Autores:** Usuário

**Pré-condição:** O aplicativo está instalado e o usuário tem acesso às funcionalidades de perfil.

**Pós-condição:** Perfis são criados, modificados ou removidos conforme solicitado, com todos os medicamentos associados gerenciados adequadamente.

**6. Marcar dose como tomada**
O usuário registra que administrou uma dose específica de medicamento.

Este caso de uso ocorre quando o usuário toma um medicamento e deseja registrar a administração para controle de adesão.

**Autores:** Usuário

**Pré-condição:** Deve existir um evento de dose pendente para o medicamento.

**Pós-condição:** A dose é marcada como tomada com registro de timestamp real.

**7. Marcar dose como pulada**
O usuário registra que escolheu não tomar uma dose específica de medicamento.

Este caso de uso ocorre quando o usuário decide intencionalmente não administrar uma dose programada.

**Autores:** Usuário

**Pré-condição:** Deve existir um evento de dose pendente para o medicamento.

**Pós-condição:** A dose é marcada como pulada para rastreamento de adesão.

---
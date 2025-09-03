## 2 REQUISITOS FUNCIONAIS

### 2.1 RF-UC01 – Exibir Lista de Medicamentos na Tela Inicial

| Campo | Descrição |
|-------|-----------|
| **Função** | Exibir a lista de medicamentos cadastrados na tela inicial (Home). |
| **Descrição** | O sistema exibe de forma clara e imediata todos os medicamentos cadastrados, destacando os que devem ser ministrados no dia atual e seus horários. Os dados são recuperados do banco local (SQLite) e exibidos em cartões ordenados pelo horário da próxima dose. |
| **Entradas** | Dados persistidos no banco de dados local: nome, dosagem, horário da próxima dose, tipo do medicamento. |
| **Origem** | Banco de dados local (SQLite). |
| **Saída** | Lista de cartões representando medicamentos (nome, dosagem, horário, tipo). Caso não existam medicamentos, exibir estado vazio ("Nenhum medicamento cadastrado"). |
| **Destino** | Tela inicial (Home). |
| **Ação** | O usuário abre o aplicativo ou navega para a tela inicial. O sistema consulta o banco de dados e retorna os medicamentos cadastrados, ordenados pelo primeiro horário. O sistema exibe cada medicamento em um cartão com nome, dosagem, horário e tipo. Caso não haja dados, exibe o estado vazio. O usuário pode visualizar, excluir (swipe left) ou editar medicamentos. |
| **Pré-condição** | O aplicativo deve estar instalado e aberto. O banco local deve estar acessível para leitura. |
| **Pós-condição** | A tela inicial é exibida com a lista de medicamentos ordenada ou, se vazia, com o estado vazio. |
| **Efeitos colaterais** | Nenhum. Em caso de falha de leitura, uma mensagem de erro é exibida com opção de tentar novamente. |

### 2.2 RF-UC02 – Cadastrar Novo Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Permite o cadastro de novos medicamentos no sistema através de um fluxo *wizard* de múltiplas telas. |
| **Descrição** | Realiza o cadastro completo de um novo medicamento no sistema, coletando todas as informações necessárias através de um fluxo sequencial de telas especializadas, validando os dados e persistindo no banco de dados local. |
| **Entradas** | Nome do medicamento (texto, máximo 100 caracteres), tipo (seleção: comprimido, injeção, gotas, líquido, inalação, pó, outros), dosagem por dose (texto livre), doses em estoque (número inteiro >= 0), primeiro horário (formato HH:MM), intervalo entre doses (seleção em horas), duração do tratamento (número inteiro >= 0 dias ou uso constante). |
| **Origem** | Formulários de entrada distribuídos em 6 telas do fluxo *wizard*. |
| **Saída** | Confirmação de cadastro realizado e redirecionamento para a tela inicial com o novo medicamento visível na lista. |
| **Destino** | Banco de dados SQLite local (tabela medicamentos) e tela inicial (Home). |
| **Ação** | O usuário toca no botão "Adicionar Medicamento" na tela inicial. O sistema apresenta o fluxo *wizard*: Tela 1 - seleção do tipo; Tela 2 - inserção da dosagem; Tela 3 - quantidade em estoque; Tela 4 - horário da primeira dose; Tela 5 - intervalo entre doses; Tela 6 - duração do tratamento. Em cada tela, o usuário pode navegar com "Próximo"/"Anterior". Na última tela, ao tocar "Concluir", o sistema valida todos os dados, executa comando INSERT no banco SQLite e retorna à tela inicial com a lista atualizada. |
| **Pré-condição** | O aplicativo está na tela inicial (Home) e o banco de dados SQLite está acessível para escrita. |
| **Pós-condição** | Um novo registro de medicamento é criado no banco de dados e o usuário é redirecionado para a tela inicial onde o novo medicamento aparece na lista ordenada. |
| **Efeitos colaterais** | Em caso de falha na validação, os campos problemáticos são destacados em vermelho com mensagens de erro. Em caso de falha na persistência, é exibido *SnackBar* com mensagem "Falha ao salvar o medicamento. Tente novamente" e o usuário permanece na última tela com os dados preservados. |

### 2.3 RF-UC03 – Excluir Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir a exclusão de um medicamento cadastrado. |
| **Descrição** | O usuário pode remover medicamentos que não deseja mais manter na lista. A exclusão remove o registro do banco local e atualiza a tela inicial. |
| **Entradas** | Seleção do cartão de medicamento e gesto de exclusão (swipe left) ou botão de deletar. |
| **Origem** | Lista de medicamentos exibida na tela inicial. |
| **Saída** | Mensagem de confirmação de exclusão. Após confirmação, o medicamento é removido da lista e do banco de dados. |
| **Destino** | Tela inicial (Home). |
| **Ação** | O usuário arrasta o cartão de medicamento para a esquerda até revelar o ícone de lixeira. O sistema exibe um diálogo de confirmação de exclusão. O usuário confirma a exclusão. O sistema remove o registro do banco e atualiza a tela inicial. O medicamento deixa de ser exibido na lista. |
| **Pré-condição** | O medicamento deve estar previamente cadastrado. |
| **Pós-condição** | O medicamento é removido do banco e da tela inicial. |
| **Efeitos colaterais** | Nenhum. Caso a exclusão falhe, o sistema exibe mensagem de erro e mantém o medicamento na lista. |

### 2.4 RF-UC04 – Editar Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir a edição dos dados de um medicamento já cadastrado. |
| **Descrição** | O usuário pode modificar informações como nome, dosagem, horário ou duração do tratamento de um medicamento já existente. O sistema atualiza o banco de dados e reflete as mudanças na tela inicial. |
| **Entradas** | Dados modificados do medicamento: nome, dosagem, estoque, horário, intervalo, duração. |
| **Origem** | Lista de medicamentos exibida na tela inicial. |
| **Saída** | Registro atualizado no banco local e lista atualizada na tela inicial. |
| **Destino** | Tela inicial (Home). |
| **Ação** | O usuário seleciona um medicamento na lista e toca em "Editar". O sistema abre a tela de edição com os dados preenchidos. O usuário altera os campos desejados. O usuário confirma a alteração. O sistema valida e salva os novos dados no banco. O sistema retorna à Home e exibe a lista atualizada. |
| **Pré-condição** | O medicamento deve estar previamente cadastrado. |
| **Pós-condição** | O medicamento é atualizado no banco e a lista da Home exibe os dados modificados. |
| **Efeitos colaterais** | Nenhum. Caso a edição falhe, os dados antigos permanecem inalterados e uma mensagem de erro é exibida. |


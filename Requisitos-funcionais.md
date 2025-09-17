## 2 REQUISITOS FUNCIONAIS

## 2.1 RF-UC01 - Exibir Lista de Medicamentos na Tela Inicial

**Identificador:** RF-UC01

**Nome:** Exibir lista de medicamentos na tela inicial (Home)

**Ator primário:** Usuário

### 2.1.1 Interessados e seus Interesses

- **Usuário:** Visualizar de forma clara e imediata todos os medicamentos cadastrados, com foco nos que devem ser ministrados no dia atual e seus horários.
- **Sistema:** Recuperar os dados da tabela `prescriptions` do banco SQLite local, consultar especificamente os campos `id`, `name`, `dose_description`, `type`, `first_dose_time` e renderizar a interface de forma performática e acessível.

#### 2.1.2 Pré-condições

- O aplicativo está instalado e foi aberto pelo usuário.
- O banco de dados SQLite está acessível para leitura.
- A tabela `prescriptions` existe no banco de dados.

#### 2.1.3 Pós-condições

A tela inicial é exibida com uma lista de cartões (cards), cada um representando um medicamento cadastrado. A lista é ordenada por `first_dose_time` em ordem crescente e deve refletir com precisão os dados salvos na tabela `prescriptions`. Se não houver medicamentos, um estado vazio (*empty state*) é exibido com botão "Adicionar medicamento".

#### 2.1.4 Disparador

O usuário abre o aplicativo ou navega para a tela inicial (Home).

#### 2.1.5 Regras de Negócio (RN)

**RN01-Consulta:** O sistema deve executar a query SQL: `SELECT id, name, dose_description, type, first_dose_time FROM prescriptions ORDER BY first_dose_time ASC` para recuperar os medicamentos.

**RN02-Exibição:** Cada cartão deve mostrar: nome do medicamento (`name`), dosagem (`dose_description`), horário (`first_dose_time` no formato HH:MM) e tipo (`type`).

**RN03-Ordenação:** Os medicamentos devem ser listados em ordem crescente do horário da próxima dose (`first_dose_time`).

**RN04-Acessibilidade visual:** Cada elemento interativo (cartão, botão) deve ter área de toque mínima de 44x44 pixels.

**RN05-Estado vazio:** Caso a query retorne zero registros, a tela deve exibir um componente de estado vazio contendo mensagem "Nenhum medicamento cadastrado" e botão "Adicionar medicamento".

**RN06-Gestão de exclusão:** Para cada cartão de medicamento na lista, deve ser possível acionar uma ação de exclusão através do gesto de "arrastar para a esquerda" (*swipe left*).

#### 2.1.6 Fluxo Principal de Sucesso

1. O usuário abre o aplicativo.
2. O sistema executa a query: `SELECT id, name, dose_description, type, first_dose_time FROM prescriptions ORDER BY first_dose_time ASC` no banco SQLite local.
3. O sistema recebe a lista de medicamentos da consulta.
4. O sistema renderiza a tela inicial:
   - **Cenário 1 (com dados):** Para cada registro retornado, um cartão é criado exibindo: `name`, `dose_description`, `first_dose_time` (formatado como HH:MM) e `type`.
   - **Cenário 2 (sem dados):** O sistema exibe o estado vazio com mensagem e botão de adicionar.
5. O usuário visualiza sua lista de medicamentos ou o estado vazio.

#### 2.1.7 Fluxos Alternativos/Exceções

**FA01 - Estado vazio:** No passo 4.2 do fluxo principal, se a query retornar zero registros, o sistema segue para exibir o estado vazio.

**EX01 - Falha na consulta ao banco:**
- Se a query falhar (exceção SQLException), o sistema deve exibir um *SnackBar* na parte inferior da tela com a mensagem: "Falha ao carregar os medicamentos."
- Esta mensagem deve conter um botão "Tentar novamente" que, ao ser pressionado, repete a consulta ao banco de dados.

#### 2.1.8 Critérios de Aceite

**CA01:** Dado que 3 medicamentos estão cadastrados na tabela `prescriptions`, ao abrir o aplicativo, a home deve listar 3 cartões, ordenados por `first_dose_time`.

**CA02:** Dado que a tabela `prescriptions` está vazia, ao abrir o aplicativo, a home deve exibir o estado vazio com o botão "Adicionar medicamento".

**CA03:** Dado um medicamento na lista, ao arrastar seu cartão para a esquerda até revelar totalmente o ícone de lixeira e soltar, o diálogo de confirmação de exclusão deve ser exibido. Ao confirmar, o registro deve ser removido da tabela `prescriptions` usando `DELETE FROM prescriptions WHERE id = ?`.

**CA04:** O aplicativo deve executar os passos 1 a 5 do fluxo principal corretamente com o dispositivo em modo avião (*offline*).

## 2.2 RF-UC02 – Cadastrar novo medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Permite o cadastro de novos medicamentos no sistema através de um fluxo *wizard* de múltiplas telas. |
| **Descrição** | Realiza o cadastro completo de um novo medicamento no sistema, coletando todas as informações necessárias através de um fluxo sequencial de telas especializadas, validando os dados e persistindo no banco de dados local. |
| **Entradas** | Nome do medicamento (texto, máximo 100 caracteres), tipo (seleção: comprimido, injeção, gotas, líquido, inalação, pó, outros), dosagem por dose (texto livre), doses em estoque (número inteiro >= 0), primeiro horário (formato HH:MM), intervalo entre doses (seleção em horas), duração do tratamento (número inteiro >= 0 dias ou uso constante). |
| **Origem** | Formulários de entrada distribuídos em 6 telas do fluxo *wizard*. |
| **Saída** | Confirmação de cadastro realizado e redirecionamento para a tela inicial com o novo medicamento visível na lista. |
| **Destino** | Banco de dados SQLite local (tabela prescriptions) e tela inicial (Home). |
| **Ação** | O usuário toca no botão "Adicionar Medicamento" na tela inicial. O sistema apresenta o fluxo *wizard*: Tela 1 - seleção do nome e tipo; Tela 2 - inserção da dosagem; Tela 3 - quantidade em estoque; Tela 4 - horário da primeira dose; Tela 5 - intervalo entre doses; Tela 6 - duração do tratamento. Em cada tela, o usuário pode navegar com "Próximo"/"Anterior". Na última tela, ao tocar "Concluir", o sistema valida todos os dados, executa comando INSERT na tabela prescriptions e retorna à tela inicial com a lista atualizada. |
| **Pré-condição** | O aplicativo está na tela inicial (Home) e o banco de dados SQLite está acessível para escrita. A tabela prescriptions existe no banco de dados. |
| **Pós-condição** | Um novo registro de medicamento é criado na tabela prescriptions e o usuário é redirecionado para a tela inicial onde o novo medicamento aparece na lista ordenada. |
| **Efeitos colaterais** | Em caso de falha na validação, os campos problemáticos são destacados em vermelho com mensagens de erro. Em caso de falha na persistência, é exibido *SnackBar* com mensagem "Falha ao salvar o medicamento. Tente novamente" e o usuário permanece na última tela com os dados preservados. |

## 2.3 RF-UC03 – Excluir medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir a exclusão de um medicamento cadastrado. |
| **Descrição** | O usuário pode remover medicamentos que não deseja mais manter na lista. A exclusão remove o registro da tabela prescriptions no banco local e atualiza a tela inicial. |
| **Entradas** | Seleção do cartão de medicamento e gesto de exclusão (swipe left) para revelar ícone de lixeira. |
| **Origem** | Lista de medicamentos exibida na tela inicial (consulta: SELECT id, name, dose_description, type, first_dose_time FROM prescriptions ORDER BY first_dose_time ASC). |
| **Saída** | Mensagem de confirmação de exclusão. Após confirmação, o medicamento é removido da lista e da tabela prescriptions usando DELETE FROM prescriptions WHERE id = ?. |
| **Destino** | Tela inicial (Home) com lista atualizada. |
| **Ação** | O usuário arrasta o cartão de medicamento para a esquerda até revelar totalmente o ícone de lixeira. O sistema exibe um diálogo de confirmação: "Deseja excluir este medicamento?". O usuário confirma tocando "Sim". O sistema executa DELETE FROM prescriptions WHERE id = ? e remove o registro. A tela inicial é atualizada e o medicamento não aparece mais na lista. |
| **Pré-condição** | O medicamento deve estar previamente cadastrado na tabela prescriptions. O banco SQLite deve estar acessível para escrita. |
| **Pós-condição** | O medicamento é removido da tabela prescriptions e não é mais exibido na tela inicial. |
| **Efeitos colaterais** | Nenhum. Caso a exclusão falhe (SQLException), o sistema exibe SnackBar com "Erro ao excluir medicamento. Tente novamente" e mantém o medicamento na lista. |

### 2.4 RF-UC04 – Editar medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir a edição dos dados de um medicamento já cadastrado. |
| **Descrição** | O usuário pode modificar informações como nome, dosagem, horário ou duração do tratamento de um medicamento existente na tabela prescriptions. O sistema carrega os dados atuais, permite alterações e atualiza o registro no banco local. |
| **Entradas** | Dados modificados do medicamento: name, dose_description, type, stock, dose_interval, duration_treatment, first_dose_time. |
| **Origem** | Lista de medicamentos na tela inicial. Dados carregados com SELECT * FROM prescriptions WHERE id = ?. |
| **Saída** | Registro atualizado na tabela prescriptions usando UPDATE e lista atualizada na tela inicial. |
| **Destino** | Tabela prescriptions no banco SQLite e tela inicial (Home). |
| **Ação** | O usuário seleciona um medicamento na lista e toca em "Editar". O sistema executa SELECT * FROM prescriptions WHERE id = ? para carregar dados atuais. O sistema abre o wizard de edição (6 telas) com campos pré-preenchidos. O usuário altera os campos desejados navegando pelas telas. O usuário confirma tocando "Salvar alterações". O sistema valida os dados e executa UPDATE prescriptions SET name=?, dose_description=?, type=?, stock=?, dose_interval=?, is_continuous=?, duration_treatment=?, first_dose_time=?, updated_at=? WHERE id=?. O sistema retorna à Home com a lista atualizada. |
| **Pré-condição** | O medicamento deve estar previamente cadastrado na tabela prescriptions. O banco SQLite deve estar acessível para leitura e escrita. |
| **Pós-condição** | O medicamento é atualizado na tabela prescriptions com novo timestamp em updated_at. A lista da Home exibe os dados modificados. |
| **Efeitos colaterais** | Nenhum. Caso a edição falhe (SQLException), os dados antigos permanecem inalterados e um SnackBar com "Falha ao atualizar medicamento. Tente novamente" é exibido. |

---
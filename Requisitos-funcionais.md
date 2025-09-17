## 2 REQUISITOS FUNCIONAIS

### 2.1 RF-UC01 - Exibir Lista de Medicamentos na Tela Inicial

**Identificador:** RF-UC01

**Nome:** Exibir lista de medicamentos na tela inicial (Home)

**Ator primário:** Usuário

#### 2.1.1 Interessados e seus Interesses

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

**CA02:** Dado que a tabela `prescriptions` está vazia, ao abrir o aplicativo, a home deve exibir### 2.4 RF-UC04 – Editar medicamento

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

### 2.5 RF-UC05 – Gerenciar perfis

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir o gerenciamento completo de perfis de usuário para organizar medicamentos por pessoa. |
| **Descrição** | O usuário pode criar, editar e excluir perfis para diferentes pessoas que necessitam de medicamentos, mantendo as informações de cada uma separadas. A exclusão de perfil requer autenticação local (biometria, PIN) e remove todos os medicamentos associados através de CASCADE DELETE. |
| **Entradas** | Nome do perfil (texto, máximo 50 caracteres), foto do perfil (opcional, caminho de arquivo de imagem). Para exclusão: confirmação de autenticação biométrica ou PIN do dispositivo. |
| **Origem** | Tela de gerenciamento de perfis acessada via menu principal. Dados carregados com SELECT id, name, photo_path, created_at FROM profiles ORDER BY created_at DESC. |
| **Saída** | Registro criado/atualizado na tabela profiles usando INSERT/UPDATE. Para exclusão: DELETE FROM profiles WHERE id = ? (com CASCADE para prescriptions). |
| **Destino** | Tabela profiles no banco SQLite local. Em exclusão, também afeta tabela prescriptions (medicamentos associados removidos). |
| **Ação** | O usuário acessa "Gerenciar Perfis" no menu. O sistema executa SELECT id, name, photo_path, created_at FROM profiles ORDER BY created_at DESC e exibe lista ou estado vazio. Para criar: usuário toca "Adicionar Perfil", preenche formulário (nome obrigatório, foto opcional) e confirma. Sistema executa INSERT INTO profiles (name, photo_path, created_at, updated_at) VALUES (?, ?, ?, ?). Para editar: usuário seleciona perfil existente, modifica dados e confirma. Sistema executa UPDATE profiles SET name=?, photo_path=?, updated_at=? WHERE id=?. Para excluir: usuário seleciona perfil e toca "Excluir". Sistema solicita autenticação local (biometria/PIN). Após confirmação, executa DELETE FROM profiles WHERE id=? (CASCADE remove medicamentos). |
| **Pré-condição** | O aplicativo está na tela de gerenciamento de perfis. O banco SQLite está acessível para leitura e escrita. As tabelas profiles e prescriptions existem com FOREIGN KEY configurada. |
| **Pós-condição** | Perfil criado/atualizado na tabela profiles com timestamps apropriados. Para exclusão: perfil e todos medicamentos associados (profile_id = ?) removidos do banco. Lista de perfis atualizada na interface. |
| **Efeitos colaterais** | Para exclusão com falha na autenticação: SnackBar "Autenticação necessária para excluir perfil" e operação cancelada. Para falha na persistência: SnackBar "Falha ao salvar perfil. Tente novamente" e dados preservados no formulário. |

### 2.6 RF-UC06 – Marcar dose como tomada

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir que o usuário marque uma dose de medicamento como administrada. |
| **Descrição** | O usuário pode registrar que tomou uma dose específica de um medicamento, atualizando o status na tabela dose_events e registrando o horário real de administração para controle de adesão ao tratamento. |
| **Entradas** | Confirmação da administração da dose e timestamp atual do sistema para registrar horário real da tomada. |
| **Origem** | Lista de medicamentos na tela inicial ou notificações de lembrete. Query: SELECT id FROM dose_events WHERE prescription_id = ? AND status = 'pendente' AND scheduled_time <= NOW() ORDER BY scheduled_time ASC LIMIT 1. |
| **Saída** | Registro atualizado na tabela dose_events com status alterado para 'tomada' e taken_time preenchido. |
| **Destino** | Tabela dose_events no banco SQLite local. |
| **Ação** | O usuário visualiza medicamento com dose pendente na lista e toca no botão "Marcar como tomada" ou confirma através de notificação. O sistema identifica o próximo evento de dose pendente com SELECT id, scheduled_time FROM dose_events WHERE prescription_id = ? AND status = 'pendente' ORDER BY scheduled_time ASC LIMIT 1. O sistema executa UPDATE dose_events SET status = 'tomada', taken_time = ?, updated_at = ? WHERE id = ?. O sistema atualiza visualmente o status do medicamento na interface e pode decrementar estoque se configurado. |
| **Pré-condição** | Deve existir ao menos um evento de dose com status 'pendente' na tabela dose_events para o medicamento selecionado. O banco SQLite deve estar acessível para escrita. |
| **Pós-condição** | O evento de dose é atualizado com status 'tomada', taken_time com timestamp atual e updated_at atualizado. A interface reflete a mudança de status do medicamento. |
| **Efeitos colaterais** | Nenhum. Em caso de falha na atualização (SQLException), o sistema exibe SnackBar "Falha ao registrar dose. Tente novamente" e mantém status anterior. |

---
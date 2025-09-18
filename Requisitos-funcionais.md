# 2 REQUISITOS FUNCIONAIS

## 2.1 RF-UC01 - Exibir Lista de Medicamentos na Tela Inicial

| Campo | Descrição |
|-------|-----------|
| **Função** | Exibir lista de medicamentos na tela inicial (Home) |
| **Descrição** | Permite a visualização de todos os medicamentos cadastrados do perfil ativo na tela inicial, com informações essenciais de dosagem e horários. O sistema deve recuperar os dados da tabela prescriptions do banco SQLite local, filtrando pelo perfil selecionado, e renderizar a interface de forma performática e acessível. |
| **Entradas** | Seleção opcional de perfil específico para filtrar medicamentos. Se nenhum perfil selecionado, exibe todos os medicamentos. |
| **Origem** | Banco de dados SQLite local - tabela prescriptions com possível JOIN com tabela profiles. Query: `SELECT p.id, p.name, p.dose_description, p.type, p.first_dose_time, pr.name as profile_name FROM prescriptions p LEFT JOIN profiles pr ON p.profile_id = pr.id ORDER BY p.first_dose_time ASC` |
| **Saída** | Lista de cartões (cards) exibidos na tela inicial, cada um representando um medicamento com informações de nome, dosagem, horário e perfil associado. Estado vazio se não houver medicamentos. |
| **Destino** | Interface da tela inicial (Home) do aplicativo |
| **Ação** | O usuário abre o aplicativo ou navega para a tela inicial. O sistema executa query no banco SQLite para recuperar medicamentos. Para cada registro retornado, um cartão é criado exibindo nome, dosagem, horário (formato HH:MM) e indicador visual do perfil. Se query retornar zero registros, exibe estado vazio com botão "Adicionar medicamento". |
| **Pré-condição** | O aplicativo está instalado e foi aberto pelo usuário. Banco de dados SQLite acessível para leitura. Tabelas prescriptions e profiles existem no banco de dados. |
| **Pós-condição** | Tela inicial exibida com lista de medicamentos ordenada por first_dose_time em ordem crescente, incluindo indicação visual de perfis. Se não houver medicamentos, estado vazio é apresentado com opção de adicionar. |
| **Efeitos colaterais** | Em caso de falha na consulta (SQLException), sistema exibe SnackBar com mensagem "Falha ao carregar os medicamentos" e botão "Tentar novamente". Em caso de perfis órfãos (medicamentos sem perfil válido), sistema exibe perfil como "Sem perfil". |

## 2.2 RF-UC02 - Cadastrar Novo Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Cadastrar novo medicamento no sistema |
| **Descrição** | Permite o cadastro completo de um novo medicamento através de um fluxo wizard de múltiplas telas, incluindo seleção de perfil de destino. Coleta informações sobre nome, tipo, dosagem, estoque, horários, duração e associação com perfil, validando dados e persistindo no banco de dados local. |
| **Entradas** | Nome do medicamento (texto, máximo 100 caracteres), tipo (seleção: comprimido, injeção, gotas, líquido, inalação, pó, outros), dosagem por dose (texto livre), doses em estoque (número inteiro >= 0), primeiro horário (formato HH:MM), intervalo entre doses (seleção em horas), duração do tratamento (número inteiro >= 0 dias ou uso constante), seleção de perfil de destino. |
| **Origem** | Formulários de entrada distribuídos em 6 telas do fluxo wizard + tela de seleção de perfil. Lista de perfis disponíveis carregada com `SELECT id, name FROM profiles ORDER BY name ASC`. |
| **Saída** | Novo registro inserido na tabela prescriptions com profile_id associado. Confirmação de cadastro e redirecionamento para tela inicial com medicamento visível na lista do perfil correspondente. |
| **Destino** | Tabela prescriptions no banco SQLite local com campo profile_id preenchido. Tela inicial (Home) atualizada com novo medicamento. |
| **Ação** | Usuário toca "Adicionar Medicamento" na tela inicial. Sistema apresenta wizard: Tela 1 - seleção de perfil (obrigatório se perfis existem); Tela 2 - nome e tipo; Tela 3 - dosagem; Tela 4 - quantidade em estoque; Tela 5 - horário da primeira dose; Tela 6 - intervalo entre doses; Tela 7 - duração do tratamento. Em cada tela, usuário pode navegar com "Próximo"/"Anterior". Na última tela, ao tocar "Concluir", sistema valida dados e executa `INSERT INTO prescriptions (name, dose_description, type, stock, dose_interval, is_continuous, duration_treatment, first_dose_time, profile_id, created_at, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)`. |
| **Pré-condição** | Aplicativo na tela inicial (Home). Banco SQLite acessível para escrita. Tabelas prescriptions e profiles existem. Se nenhum perfil existe, sistema permite criar perfil padrão durante cadastro. |
| **Pós-condição** | Novo registro criado na tabela prescriptions com profile_id válido. Usuário redirecionado para Home onde novo medicamento aparece na lista ordenada do perfil correspondente. |
| **Efeitos colaterais** | Falha na validação: campos problemáticos destacados em vermelho com mensagens de erro. Falha na persistência: SnackBar "Falha ao salvar o medicamento. Tente novamente" e usuário permanece na última tela com dados preservados. Se profile_id inválido: medicamento salvo com profile_id NULL e exibido como "Sem perfil". |

## 2.3 RF-UC03 - Excluir Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Excluir medicamento cadastrado |
| **Descrição** | Permite a remoção de medicamentos que o usuário não deseja mais manter na lista. A exclusão remove o registro da tabela prescriptions no banco local, incluindo todos os eventos de dose associados (CASCADE), e atualiza a tela inicial. |
| **Entradas** | Seleção do cartão de medicamento através de gesto de exclusão (swipe left) para revelar ícone de lixeira. Confirmação de exclusão através de diálogo. |
| **Origem** | Lista de medicamentos exibida na tela inicial. Query: `SELECT p.id, p.name, p.dose_description, p.type, p.first_dose_time, pr.name as profile_name FROM prescriptions p LEFT JOIN profiles pr ON p.profile_id = pr.id ORDER BY p.first_dose_time ASC` |
| **Saída** | Registro removido da tabela prescriptions e dose_events associados. Lista atualizada na tela inicial sem o medicamento excluído. |
| **Destino** | Tabelas prescriptions e dose_events no banco SQLite (remoção CASCADE). Tela inicial (Home) com lista atualizada. |
| **Ação** | Usuário arrasta cartão de medicamento para esquerda até revelar totalmente ícone de lixeira. Sistema exibe diálogo de confirmação: "Deseja excluir este medicamento? Todos os registros de doses também serão removidos." Usuário confirma tocando "Sim". Sistema executa `DELETE FROM prescriptions WHERE id = ?` (CASCADE remove dose_events automaticamente). Tela inicial é atualizada e medicamento não aparece mais na lista. |
| **Pré-condição** | Medicamento previamente cadastrado na tabela prescriptions. Banco SQLite acessível para escrita. Foreign keys configuradas para CASCADE DELETE entre prescriptions e dose_events. |
| **Pós-condição** | Medicamento removido da tabela prescriptions junto com todos eventos de dose associados. Interface atualizada sem o medicamento excluído. |
| **Efeitos colaterais** | Falha na exclusão (SQLException): SnackBar "Erro ao excluir medicamento. Tente novamente" e medicamento mantido na lista. Se medicamento possui dose_events, todos são removidos em CASCADE. |

## 2.4 RF-UC04 - Editar Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Editar dados de medicamento existente |
| **Descrição** | Permite modificar informações de medicamentos já cadastrados, incluindo alteração do perfil associado. Sistema carrega dados atuais, permite alterações através do mesmo wizard de cadastro e atualiza registro no banco local. |
| **Entradas** | Dados modificados do medicamento: name, dose_description, type, stock, dose_interval, duration_treatment, first_dose_time, profile_id. |
| **Origem** | Lista de medicamentos na tela inicial com ação de editar. Dados carregados com `SELECT * FROM prescriptions WHERE id = ?`. Lista de perfis para alteração com `SELECT id, name FROM profiles ORDER BY name ASC`. |
| **Saída** | Registro atualizado na tabela prescriptions com novo profile_id se alterado. Lista atualizada na tela inicial refletindo mudanças e possível mudança de perfil. |
| **Destino** | Tabela prescriptions no banco SQLite com possível alteração de profile_id. Tela inicial (Home) com dados atualizados. |
| **Ação** | Usuário seleciona medicamento na lista e toca "Editar". Sistema executa `SELECT * FROM prescriptions WHERE id = ?` para carregar dados atuais. Sistema abre wizard de edição (7 telas) com campos pré-preenchidos, incluindo perfil atual selecionado. Usuário pode alterar qualquer campo, incluindo perfil de destino. Usuário confirma tocando "Salvar alterações". Sistema valida dados e executa `UPDATE prescriptions SET name=?, dose_description=?, type=?, stock=?, dose_interval=?, is_continuous=?, duration_treatment=?, first_dose_time=?, profile_id=?, updated_at=? WHERE id=?`. Sistema retorna à Home com lista atualizada. |
| **Pré-condição** | Medicamento previamente cadastrado na tabela prescriptions. Banco SQLite acessível para leitura e escrita. Tabelas prescriptions e profiles existem com foreign keys configuradas. |
| **Pós-condição** | Medicamento atualizado na tabela prescriptions com novo timestamp em updated_at e possível novo profile_id. Lista da Home exibe dados modificados no perfil correto (original ou novo). |
| **Efeitos colaterais** | Falha na edição (SQLException): dados antigos permanecem inalterados e SnackBar "Falha ao atualizar medicamento. Tente novamente". Se profile_id alterado para inválido: medicamento movido para "Sem perfil". Alteração de perfil move medicamento visualmente na lista. |

## 2.5 RF-UC05 - Gerenciar Perfis

| Campo | Descrição |
|-------|-----------|
| **Função** | Gerenciar perfis de usuário |
| **Descrição** | Permite o gerenciamento completo de perfis para organizar medicamentos por pessoa. Usuário pode criar, editar e excluir perfis, mantendo informações separadas. Exclusão requer autenticação local (biometria, PIN) e remove todos medicamentos associados através de CASCADE DELETE. |
| **Entradas** | Nome do perfil (texto, máximo 50 caracteres), foto do perfil (opcional, caminho de arquivo de imagem). Para exclusão: confirmação de autenticação biométrica ou PIN do dispositivo. |
| **Origem** | Tela de gerenciamento de perfis acessada via menu principal. Dados carregados com `SELECT id, name, photo_path, created_at FROM profiles ORDER BY created_at DESC`. |
| **Saída** | Registro criado/atualizado na tabela profiles usando INSERT/UPDATE. Para exclusão: `DELETE FROM profiles WHERE id = ?` (com CASCADE para prescriptions). Lista de perfis atualizada na interface. |
| **Destino** | Tabela profiles no banco SQLite local. Em exclusão, também afeta tabela prescriptions (medicamentos associados removidos via CASCADE). |
| **Ação** | Usuário acessa "Gerenciar Perfis" no menu. Sistema executa `SELECT id, name, photo_path, created_at FROM profiles ORDER BY created_at DESC` e exibe lista ou estado vazio. **Para criar:** usuário toca "Adicionar Perfil", preenche formulário (nome obrigatório, foto opcional) e confirma. Sistema executa `INSERT INTO profiles (name, photo_path, created_at, updated_at) VALUES (?, ?, ?, ?)`. **Para editar:** usuário seleciona perfil existente, modifica dados e confirma. Sistema executa `UPDATE profiles SET name=?, photo_path=?, updated_at=? WHERE id=?`. **Para excluir:** usuário seleciona perfil e toca "Excluir". Sistema solicita autenticação local (biometria/PIN). Após confirmação, executa `DELETE FROM profiles WHERE id = ?` (CASCADE remove medicamentos). |
| **Pré-condição** | Aplicativo na tela de gerenciamento de perfis. Banco SQLite acessível para leitura e escrita. Tabelas profiles e prescriptions existem com FOREIGN KEY configurada com CASCADE DELETE. |
| **Pós-condição** | Perfil criado/atualizado na tabela profiles com timestamps apropriados. Para exclusão: perfil e todos medicamentos associados (profile_id = ?) removidos do banco. Lista de perfis atualizada na interface. |
| **Efeitos colaterais** | Falha na autenticação para exclusão: SnackBar "Autenticação necessária para excluir perfil" e operação cancelada. Falha na persistência: SnackBar "Falha ao salvar perfil. Tente novamente" e dados preservados no formulário. Exclusão de perfil com medicamentos mostra aviso: "Este perfil possui X medicamentos que também serão excluídos". |

## 2.6 RF-UC06 - Marcar Dose como Tomada

| Campo | Descrição |
|-------|-----------|
| **Função** | Marcar dose de medicamento como administrada |
| **Descrição** | Permite registrar que uma dose específica de medicamento foi administrada, atualizando status na tabela dose_events e registrando horário real para controle de adesão ao tratamento. Funciona com medicamentos de todos os perfis. |
| **Entradas** | Confirmação da administração da dose e timestamp atual do sistema para registrar horário real da tomada. |
| **Origem** | Lista de medicamentos na tela inicial ou notificações de lembrete. Query: `SELECT de.id, de.scheduled_time, p.name, pr.name as profile_name FROM dose_events de JOIN prescriptions p ON de.prescription_id = p.id LEFT JOIN profiles pr ON p.profile_id = pr.id WHERE de.status = 'pendente' AND de.scheduled_time <= datetime('now') ORDER BY de.scheduled_time ASC LIMIT 1` |
| **Saída** | Registro atualizado na tabela dose_events com status 'tomada' e taken_time preenchido. Interface atualizada mostrando status do medicamento no perfil correspondente. |
| **Destino** | Tabela dose_events no banco SQLite local. Interface da tela inicial com status atualizado por perfil. |
| **Ação** | Usuário visualiza medicamento com dose pendente na lista (independente do perfil) e toca "Marcar como tomada" ou confirma através de notificação. Sistema identifica próximo evento de dose pendente com query JOIN para obter informações do perfil. Sistema executa `UPDATE dose_events SET status = 'tomada', taken_time = datetime('now'), updated_at = datetime('now') WHERE id = ?`. Sistema atualiza visualmente status do medicamento na interface, incluindo indicador de perfil. |
| **Pré-condição** | Existe ao menos um evento de dose com status 'pendente' na tabela dose_events. Banco SQLite acessível para escrita. Foreign keys entre dose_events, prescriptions e profiles configuradas. |
| **Pós-condição** | Evento de dose atualizado com status 'tomada', taken_time com timestamp atual e updated_at atualizado. Interface reflete mudança de status no perfil correto. |
| **Efeitos colaterais** | Falha na atualização (SQLException): SnackBar "Falha ao registrar dose. Tente novamente" e status anterior mantido. Se medicamento não possui perfil válido, ação funciona normalmente mas exibe "Sem perfil". |

## 2.7 RF-UC07 - Marcar Dose como Pulada

| Campo | Descrição |
|-------|-----------|
| **Função** | Marcar dose de medicamento como intencionalmente pulada |
| **Descrição** | Permite registrar que usuário escolheu não tomar uma dose específica de medicamento, atualizando status na tabela dose_events para 'pulada'. Permite rastreamento de adesão e motivos de não administração por perfil. |
| **Entradas** | Confirmação de que a dose foi pulada intencionalmente. Opcionalmente, motivo da não administração (campo notes). |
| **Origem** | Lista de medicamentos na tela inicial ou notificações de lembrete. Query: `SELECT de.id, de.scheduled_time, p.name, pr.name as profile_name FROM dose_events de JOIN prescriptions p ON de.prescription_id = p.id LEFT JOIN profiles pr ON p.profile_id = pr.id WHERE de.status = 'pendente' AND de.scheduled_time <= datetime('now') ORDER BY de.scheduled_time ASC LIMIT 1` |
| **Saída** | Registro atualizado na tabela dose_events com status 'pulada' e timestamp de atualização. Interface mostrando status atualizado no perfil correspondente. |
| **Destino** | Tabela dose_events no banco SQLite local. Interface da tela inicial com status atualizado por perfil. |
| **Ação** | Usuário visualiza medicamento com dose pendente na lista (qualquer perfil) e toca "Marcar como pulada" ou confirma através de notificação. Sistema pode exibir diálogo opcional para registrar motivo. Sistema identifica próximo evento de dose pendente com query JOIN para informações de perfil. Sistema executa `UPDATE dose_events SET status = 'pulada', updated_at = datetime('now') WHERE id = ?`. Sistema atualiza visualmente status do medicamento na interface com indicação de perfil. |
| **Pré-condição** | Existe ao menos um evento de dose com status 'pendente' na tabela dose_events. Banco SQLite acessível para escrita. Foreign keys entre tabelas configuradas adequadamente. |
| **Pós-condição** | Evento de dose atualizado com status 'pulada' e updated_at com timestamp atual. Interface reflete mudança de status no perfil correto do medicamento. |
| **Efeitos colaterais** | Falha na atualização (SQLException): SnackBar "Falha ao registrar dose pulada. Tente novamente" e status anterior mantido. Medicamento sem perfil válido funciona normalmente mas exibe "Sem perfil". |

---

# 4. Requisitos Funcionais

## 4.1. RF01: Exibir Lista de Medicamentos na Tela Inicial

| Campo | Descrição |
|-------|-----------|
| **Função** | Exibir lista de medicamentos do perfil ativo na tela inicial |
| **Descrição** | O sistema deve permitir a visualização de todos os medicamentos cadastrados associados ao perfil atualmente selecionado. A lista deve apresentar informações essenciais de cada medicamento de forma clara e organizada, com performance adequada mesmo com grande quantidade de dados. |
| **Entradas** | Seleção opcional de perfil específico através do toque no nome do perfil no AppBar. Se nenhum perfil for explicitamente selecionado, o sistema utiliza o último perfil ativo da sessão anterior recuperado do SharedPreferences. |
| **Origem** | Dados obtidos do provider MedicationProvider que observa Stream do repositório PrescriptionRepository. O provider mantém lista _prescriptionList atualizada automaticamente através de watchAllPrescriptionsForUser(userId) que consulta tabela prescriptions WHERE user_id = ? através do Drift. |
| **Saída** | Lista visual de cartões (DoseEventCard widgets) renderizados na HomeScreen organizados por status. Cada cartão exibe: horário agendado (scheduledTime formatado como HH:mm), nome do medicamento (prescription.name), descrição da dosagem (prescription.doseDescription), imagem se disponível (prescription.imagePath), status visual (ícone pendente/tomada/pulada), e indicador de dose atrasada (fundo laranja claro se isOverdue). Lista ordenada por prioridade: doses atrasadas primeiro (pendentes com horário passado), depois pendentes futuras, depois completas (tomadas/puladas). Se consulta não retornar registros, exibe TutorialDoseCardPlaceholder durante tutorial ou mensagem "Nenhuma dose para este dia." após tutorial. |
| **Destino** | Interface da HomeScreen renderizada através do Consumer<MedicationProvider> que reconstrói automaticamente quando provider.doseEventsForDay muda. Estado mantido em memória pelo provider que observa Streams reativos. |
| **Ação** | Quando usuário abre aplicativo ou navega para HomeScreen, AppInitializer aguarda UserProvider.initializationDone (Completer) para garantir carregamento de perfis. UserProvider carrega todos perfis via watchAllUsers Stream e seleciona último ativo do SharedPreferences (chave 'last_active_user_id'). MedicationProvider observa mudanças em UserProvider e carrega medicamentos do perfil ativo via watchAllPrescriptionsForUser mantendo _prescriptionList. Simultaneamente, provider carrega doses do dia através de fetchDoseEventsForDay que cria Stream watchDoseEventsForDay filtrando por userId e data (startOfDay até endOfDay) com JOIN em prescriptions. Para cada registro retornado como DoseEventWithPrescription, sistema aplica _sortDoseEvents que ordena por: 1) _getDosePriority (atrasadas=2, pendentes=1, completas=3), 2) scheduledTime crescente. HomeScreen renderiza Consumer<MedicationProvider> que reconstrói quando doseEventsForDay muda. Para cada dose, sistema verifica se está atrasada (scheduledTime < now && status == pendente) e passa isOverdue=true para DoseEventCard. Sistema insere separadores textuais ("Atrasadas" em laranja, "Pendentes", "Tomadas") quando status muda entre itens consecutivos. Se lista vazia e _showTutorialPlaceholder=true, renderiza TutorialDoseCardPlaceholder envolvido em Showcase para tutorial. |
| **Pré-condição** | - O aplicativo está instalado no dispositivo (Android 8.0+ API 26 ou iOS 12.0+)<br>- Usuário completou onboarding ou "Perfil Principal" foi criado automaticamente<br>- Banco de dados SQLite está acessível para operações de leitura<br>- Tabelas prescriptions, users e dose_events existem com schema versão 7<br>- Existe pelo menos um perfil cadastrado na tabela users<br>- UserProvider completou inicialização (initializationDone) |
| **Pós-condição** | - HomeScreen renderizada completamente com lista de doses do dia selecionado<br>- Doses ordenadas por prioridade (atrasadas, pendentes, completas) e horário<br>- Cada dose exibe perfil associado através de user_id do medicamento<br>- Doses atrasadas destacadas com fundo laranja claro (Colors.orange.shade50)<br>- Separadores textuais inseridos entre mudanças de status<br>- Se lista vazia, estado apropriado exibido (tutorial ou mensagem padrão)<br>- Performance de renderização atende requisito de ≤ 300ms conforme RNF05<br>- Lista permanece observando mudanças via Streams reativos |
| **Efeitos colaterais** | Em caso de falha na consulta ao banco (SQLException, DatabaseException), MedicationProvider captura exceção no listen(), registra log em modo debug via debugPrint(), e mantém lista anterior sem atualizar (nenhum SnackBar exibido - tratamento silencioso). Se existirem medicamentos com user_id referenciando perfil inexistente (órfão por inconsistência de dados), watchDoseEventsForDay com INNER JOIN não retorna esses registros (filtrados automaticamente). Se _showTutorialPlaceholder=true mas tutorial já foi concluído (flag 'home_tutorial_concluido'), placeholder ainda é exibido até hideTutorialPlaceholder() ser chamado. |

## 4.2. RF02: Cadastrar Novo Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Cadastrar novo medicamento no sistema associado ao perfil ativo |
| **Descrição** | O sistema deve permitir o cadastro completo de um novo medicamento através de um fluxo wizard de múltiplas etapas sequenciais (PageView), coletando todas as informações necessárias de forma organizada e validando dados antes da persistência. Número de telas varia dinamicamente: 8 telas se tratamento recorrente (não dose única), 6 telas se dose única. |
| **Entradas** | Fluxo wizard com telas sequenciais coletando:<br>**Tela 0:** Nome do medicamento (String, 1-50 caracteres, TextFormField com maxLength=50) e imagem opcional (via ImagePicker com ImageSource.camera ou ImageSource.gallery)<br>**Tela 1:** Tipo (ChoiceChip: Comprimido, Injeção, Gotas, Líquido, Inalação, Pó, Outros com TextField customizado se Outros)<br>**Tela 2:** Quantidade da dose (TextField numérico maxLength=4) e unidade (DropdownButtonFormField com _allDoseUnits pré-selecionada via _preselectDoseUnit baseado em _medicationTypeToUnitMap)<br>**Tela 3:** Estoque (TextField numérico maxLength=6 ou SwitchListTile "Não controlar estoque" que define stock=-1)<br>**Tela 4:** Data primeira dose (DatePicker) e horário (TimePicker) com CheckboxListTile "Uma dose apenas" que define _isSingleDose<br>**Se !_isSingleDose:**<br>**Tela 5:** Intervalo (Card com InkWell abrindo _showIntervalPickerModal que valida valor > 0 com Form e permite escolher unidade via SegmentedButton em duas linhas: Horas/Dias e Semanas/Meses)<br>**Tela 6:** Duração (TextField numérico maxLength=3 + DropdownButtonFormField unidade ou SwitchListTile "Uso constante" definindo _isContinuous)<br>**Tela final:** Observações (TextField multiline maxLength=500, opcional) |
| **Origem** | FormuláriosPageView distribuídos no AddMedicationScreen exibido via showModalBottomSheet. Perfil de destino é sempre o perfil ativo do UserProvider (activeUser), não há seleção manual de perfil durante cadastro. Controllers gerenciam estado temporário: _nameController, _doseQuantityController, _stockController, _treatmentLengthController, _notesController. Estados booleanos: _isSingleDose, _isContinuous, _dontTrackStock. ImagePicker acessa galeria/câmera para _imagePath. |
| **Saída** | Novo registro inserido na tabela prescriptions via PrescriptionRepository.addPrescription(). Campos preenchidos: name (de _nameController), doseDescription (construído como "${_doseQuantityController.text} $_selectedDoseUnit"), type (de _selectedType ou _customTypeController se Outros), stock (de _stockController parseado ou -1 se _dontTrackStock), firstDoseTime (DateTime construído combinando _selectedFirstDoseDate + _selectedHour/_selectedMinute), intervalValue (_isSingleDose ? 0 : _intervalValue), intervalUnit (_isSingleDose ? 'Dias' : _selectedIntervalUnit), isContinuous (_isSingleDose ? false : _isContinuous), durationTreatment (_isSingleDose ? 1 : _isContinuous ? null : parseado de _treatmentLengthController), unitTreatment (_isSingleDose ? 'Dias' : _isContinuous ? null : _selectedTreatmentUnit), notes (de _notesController), imagePath (_imagePath copiado para ApplicationDocumentsDirectory com nome único), userId (de UserProvider.activeUser.id), enableNotifications (true padrão), notifyOnTime (true padrão), updatedAt/createdAt (DateTime.now() e CURRENT_TIMESTAMP). Sistema retorna ID do registro inserido. Após inserção bem-sucedida, MedicationProvider._generateAndInsertDoseEvents cria eventos na tabela dose_events: se intervalValue=0 cria 1 evento, senão loop calculando nextDoseTime via _calculateNextDoseTime até endDate calculado por _calculateTreatmentEndDate. Mensagem "Medicamento cadastrado" não exibida via SnackBar (modal simplesmente fecha). Navegação: Navigator.pop(context) fecha modal retornando para HomeScreen. |
| **Destino** | Tabela prescriptions através do método MedicationProvider.addPrescription() que chama PrescriptionRepository.addPrescription() executando INSERT via Drift. Tabela dose_events populada automaticamente via DoseEventRepository.addDoseEvent() em loop. Após inserção, HomeScreen atualiza automaticamente pois MedicationProvider observa Stream watchAllPrescriptionsForUser que emite novo evento. |
| **Ação** | Quando usuário toca botão FAB "+" na HomeScreen (FloatingActionButton.centerDocked), sistema chama showModalBottomSheet com AddMedicationScreen(key: ValueKey('add_new_medication')). Modal renderiza AppBar com título "Adicionar Medicamento" e FormProgressBar mostrando progresso atual. Sistema inicializa _pageController controlando PageView e currentPage=0. Sistema constrói lista dinâmica de telas através de _buildFormPages() que retorna 6-8 widgets dependendo de _isSingleDose. Para cada tela, usuário preenche dados e sistema valida através de _validatePage() que verifica: tela 0 (nome não vazio), tela 1 (tipo selecionado e se Outros tem customType), tela 2 (quantidade > 0), tela 3 (_dontTrackStock OU stock não vazio), tela 4/5/final (sempre true), tela 6 (_isContinuous OU duration não vazio). Botão "Próximo" habilitado apenas se _isPageValid=true. Ao tocar "Próximo", sistema chama _pageController.nextPage() com animação 300ms e _handleFocusRequest(pageIndex+1) que foca próximo campo após 400ms delay. Se tela 1 e passou para tela 2, sistema chama _preselectDoseUnit() que define _selectedDoseUnit baseado em _medicationTypeToUnitMap[_selectedType]. Na tela final (índice = formPages.length-1), botão muda para "Salvar Medicamento" que chama _onSave(). _onSave() constrói PrescriptionCompanion com todos dados, determina finalType (se Outros usa customType senão usa _selectedType), constrói firstDoseDateTime combinando data+hora, constrói doseDescription concatenando quantidade+unidade, e chama provider.addPrescription(prescriptionCompanion) que adiciona userId via copyWith e insere no banco. Após inserção, provider chama _generateAndInsertDoseEvents que: se intervalValue=0 cria 1 DoseEvent, senão calcula endDate via _calculateTreatmentEndDate (se !isContinuous usa duration+unit, senão +365 dias), loop while nextDoseTime < endDate criando DoseEvents e incrementando via _calculateNextDoseTime (switch em intervalUnit: Horas +hours, Dias +days, Semanas +days*7, Meses +months com DateTime constructor). Navigator.pop fecha modal. |
| **Pré-condição** | - Aplicativo na HomeScreen<br>- Banco SQLite acessível para escrita<br>- Tabelas prescriptions, dose_events e users existem com schema v7<br>- Existe pelo menos um perfil cadastrado (UserProvider.activeUser != null)<br>- PermissãoImagePicker concedida para galeria/câmera (solicitada em runtime)<br>- Espaço em disco suficiente para salvar imagem |
| **Pós-condição** | - Novo registro criado na tabela prescriptions com ID único autoincremental<br>- Campo user_id preenchido com ID do perfil ativo<br>- Todos campos obrigatórios preenchidos conforme validações<br>- Campos enableNotifications=true, notifyOnTime=true por padrão<br>- Se imagem selecionada, arquivo copiado para ApplicationDocumentsDirectory<br>- Eventos de doses criados na tabela dose_events (1 se dose única, múltiplos se recorrente)<br>- Timestamps created_at e updated_at preenchidos<br>- Usuário retorna para HomeScreen com medicamento visível na lista do dia se houver dose agendada para hoje<br>- MedicationProvider._prescriptionList atualizado via Stream |
| **Efeitos colaterais** | Se validação falhar em qualquer tela, campo com erro não gera errorText mas botão "Próximo" permanece desabilitado visualmente (sem feedback explícito). Usuário permanece na tela atual com dados preservados em controllers. Se falha na persistência (SQLException), provider não captura exceção (sem try-catch em addPrescription), causando erro não tratado que pode crashar app. Se ImagePicker retorna null (usuário cancelou), _imagePath permanece null e medicamento é salvo sem imagem. Se _dontTrackStock=true, stock=-1 é salvo indicando "não controlar". Se _isSingleDose=true, intervalValue=0, durationTreatment=1, unitTreatment='Dias' são forçados. Se _isContinuous=true, durationTreatment=null e unitTreatment=null. Se intervalo inválido no modal (Form validation falha), modal não fecha e usuário deve corrigir. Se nome vazio ou tipo não selecionado, wizard não permite avançar. FocusNodes automaticamente focados via _handleFocusRequest com delay de 400ms, exceto última tela que foca _notesFocusNode. |

## 4.3. RF03: Excluir Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Remover permanentemente medicamento do sistema incluindo histórico de doses |
| **Descrição** | O sistema deve permitir a remoção segura de medicamentos cadastrados, com confirmação do usuário através de AlertDialog e exclusão em cascata de todos os dados relacionados através de constraints CASCADE do SQLite. Não requer autenticação biométrica (diferente de exclusão de perfil). |
| **Entradas** | Gesto de swipe (arrastar) para esquerda no DoseEventCard revelando Container vermelho com Icon de lixeira através de Dismissible widget, OU seleção de "Excluir Medicamento" no menu de três pontos do DoseDetailsModal. Confirmação através de AlertDialog com botões "Cancelar" (retorna false) e "Sim, Excluir" (retorna true). |
| **Origem** | Medicamento selecionado da lista de doseEventsForDay na HomeScreen através de índice ou do DoseDetailsModal aberto via _showDoseDetails. Objeto DoseEventWithPrescription em memória fornece prescription.id usado para exclusão. |
| **Saída** | Registro removido permanentemente da tabela prescriptions via DELETE WHERE id=?. Todos os registros relacionados na tabela dose_events removidos automaticamente via CASCADE DELETE configurado na foreign key. DoseEventCard removido da lista com animação (Dismissible). Nenhum SnackBar de confirmação exibido (exclusão silenciosa após confirmação). |
| **Destino** | Tabela prescriptions (registro removido) através do método MedicationProvider.deletePrescription(id) que chama PrescriptionRepository.deletePrescription(id) executando DELETE via Drift. Tabela dose_events (registros relacionados removidos automaticamente via CASCADE). HomeScreen atualizada automaticamente pois MedicationProvider observa Stream watchAllPrescriptionsForUser que emite evento após DELETE. |
| **Ação** | **Fluxo via Dismissible:** Quando usuário arrasta DoseEventCard para esquerda, Dismissible widget com direction=DismissDirection.endToStart renderiza secondaryBackground vermelho com Icon delete. Ao soltar, callback confirmDismiss é acionado com direction. Sistema verifica if direction == DismissDirection.endToStart (exclusão) vs startToEnd (edição). Para exclusão, sistema chama _handleDelete(context, provider, prescription) assíncrono. _handleDelete exibe AlertDialog com icon=Icons.delete_forever_rounded cor error, título "Confirmar Exclusão", content RichText formatado destacando prescription.name em negrito dentro de texto explicativo, actions Column com ElevatedButton "Sim, Excluir" (cor error) e OutlinedButton "Cancelar". Usuário toca "Sim, Excluir", dialog retorna Navigator.pop(true). Sistema recebe confirm=true, chama provider.deletePrescription(prescription.id) que executa await database.prescriptionsDao.deletePrescription(id). DAO executa (delete(prescriptions)..where((t) => t.id.equals(id))).go() retornando affected_rows. SQLite automaticamente executa CASCADE DELETE em dose_events. Stream watchAllPrescriptionsForUser detecta mudança, emite novo evento, MedicationProvider._prescriptionList atualizado, Consumer reconstrói HomeScreen sem o medicamento. confirmDismiss retorna false para evitar animação padrão do Dismissible. **Fluxo via DoseDetailsModal:** No modal aberto via showModalBottomSheet, usuário toca Ícone de lixeira na barra de ações inferior. Callback onDelete fecha modal via Navigator.pop e chama _handleDelete com mesma lógica acima. |
| **Pré-condição** | - Medicamento existe na tabela prescriptions<br>- Banco SQLite acessível para escrita<br>- Foreign keys habilitadas (PRAGMA foreign_keys = ON configurado em LazyDatabase)<br>- Constraint ON DELETE CASCADE configurada em dose_events.prescription_id<br>- Usuário visualizando lista na HomeScreen ou DoseDetailsModal aberto |
| **Pós-condição** | - Registro removido da tabela prescriptions<br>- Registros relacionados removidos da dose_events via CASCADE<br>- Medicamento não aparece mais em prescriptionList nem doseEventsForDay<br>- Lista reordenada automaticamente via Stream<br>- Se era único medicamento do dia, exibe "Nenhuma dose para este dia."<br>- _eventsByDay Map atualizado removendo entradas do medicamento |
| **Efeitos colaterais** | Se usuário arrasta para direita (startToEnd), sistema chama _navigateToEditScreen abrindo AddMedicationScreen em modo edição com prescription pré-preenchida. Se falha na exclusão (SQLException não capturado), erro pode propagar causando crash. Se usuário cancela AlertDialog (toca "Cancelar" ou fora do dialog), confirmDismiss retorna false, Dismissible reverte posição com animação, medicamento permanece na lista. Se medicamento possui dose_events relacionados (sempre tem se não for recém-criado), todos são removidos em cascata sem logs ou feedback. Se outro usuário/provider tentasse acessar doses deletadas entre DELETE e Stream update, receberia lista vazia (race condition improvável devido a natureza local single-user do app). Se prescription.id inválido (não existe), DELETE retorna affected_rows=0 mas sem tratamento de erro específico. |

## 4.4. RF04: Editar Medicamento Existente

| Campo | Descrição |
|-------|-----------|
| **Função** | Editar informações de medicamento já cadastrado mantendo perfil associado |
| **Descrição** | O sistema deve permitir a modificação de todas as informações de um medicamento existente através do mesmo fluxo wizard do cadastro, mas com dados pré-preenchidos. Perfil associado (user_id) não pode ser alterado - medicamento sempre pertence ao mesmo perfil. Após salvar, doses futuras são recalculadas. |
| **Entradas** | Seleção do medicamento através de: swipe para direita no DoseEventCard (Dismissible direction=startToEnd), ou toque em "Editar" no DoseDetailsModal. Mesmo conjunto de dados do cadastro (RF02) mas com todos campos pré-preenchidos via _prefillFields(). Controllers inicializados com valores atuais do prescription. |
| **Origem** | Medicamento selecionado via DoseEventWithPrescription da lista doseEventsForDay. Dados completos carregados diretamente do objeto prescription em memória (não há busca adicional ao banco). AddMedicationScreen recebe prescription não-nulo via construtor: AddMedicationScreen(key: ValueKey(prescription.id), prescription: prescription). |
| **Saída** | Registro atualizado na tabela prescriptions via UPDATE WHERE id=? com novos valores nos campos modificados. Campo updated_at automaticamente atualizado para DateTime.now(). Doses futuras (scheduled_time >= hoje) deletadas via deleteFutureDoseEventsForPrescription e recriadas via _generateAndInsertDoseEvents com novos parâmetros. Medicamento permanece associado ao mesmo user_id (imutável). Modal fecha com Navigator.pop(context) sem SnackBar de confirmação. |
| **Destino** | Tabela prescriptions através do método MedicationProvider.updatePrescription(id, companion) que: 1) chama PrescriptionRepository.updatePrescription executando UPDATE via Drift, 2) deleta doses futuras via DoseEventRepository.deleteFutureDoseEventsForPrescription, 3) recarrega prescription via getPrescriptionById, 4) recria doses via _generateAndInsertDoseEvents. HomeScreen atualizada automaticamente via Streams. |
| **Ação** | **Abertura:** Usuário arrasta card para direita OU toca "Editar" no modal. Sistema chama _navigateToEditScreen(prescription) que executa showModalBottomSheet com AddMedicationScreen(key: ValueKey(prescription.id), prescription: prescription). Modal detecta prescription != null no initState e chama _prefillFields(). **Preenchimento:** _prefillFields popula todos controllers e estados: _imagePath = p.imagePath, _nameController.text = p.name, _doseQuantityController.text = primeira palavra de p.doseDescription.split(' '), _selectedDoseUnit = resto de doseDescription, _selectedType = p.type (se em _medicationTypes) senão 'Outros' + _customTypeController.text = p.type, _isSingleDose = (p.intervalValue == 0), _dontTrackStock = (p.stock == -1), _stockController.text = p.stock.toString() se >= 0, _selectedFirstDoseDate/Hour/Minute = p.firstDoseTime, _intervalValue = p.intervalValue, _selectedIntervalUnit = p.intervalUnit, _isContinuous = p.isContinuous, _treatmentLengthController.text = p.durationTreatment?.toString(), _selectedTreatmentUnit = p.unitTreatment, _notesController.text = p.notes. **Navegação:** Usuário navega pelas mesmas 6-8 telas modificando dados. Validações idênticas ao cadastro. AppBar título muda para "Editar Medicamento". **Salvamento:** Na tela final, botão exibe "Salvar Medicamento". Ao tocar, _onSave() detecta widget.prescription != null (modo edição). Sistema constrói PrescriptionCompanion com TODOS campos (não apenas modificados - full update). Sistema adiciona userId do prescription original via copyWith(userId: Value(widget.prescription!.userId)) garantindo que perfil não muda. Sistema chama provider.updatePrescription(widget.prescription!.id, finalCompanion). **Update:** MedicationProvider.updatePrescription executa: 1) await database.prescriptionsDao.updatePrescription(companion.copyWith(id: Value(id))) que faz UPDATE completo, 2) await database.doseEventsDao.deleteFutureDoseEventsForPrescription(id) que deleta WHERE prescription_id=id AND scheduled_time >= startOfToday usando (delete(doseEvents)..where...).go(), 3) reloadedPrescription = await database.prescriptionsDao.getPrescriptionById(id) para obter dados atualizados do banco, 4) await _generateAndInsertDoseEvents(reloadedPrescription) que recria doses com novos parâmetros. Navigator.pop fecha modal. |
| **Pré-condição** | - Medicamento existe na tabela prescriptions<br>- Banco SQLite acessível para leitura e escrita<br>- Tabelas prescriptions e dose_events existem<br>- ID do medicamento é válido (prescription.id não-nulo)<br>- Perfil associado (user_id) ainda existe |
| **Pós-condição** | - Registro atualizado na tabela prescriptions com todos campos<br>- Campo updated_at com novo timestamp<br>- user_id mantém valor original (imutável)<br>- Doses futuras (>= hoje) deletadas e recriadas com novos parâmetros<br>- Doses passadas (< hoje) preservadas intactas para manter histórico<br>- Medicamento na lista do perfil correto (não muda)<br>- Lista reflete mudanças via Stream watchAllPrescriptionsForUser<br>- _eventsByDay Map atualizado com novas doses |
| **Efeitos colaterais** | Se falha na edição (SQLException), transação não é atômica - UPDATE pode ter sucesso mas DELETE de doses falhar, deixando dados inconsistentes. Se usuário altera intervalValue ou firstDoseTime, doses futuras são completamente recriadas, perdendo qualquer customização manual (ex: reagendamentos). Se doses passadas ficaram "órfãs" por bug, não são afetadas pois DELETE filtra por >= hoje. Se falha ao recarregar via getPrescriptionById (id inválido), _generateAndInsertDoseEvents recebe prescription desatualizado. Se imagem alterada, arquivo antigo não é deletado do filesystem (memory leak de imagens). didUpdateWidget detecta mudança em widget.prescription e rechama _prefillFields, permitindo editar mesmo medicamento múltiplas vezes sem fechar modal. |

## 4.5. RF05: Criar Novo Perfil

| Campo | Descrição |
|-------|-----------|
| **Função** | Cadastrar novo perfil de usuário no sistema |
| **Descrição** | O sistema deve permitir a criação de novos perfis para organizar medicamentos por pessoa, coletando nome obrigatório (1-30 caracteres). Criação de configurações padrão (user_settings) ocorre automaticamente ao adicionar perfil. Novo perfil torna-se automaticamente o perfil ativo após criação. |
| **Entradas** | Nome do perfil através de TextField em AlertDialog exibido ao tocar ícone "+" no AppBar da ProfileManagementScreen. Campo obrigatório, validado no onPressed do botão "Salvar" através de if (name.isNotEmpty). Máximo 30 caracteres forçado por LengthLimitingTextInputFormatter(30) no TextFormField do onboarding. |
| **Origem** | Dialog showDialog com AlertDialog contendo TextField(controller: controller, hintText: 'Nome do perfil', autofocus: true). Controller inicializado vazio: TextEditingController(text: ''). Dialog invocado via IconButton no AppBar ou botão "Adicionar Novo Perfil" na ProfileManagementScreen. Durante onboarding, TextField na página 4 com validação de nome não vazio. |
| **Saída** | Novo registro inserido na tabela users com campos: name (valor fornecido), created_at (CURRENT_TIMESTAMP automático). Sistema retorna ID gerado (newId). Automaticamente cria registro em user_settings com: user_id=newId, theme_mode=0, refill_reminder=5 (valores padrão via UserSettingsCompanion.insert). Novo perfil adicionado à _allUsers e se é o primeiro perfil OU foi criado manualmente (não durante init), torna-se activeUser via selectUser. Dialog fecha com Navigator.pop. SharedPreferences atualizado com 'last_active_user_id'=newId. |
| **Destino** | Tabela users através do método UserProvider.addUser(name) que: 1) cria UsersCompanion.insert(name: name), 2) chama ProfileRepository (UsersDao).addUser(companion) executando INSERT via into(users).insert(companion) retornando newId, 3) cria UserSettingsCompanion.insert(userId: Value(newId), themeMode: Value(0), refillReminder: Value(5)), 4) chama SettingsRepository.updateSettingsForUser(defaultSettings) executando insertOnConflictUpdate. UserProvider notifica listeners via notifyListeners(), reconstroi toda UI observando UserProvider. |
| **Ação** | **Via ProfileManagementScreen:** Usuário acessa "Configurações" > "Gerenciar Perfis" na HomeScreen. Sistema exibe ProfileManagementScreen com ListView de todos perfis e IconButton "+" no AppBar. Usuário toca "+", sistema chama _showAddOrEditProfileDialog(context, provider, userToEdit: null) que exibe AlertDialog com título "Adicionar Novo Perfil", TextField com controller vazio, botões "Cancelar" (Navigator.pop) e "Salvar". Usuário digita nome e toca "Salvar". Sistema verifica if (controller.text.isNotEmpty), se true chama provider.addUser(controller.text) e Navigator.pop fechando dialog. **Durante Onboarding:** OnboardingScreen página 4 exibe TextField com _nameController, botão "Concluir" (ícone check) desabilitado até _isNameValid=true. Ao tocar "Concluir" com nome válido, chama _finishOnboarding() que: 1) verifica se existe perfil "Perfil Principal" padrão via userProvider.allUsers.any((user) => user.name == 'Perfil Principal'), 2) se existe, obtém user e chama userProvider.deleteUser(defaultUser.id), 3) chama await userProvider.addUser(_nameController.text.trim()), 4) salva flag await prefs.setBool('onboarding_concluido', true), 5) chama widget.onFinish() que atualiza AppInitializer._status = AppStatus.home causando rebuild para MainScreen. **Interno addUser:** UserProvider.addUser executa newUserCompanion = UsersCompanion.insert(name: name), newId = await database.usersDao.addUser(newUserCompanion), defaultSettings = UserSettingsCompanion.insert(userId: Value(newId), themeMode: Value(0), refillReminder: Value(5)), await database.userSettingsDao.updateSettingsForUser(defaultSettings). UsersDao.addUser executa into(users).insert(entry) retornando ID. UserSettingsDao.updateSettingsForUser executa into(userSettings).insertOnConflictUpdate(entry) que faz INSERT OR REPLACE. Stream watchAllUsers detecta INSERT, emite novo evento, UserProvider._listenToUserChanges atualiza _allUsers incluindo novo perfil, se _isFirstUserLoad ou lista era vazia define _activeUser=novo perfil, notifyListeners reconstrói ProfileManagementScreen mostrando novo perfil na lista. |
| **Pré-condição** | - Aplicativo iniciado e banco inicializado<br>- Tabelas users e user_settings existem com schema v7<br>- Usuário tem acesso à ProfileManagementScreen ou está no onboarding<br>- Banco SQLite acessível para escrita<br>- Foreign keys habilitadas<br>- Durante onboarding, flag 'onboarding_concluido'=false |
| **Pós-condição** | - Novo registro criado na tabela users com ID único autoincremental<br>- Campo name preenchido com valor validado<br>- Campo created_at com timestamp da criação<br>- Registro correspondente criado em user_settings com userId=newId<br>- Configurações padrão: themeMode=0 (system), refillReminder=5<br>- Perfil na lista _allUsers ordenada por ID (ordem de inserção)<br>- Se primeiro perfil OU criado manualmente, torna-se activeUser<br>- SharedPreferences atualizado com 'last_active_user_id'<br>- ProfileManagementScreen reconstroi mostrando novo perfil<br>- MedicationProvider e UserSettingsProvider recarregam dados do novo perfil ativo |
| **Efeitos colaterais** | Se validação falhar (nome vazio), botão "Salvar" chama código mas addUser não é executado, dialog não fecha, sem feedback visual de erro. Se falha ao salvar no banco (SQLException), exceção não tratada pode crashar app. Se falha ao criar user_settings (FK constraint violation improvável), perfil fica sem configurações causando erro ao tentar carregar settings. Durante onboarding, se perfil "Perfil Principal" não existe (já foi deletado), tentativa de delete não causa erro (any retorna false). Se usuário fecha app durante addUser (após INSERTusers antes de INSERT user_settings), perfil fica órfão sem configurações, causando null em UserSettingsProvider ao carregar. Se nome contém apenas espaços, validação isNotEmpty passa mas nome visualmente vazio é salvo. Durante onboarding, se usuário fecha app após salvar flag 'onboarding_concluido' mas antes de criar perfil, próxima inicialização vai direto para HomeScreen mas sem perfis, causando erro. TextEditingController não é disposed no AlertDialog (memory leak menor). Se múltiplos perfis criados rapidamente, race condition em Stream pode não atualizar _activeUser corretamente. |

## 4.6. RF06: Editar Perfil Existente

| Campo | Descrição |
|-------|-----------|
| **Função** | Modificar nome de perfil já cadastrado |
| **Descrição** | O sistema deve permitir a edição apenas do nome de perfis existentes através de AlertDialog, mantendo integridade dos medicamentos associados via user_id. Não é possível alterar outros atributos pois perfil possui apenas id, name e created_at (imutável). |
| **Entradas** | Nome do perfil atualizado (String, mesmas validações do cadastro: isNotEmpty, validação 1-30 caracteres na aplicação). TextField pré-preenchido com nome atual via initialValue no AlertDialog. |
| **Origem** | Perfil selecionado da lista na ProfileManagementScreen através de PopupMenuButton "Renomear" no trailing de cada Card/ListTile. Também acessível via "Alterar Nome do Perfil" na ConfigurationScreen (edita apenas perfil ativo). Dados atuais carregados diretamente do objeto User em memória (_allUsers ou activeUser), não há busca ao banco. |
| **Saída** | Registro atualizado na tabela users com novo valor em name via UPDATE WHERE id=?. Campo created_at mantém valor original (imutável). Mensagem de confirmação não exibida (atualização silenciosa). Dialog fecha com Navigator.pop. |
| **Destino** | Tabela users através do método UserProvider.updateUser(UsersCompanion) que chama ProfileRepository (UsersDao).updateUser(companion) executando update(users).replace(companion) via Drift. UserProvider notifica listeners reconstrói ProfileManagementScreen/ConfigurationScreen. |
| **Ação** | **Via ProfileManagementScreen:** Usuário visualiza lista de perfis com Cards. Cada Card possui PopupMenuButton no trailing com opções "Renomear" e "Excluir". Usuário toca "Renomear", sistema chama _showAddOrEditProfileDialog(context, provider, userToEdit: user) que exibe AlertDialog com título "Renomear Perfil", TextField(controller: controller inicializado com texto user.name), botões "Cancelar" e "Salvar". Sistema detecta userToEdit != null (modo edição). Usuário modifica nome e toca "Salvar". Sistema verifica if (controller.text.isNotEmpty), se true chama provider.updateUser(UsersCompanion(id: Value(userToEdit.id), name: Value(controller.text))) e Navigator.pop. **Via ConfigurationScreen:** Usuário acessa "Configurações". Sistema exibe seção "Perfil" com ListTile mostrando activeUser.name (truncado com TextOverflow.ellipsis se longo) e trailing Icon edit. Usuário toca ListTile, sistema chama _showUserNameDialog(context, userProvider) que valida if (activeUser != null), exibe AlertDialog com título "Alterar Nome do Perfil", TextField(controller: userNameController inicializado com activeUser.name), botões "Cancelar" e "Salvar". Usuário modifica e confirma, sistema chama provider.updateUser(UsersCompanion(id: Value(activeUser.id), name: Value(newName))) e Navigator.pop. **Interno updateUser:** UserProvider.updateUser executa await database.usersDao.updateUser(updatedUser) que chama update(users).replace(entry) retornando bool. Sistema verifica if (updatedUser.id.present && _activeUser?.id == updatedUser.id.value) para detectar se perfil ativo foi editado, se true atualiza _activeUser em memória via if (updatedUser.name.present) _activeUser = _activeUser?.copyWith(name: updatedUser.name.value). Chama notifyListeners() reconstrói todas telas observando UserProvider. Stream watchAllUsers detecta UPDATE, emite novo evento, _listenToUserChanges atualiza _allUsers com nome modificado. |
| **Pré-condição** | - Perfil existe na tabela users<br>- Banco SQLite acessível para leitura e escrita<br>- ID do perfil é válido (user.id não-nulo)<br>- Usuário tem acesso à ProfileManagementScreen ou ConfigurationScreen |
| **Pós-condição** | - Registro atualizado na tabela users com novo name<br>- Campo created_at mantém valor original<br>- Nome refletido em toda interface (AppBar HomeScreen, lista ProfileManagementScreen, ConfigurationScreen)<br>- Medicamentos associados mantêm referência (user_id inalterado)<br>- _allUsers e _activeUser atualizados em memória<br>- Listas reconstrói via notifyListeners |
| **Efeitos colaterais** | Se validação falhar (nome vazio), código executa mas updateUser não é chamado, dialog não fecha, sem feedback visual. Se update falhar (SQLException), exceção não tratada pode crashar app. Se perfil não é o ativo, _activeUser não é atualizado em memória mas Stream atualiza _allUsers corretamente. Se perfil foi excluído entre abrir dialog e salvar (race condition improvável em uso single-user), UPDATE retorna false e erro não é tratado, dialog fecha sem efeito. Se nome contém apenas espaços, passa validação mas fica visualmente vazio. TextEditingController não disposed (memory leak menor). Se usuário edita perfil ativo, todas telas observando UserProvider reconstrói, incluindo MedicationProvider e UserSettingsProvider que mantêm dados pois user_id não mudou. |

## 4.7. RF07: Excluir Perfil e Medicamentos Associados

| Campo | Descrição |
|-------|-----------|
| **Função** | Remover permanentemente perfil e todos medicamentos associados com autenticação biométrica |
| **Descrição** | O sistema deve permitir exclusão segura de perfis com dupla confirmação: 1) AlertDialog visual, 2) autenticação biométrica/PIN do dispositivo via local_auth. Exclusão em cascata remove automaticamente medicamentos (prescriptions) e doses (dose_events). Exclusão bloqueada se for o último perfil. |
| **Entradas** | Seleção do perfil através de PopupMenuButton "Excluir" no trailing de cada Card na ProfileManagementScreen. Confirmação em AlertDialog informando que medicamentos serão perdidos. Autenticação biométrica (Touch ID, Face ID, impressão digital) ou PIN do dispositivo através de LocalAuthentication.authenticate(localizedReason: "Por favor, autentique-se para excluir o perfil..."). |
| **Origem** | Perfil selecionado da lista _allUsers na ProfileManagementScreen. PopupMenuItem "Excluir" enabled apenas se allUsers.length > 1 (não permite excluir último perfil). Objeto User completo disponível em memória. |
| **Saída** | Registro removido da tabela users via DELETE WHERE id=?. Todos registros relacionados removidos em cascata: user_settings via CASCADE (PK=FK), prescriptions via CASCADE (FK user_id), dose_events via duplo CASCADE (FK prescription_id). SnackBar exibida: sucesso (verde "Perfil excluído com sucesso") ou erro (vermelho/laranja dependendo do tipo). Dialog fecha após autenticação. Se perfil excluído era o ativo, sistema seleciona outro perfil automaticamente (primeiro da lista). |
| **Destino** | Tabela users (e cascata para user_settings, prescriptions, dose_events) através do método UserProvider.deleteUser(id) que chama ProfileRepository (UsersDao).deleteUser(id) executando (delete(users)..where((t) => t.id.equals(id))).go() via Drift. UserProvider atualiza _allUsers via Stream, seleciona novo activeUser se necessário. |
| **Ação** | **Confirmação inicial:** Usuário visualiza ProfileManagementScreen com lista de perfis. Cada Card possui PopupMenuButton com opções "Renomear" e "Excluir" (enabled: allUsers.length > 1). Usuário toca "Excluir", sistema chama _showConfirmDeleteDialog(context, provider, userToDelete) que exibe AlertDialog com título "Confirmar Exclusão", content Text explicando que medicamentos e dados serão perdidos permanentemente mencionando userToDelete.name, actions com TextButton "Cancelar" (Navigator.pop) e TextButton "Excluir" (cor error) que fecha dialog via Navigator.pop e chama _authenticateAndDelete. **Autenticação:** _authenticateAndDelete assíncrono cria LocalAuthentication auth = LocalAuthentication(). Executa try-catch: bool didAuthenticate = await auth.authenticate(localizedReason: "Por favor, autentique-se para excluir o perfil \"${userToDelete.name}\".", options: AuthenticationOptions padrão). Sistema abre dialog nativo do SO (biometria ou PIN conforme disponível). **Se sucesso:** if (didAuthenticate && context.mounted) executa provider.deleteUser(userToDelete.id) e ScaffoldMessenger.showSnackBar com SnackBar verde "Perfil excluído com sucesso". **Se falha autenticação:** else if (context.mounted) exibe SnackBar laranja "Exclusão cancelada". **Catch PlatformException:** on PlatformException catch (e) verifica e.code: 'NotEnrolled' → "Nenhum método biométrico cadastrado", 'NotAvailable' → "Autenticação não disponível", 'LockedOut'/'PermanentlyLockedOut' → "Dispositivo bloqueado por muitas tentativas", default → "Erro inesperado". Exibe SnackBar vermelha com mensagem apropriada. **Interno deleteUser:** UserProvider.deleteUser executa await database.usersDao.deleteUser(userId) que chama (delete(users)..where((t) => t.id.equals(userId))).go() retornando affected_rows. SQLite automaticamente executa: 1) DELETE FROM user_settings WHERE user_id=? (CASCADE PK), 2) DELETE FROM prescriptions WHERE user_id=? (CASCADE FK), 3) Para cada prescription deletado, DELETE FROM dose_events WHERE prescription_id=? (CASCADE FK duplo). Stream watchAllUsers detecta DELETE, emite novo evento, _listenToUserChanges atualiza _allUsers removendo perfil, se perfil deletado era _activeUser, sistema seleciona outro: if (users.isNotEmpty) userToSelect = users.first senão userToSelect = null, _activeUser = userToSelect, notifyListeners reconstrói toda UI. MedicationProvider e UserSettingsProvider observam mudança em activeUser e recarregam dados do novo perfil via _loadDataForActiveUser / _loadSettingsForActiveUser. |
| **Pré-condição** | - Perfil existe na tabela users<br>- Banco SQLite acessível para escrita<br>- Foreign keys habilitadas (PRAGMA foreign_keys = ON)<br>- Constraints CASCADE configuradas em user_settings, prescriptions e dose_events<br>- Existe mais de um perfil (allUsers.length > 1) para habilitar botão<br>- Dispositivo possui autenticação configurada (biometria ou PIN)<br>- Permissão de biometria concedida ou será solicitada no primeiro uso |
| **Pós-condição** | - Registro removido da tabela users<br>- Configurações removidas de user_settings via CASCADE<br>- Medicamentos associados removidos de prescriptions via CASCADE<br>- Eventos de dose removidos de dose_events via duplo CASCADE<br>- Perfil não aparece mais em _allUsers<br>- Se era perfil ativo, novo perfil selecionado automaticamente (primeiro da lista)<br>- SharedPreferences atualizado com novo 'last_active_user_id'<br>- MedicationProvider._prescriptionList esvaziado ou recarregado com dados do novo perfil<br>- UserSettingsProvider._settings recarregado com configurações do novo perfil |
| **Efeitos colaterais** | Se autenticação falhar, sistema exibe SnackBar apropriada e operação cancelada, perfil permanece intacto, nenhuma mudança no banco. Se usuário cancela autenticação (toca botão cancelar no dialog nativo), authenticate retorna false, tratado como falha. Se usuário cancela no primeiro AlertDialog (confirmação visual), nenhuma autenticação solicitada, nenhuma ação tomada. Se dispositivo não possui biometria cadastrada (NotEnrolled), SnackBar específica exibida, exclusão bloqueada. Se falha no DELETE (SQLException improvável), exceção não tratada pode crashar app após autenticação bem-sucedida. Se perfil tem muitos medicamentos (>100), exclusão em cascata pode demorar alguns ms mas é atômico (transação SQLite). Se perfil excluído não era o ativo, _activeUser não muda mas _allUsers atualizado. Se era o único outro perfil além do ativo e usuário exclui o ativo, sistema seleciona o único restante. PopupMenuItem "Excluir" desabilitado (enabled: false) se allUsers.length == 1, impossibilitando exclusão do último perfil pela UI (proteção). |

## 4.8. RF08: Marcar Dose como Tomada

| Campo | Descrição |
|-------|-----------|
| **Função** | Registrar administração de dose de medicamento com timestamp real e gerenciar estoque |
| **Descrição** | O sistema deve permitir que usuário registre que tomou uma dose pendente, atualizando status para DoseStatus.tomada (1), registrando horário real com DateTime.now(), decrementando estoque se controlado, e exibindo alertas de estoque baixo quando aplicável. Não requer seleção prévia de perfil pois dose já está vinculada a medicamento com user_id. |
| **Entradas** | Confirmação através de tap no ícone de status (IconButton com icon radio_button_unchecked) no DoseEventCard, ou tap no header de status do DoseDetailsModal quando status é pendente. Sistema captura timestamp automaticamente via DateTime.now() no momento do tap. |
| **Origem** | Dose pendente da lista doseEventsForDay na HomeScreen ou DoseDetailsModal aberto via _showDoseDetails. Objeto DoseEventWithPrescription em memória fornece doseEvent.id (para UPDATE) e prescription (para validações de estoque). Filtros aplicados: status == DoseStatus.pendente para habilitar botão. |
| **Saída** | Registro atualizado na tabela dose_events com: status=1 (DoseStatus.tomada), taken_time=DateTime.now() formatado ISO-8601, updated_at=DateTime.now(). Se prescription.stock != -1 (estoque controlado), registro atualizado na tabela prescriptions com: stock=stock-doseQuantity (quantidade extraída de dose_description parseando primeira palavra como int ?? 1), updated_at=DateTime.now(). Interface mostrando status "Tomada" com ícone check_circle verde no DoseEventCard. AlertDialog de estoque baixo exibido se shouldShowWarning=true retornado por toggleDoseStatus. |
| **Destino** | Tabela dose_events através de DoseEventRepository.updateDoseEventStatus(id, DoseStatus.tomada, DateTime.now()). Tabela prescriptions através de PrescriptionRepository.updateStock(id, newStock) se estoque controlado. Interface atualizada via Streams observados por MedicationProvider que reconstrói Consumer na HomeScreen. |
| **Ação** | **Identificação:** Sistema identifica doses pendentes através de filtros: doseEventsForDay onde status == DoseStatus.pendente. Doses atrasadas detectadas via isOverdue = scheduledTime < DateTime.now() && status == pendente, destacadas com fundo laranja claro. **Interação usuário:** Usuário toca ícone de status no card OU abre DoseDetailsModal e toca header de status (se pendente). Sistema chama onToggleStatus callback que verifica: if (isTaken) chama provider.toggleDoseStatus (desmarcação - reverte para pendente e incrementa estoque), senão valida estoque e chama toggleDoseStatus (marcação). **Validação estoque:** Antes de marcar, sistema verifica if (prescription.stock == -1 || prescription.stock > 0). Se stock == 0, chama _showOutOfStockDialog bloqueando marcação e oferecendo adicionar estoque ou parar de controlar. Se stock > 0 ou -1, prossegue. **Execução toggleDoseStatus:** MedicationProvider.toggleDoseStatus recebe doseData, determina newStatus (pendente→tomada), define takenTime=DateTime.now() se tomada senão null. Chama await database.doseEventsDao.updateDoseEventStatus(doseEvent.id, newStatus, takenTime) que executa UPDATE dose_events SET status=1, taken_time=?, updated_at=CURRENT_TIMESTAMP WHERE id=?. Se newStatus == pendente (desmarcação), incrementa estoque e retorna false. Se newStatus == tomada (marcação), calcula newStock: if (prescription.stock != -1) doseQuantity = int.tryParse(prescription.doseDescription.split(' ').first) ?? 1, newStock = prescription.stock - doseQuantity, await database.prescriptionsDao.updateStock(prescription.id, newStock) executando UPDATE prescriptions SET stock=?, updated_at=CURRENT_TIMESTAMP WHERE id=?. **Verificação alerta:** Após atualizar estoque, sistema executa lógica de alerta: if (prescription.intervalValue == 0 || newStock == -1) return false (dose única ou estoque não controlado, sem alerta). if (!prescription.isContinuous) remainingDoses = await database.doseEventsDao.countFutureDoseEvents(prescription.id) executando SELECT COUNT(*) WHERE prescription_id=? AND scheduled_time >= now, if (newStock >= remainingDoses) return false (estoque suficiente para terminar tratamento). settings = await database.userSettingsDao.getSettingsForUser(activeUser.id), refillReminder = settings?.refillReminder ?? 5, if (newStock <= refillReminder) return true (alerta acionado). **Exibição alerta:** Se toggleDoseStatus retorna true, sistema chama Future.delayed(100ms, () => _showLowStockDialog(updatedPrescription)) que exibe AlertDialog com icon warning laranja, título "Estoque Baixo", content RichText destacando prescription.name em negrito, actions Column com ElevatedButton "Adicionar Estoque" (abre _showAddStockDialog), ElevatedButton secundário "Não controlar estoque" (chama stopTrackingStock definindo stock=-1), TextButton "Lembrar Depois". **Atualização interface:** Streams watchDoseEventsForDay e watchAllPrescriptionsForUser detectam UPDATEs, emitem novos eventos, MedicationProvider atualiza _doseEventsForDay e _prescriptionList, Consumer reconstrói HomeScreen/DoseDetailsModal, DoseEventCard renderiza com opacidade 0.6, textDecoration lineThrough, icon check_circle verde. |
| **Pré-condição** | - Existe registro em dose_events com status=0 (DoseStatus.pendente)<br>- Medicamento associado possui user_id válido referenciando perfil existente<br>- Banco SQLite acessível para escrita<br>- Sistema de clock funcionando para DateTime.now()<br>- Constraint CHECK (status IN (0,1,2)) configurada<br>- Se estoque controlado, prescription.stock >= 0 |
| **Pós-condição** | - Registro dose_events atualizado com status=1, taken_time com timestamp ISO-8601 atual, updated_at atualizado<br>- Se estoque controlado, prescription.stock decrementado pela quantidade da dose<br>- Interface reflete mudança no perfil correto através de filtro user_id<br>- Histórico de adesão atualizado (dose marcada como tomada)<br>- AlertDialog de estoque baixo exibido se threshold atingido<br>- DoseEventCard visualmente atualizado (opacidade reduzida, texto riscado, ícone verde) |
| **Efeitos colaterais** | Se falha no UPDATE de dose_events, exceção não tratada pode crashar app, estado anterior mantido. Se falha no UPDATE de prescriptions (stock), dose fica marcada mas estoque não decrementa (inconsistência). Se medicamento sem perfil válido (órfão), toggleDoseStatus funciona mas interface pode mostrar dados incorretos. Se múltiplas doses pendentes do mesmo medicamento, apenas a dose clicada é marcada, outras permanecem pendentes. Se usuário marca dose rapidamente múltiplas vezes (double-tap), race condition pode causar múltiplos UPDATEs mas último vence (last-write-wins). Se stock chega exatamente a refillReminder, alerta exibido. Se stock < 0 após decremento (bug), CHECK constraint falha causando SQLException. Se doseQuantity não pode ser parseado (dose_description mal formatado), usa fallback 1. Se settings não existir para usuário (órfão), usa refillReminder=5 padrão via ?? operator. Se AlertDialog está aberto e usuário marca outra dose, múltiplos dialogs podem empilhar. _showLowStockDialog usa Future.delayed(100ms) para aguardar reconstrução do Consumer antes de abrir dialog, evitando usar prescription desatualizado. Se usuário fecha DoseDetailsModal após marcar (via Consumer), modal reconstrói com novos dados antes de fechar. |

## 4.9. RF09: Marcar Dose como Pulada

| Campo | Descrição |
|-------|-----------|
| **Função** | Registrar que usuário escolheu intencionalmente não tomar dose e reagendar tratamento |
| **Descrição** | O sistema deve permitir registro de doses não administradas para rastreamento de adesão. Para doses únicas, oferece opção de "Não Vou Tomar" (marca como pulada sem reagendar) ou "Reagendar" (altera scheduled_time e volta para pendente). Para doses recorrentes, marca como pulada e adiciona dose extra no final do tratamento via skipDoseAndReschedule. Não requer seleção prévia de perfil. |
| **Entradas** | Confirmação através de tap em botão "Pular Dose" no DoseDetailsModal quando status é pendente. Para doses únicas (intervalValue==0), AlertDialog adicional oferece escolha: "Cancelar", "Não Vou Tomar" ou "Reagendar...". Para reagendamento, DatePicker (data >= hoje) e TimePicker (horário) sequenciais. |
| **Origem** | Dose pendente do DoseDetailsModal aberto via _showDoseDetails. Objeto DoseEventWithPrescription fornece doseEvent (id, scheduled_time, status) e prescription (intervalValue para detectar dose única). Botão "Pular Dose" habilitado apenas se doseEvent.status == DoseStatus.pendente. |
| **Saída** | **Para doses recorrentes:** Registro atualizado em dose_events com status=2 (DoseStatus.pulada), taken_time=null, updated_at=DateTime.now(). Novo registro inserido em dose_events ao final do tratamento: scheduled_time=newFinalDoseTime calculado por _calculateNextDoseTime a partir da última dose existente, status=0 (pendente), prescription_id=original. **Para doses únicas - "Não Vou Tomar":** Registro atualizado com status=2, taken_time=null. **Para doses únicas - "Reagendar":** Registro atualizado com scheduled_time=newDateTime escolhido, status=0 (volta para pendente). Interface mostrando status "Pulada" com ícone skip_next cinza ou voltando para "Pendente" se reagendado. |
| **Destino** | Tabela dose_events através de: DoseEventRepository.updateDoseEventStatus (marca como pulada), addDoseEvent (adiciona dose no final), ou updateDoseEvent (reagenda dose única). Interface atualizada via Streams. |
| **Ação** | **Abertura:** Usuário visualiza DoseDetailsModal com botão "Pular Dose" na barra de ações. Toca botão, sistema fecha modal via Navigator.pop e verifica if (prescription.intervalValue == 0) para detectar dose única. **Dose única:** Sistema chama _handleSingleDoseSkip(doseData) que exibe AlertDialog com título "Pular Dose Única?", content "Esta é uma dose única. O que você gostaria de fazer?", actions: TextButton "Cancelar" (fecha dialog), TextButton "Não Vou Tomar" (marca como pulada), ElevatedButton "Reagendar..." (abre pickers). **Não Vou Tomar:** Sistema chama provider.markDoseAsSkipped(doseEvent.id) que executa await database.doseEventsDao.updateDoseEventStatus(doseEvent.id, DoseStatus.pulada, null) fazendo UPDATE dose_events SET status=2, taken_time=NULL, updated_at=CURRENT_TIMESTAMP WHERE id=?. Fecha dialog, exibe SnackBar laranja "Dose marcada como 'não tomada'". **Reagendar:** Sistema calcula initialPickerDate = doseDate.isBefore(now) ? now : doseDate para garantir data >= hoje. Abre DatePicker: pickedDate = await showDatePicker(initialDate: initialPickerDate, firstDate: now, lastDate: 2101). Se user cancela (null) ou context desmontado, retorna. Abre TimePicker: pickedTime = await showTimePicker(initialTime: TimeOfDay.fromDateTime(scheduledTime)). Se user cancela, retorna. Constrói newDateTime combinando picked date+time. Chama await provider.rescheduleSingleDose(doseEvent.id, newDateTime) que executa await database.doseEventsDao.updateDoseEvent(doseEvent.id, DoseEventsCompanion(scheduledTime: Value(newDateTime), status: const Value(DoseStatus.pendente))) fazendo UPDATE dose_events SET scheduled_time=?, status=0 WHERE id=?. Exibe SnackBar verde formatando data com DateFormat('dd/MM \'às\' HH:mm'). **Dose recorrente:** Sistema chama provider.skipDoseAndReschedule(doseData) que: 1) Marca como pulada: await database.doseEventsDao.updateDoseEventStatus(doseEvent.id, DoseStatus.pulada, null), 2) Verifica if (prescription.intervalValue == 0) return (dose única, sem reagendamento), 3) Busca última dose: lastDose = await database.doseEventsDao.getLastDoseEventForPrescription(prescription.id) executando SELECT * WHERE prescription_id=? ORDER BY scheduled_time DESC LIMIT 1, 4) Se lastDose null retorna, 5) Calcula nova data final: newFinalDoseTime = _calculateNextDoseTime(lastDose.scheduledTime, prescription) aplicando switch em intervalUnit (Horas +hours, Dias +days, Semanas +days*7, Meses +months), 6) Calcula data de término: endDate = _calculateTreatmentEndDate(prescription) (se !isContinuous usa duration+unit senão +365 dias), 7) Verifica if (!newFinalDoseTime.isAfter(endDate)) para garantir que não ultrapassa tratamento, 8) Se válido, cria DoseEventsCompanion.insert(prescriptionId: id, scheduledTime: newFinalDoseTime, status: pendente) e insere via addDoseEvent. **Atualização interface:** Streams detectam UPDATEs/INSERTs, MedicationProvider atualiza _doseEventsForDay e _eventsByDay, Consumer reconstrói, DoseEventCard renderiza com status pulada (opacidade 0.6, icon skip_next cinza) ou pendente se reagendada. |
| **Pré-condição** | - Existe registro em dose_events com status=0 (DoseStatus.pendente)<br>- Medicamento associado possui user_id válido<br>- Banco SQLite acessível para escrita<br>- Constraint CHECK permite status=2<br>- Para reagendamento, DatePicker e TimePicker funcionais |
| **Pós-condição** | - **Dose recorrente:** Registro atualizado com status=2, taken_time=NULL, updated_at atualizado. Novo registro criado no final do tratamento com status=0.<br>- **Dose única "Não Vou Tomar":** Registro atualizado com status=2, taken_time=NULL.<br>- **Dose única "Reagendar":** Registro atualizado com scheduled_time=novo horário, status=0 (pendente).<br>- Interface reflete novo status no perfil correto<br>- Histórico de adesão registra dose pulada<br>- _eventsByDay Map atualizado com nova dose no final (se recorrente) |
| **Efeitos colaterais** | Se falha no UPDATE (SQLException), exceção não tratada pode crashar app, dose permanece pendente. Se usuário cancela DatePicker ou TimePicker durante reagendamento, operação toda cancelada, dose permanece pendente, nenhuma mudança. Se newFinalDoseTime ultrapassa endDate (tratamento terminaria antes da nova dose), sistema não insere nova dose silenciosamente (sem feedback ao usuário). Se lastDose não existe (tabela vazia, improvável), getLastDoseEventForPrescription retorna null, skipDoseAndReschedule retorna sem fazer nada. Se _calculateNextDoseTime recebe intervalUnit inválido (não em switch), retorna currentTime sem modificação (bug). Se prescription.isContinuous=true, endDate é now+365 dias, permitindo reagendamento até 1 ano no futuro. Se múltiplas doses puladas rapidamente, múltiplas doses adicionadas no final (comportamento correto). Se dose reagendada para passado (improvável devido a firstDate: now), fica imediatamente atrasada. Se DatePicker/TimePicker falham (null), context.mounted verificado antes de continuar evitando uso de context após unmount. SnackBar formatação usa DateFormat da biblioteca intl com locale pt_BR. AlertDialog para dose única não é modal blocking, usuário pode tocar fora para cancelar (comportamento padrão). |

## 4.10. RF10: Configurar Tema do Aplicativo

| Campo | Descrição |
|-------|-----------|
| **Função** | Permitir escolha entre temas sistema/claro/escuro com aplicação imediata |
| **Descrição** | O sistema deve permitir personalização do tema visual aplicando mudanças imediatamente sem reiniciar aplicativo. Configuração armazenada como inteiro (0/1/2) na tabela user_settings e aplicada globalmente através de UserSettingsProvider que notifica MaterialApp para reconstruir com ThemeMode apropriado. |
| **Entradas** | Seleção de tema através de tap em ListTile "Tema" na ConfigurationScreen que abre SimpleDialog com três opções via SimpleDialogOption: "Padrão do Sistema" (value: 0), "Claro" (value: 1), "Escuro" (value: 2). |
| **Origem** | Tela ConfigurationScreen acessada via botão "Configurações" na BottomAppBar. Tema atual carregado de UserSettingsProvider.settings?.themeMode que observa Stream de SettingsRepository.watchSettingsForUser(activeUser.id) consultando tabela user_settings campo theme_mode WHERE user_id = userId. |
| **Saída** | Registro atualizado em user_settings campo theme_mode com valores: 0 ('system'), 1 ('light'), 2 ('dark'). Campo updated_at atualizado para DateTime.now(). Tema aplicado imediatamente através de UserSettingsProvider.notifyListeners() que dispara rebuild de MaterialApp no MyApp widget, aplicando themeMode correspondente. Interface reconstrói com lightTheme ou darkTheme definidos em app_theme.dart aplicando ColorScheme apropriado (lightColorScheme vs darkColorScheme). |
| **Destino** | Tabela user_settings através do método UserSettingsProvider.updateSettings(UserSettingsCompanion(themeMode: Value(newValue))) que chama SettingsRepository.updateSettingsForUser() executando insertOnConflictUpdate via Drift. Stream watchSettingsForUser detecta UPDATE e emite novo evento. MyApp widget observa UserSettingsProvider através de context.watch e reconstrói MaterialApp. |
| **Ação** | **Abertura:** Usuário toca ícone "Configurações" (settings) na BottomAppBar. Sistema navega para ConfigurationScreen renderizada com SingleChildScrollView contendo seções organizadas por _buildSectionHeader. Seção "APARÊNCIA" exibe ListTile com leading Icon brightness_6_outlined, title "Tema", subtitle Text exibindo nome atual via _getCurrentThemeName(settings.themeMode) que faz switch retornando 'Padrão do Sistema'/'Claro'/'Escuro'. **Seleção:** Usuário toca ListTile "Tema", sistema chama _showThemeSelectionDialog(context, settingsProvider) que exibe SimpleDialog com title "Selecionar Tema" e três SimpleDialogOption. **Opção Sistema:** Usuário toca "Padrão do Sistema", sistema chama provider.updateSettings(UserSettingsCompanion(themeMode: Value(0))) e Navigator.pop fecha dialog. **Opção Claro:** Toca "Claro", chama Value(1) e fecha. **Opção Escuro:** Toca "Escuro", chama Value(2) e fecha. **Interno updateSettings:** UserSettingsProvider.updateSettings recebe companion, atualiza _settings em memória: if (newSettings.themeMode.present) _settings = _settings?.copyWith(themeMode: newSettings.themeMode.value). Chama notifyListeners() que dispara rebuild em todos Consumers/context.watch. Persiste no banco: await database.userSettingsDao.updateSettingsForUser(newSettings.copyWith(userId: Value(activeUser.id))) que executa into(userSettings).insertOnConflictUpdate(entry) fazendo INSERT OR REPLACE INTO user_settings (user_id, theme_mode, ...) VALUES (?, ?, ...). **Propagação:** MyApp widget possui context.watch<UserSettingsProvider>() que detecta notifyListeners. MyApp reconstrói, recalcula currentThemeMode via switch: case 1 → ThemeMode.light, case 2 → ThemeMode.dark, default → ThemeMode.system. MaterialApp reconstrói com novo themeMode, theme: lightTheme (definido com _lightColorScheme), darkTheme: darkTheme (definido com _darkColorScheme). Se themeMode=system, MaterialApp usa brightness do SO (MediaQuery.platformBrightnessOf) para escolher theme ou darkTheme. **Aplicação:** Toda árvore de widgets reconstrói instantaneamente aplicando ColorScheme apropriado: primary (_primaryBlue #23AFDC), secondary (_accentOrange #DC5023), surface (branco vs #1E1E1E), onSurface (preto vs branco), scaffoldBackgroundColor (_lightGreyBackground #D9D9D9 vs #121212). Animação de transição smooth natural do Flutter (fade). Contraste WCAG 2.1 AA mantido em ambos temas conforme RNF04. |
| **Pré-condição** | - Aplicativo na tela de configurações (ConfigurationScreen)<br>- Banco SQLite acessível para leitura e escrita<br>- Tabela user_settings existe com registro id = activeUser.id<br>- UserSettingsProvider inicializado e observando Stream<br>- Constraint CHECK (theme_mode IN (0, 1, 2)) configurada |
| **Pós-condição** | - Campo theme_mode atualizado em user_settings com valor 0/1/2<br>- Campo updated_at atualizado para timestamp atual<br>- Tema aplicado imediatamente em toda interface (< 100ms conforme RNF05)<br>- Todas telas refletem novo tema através de Theme.of(context)<br>- Preferência persistida para próximas sessões<br>- Se valor=0 (system), tema segue automaticamente SO quando usuário altera em configurações do dispositivo |
| **Efeitos colaterais** | Se falha ao salvar (SQLException improvável), tema aplicado temporariamente apenas na sessão atual (memória via _settings), mas não persiste, próxima inicialização volta ao tema anterior, nenhum SnackBar de erro exibido. Se tema=0 (system), app observa mudanças no MediaQuery.platformBrightness e reconstrói automaticamente quando usuário altera tema do SO, mesmo com app aberto. Se updateSettings chamado múltiplas vezes rapidamente (usuário trocando temas rapidamente), múltiplos UPDATEs executados, último vence (last-write-wins), múltiplos rebuilds podem ocorrer causando flicker visual breve. Se _settings null (UserSettingsProvider não carregou ainda), MyApp usa themeValue=0 como fallback via ?? operator, aplicando ThemeMode.system por padrão. Se activeUser.id inválido (null), copyWith(userId: Value(...)) lança exception não tratada. Se dialog SimpleDialog fechado tocando fora (sem selecionar opção), nenhuma mudança ocorre. ColorScheme usa Material Design 3 (useMaterial3: true) com cores personalizadas, AppBarTheme com elevation: 0 (flat), CardTheme com elevation: 1 (sutil). Contraste mínimo 4.5:1 para texto normal, 3:1 para texto grande conforme WCAG 2.1 AA verificado em RNF04. |

## 4.11. RF11: Configurar Notificações de Medicamento

| Campo | Descrição |
|-------|-----------|
| **Função** | Definir preferências individuais de notificação para cada medicamento durante cadastro/edição |
| **Descrição** | O sistema deve permitir configuração granular de notificações através de campos booleanos e numéricos na tabela prescriptions: enableNotifications (ativa/desativa), notifyMinutesBefore (antecedência em minutos), notifyOnTime (no horário exato), notifyAfterMinutes (atraso permitido em minutos). Configuração ocorre implicitamente durante cadastro/edição através de valores padrão. Estrutura preparada para implementação futura via NotificationService. |
| **Entradas** | Campos na tabela prescriptions preenchidos com valores padrão durante cadastro via AddMedicationScreen._onSave(): enableNotifications=true (sempre ativo), notifyMinutesBefore=null (sem antecedência), notifyOnTime=true (notificar no horário), notifyAfterMinutes=null (sem notificação de atraso). Não há UI explícita para configurar esses campos na versão atual - preparado para incremento futuro. |
| **Origem** | Valores padrão definidos em código durante construção de PrescriptionsCompanion em _onSave(). Schema versão 7 adicionou esses campos com migrações: if (from < 7) await migrator.addColumn para cada campo. Campos definidos em database.dart como: enableNotifications boolean NOT NULL DEFAULT TRUE, notifyMinutesBefore integer NULLABLE, notifyOnTime boolean NOT NULL DEFAULT TRUE, notifyAfterMinutes integer NULLABLE. |
| **Saída** | Campos persistidos na tabela prescriptions: enableNotifications=true, notifyMinutesBefore=null, notifyOnTime=true, notifyAfterMinutes=null. Estrutura JSON não utilizada (diferente do documento que menciona notification_config JSON). Sistema de notificações (NotificationService) possui estrutura básica mas scheduleNotification está vazio ("Lógica futura aqui" como comentário). |
| **Destino** | Campos individuais da tabela prescriptions salvos via PrescriptionRepository.addPrescription() ou updatePrescription(). NotificationService.scheduleNotification() preparado mas não implementado - não há agendamento real de notificações no SO. |
| **Ação** | **Durante cadastro:** AddMedicationScreen._onSave() constrói PrescriptionsCompanion sem especificar campos de notificação explicitamente, sistema usa valores DEFAULT do banco: enableNotifications DEFAULT TRUE, notifyOnTime DEFAULT TRUE. INSERT executa: INSERT INTO prescriptions (..., enable_notifications, notify_on_time, ...) VALUES (..., TRUE, TRUE, ...). **Durante edição:** Similar, UPDATE mantém valores atuais ou aplica defaults se não especificados. **NotificationService:** Singleton instanciado no main.dart: await NotificationService.instance.init() que configura FlutterLocalNotificationsPlugin com AndroidInitializationSettings('@mipmap/ic_launcher') e DarwinInitializationSettings(requestAlertPermission: true, requestBadgePermission: true, requestSoundPermission: true). await NotificationService.instance.requestPermissions() solicita permissões em runtime. Método scheduleNotification(id, title, body, scheduledDate) existe mas corpo vazio com comentário "Lógica futura aqui". MedicationProvider não chama NotificationService após inserir/atualizar medicamento - integração pendente. **Estrutura preparada:** Campos armazenados permitiriam implementação futura: if (prescription.enableNotifications) calcular horários baseado em scheduled_time + notifyMinutesBefore offset negativo, scheduled_time exato se notifyOnTime, scheduled_time + notifyAfterMinutes offset positivo. Agendar múltiplas notificações via zonedSchedule() do plugin. |
| **Pré-condição** | - Usuário no fluxo de cadastro/edição de medicamento (AddMedicationScreen)<br>- Banco SQLite com schema versão 7 (campos de notificação existem)<br>- Permissão de notificações concedida (solicitada em main.dart)<br>- SO permite notificações agendadas (Android 8+ API 26, iOS 12+) |
| **Pós-condição** | - Campos enableNotifications, notifyMinutesBefore, notifyOnTime, notifyAfterMinutes preenchidos na tabela prescriptions<br>- Valores padrão: enableNotifications=true, notifyOnTime=true, outros=null<br>- NotificationService inicializado e permissões solicitadas<br>- Nenhuma notificação real agendada no SO (funcionalidade não implementada)<br>- Estrutura de dados preparada para implementação futura |
| **Efeitos colaterais** | Como scheduleNotification não implementado, nenhuma notificação é realmente agendada no SO mesmo com enableNotifications=true. Usuário não recebe lembretes de doses. Permissões de notificação solicitadas em main.dart mas não utilizadas. Campos ocupam espaço no banco mas não têm efeito prático. Se implementação futura adicionar UI para configurar notificações, precisará: 1) adicionar tela no wizard AddMedicationScreen, 2) implementar lógica de cálculo de horários em NotificationService, 3) chamar scheduleNotification em MedicationProvider após INSERT/UPDATE, 4) cancelar notificações ao marcar dose como tomada/pulada, 5) reagendar ao editar medicamento. Documento original menciona notification_config como JSON string mas implementação usa campos individuais (design divergente). |

## 4.12. RF12: Visualizar Onboarding na Primeira Utilização

| Campo | Descrição |
|-------|-----------|
| **Função** | Apresentar tutorial e realizar configuração inicial na primeira utilização |
| **Descrição** | O sistema deve detectar primeira inicialização através de flag 'onboarding_concluido' no SharedPreferences, apresentar sequência de 4 telas (3 explicativas + 1 cadastro obrigatório), permitir navegação/skip, exigir cadastro de nome do primeiro perfil, remover perfil padrão "Perfil Principal" se existir, e direcionar para HomeScreen onde tutorial interativo (ShowcaseView) será exibido automaticamente. |
| **Entradas** | Navegação entre telas através de FloatingActionButton.small com ícones arrow_back_ios_new (voltar), arrow_forward_ios (próximo) e check (concluir). Botão voltar desabilitado na página 0. Botão avançar/concluir desabilitado na página 3 até nome válido. Dados para cadastro inicial: nome do primeiro perfil (TextField, 1-30 caracteres, LengthLimitingTextInputFormatter(30), validação isNotEmpty). |
| **Origem** | Flag verificada em AppInitializer.initState() através de await SharedPreferences.getInstance() e prefs.getBool('onboarding_concluido') ?? false. Se false, _status = AppStatus.onboarding renderiza OnboardingScreen. |
| **Saída** | Flag 'onboarding_concluido'=true salva em SharedPreferences via await prefs.setBool('onboarding_concluido', true). Perfil "Perfil Principal" removido se existe via userProvider.allUsers.any e userProvider.deleteUser(defaultUser.id). Primeiro perfil criado com nome fornecido via await userProvider.addUser(_nameController.text.trim()). AppInitializer._status atualizado para AppStatus.home via widget.onFinish() callback. MainScreen renderizado com tutorial ShowcaseView iniciando automaticamente. |
| **Destino** | SharedPreferences (arquivo local) para flag. Tabela users (DELETE "Perfil Principal" se existe, INSERT novo perfil). Tabela user_settings (configurações padrão criadas automaticamente). AppInitializer.setState atualiza _status causando rebuild para MainScreen. TutorialController em MainScreen agenda ShowcaseView.get().startShowCase após 200ms delay. |
| **Ação** | **Inicialização:** App inicia, main.dart executa runApp com MultiProvider contendo UserProvider, UserSettingsProvider, MedicationProvider. MyApp renderiza MaterialApp com home: AppInitializer(). **Verificação:** AppInitializer.initState chama _initializeApp() assíncrono que: 1) await userProvider.initializationDone aguarda Completer de UserProvider carregar perfis, 2) final prefs = await SharedPreferences.getInstance(), 3) final bool isCompleted = prefs.getBool('onboarding_concluido') ?? false, 4) if (mounted) setState(() => _status = isCompleted ? AppStatus.home : AppStatus.onboarding). **Renderização:** Switch em _status: case onboarding renderiza OnboardingScreen(onFinish: () => setState(() => _status = AppStatus.home)). **Páginas:** OnboardingScreen.initState inicializa _pageController = PageController(), _nameController = TextEditingController() com listener atualizando _isNameValid = text.trim().isNotEmpty. Sistema constrói List<Widget> pages com 4 widgets: _buildPage para páginas 0-2 (boas-vindas, medicamentos, lembretes) exibindo Column com Icon(size: 100), Text título headlineSmall, Text subtítulo bodyLarge. _buildNamePage para página 3 exibindo Column com Text pergunta, Text explicação, TextField com _nameController maxLength=30. **Navegação:** Páginas 0-2 exibem TextButton "Pular" no topo que chama _pageController.animateToPage(pages.length - 1) pulando para página final. Row inferior com 3 elementos: FloatingActionButton.small voltar (desabilitado se _currentPage == 0, cor cinza, senão cor surface com ícone primary, onPressed: _pageController.previousPage), Row de indicadores (dots) com AnimatedContainer para cada página (height: 8, width: 24 se ativa senão 8, cor primary se ativa senão cinza 300), FloatingActionButton.small próximo/concluir (cor primary exceto página 3 sem nome válido fica cinza, onPressed verifica: se última página E nome válido chama _finishOnboarding senão _pageController.nextPage). PageView permite swipe entre páginas. PageController tem listener atualizando _currentPage = _pageController.page!.round(). **Conclusão:** Usuário preenche nome na página 3 (_isNameValid vira true habilitando botão). Toca botão check, sistema chama _finishOnboarding() que: 1) if (!_isNameValid) return, 2) verifica if (userProvider.allUsers.any((user) => user.name == 'Perfil Principal')) obtém firstWhere e await userProvider.deleteUser(defaultUser.id), 3) await userProvider.addUser(_nameController.text.trim()) cria perfil com configurações padrão, 4) await prefs.setBool('onboarding_concluido', true), 5) widget.onFinish() chama callback que executa setState no AppInitializer atualizando _status = AppStatus.home. **Transição:** AppInitializer reconstrói, switch renderiza case home retornando MainScreen(). **Tutorial HomeScreen:** MainScreen possui TutorialController que: initState agenda WidgetsBinding.addPostFrameCallback(_checkAndShowTutorial), _checkAndShowTutorial aguarda prefs.getBool('home_tutorial_concluido') ?? false, se false executa Future.delayed(200ms, () => if (mounted) ShowcaseView.get().startShowCase([_profileKey, _weekNavKey, ...])) iniciando sequência de Showcases, após conclusão prefs.setBool('home_tutorial_concluido', true). HomeScreen renderiza com _showTutorialPlaceholder=true exibindo TutorialDoseCardPlaceholder envolvido em Showcase até tutorial concluir. |
| **Pré-condição** | - Primeira inicialização no dispositivo<br>- SharedPreferences acessível<br>- Flag 'onboarding_concluido' não existe ou = false<br>- Banco SQLite criado e inicializado<br>- UserProvider pode criar perfil "Perfil Principal" automaticamente no primeiro acesso<br>- Nenhum perfil existe OU existe apenas "Perfil Principal" |
| **Pós-condição** | - Flag 'onboarding_concluido'=true em SharedPreferences<br>- Perfil "Perfil Principal" removido se existia<br>- Pelo menos um perfil criado em users com nome fornecido<br>- Registro em user_settings com valores padrão (themeMode=0, refillReminder=5)<br>- Usuário na MainScreen/HomeScreen com tutorial ShowcaseView iniciando<br>- Tutorial exibe 7 Showcases sequenciais: profileKey (trocar perfis), weekNavKey (navegação semana), calendarKey (calendário), doseCardKey (card de dose), homeKey (botão home), fabKey (adicionar medicamento), settingsKey (configurações)<br>- Flag 'home_tutorial_concluido'=true salva após completar tutorial |
| **Efeitos colaterais** | Se usuário fechar app durante onboarding (antes de salvar flag), processo reinicia na próxima abertura pois flag permanece false. Se usuário fechar app após salvar flag mas antes de criar perfil (race condition), próxima inicialização vai para HomeScreen mas UserProvider cria "Perfil Principal" automaticamente evitando crash. Se usuário fechar app durante tutorial ShowcaseView, flag 'home_tutorial_concluido' não salva, tutorial reinicia na próxima abertura. Se perfil "Perfil Principal" não existe (já foi deletado manualmente), any retorna false, tentativa de delete não executa, sem erro. Se falha ao criar perfil (SQLException), addUser lança exceção não tratada, app pode crashar, flag já foi salva então onboarding não reinicia (inconsistência). Se nome contém apenas espaços, trim() remove, isNotEmpty falha corretamente. Se nome muito longo (>30 chars), LengthLimitingTextInputFormatter bloqueia entrada. Botão "Pular" presente apenas nas páginas 0-2, não permite pular cadastro de nome (página 3 obrigatória). PageView permite navegar via swipe mas validação de botão próximo garante que não avança sem nome válido na página 3. AnimatedContainer em indicadores (dots) anima mudança de largura com duration 300ms. FloatingActionButton.small tem tamanho fixo independente de screenWidth (não responsivo como outros elementos). Tutorial ShowcaseView usa delay de 200ms em TutorialController._checkAndShowTutorial para garantir que widgets foram completamente construídos antes de iniciar, evitando erro "GlobalKey not attached". CustomShowcaseTooltip personaliza aparência com Card elevation 8, botões "Pular" e "Próximo"/"Concluir", callback onTutorialFinish em cada passo. ShowcaseView.get() usa nova API do package showcaseview para controlar fluxo (dismiss, next). |

## 4.13. RF13: Compartilhar Texto de Medicamentos

| Campo | Descrição |
|-------|-----------|
| **Função** | Gerar e compartilhar texto formatado com informações de medicamentos via apps ou copiar para clipboard |
| **Descrição** | O sistema deve permitir geração de texto contendo informações de um medicamento específico (não seleção múltipla), possibilitando cópia para clipboard via FlutterClipboard ou compartilhamento direto via Share.share() usando share_plus package. Texto inclui saudação com nome do perfil, detalhes do medicamento, horário agendado, estoque atual (se controlado) e observações (se existirem). |
| **Entradas** | Acesso através de PopupMenuButton (três pontos) no AppBar do DoseDetailsModal com opções "Copiar detalhes" e "Compartilhar". Medicamento único já selecionado através do DoseEventWithPrescription passado para o modal. Não há seleção múltipla ou ShareDialog mencionado no documento - funcionalidade simplificada para um medicamento por vez. |
| **Origem** | Medicamento e dose obtidos do DoseEventWithPrescription passado para DoseDetailsModal via _showDoseDetails na HomeScreen. Nome do perfil obtido via Provider.of<UserProvider>(context, listen: false).activeUser?.name. Imagem opcional via doseData.prescription.imagePath verificando File(imagePath).exists(). |
| **Saída** | **Para "Copiar detalhes":** String formatada copiada para clipboard via await FlutterClipboard.copy(message). SnackBar verde exibida: "Lembrete copiado para a área de transferência!". **Para "Compartilhar":** String compartilhada via share_plus: se imagem existe, ShareParams(text: message, files: [XFile(imagePath)]) senão ShareParams(text: message). Sistema abre share sheet nativo do SO mostrando apps disponíveis (WhatsApp, Telegram, Email, etc). Formato do texto: "Olá, {userName}.\n\nLembrete de medicação:\n• Medicamento: {name} ({doseDescription})\n• Horário: Agendado para às {HH:mm} do dia {dd 'de' MMMM 'de' yyyy}.\n• Estoque Atual: {stock} unidades (se stock != -1)\n• Observações: {notes} (se notes não vazio)". |
| **Destino** | Clipboard do sistema (FlutterClipboard do package clipboard) ou Share sheet nativo (SharePlus.instance.share do package share_plus v10.0.4). Apps escolhidos pelo usuário recebem texto pré-preenchido e opcionalmente imagem anexada. |
| **Ação** | **Abertura modal:** Usuário visualiza dose na HomeScreen, toca DoseEventCard abrindo showModalBottomSheet com DoseDetailsModal. Modal renderiza AppBar com título prescription.name e PopupMenuButton<String> no actions. **Seleção ação:** Usuário toca PopupMenuButton (três pontos), sistema exibe menu com dois PopupMenuItem: 1) value: 'copy', ListTile(leading: Icon copy_all_outlined, title: 'Copiar detalhes'), 2) value: 'share', ListTile(leading: Icon share_outlined, title: 'Compartilhar'). **Geração texto:** Sistema captura context-dependent values antes de awaits: final scaffoldMessenger = ScaffoldMessenger.of(context). Chama método interno _buildShareableMessage(context) que: 1) userName = Provider.of<UserProvider>(context, listen: false).activeUser?.name ?? 'Usuário', 2) formattedTime = DateFormat('HH:mm').format(doseData.doseEvent.scheduledTime), 3) formattedDate = DateFormat("dd 'de' MMMM 'de' yyyy", 'pt_BR').format(scheduledTime), 4) Constrói List<String> messageParts com linhas: "Olá, $userName.", "", "Lembrete de medicação:", "• Medicamento: ${prescription.name} (${prescription.doseDescription})", "• Horário: Agendado para às $formattedTime do dia $formattedDate.", 5) if (prescription.stock != -1) adiciona "• Estoque Atual: ${prescription.stock} unidades", 6) if (prescription.notes?.isNotEmpty ?? false) adiciona "• Observações: ${prescription.notes}", 7) return messageParts.join('\n') concatenando com quebras de linha. **Copiar:** Se value == 'copy', executa await FlutterClipboard.copy(message) do package clipboard que acessa Clipboard.setData nativo. Após await, chama scaffoldMessenger.showSnackBar(SnackBar(content: Text('Lembrete copiado...'), backgroundColor: Colors.green)). **Compartilhar:** Se value == 'share', verifica imagePath: final imagePath = doseData.prescription.imagePath, if (imagePath != null && await File(imagePath).exists()) cria ShareParams(text: message, files: [XFile(imagePath)]) senão ShareParams(text: message). Executa await SharePlus.instance.share(params) que abre share sheet nativo do SO. **Share sheet:** Sistema operacional exibe apps compatíveis (WhatsApp, Telegram, Gmail, Drive, etc). Usuário seleciona app, app abre com texto pré-preenchido e imagem anexada (se disponível). Usuário pode editar texto antes de enviar. **Fechamento:** Após copiar ou compartilhar, PopupMenuButton fecha automaticamente. Modal DoseDetailsModal permanece aberto (não fecha após ação). |
| **Pré-condição** | - Existe medicamento cadastrado com dose agendada<br>- DoseDetailsModal aberto via _showDoseDetails<br>- Perfil ativo possui nome (activeUser != null)<br>- Para compartilhamento, apps compatíveis instalados no dispositivo<br>- Permissão de clipboard disponível (concedida automaticamente)<br>- Package clipboard instalado para FlutterClipboard<br>- Package share_plus instalado para Share |
| **Pós-condição** | - **Se copiar:** Texto formatado na área de transferência acessível via Ctrl+V, SnackBar verde exibida<br>- **Se compartilhar:** Share sheet aberto ou app de destino com texto/imagem, modal permanece aberto<br>- Nenhuma modificação no banco (operação read-only)<br>- Texto formatado corretamente em português brasileiro com DateFormat locale pt_BR |
| **Efeitos colaterais** | Se activeUser null (improvável, sempre existe), usa 'Usuário' como fallback. Se prescription.stock == -1 (não controlado), linha de estoque omitida do texto. Se prescription.notes null ou vazio, linha de observações omitida. Se imagePath null ou File não existe, compartilha apenas texto sem anexo. Se nenhum app compatível instalado (improvável), Share.share() pode não abrir nada ou mostrar mensagem de erro do SO. Se falha ao copiar (erro de clipboard, improvável), exceção não tratada pode crashar app. Se usuário cancela share sheet (toca fora ou voltar), modal permanece aberto, nenhuma ação. Texto pode ser longo se nome medicamento/notas extensos mas sem limite forçado. DateFormat usa locale 'pt_BR' formatando mês por extenso ("janeiro", "fevereiro", etc). PopupMenuButton<String> onSelected é async mas não aguarda completion do share, pode fechar menu antes de share sheet abrir. FlutterClipboard.copy é async mas clipboard nativo geralmente instantâneo. ShareParams aceita List<XFile> permitindo anexar múltiplos arquivos mas implementação atual anexa apenas imagem do medicamento. Share sheet pode incluir opção "Salvar em Arquivos" (iOS) ou "Drive" (Android) permitindo salvar texto localmente. Consumer<MedicationProvider> no DoseDetailsModal garante que se prescription mudar durante modal aberto (editado em outra tela), texto gerado usa dados atualizados. |

---

# 5. Requisitos Não Funcionais (RNF)

| Identificador | Nome | Descrição detalhada | Critério de aceite / métrica de validação |
|---------------|------|-------------------|-------------------------------------------|
| RNF01 | Plataforma e tecnologia | O aplicativo deve ser desenvolvido usando Flutter SDK versão 3.16.0 ou superior com linguagem Dart 3.2.0+. Persistência com Drift ORM 2.14.0+ abstraindo SQLite 3.39.0+. Build system usando Gradle 8.0+ (Android) e Xcode 15+ (iOS). Gerenciamento de estado com Provider 6.0+ implementado via ChangeNotifier (UserProvider, UserSettingsProvider, MedicationProvider). Null safety obrigatório. Packages principais: drift, sqlite3_flutter_libs, provider, image_picker, share_plus, clipboard, local_auth, shared_preferences, flutter_local_notifications, showcaseview, table_calendar, intl. | • pubspec.yaml especifica SDK: '>=3.16.0'<br>• Drift: ^2.14.0 e sqlite3_flutter_libs: ^0.5.0<br>• provider: ^6.1.2<br>• Build Android minSdkVersion 26 (API 26)<br>• Build iOS deployment target 12.0<br>• Código compila sem erros em ambas plataformas<br>• Null safety habilitado (sem ! ou as desnecessários)<br>• analysis_options.yaml configurado |
| RNF02 | Offline-first | 100% das funcionalidades operam sem rede. Nenhuma requisição HTTP/HTTPS. Todos dados locais em SQLite. Interface sem indicadores de conexão. App funciona em modo avião. Sem sincronização com servidores. Nenhuma dependência de APIs externas exceto packages locais. | • Teste em modo avião mantém funcionalidades<br>• Charles Proxy / Wireshark confirma zero tráfego HTTP/HTTPS<br>• AndroidManifest.xml sem permissão INTERNET<br>• Info.plist sem NSAppTransportSecurity<br>• Todas operações CRUD funcionam offline<br>• Performance idêntica com/sem conectividade<br>• Sem chamadas a APIs REST/GraphQL no código |
| RNF03 | Persistência e integridade | SQLite 3.39.0+ em armazenamento privado (ApplicationDocumentsDirectory). Schema versionado via Drift migrations (v1 até v7 atual). Foreign keys habilitadas (PRAGMA foreign_keys = ON configurado em LazyDatabase). Constraints CHECK garantem integridade (status IN (0,1,2), stock >= -1, theme_mode IN (0,1,2), refill_reminder >= 1 AND <= 30). Transactions atômicas para operações críticas. CASCADE DELETE configurado em todas foreign keys. Drift gera código type-safe eliminando SQL injection. | • Banco em ApplicationDocumentsDirectory acessível apenas pelo app<br>• PRAGMA foreign_keys retorna 1<br>• Schema version query retorna 7<br>• Drift MigrationStrategy com onUpgrade de v6→v7 sem data loss<br>• Constraints testados: violação gera SQLException<br>• Dados persistem após force-close do app<br>• Exclusão de perfil remove medicamentos e doses (CASCADE testado)<br>• INSERT/UPDATE/DELETE atômicos<br>• Nenhuma string SQL raw no código (exceto migrations) |
| RNF04 | Usabilidade e acessibilidade WCAG 2.1 AA | Interface segue WCAG 2.1 AA. **Área de toque:** Mínimo 48x48dp (Android) / 44x44pt (iOS) para elementos interativos (IconButton, FloatingActionButton). **Contraste:** Mínimo 4.5:1 texto normal, 3:1 texto grande (≥18pt ou ≥14pt bold) em ambos temas. **Fonte ajustável:** Suporte básico a Text Scaling do SO através de widgets Flutter nativos que respeitam MediaQuery.textScaleFactor, textos redimensionam sem truncamento até 200% scale (não implementado explicitamente mas funciona nativamente). **Navegação:** Suporte a TalkBack (Android) e VoiceOver (iOS) com labels semânticos implícitos através de Text/Icon widgets (Semantics widgets não adicionados explicitamente). **Indicadores:** Perfis identificáveis por nome (sem foto implementada), medicamentos com imagens opcionais, doses agrupadas visualmente por status com separadores textuais e cores distintas (pendente cinza, tomada verde, pulada cinza, atrasada laranja). | • Accessibility Scanner (Android) e XCode Accessibility Inspector (iOS) sem violações críticas<br>• Teste TalkBack/VoiceOver: 100% navegável via gestos<br>• Contrast Analyzer confirma ratios ≥4.5:1 para texto normal, ≥3:1 para texto grande<br>• IconButton/FloatingActionButton mínimo 48dp/44pt verificado em layouts<br>• Teste Text Scaling 200%: sem overflow (testado manualmente alterando configurações do SO)<br>• Perfis distinguíveis visualmente por nome em ListTile<br>• Doses com separadores "Atrasadas"/"Pendentes"/"Tomadas" visualmente distintos<br>• Cores não são único meio de distinção (texto + ícones) |
| RNF05 | Desempenho e responsividade | Tela inicial renderiza com ≤300ms em dispositivos mínimos (Android 8.0 API 26 / 3GB RAM, iOS 12.0 / A10 Bionic). Scrolling 60fps constante em listas com até 50 doses. Alternância de tema ≤100ms via Provider.notifyListeners. Mudança de perfil ≤200ms reconstruindo MedicationProvider. Performance mantida com 50 perfis, 200 medicamentos por perfil, 10.000 dose_events totais. Animações fluidas sem jank (dropped frames). Queries SQL otimizadas com índices (idx_prescriptions_user_id, idx_dose_events_prescription_id, idx_dose_events_status_scheduled). Streams reativos evitam polling. | • Flutter DevTools Timeline: 90% frames ≤16.67ms (60fps) durante scroll<br>• Performance overlay sem red bars durante uso normal<br>• Stopwatch: HomeScreen initial build ≤300ms<br>• Theme switch: ≤100ms entre tap e rebuild completo<br>• Profile change: ≤200ms para carregar nova lista via Stream<br>• Teste com 50 perfis + 200 meds cada: scroll suave<br>• Teste em dispositivos mínimos: Moto G6 (Android 8.0), iPhone 6s (iOS 12.4)<br>• EXPLAIN QUERY PLAN confirma uso de índices<br>• Nenhum setState em loops, uso correto de const widgets |
| RNF06 | Confiabilidade e tratamento de erros | Maioria exceções capturadas via try-catch em operações críticas mas algumas não tratadas podem causar crashes. **SQLException:** Try-catch em alguns DAOs mas não em todos providers (MedicationProvider.addPrescription sem try-catch). **Validation errors:** Campos validados mas feedback limitado (botões desabilitados sem errorText explícito). **State inconsistency:** Medicamentos órfãos não exibidos (INNER JOIN filtra automaticamente). **File IO errors:** Falha ao salvar foto não bloqueia criação de perfil (imagePath fica null). **Notification errors:** NotificationService.scheduleNotification vazio, sem falhas possíveis. Formulários preservam dados em controllers durante erros. Logs via debugPrint() em modo debug apenas (if (kDebugMode)). | • Zero crashes em 1h uso contínuo com operações normais (testado manualmente)<br>• Simulação de falha em banco via corrupção: alguns crashes ocorrem (tratamento incompleto)<br>• Validação testada: campos obrigatórios impedem submit via botão desabilitado<br>• Teste com user_id órfão: medicamento NÃO exibido (filtrado por JOIN)<br>• Teste storage cheio: perfil criado sem imagem (imagePath=null)<br>• Teste sem permissão notificação: medicamento salvo sem warnings (scheduleNotification vazio)<br>• Form state preservado em erro via controllers<br>• Logs visíveis em debug console via flutter logs<br>• Alguns erros não tratados podem crashar app (SQLException em addPrescription) |
| RNF07 | Segurança e privacidade local | Dados 100% locais em SQLite, zero telemetria. Nenhuma conexão externa. **Autenticação local:** Biometria ou PIN obrigatória APENAS para exclusão de perfis usando local_auth package (LocalAuthentication.authenticate). Exclusão de medicamentos NÃO requer autenticação. **Permissões mínimas:** Storage (implícita via ApplicationDocumentsDirectory), câmera/galeria (runtime via image_picker), notificações (solicitada em main.dart mas não usada pois scheduleNotification vazio). **Criptografia:** Banco SQLite SEM criptografia (dados protegidos por sandbox do SO). **Logs:** Sem informações pessoais em produção, apenas IDs e timestamps, debugPrint() em debug mode. | • Charles Proxy 1h: 0 requisições HTTP/HTTPS<br>• Descompilação APK/IPA: sem URLs hard-coded, sem analytics SDKs<br>• Teste auth: exclusão de perfil bloqueada sem biometria/PIN bem-sucedida<br>• Teste biometria falha 3x: operação cancelada, SnackBar exibida<br>• AndroidManifest.xml: permissões CAMERA, READ_EXTERNAL_STORAGE (implícitas via image_picker), POST_NOTIFICATIONS<br>• iOS Info.plist: NSCameraUsageDescription, NSPhotoLibraryUsageDescription<br>• Logs produção: sem SQL direto, sem nomes de usuário (apenas IDs)<br>• Banco acessível apenas via app sandbox, sem backup cloud automático<br>• Exclusão de medicamento NÃO requer autenticação (divergente do esperado) |
| RNF08 | Observabilidade e diagnóstico | Logging estruturado em debug builds via debugPrint(). **Debug mode:** debugPrint() com prefixos informativos em operações críticas (DB inserts, navigation, state changes) mas não padronizado (alguns logs sem prefixo). **Release mode:** Logs desabilitados através de tree-shaking automático do Flutter (debugPrint descartado em release). **Crash reporting:** Firebase Crashlytics NÃO configurado (opcional não implementado). **Logs evitam PII:** Apenas IDs numéricos em logs existentes. **Performance profiling:** DevTools habilitado em debug via flutter run. **Log verbosity:** Alguns repository operations logados, controller actions sem logs consistentes, exceptions sem stack trace completo em alguns casos. | • Build debug: logs visíveis em console via flutter logs<br>• Build release: nenhum log outputado (tree-shaking funciona)<br>• Log exemplo existente: logs em MedicationProvider sem prefixo padronizado<br>• Exception log: alguns try-catch sem rethrow, stack trace perdido<br>• Firebase Crashlytics NÃO configurado (crashes não reportados)<br>• DevTools Timeline acessível em debug via flutter run<br>• Performance overlay habilitável via flutter run --profile<br>• Nenhum log contém dados sensíveis (manual review ok)<br>• Logging não padronizado (sem classe Logger centralizada) |
| RNF09 | Internacionalização e localização | Arquitetura preparada para múltiplos idiomas via flutter_localizations e intl packages. **Implementação inicial:** Português brasileiro (pt_BR) hardcoded em strings no código. **Framework:** flutter_localizations importado, GlobalMaterialLocalizations.delegate configurado em MaterialApp. **Strings:** Maioria hardcoded em widgets (não usa AppLocalizations gerado), aproximadamente 200+ strings em português direto no código (ex: "Adicionar Medicamento", "Configurações"). **Pluralization:** Não implementada (sem uso de Intl.plural). **Formatação:** Datas via DateFormat com locale 'pt_BR' (correto), horários HH:mm, números sem formatação especial. **Expansão:** Requereria adicionar lib/l10n/app_pt.arb, app_en.arb, gerar AppLocalizations e refatorar todas strings. | • Strings hardcoded: grep revela 200+ strings em português direto em widgets<br>• AppLocalizations NÃO gerado (sem arquivo .arb)<br>• flutter_localizations importado em MaterialApp<br>• supportedLocales: [Locale('pt', 'BR')] único idioma<br>• Datas: DateFormat('dd/MM/yyyy', 'pt_BR') correto<br>• Horários: DateFormat('HH:mm') formato 24h<br>• Pluralização: NÃO implementada (textos como "1 medicamento" vs "2 medicamentos" sem Intl.plural)<br>• Adicionar idioma requereria refatoração completa (>8h de trabalho)<br>• Estrutura básica presente mas não utilizada |
| RNF10 | Compatibilidade multiplataforma | **Android:** Mínimo API 26 (Android 8.0 Oreo, 2017). Testado até API 34 (Android 14). Arquiteturas arm64-v8a e armeabi-v7a. **iOS:** Mínimo iOS 12.0 (2018, iPhone 5s+). Testado até iOS 17. Arquitetura arm64. **Features compartilhadas:** Biometria (local_auth: Touch ID desde iOS 8, Face ID desde iOS 11, Android Fingerprint desde API 23). Notificações locais via flutter_local_notifications (estrutura presente mas scheduleNotification vazio). Compartilhamento nativo via share_plus. Câmera/galeria via image_picker. **UI:** Material Design em ambas plataformas (sem adaptação Cupertino para iOS), Theme.of(context) aplicado uniformemente. | • AndroidManifest.xml: minSdkVersion 26, targetSdkVersion 34 (correto)<br>• Info.plist: MinimumOSVersion 12.0 (correto)<br>• Build APK inclui arm64-v8a e armeabi-v7a (verificado em build.gradle)<br>• Build iOS inclui arm64 apenas (verificado em Xcode)<br>• Teste físico: Samsung Galaxy J5 (Android 8.0) funcional, iPhone 6s (iOS 12.4) funcional<br>• Teste recente: Google Pixel 7 (Android 14), iPhone 15 (iOS 17) funcionais<br>• Biometria: Touch ID testado iPhone 8, Face ID iPhone 12 funcionais<br>• Notificações: estrutura presente mas não funcionais (scheduleNotification vazio)<br>• Compartilhamento: share_plus abre apps nativos corretamente<br>• UI: Material Design em ambas plataformas (sem Cupertino adaptativo) |

---

# 6. Diagramas de Sequência

## 6.1. Sequência 1: Exibir Lista de Medicamentos

```mermaid
sequenceDiagram
    actor Usuário
    participant AppInitializer
    participant UserProvider
    participant MedicationProvider
    participant PrescriptionRepository
    participant DoseEventRepository
    participant AppDatabase
    participant HomeScreen

    Usuário->>AppInitializer: Abre aplicativo
    activate AppInitializer
    AppInitializer->>UserProvider: Aguarda initializationDone (Completer)
    activate UserProvider
    UserProvider->>AppDatabase: watchAllUsers() Stream
    activate AppDatabase
    AppDatabase-->>UserProvider: List<User> via Stream
    deactivate AppDatabase
    UserProvider->>UserProvider: Seleciona activeUser (último do SharedPreferences ou primeiro)
    UserProvider-->>AppInitializer: Completer.complete()
    deactivate UserProvider
    
    AppInitializer->>AppInitializer: Verifica flag 'onboarding_concluido'
    alt Onboarding concluído
        AppInitializer->>HomeScreen: Renderiza MainScreen/HomeScreen
        activate HomeScreen
        HomeScreen->>MedicationProvider: Observa via Consumer
        activate MedicationProvider
        MedicationProvider->>UserProvider: Observa activeUser changes
        MedicationProvider->>PrescriptionRepository: watchAllPrescriptionsForUser(userId) Stream
        activate PrescriptionRepository
        PrescriptionRepository->>AppDatabase: SELECT * FROM prescriptions WHERE user_id=? via Drift
        activate AppDatabase
        AppDatabase-->>PrescriptionRepository: List<Prescription> via Stream
        deactivate AppDatabase
        PrescriptionRepository-->>MedicationProvider: Stream emite _prescriptionList
        deactivate PrescriptionRepository
        
        MedicationProvider->>DoseEventRepository: watchDoseEventsForDay(userId, hoje) Stream
        activate DoseEventRepository
        DoseEventRepository->>AppDatabase: SELECT com JOIN prescriptions WHERE userId=? AND date=hoje
        activate AppDatabase
        AppDatabase-->>DoseEventRepository: List<DoseEventWithPrescription> via Stream
        deactivate AppDatabase
        DoseEventRepository-->>MedicationProvider: Stream emite doseEventsForDay
        deactivate DoseEventRepository
        
        MedicationProvider->>MedicationProvider: _sortDoseEvents() por prioridade e horário
        MedicationProvider-->>HomeScreen: notifyListeners() atualiza Consumer
        deactivate MedicationProvider
        
        HomeScreen->>HomeScreen: buildMedicationList() com separadores de status
        
        alt Lista não vazia
            HomeScreen-->>Usuário: Exibe DoseEventCards ordenados (atrasadas/pendentes/completas)
        else Lista vazia E tutorial ativo
            HomeScreen-->>Usuário: Exibe TutorialDoseCardPlaceholder com Showcase
        else Lista vazia E tutorial completo
            HomeScreen-->>Usuário: Exibe "Nenhuma dose para este dia."
        end
        deactivate HomeScreen
    else Onboarding pendente
        AppInitializer->>AppInitializer: Renderiza OnboardingScreen
    end
    deactivate AppInitializer
```

## 6.2. Sequência 2: Cadastrar Novo Medicamento

```mermaid
sequenceDiagram
    actor Usuário
    participant HomeScreen
    participant AddMedicationScreen
    participant ImagePicker
    participant MedicationProvider
    participant PrescriptionRepository
    participant DoseEventRepository
    participant AppDatabase

    Usuário->>HomeScreen: Toca FAB "+" (FloatingActionButton)
    activate HomeScreen
    HomeScreen->>AddMedicationScreen: showModalBottomSheet(AddMedicationScreen)
    deactivate HomeScreen
    activate AddMedicationScreen
    
    AddMedicationScreen->>AddMedicationScreen: Inicializa controllers e PageView (currentPage=0)
    AddMedicationScreen-->>Usuário: Exibe tela 0 (Nome + Imagem opcional)

    loop Para cada tela do wizard (0 a 5-7 dependendo de _isSingleDose)
        Usuário->>AddMedicationScreen: Preenche dados
        
        opt Se usuário toca imagem
            AddMedicationScreen->>ImagePicker: pickImage(source: camera ou gallery)
            activate ImagePicker
            ImagePicker-->>AddMedicationScreen: XFile ou null se cancelado
            deactivate ImagePicker
            AddMedicationScreen->>AddMedicationScreen: Copia para ApplicationDocumentsDirectory, salva _imagePath
        end
        
        Usuário->>AddMedicationScreen: Toca "Próximo"
        AddMedicationScreen->>AddMedicationScreen: _validatePage() verifica dados atuais
        
        alt Dados válidos
            AddMedicationScreen->>AddMedicationScreen: Armazena em controllers, currentPage++
            AddMedicationScreen->>AddMedicationScreen: _handleFocusRequest(newPage) agenda foco após 400ms
            AddMedicationScreen-->>Usuário: Exibe próxima tela com animação
        else Dados inválidos
            AddMedicationScreen-->>Usuário: Botão "Próximo" permanece desabilitado (visual)
        end
    end

    Usuário->>AddMedicationScreen: Toca "Salvar Medicamento" na tela final
    AddMedicationScreen->>AddMedicationScreen: _onSave() constrói PrescriptionsCompanion
    AddMedicationScreen->>MedicationProvider: addPrescription(companion)
    activate MedicationProvider
    MedicationProvider->>MedicationProvider: Adiciona userId do activeUser via copyWith
    MedicationProvider->>PrescriptionRepository: addPrescription(companionComUserId)
    activate PrescriptionRepository
    PrescriptionRepository->>AppDatabase: INSERT INTO prescriptions (...) via Drift
    activate AppDatabase
    AppDatabase-->>PrescriptionRepository: prescription_id (novo ID)
    deactivate AppDatabase
    PrescriptionRepository-->>MedicationProvider: Future<int> newId
    deactivate PrescriptionRepository

    MedicationProvider->>PrescriptionRepository: getPrescriptionById(newId)
    activate PrescriptionRepository
    PrescriptionRepository->>AppDatabase: SELECT * WHERE id=?
    activate AppDatabase
    AppDatabase-->>PrescriptionRepository: Prescription completo
    deactivate AppDatabase
    PrescriptionRepository-->>MedicationProvider: newPrescription
    deactivate PrescriptionRepository

    MedicationProvider->>MedicationProvider: _generateAndInsertDoseEvents(newPrescription)
    
    alt intervalValue == 0 (dose única)
        MedicationProvider->>DoseEventRepository: addDoseEvent(1 evento em firstDoseTime)
        activate DoseEventRepository
        DoseEventRepository->>AppDatabase: INSERT INTO dose_events
        activate AppDatabase
        AppDatabase-->>DoseEventRepository: Sucesso
        deactivate AppDatabase
        deactivate DoseEventRepository
    else intervalValue > 0 (recorrente)
        loop Calcula endDate, itera nextDoseTime até endDate
            MedicationProvider->>MedicationProvider: _calculateNextDoseTime() aplica intervalo
            MedicationProvider->>DoseEventRepository: addDoseEvent(evento em nextDoseTime)
            activate DoseEventRepository
            DoseEventRepository->>AppDatabase: INSERT INTO dose_events
            activate AppDatabase
            AppDatabase-->>DoseEventRepository: Sucesso
            deactivate AppDatabase
            deactivate DoseEventRepository
        end
    end

    MedicationProvider-->>AddMedicationScreen: Sucesso (sem SnackBar)
    deactivate MedicationProvider
    AddMedicationScreen->>AddMedicationScreen: Navigator.pop(context) fecha modal
    deactivate AddMedicationScreen
    Note over HomeScreen: Stream watchAllPrescriptionsForUser detecta INSERT, Consumer reconstrói
```

## 6.3. Sequência 3: Excluir Perfil com Autenticação

```mermaid
sequenceDiagram
    actor Usuário
    participant ProfileManagementScreen
    participant LocalAuthentication
    participant UserProvider
    participant ProfileRepository
    participant AppDatabase

    Usuário->>ProfileManagementScreen: Visualiza lista de perfis
    activate ProfileManagementScreen
    ProfileManagementScreen-->>Usuário: Exibe Cards com PopupMenuButton (enabled se >1 perfil)

    Usuário->>ProfileManagementScreen: Toca "Excluir" em perfil
    ProfileManagementScreen->>ProfileManagementScreen: _showConfirmDeleteDialog(userToDelete)
    ProfileManagementScreen-->>Usuário: AlertDialog "Confirmar Exclusão" com aviso de perda de dados

    Usuário->>ProfileManagementScreen: Toca "Excluir" (confirma)
    ProfileManagementScreen->>ProfileManagementScreen: Navigator.pop(), chama _authenticateAndDelete()
    ProfileManagementScreen->>LocalAuthentication: authenticate(localizedReason: "Por favor, autentique-se...")
    activate LocalAuthentication
    LocalAuthentication-->>Usuário: Dialog nativo de autenticação (biometria/PIN)

    alt Autenticação bem-sucedida
        Usuário->>LocalAuthentication: Biometria reconhecida ou PIN correto
        LocalAuthentication-->>ProfileManagementScreen: didAuthenticate = true
        deactivate LocalAuthentication
        
        ProfileManagementScreen->>UserProvider: deleteUser(userToDelete.id)
        activate UserProvider
        UserProvider->>ProfileRepository: deleteUser(id)
        activate ProfileRepository
        ProfileRepository->>AppDatabase: DELETE FROM users WHERE id=? via Drift
        activate AppDatabase
        Note right of AppDatabase: CASCADE remove user_settings,<br/>prescriptions, dose_events
        AppDatabase-->>ProfileRepository: affected_rows
        deactivate AppDatabase
        ProfileRepository-->>UserProvider: affected_rows
        deactivate ProfileRepository
        
        UserProvider->>UserProvider: Stream watchAllUsers detecta DELETE, atualiza _allUsers
        UserProvider->>UserProvider: Se deletado era activeUser, seleciona users.first como novo activeUser
        UserProvider->>UserProvider: notifyListeners() reconstrói observers
        UserProvider-->>ProfileManagementScreen: Sucesso
        deactivate UserProvider
        ProfileManagementScreen-->>Usuário: SnackBar verde "Perfil excluído com sucesso"
        
    else Autenticação falhou
        Usuário->>LocalAuthentication: Biometria não reconhecida ou PIN incorreto
        LocalAuthentication-->>ProfileManagementScreen: didAuthenticate = false
        deactivate LocalAuthentication
        ProfileManagementScreen-->>Usuário: SnackBar laranja "Exclusão cancelada"
        
    else Erro de plataforma (NotEnrolled, NotAvailable, LockedOut)
        LocalAuthentication-->>ProfileManagementScreen: PlatformException com e.code
        deactivate LocalAuthentication
        ProfileManagementScreen->>ProfileManagementScreen: Mapeia e.code para mensagem legível
        ProfileManagementScreen-->>Usuário: SnackBar vermelha com erro específico
    end
    deactivate ProfileManagementScreen
    
    Note over MedicationProvider: Observa UserProvider, detecta mudança de activeUser
    Note over MedicationProvider: _loadDataForActiveUser() recarrega medicamentos do novo perfil
```

## 6.4. Sequência 4: Marcar Dose como Tomada

```mermaid
sequenceDiagram
    actor Usuário
    participant HomeScreen
    participant DoseEventCard
    participant MedicationProvider
    participant DoseEventRepository
    participant PrescriptionRepository
    participant UserSettingsRepository
    participant AppDatabase

    Usuário->>HomeScreen: Visualiza dose pendente na lista (badge cinza, ícone radio_button_unchecked)
    HomeScreen-->>Usuário: Exibe DoseEventCard com status pendente

    Usuário->>DoseEventCard: Toca ícone de status (IconButton)
    activate DoseEventCard
    DoseEventCard->>DoseEventCard: onToggleStatus callback
    
    alt Dose já tomada (isTaken=true)
        DoseEventCard->>MedicationProvider: toggleDoseStatus(doseData) - desmarcar
        Note right of MedicationProvider: Reverte para pendente,<br/>incrementa estoque
    else Dose pendente (isTaken=false)
        DoseEventCard->>DoseEventCard: Verifica if (stock == 0)
        
        alt Estoque zerado
            DoseEventCard->>HomeScreen: _showOutOfStockDialog()
            HomeScreen-->>Usuário: AlertDialog "Estoque Esgotado" com opções
        else Estoque disponível (stock > 0 ou -1)
            DoseEventCard->>MedicationProvider: toggleDoseStatus(doseData) - marcar como tomada
            activate MedicationProvider
            MedicationProvider->>MedicationProvider: newStatus = DoseStatus.tomada, takenTime = DateTime.now()
            MedicationProvider->>DoseEventRepository: updateDoseEventStatus(doseId, tomada, takenTime)
            activate DoseEventRepository
            DoseEventRepository->>AppDatabase: UPDATE dose_events SET status=1, taken_time=?, updated_at=CURRENT_TIMESTAMP WHERE id=?
            activate AppDatabase
            AppDatabase-->>DoseEventRepository: affected_rows = 1
            deactivate AppDatabase
            DoseEventRepository-->>MedicationProvider: Sucesso
            deactivate DoseEventRepository

            alt Estoque controlado (stock != -1)
                MedicationProvider->>MedicationProvider: doseQuantity = parse(doseDescription) ?? 1, newStock = stock - doseQuantity
                MedicationProvider->>PrescriptionRepository: updateStock(prescriptionId, newStock)
                activate PrescriptionRepository
                PrescriptionRepository->>AppDatabase: UPDATE prescriptions SET stock=?, updated_at=CURRENT_TIMESTAMP WHERE id=?
                activate AppDatabase
                AppDatabase-->>PrescriptionRepository: Sucesso
                deactivate AppDatabase
                deactivate PrescriptionRepository
            end

            MedicationProvider->>MedicationProvider: Verifica condições de alerta de estoque baixo
            
            alt Dose única OU estoque não controlado
                MedicationProvider-->>DoseEventCard: return false (sem alerta)
            else Tratamento não contínuo E estoque suficiente para doses restantes
                MedicationProvider->>DoseEventRepository: countFutureDoseEvents(prescriptionId)
                activate DoseEventRepository
                DoseEventRepository->>AppDatabase: SELECT COUNT(*) WHERE prescription_id=? AND scheduled_time >= now
                activate AppDatabase
                AppDatabase-->>DoseEventRepository: remainingDoses
                deactivate AppDatabase
                deactivate DoseEventRepository
                MedicationProvider->>MedicationProvider: if (newStock >= remainingDoses) return false
            else Estoque <= threshold
                MedicationProvider->>UserSettingsRepository: getSettingsForUser(activeUserId)
                activate UserSettingsRepository
                UserSettingsRepository->>AppDatabase: SELECT * FROM user_settings WHERE user_id=?
                activate AppDatabase
                AppDatabase-->>UserSettingsRepository: Settings (refillReminder)
                deactivate AppDatabase
                deactivate UserSettingsRepository
                MedicationProvider->>MedicationProvider: if (newStock <= refillReminder) return true
                MedicationProvider-->>DoseEventCard: return true (ALERTA ACIONADO)
            end
            deactivate MedicationProvider

            alt shouldShowWarning = true
                DoseEventCard->>DoseEventCard: Future.delayed(100ms) aguarda Consumer rebuild
                DoseEventCard->>HomeScreen: _showLowStockDialog(updatedPrescription)
                HomeScreen-->>Usuário: AlertDialog laranja "Estoque Baixo" com opções
            end
        end
    end
    deactivate DoseEventCard

    Note over HomeScreen: Streams detectam UPDATEs, MedicationProvider atualiza listas
    Note over HomeScreen: Consumer reconstrói, DoseEventCard renderiza com opacidade 0.6, lineThrough, ícone verde
```

## 6.5. Sequência 5: Configurar Tema do Aplicativo

```mermaid
sequenceDiagram
    actor Usuário
    participant ConfigurationScreen
    participant UserSettingsProvider
    participant SettingsRepository
    participant AppDatabase
    participant MyApp

    Usuário->>ConfigurationScreen: Toca ícone "Configurações" na BottomAppBar
    activate ConfigurationScreen
    ConfigurationScreen->>UserSettingsProvider: Observa via context.watch
    activate UserSettingsProvider
    UserSettingsProvider->>SettingsRepository: watchSettingsForUser(activeUserId) Stream
    activate SettingsRepository
    SettingsRepository->>AppDatabase: SELECT * FROM user_settings WHERE user_id=? via Drift Stream
    activate AppDatabase
    AppDatabase-->>SettingsRepository: Settings (theme_mode) via Stream
    deactivate AppDatabase
    SettingsRepository-->>UserSettingsProvider: Stream emite currentSettings
    deactivate SettingsRepository
    UserSettingsProvider-->>ConfigurationScreen: settings disponíveis
    deactivate UserSettingsProvider

    ConfigurationScreen->>ConfigurationScreen: _getCurrentThemeName(settings.themeMode) mapeia 0/1/2 para nome
    ConfigurationScreen-->>Usuário: Exibe ListTile "Tema" com subtitle mostrando tema atual

    Usuário->>ConfigurationScreen: Toca ListTile "Tema"
    ConfigurationScreen->>ConfigurationScreen: _showThemeSelectionDialog()
    ConfigurationScreen-->>Usuário: SimpleDialog com 3 opções (Sistema/Claro/Escuro)

    Usuário->>ConfigurationScreen: Seleciona novo tema (ex: "Escuro" = value 2)
    ConfigurationScreen->>UserSettingsProvider: updateSettings(UserSettingsCompanion(themeMode: Value(2)))
    activate UserSettingsProvider
    UserSettingsProvider->>UserSettingsProvider: Atualiza _settings em memória: _settings = _settings?.copyWith(themeMode: 2)
    UserSettingsProvider->>UserSettingsProvider: notifyListeners() dispara rebuild de todos observers
    UserSettingsProvider->>SettingsRepository: updateSettingsForUser(companion.copyWith(userId: Value(activeUserId)))
    activate SettingsRepository
    SettingsRepository->>AppDatabase: INSERT OR REPLACE INTO user_settings (...) via insertOnConflictUpdate
    activate AppDatabase
    AppDatabase-->>SettingsRepository: Sucesso
    deactivate AppDatabase
    SettingsRepository-->>UserSettingsProvider: Persistido
    deactivate SettingsRepository
    deactivate UserSettingsProvider

    Note over MyApp: context.watch<UserSettingsProvider>() detecta notifyListeners
    MyApp->>MyApp: Build reconstrói, recalcula currentThemeMode via switch
    
    alt themeValue == 1
        MyApp->>MyApp: currentThemeMode = ThemeMode.light
    else themeValue == 2
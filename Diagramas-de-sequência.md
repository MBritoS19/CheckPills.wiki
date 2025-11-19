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

## 6.3. Sequência 3: Login de Usuário

```mermaid
sequenceDiagram
    actor Usuário
    participant LoginScreen
    participant AuthController
    participant UserRepository
    participant AppDatabase
    participant UserProvider

    Usuário->>LoginScreen: Abre tela de login
    activate LoginScreen
    LoginScreen-->>Usuário: Exibe campos Email e Senha, botão "Entrar"

    Usuário->>LoginScreen: Preenche email e senha
    Usuário->>LoginScreen: Toca "Entrar"

    %% Ativação do AuthController antes do alt
    LoginScreen->>AuthController: login(email, senha)
    activate AuthController

    AuthController->>UserRepository: getUserByEmail(email)
    activate UserRepository
    UserRepository->>AppDatabase: SELECT * FROM users WHERE email=?
    activate AppDatabase
    AppDatabase-->>UserRepository: Retorna usuário
    deactivate AppDatabase
    UserRepository-->>AuthController: usuário
    deactivate UserRepository

    alt Usuário encontrado e senha correta
        AuthController->>UserProvider: setActiveUser(user)
        activate UserProvider
        UserProvider->>UserProvider: notifyListeners()
        UserProvider-->>AuthController: Atualizado
        deactivate UserProvider

        AuthController-->>LoginScreen: login sucesso
        LoginScreen->>LoginScreen: Navigator.pushAndRemoveUntil(HomeScreen)
        Usuário->>Usuário: Chega na HomeScreen
    else Usuário não encontrado ou senha incorreta
        AuthController-->>LoginScreen: login falhou
        LoginScreen-->>Usuário: Mostra SnackBar vermelho "Email ou senha incorretos"
    end

    %% Desativa AuthController apenas uma vez no final
    deactivate AuthController
    deactivate LoginScreen

```

---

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

---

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

    Usuário->>ConfigurationScreen: Seleciona novo tema (ex: "Escuro")
    ConfigurationScreen->>UserSettingsProvider: updateSettings(UserSettingsCompanion(themeMode: Value(2)))
    activate UserSettingsProvider
    UserSettingsProvider->>UserSettingsProvider: Atualiza _settings em memória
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
    MyApp->>MyApp: Build reconstrói, recalcula currentThemeMode

    alt Tema claro selecionado
        MyApp->>MyApp: currentThemeMode = ThemeMode.light
    else Tema escuro selecionado
        MyApp->>MyApp: currentThemeMode = ThemeMode.dark
    else Tema do sistema selecionado
        MyApp->>MyApp: currentThemeMode = ThemeMode.system
    end
```

---

## 6.6. Sequência 6: Visualizar onboarding na primeira utilização

```mermaid
sequenceDiagram
    actor Usuário
    participant main.dart
    participant OnboardingScreen
    participant OnboardingController
    participant InitialSetupScreen
    participant ProfileRepository
    participant SettingsRepository
    participant AppDatabase

    Usuário->>main.dart: Abre app pela primeira vez
    activate main.dart
    main.dart->>SettingsRepository: get()
    activate SettingsRepository
    SettingsRepository->>AppDatabase: SELECT first_time_setup_complete FROM user_settings WHERE id = 1
    activate AppDatabase
    AppDatabase-->>SettingsRepository: firstTimeSetupComplete = false
    deactivate AppDatabase
    SettingsRepository-->>main.dart: settings
    deactivate SettingsRepository

    main.dart->>OnboardingScreen: Navigator.push(OnboardingScreen)
    deactivate main.dart
    activate OnboardingScreen

    OnboardingScreen->>OnboardingScreen: Inicializa PageView com 5 páginas
    OnboardingScreen-->>Usuário: Exibe página 1 (Welcome + logo)

    loop Para páginas 1-5
        Usuário->>OnboardingScreen: Toca "Próximo" ou swipe
        OnboardingScreen->>OnboardingController: nextPage()
        activate OnboardingController
        OnboardingController->>OnboardingController: currentPage++
        OnboardingController-->>OnboardingScreen: Atualiza estado
        deactivate OnboardingController
        OnboardingScreen-->>Usuário: Exibe próxima página (Perfis, Medicamentos, etc)
        
        alt Usuário decide pular
            Usuário->>OnboardingScreen: Toca "Pular"
            OnboardingScreen->>OnboardingController: skipToSetup()
            activate OnboardingController
            OnboardingController->>OnboardingController: currentPage = 5
            OnboardingController-->>OnboardingScreen: Estado atualizado
            deactivate OnboardingController
        end
    end

    OnboardingScreen->>InitialSetupScreen: Navigator.push(InitialSetupScreen)
    deactivate OnboardingScreen
    activate InitialSetupScreen

    InitialSetupScreen-->>Usuário: Exibe formulário obrigatório: Nome do perfil

    Usuário->>InitialSetupScreen: Preenche nome "João Silva"
    Usuário->>InitialSetupScreen: Toca "Começar"

    InitialSetupScreen->>InitialSetupScreen: Valida nome (1-50 caracteres)
    InitialSetupScreen->>OnboardingController: completeInitialSetup(name: "João Silva")
    activate OnboardingController
    OnboardingController->>ProfileRepository: insert(profile)
    activate ProfileRepository
    ProfileRepository->>AppDatabase: INSERT INTO users (name, created_at) VALUES (?, CURRENT_TIMESTAMP)
    activate AppDatabase
    AppDatabase-->>ProfileRepository: user_id = 1
    deactivate AppDatabase
    ProfileRepository-->>OnboardingController: profileId
    deactivate ProfileRepository

    OnboardingController->>SettingsRepository: completeFirstTimeSetup()
    activate SettingsRepository
    SettingsRepository->>AppDatabase: UPDATE user_settings SET first_time_setup_complete = 1 WHERE id = 1
    activate AppDatabase
    AppDatabase-->>SettingsRepository: success
    deactivate AppDatabase
    SettingsRepository-->>OnboardingController: true
    deactivate SettingsRepository

    OnboardingController-->>InitialSetupScreen: true (sucesso)
    deactivate OnboardingController
    InitialSetupScreen->>InitialSetupScreen: Navigator.pushAndRemoveUntil(HomeScreen)
    deactivate InitialSetupScreen
    Usuário->>Usuário: Chega na HomeScreen pronto para usar app
```

---

## 6.7. Sequência 7: Compartilhar texto de medicamentos

```mermaid
sequenceDiagram
    actor Usuário
    participant HomeScreen
    participant ShareDialog
    participant HomeController
    participant PrescriptionRepository
    participant ShareService
    participant Clipboard

    Usuário->>HomeScreen: Visualiza perfil com medicamentos
    HomeScreen-->>Usuário: Exibe botão "Compartilhar" no AppBar

    Usuário->>HomeScreen: Toca botão compartilhar
    activate HomeScreen
    HomeScreen->>HomeController: getMedicationsByProfile(activeProfile.id)
    activate HomeController
    HomeController->>PrescriptionRepository: getByProfile(activeProfile.id)
    activate PrescriptionRepository
    PrescriptionRepository-->>HomeController: List<Prescription>
    deactivate PrescriptionRepository
    HomeController-->>HomeScreen: medications
    deactivate HomeController

    HomeScreen->>ShareDialog: showDialog(ShareDialog)
    activate ShareDialog
    ShareDialog-->>Usuário: Exibe lista com CheckboxListTile

    Usuário->>ShareDialog: Marca 2 medicamentos
    Usuário->>ShareDialog: Toca "Copiar texto" ou "Compartilhar"

    ShareDialog->>ShareDialog: if (selectedMeds.isEmpty) exibe alerta
    ShareDialog->>HomeController: generateShareText(selectedMeds)
    activate HomeController
    HomeController->>HomeController: Constrói texto formatado com loop
    HomeController-->>ShareDialog: String textCompleto
    deactivate HomeController

    alt Usuário escolheu "Copiar texto"
        ShareDialog->>Clipboard: setData(ClipboardData(text: textCompleto))
        activate Clipboard
        Clipboard-->>ShareDialog: Texto copiado
        deactivate Clipboard
        ShareDialog-->>Usuário: SnackBar verde "Texto copiado"
        
    else Usuário escolheu "Compartilhar"
        ShareDialog->>ShareService: share(text: textCompleto, subject: "Medicamentos")
        activate ShareService
        ShareService->>ShareService: Abre share sheet nativo do SO
        ShareService-->>Usuário: Mostra apps disponíveis (WhatsApp, Email, etc)
        deactivate ShareService
        
        Usuário->>Usuário: Seleciona WhatsApp
        Usuário->>Usuário: App abre com texto pré-preenchido
    end

    ShareDialog->>ShareDialog: Navigator.pop()
    deactivate ShareDialog
    deactivate HomeScreen
```

## 6.8. Sequência: Visualizar Relatório de Histórico

```mermaid
sequenceDiagram
    actor Usuário
    participant ConfigScreen as Tela de Configurações
    participant ReportsScreen as Tela de Relatórios
    participant ReportsProvider as Provedor de Relatórios
    participant DoseEventRepo as Repositório de Doses
    participant Database as Banco de Dados

    Usuário->>ConfigScreen: Toca "Relatórios e Estatísticas"
    activate ConfigScreen
    ConfigScreen->>ReportsScreen: Navega para tela de relatórios
    deactivate ConfigScreen
    
    activate ReportsScreen
    ReportsScreen->>ReportsScreen: Exibe indicador de carregamento
    ReportsScreen->>ReportsProvider: Inicializa e carrega dados
    activate ReportsProvider
    
    ReportsProvider->>DoseEventRepo: Consultar doses passadas
    activate DoseEventRepo
    Note over DoseEventRepo: Filtra por userId e data < hoje<br/>Ordena por data decrescente
    DoseEventRepo->>Database: SELECT com JOIN em prescriptions
    activate Database
    Database-->>DoseEventRepo: Lista de doses com detalhes
    deactivate Database
    DoseEventRepo-->>ReportsProvider: Lista de DoseEventWithPrescription
    deactivate DoseEventRepo
    
    ReportsProvider->>ReportsProvider: Calcula estatísticas
    Note over ReportsProvider: Total de doses<br/>Doses tomadas (status=1)<br/>Percentual de adesão<br/>Tempo médio de atraso
    
    ReportsProvider-->>ReportsScreen: Dados processados
    deactivate ReportsProvider
    
    ReportsScreen->>ReportsScreen: Renderiza cabeçalho com estatísticas
    ReportsScreen->>ReportsScreen: Renderiza lista de doses agrupadas
    ReportsScreen-->>Usuário: Exibe relatório completo
    
    loop Para cada dose na lista
        Usuário->>ReportsScreen: Rola lista verticalmente
        ReportsScreen->>ReportsScreen: Carrega próximo lote (paginação)
        
        opt Usuário expande dose
            Usuário->>ReportsScreen: Toca card de dose
            ReportsScreen->>ReportsScreen: Anima expansão do card
            ReportsScreen-->>Usuário: Mostra detalhes adicionais
        end
    end
    
    opt Usuário filtra por perfil
        Usuário->>ReportsScreen: Seleciona perfil diferente
        ReportsScreen->>ReportsProvider: Recarrega com novo userId
        activate ReportsProvider
        ReportsProvider->>DoseEventRepo: Nova consulta filtrada
        DoseEventRepo-->>ReportsProvider: Novos dados
        ReportsProvider-->>ReportsScreen: Atualiza interface
        deactivate ReportsProvider
    end
    
    opt Usuário exporta relatório
        Usuário->>ReportsScreen: Toca botão de compartilhamento
        ReportsScreen->>ReportsScreen: Gera texto ou imagem
        ReportsScreen->>ReportsScreen: Abre seletor de compartilhamento
        ReportsScreen-->>Usuário: Sistema exibe apps disponíveis
    end
    
    Usuário->>ReportsScreen: Toca botão voltar
    ReportsScreen->>ConfigScreen: Retorna para configurações
    deactivate ReportsScreen
```

---

## 6.9. Sequência: Criar Backup Local

```mermaid
sequenceDiagram
    actor Usuário
    participant ConfigScreen as Tela de Configurações
    participant BackupModal as Modal de Backup
    participant BackupProvider as Provedor de Backup
    participant BackupService as Serviço de Backup
    participant Database as Banco de Dados
    participant FileSystem as Sistema de Arquivos
    participant ShareService as Serviço de Compartilhamento

    Usuário->>ConfigScreen: Toca "Backup e Restauração"
    activate ConfigScreen
    ConfigScreen->>BackupModal: Exibe modal (70% altura)
    deactivate ConfigScreen
    activate BackupModal
    
    BackupModal->>BackupModal: Renderiza lista de backups existentes
    BackupModal-->>Usuário: Mostra seção de backups e botões
    
    Usuário->>BackupModal: Toca "Criar Backup"
    BackupModal->>BackupModal: Exibe modal de escolha
    BackupModal-->>Usuário: "Backup Local" ou "Compartilhar"
    
    alt Usuário escolhe Backup Local
        Usuário->>BackupModal: Toca "Backup Local"
        BackupModal->>BackupProvider: Chama createLocalBackup()
        activate BackupProvider
        BackupProvider->>BackupProvider: Atualiza estado (isBackingUp=true)
        BackupProvider-->>BackupModal: Reconstrói interface
        BackupModal->>BackupModal: Exibe indicador de progresso
        
        BackupProvider->>BackupService: Executa exportBackupToFile()
        activate BackupService
        
        BackupService->>BackupService: Obtém versão do app
        BackupService->>BackupService: Captura timestamp
        
        BackupService->>Database: Consulta tabela users
        activate Database
        Database-->>BackupService: Lista de perfis
        BackupService->>Database: Consulta tabela prescriptions
        Database-->>BackupService: Lista de medicamentos
        BackupService->>Database: Consulta tabela user_settings
        Database-->>BackupService: Lista de configurações
        BackupService->>Database: Consulta tabela dose_events
        Database-->>BackupService: Lista de doses
        deactivate Database
        
        BackupService->>BackupService: Converte para objetos de backup
        BackupService->>BackupService: Serializa para JSON
        Note over BackupService: Gera string JSON completa<br/>com todos os dados
        
        BackupService->>FileSystem: Obtém diretório de documentos
        activate FileSystem
        FileSystem-->>BackupService: Caminho do diretório
        BackupService->>FileSystem: Cria arquivo com nome único
        Note over FileSystem: checkpills_backup_[timestamp].json
        BackupService->>FileSystem: Escreve string JSON
        FileSystem-->>BackupService: Arquivo criado com sucesso
        deactivate FileSystem
        
        BackupService-->>BackupProvider: Retorna objeto File
        deactivate BackupService
        
        BackupProvider->>BackupProvider: Atualiza estado (isBackingUp=false)
        BackupProvider->>BackupProvider: Recarrega lista de backups
        BackupProvider-->>BackupModal: Notifica conclusão
        deactivate BackupProvider
        
        BackupModal->>BackupModal: Oculta indicador
        BackupModal->>BackupModal: Atualiza lista com novo backup
        BackupModal-->>Usuário: Exibe SnackBar verde "Backup criado"
        
    else Usuário escolhe Compartilhar
        Usuário->>BackupModal: Toca "Compartilhar Backup"
        BackupModal->>BackupProvider: Chama createAndShareBackup()
        activate BackupProvider
        BackupProvider->>BackupService: Executa shareBackup()
        activate BackupService
        
        BackupService->>BackupService: Cria arquivo (processo anterior)
        BackupService->>ShareService: Invoca shareXFiles()
        activate ShareService
        Note over ShareService: Prepara arquivo para compartilhamento<br/>com assunto e texto descritivo
        ShareService-->>Usuário: Abre seletor nativo
        deactivate ShareService
        
        Usuário->>Usuário: Escolhe app de destino
        Note over Usuário: WhatsApp, Email, Drive, etc
        
        BackupService-->>BackupProvider: Compartilhamento iniciado
        deactivate BackupService
        BackupProvider-->>BackupModal: Operação concluída
        deactivate BackupProvider
        
        BackupModal-->>Usuário: Arquivo disponibilizado
    end
    
    deactivate BackupModal
```

---

## 6.10. Sequência: Restaurar Backup

```mermaid
sequenceDiagram
    actor Usuário
    participant BackupModal as Modal de Backup
    participant FilePicker as Seletor de Arquivos
    participant BackupProvider as Provedor de Backup
    participant BackupService as Serviço de Backup
    participant Database as Banco de Dados
    participant SharedPrefs as SharedPreferences
    participant MainScreen as Tela Principal

    Usuário->>BackupModal: Toca "Procurar Arquivo"
    activate BackupModal
    BackupModal->>FilePicker: Abre seletor nativo
    activate FilePicker
    Note over FilePicker: Filtro: apenas arquivos .json
    FilePicker-->>Usuário: Exibe arquivos disponíveis
    
    Usuário->>FilePicker: Seleciona arquivo de backup
    FilePicker-->>BackupModal: Retorna caminho do arquivo
    deactivate FilePicker
    
    BackupModal->>BackupService: Lê e valida arquivo
    activate BackupService
    BackupService->>BackupService: Lê conteúdo JSON
    BackupService->>BackupService: Decodifica JSON
    BackupService->>BackupService: Cria objeto BackupData
    
    BackupService->>BackupService: Valida integridade
    Note over BackupService: Verifica estrutura<br/>Valida chaves estrangeiras<br/>Confirma consistência
    
    alt Arquivo válido
        BackupService-->>BackupModal: Validação OK
        deactivate BackupService
        
        BackupModal->>BackupModal: Exibe diálogo de confirmação
        Note over BackupModal: Mostra estatísticas do backup<br/>Avisa sobre substituição de dados
        BackupModal-->>Usuário: Aguarda confirmação
        
        alt Usuário confirma
            Usuário->>BackupModal: Toca "Restaurar"
            BackupModal->>BackupProvider: Chama restoreFromSpecificFile()
            activate BackupProvider
            BackupProvider->>BackupProvider: Atualiza estado (isRestoring=true)
            BackupProvider-->>BackupModal: Reconstrói interface
            BackupModal->>BackupModal: Exibe indicador de progresso
            
            BackupProvider->>SharedPrefs: Salva estado atual
            activate SharedPrefs
            Note over SharedPrefs: Preserva flags:<br/>- home_tutorial_concluido<br/>- onboarding_concluido
            SharedPrefs-->>BackupProvider: Estado salvo
            deactivate SharedPrefs
            
            BackupProvider->>BackupService: Executa _restoreBackup()
            activate BackupService
            BackupService->>Database: Inicia transação
            activate Database
            
            Database->>Database: DELETE FROM dose_events
            Database->>Database: DELETE FROM prescriptions
            Database->>Database: DELETE FROM user_settings
            Database->>Database: DELETE FROM users
            Note over Database: Remove todos os dados<br/>em ordem reversa
            
            loop Para cada tabela do backup
                BackupService->>Database: INSERT registros
                Note over Database: Insere com IDs originais<br/>preservando chaves
            end
            
            Database->>Database: Valida integridade referencial
            Database->>Database: Commit da transação
            Database-->>BackupService: Restauração concluída
            deactivate Database
            deactivate BackupService
            
            BackupProvider->>SharedPrefs: Restaura flags preservadas
            activate SharedPrefs
            SharedPrefs-->>BackupProvider: Flags restauradas
            deactivate SharedPrefs
            
            BackupProvider->>BackupProvider: Atualiza estado (isRestoring=false)
            BackupProvider-->>BackupModal: Notifica conclusão
            deactivate BackupProvider
            
            BackupModal->>MainScreen: Navega para tela inicial
            activate MainScreen
            MainScreen->>MainScreen: Recarrega todos os providers
            MainScreen-->>Usuário: Exibe SnackBar verde "Restauração OK"
            deactivate MainScreen
            
        else Usuário cancela
            Usuário->>BackupModal: Toca "Cancelar"
            BackupModal-->>Usuário: Fecha diálogo sem ação
        end
        
    else Arquivo inválido
        BackupService-->>BackupModal: Erro de validação
        BackupModal-->>Usuário: Exibe SnackBar vermelho com erro
    end
    
    deactivate BackupModal
```

---

## 6.11. Sequência: Reinicializar Aplicativo

```mermaid
sequenceDiagram
    actor Usuário
    participant ConfigScreen as Tela de Configurações
    participant UserProvider as Provedor de Usuários
    participant Database as Banco de Dados
    participant SharedPrefs as SharedPreferences
    participant AppInitializer as Inicializador
    participant OnboardingScreen as Tela de Onboarding

    Usuário->>ConfigScreen: Toca "Reiniciar Aplicativo" (vermelho)
    activate ConfigScreen
    ConfigScreen->>ConfigScreen: Exibe diálogo de confirmação
    Note over ConfigScreen: Lista completa de dados<br/>que serão perdidos<br/>Aviso de irreversibilidade
    ConfigScreen-->>Usuário: Aguarda confirmação
    
    alt Usuário confirma
        Usuário->>ConfigScreen: Toca "Reiniciar Tudo"
        ConfigScreen->>ConfigScreen: Fecha diálogo
        ConfigScreen->>ConfigScreen: Atualiza estado (isResetting=true)
        ConfigScreen->>ConfigScreen: Exibe tela de carregamento
        Note over ConfigScreen: CircularProgressIndicator<br/>"Reiniciando aplicativo..."
        
        ConfigScreen->>UserProvider: Chama resetApp()
        activate UserProvider
        
        UserProvider->>Database: Executa resetDatabase()
        activate Database
        Database->>Database: Inicia transação
        Database->>Database: DELETE FROM dose_events
        Database->>Database: DELETE FROM prescriptions  
        Database->>Database: DELETE FROM user_settings
        Database->>Database: DELETE FROM users
        Note over Database: Remove todos os registros<br/>mantém estrutura das tabelas
        Database->>Database: Commit da transação
        Database-->>UserProvider: Banco limpo
        deactivate Database
        
        UserProvider->>SharedPrefs: Remove chaves específicas
        activate SharedPrefs
        SharedPrefs->>SharedPrefs: remove('last_active_user_id')
        SharedPrefs->>SharedPrefs: remove('onboarding_concluido')
        SharedPrefs->>SharedPrefs: remove('home_tutorial_concluido')
        SharedPrefs-->>UserProvider: Preferências limpas
        deactivate SharedPrefs
        
        UserProvider->>UserProvider: Aguarda 500ms
        Note over UserProvider: Garante conclusão de I/O
        UserProvider-->>ConfigScreen: Reset concluído
        deactivate UserProvider
        
        ConfigScreen->>AppInitializer: Navega para MyApp (root)
        Note over ConfigScreen,AppInitializer: pushAndRemoveUntil()<br/>Remove todas as rotas
        activate AppInitializer
        
        AppInitializer->>AppInitializer: Re-executa inicialização
        AppInitializer->>UserProvider: Aguarda initializationDone
        activate UserProvider
        UserProvider->>Database: watchAllUsers()
        activate Database
        Database-->>UserProvider: Lista vazia
        deactivate Database
        UserProvider-->>AppInitializer: Completer.complete()
        deactivate UserProvider
        
        AppInitializer->>SharedPrefs: Verifica 'onboarding_concluido'
        activate SharedPrefs
        SharedPrefs-->>AppInitializer: null (chave removida)
        deactivate SharedPrefs
        Note over AppInitializer: null ?? false = false
        
        AppInitializer->>AppInitializer: Define status = onboarding
        AppInitializer->>OnboardingScreen: Renderiza tela inicial
        deactivate AppInitializer
        activate OnboardingScreen
        
        OnboardingScreen-->>Usuário: Exibe tutorial de boas-vindas
        Note over OnboardingScreen: Sequência de 4 telas:<br/>1. Boas-vindas<br/>2. Cadastro medicamentos<br/>3. Lembretes<br/>4. Nome do perfil
        
        loop Navegação pelas telas
            Usuário->>OnboardingScreen: Navega ou pula
            OnboardingScreen-->>Usuário: Exibe próxima tela
        end
        
        Usuário->>OnboardingScreen: Preenche nome do perfil
        Usuário->>OnboardingScreen: Toca "Concluir"
        
        OnboardingScreen->>UserProvider: Cria primeiro perfil
        activate UserProvider
        UserProvider->>Database: addUser(nome)
        Database-->>UserProvider: Perfil criado
        UserProvider-->>OnboardingScreen: Sucesso
        deactivate UserProvider
        
        OnboardingScreen->>SharedPrefs: Marca onboarding_concluido=true
        SharedPrefs-->>OnboardingScreen: Flag salva
        
        OnboardingScreen->>AppInitializer: Callback onFinish()
        activate AppInitializer
        AppInitializer->>AppInitializer: Atualiza status = home
        AppInitializer->>MainScreen: Renderiza tela inicial
        activate MainScreen
        MainScreen-->>Usuário: Exibe app reiniciado (estado inicial)
        deactivate MainScreen
        deactivate AppInitializer
        deactivate OnboardingScreen
        
    else Usuário cancela
        Usuário->>ConfigScreen: Toca "Cancelar"
        ConfigScreen-->>Usuário: Fecha diálogo sem ação
    end
    
    deactivate ConfigScreen
```

---



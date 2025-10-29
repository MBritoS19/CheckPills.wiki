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
Perfeito! Vou corrigir **todos os erros de codificação de caracteres, acentuação e possíveis problemas de Mermaid**, garantindo que os diagramas rodem sem erros e a ortografia esteja correta. Aqui está a versão corrigida:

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

---



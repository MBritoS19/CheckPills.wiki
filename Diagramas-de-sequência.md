# 6 DIAGRAMAS DE SEQUÊNCIA

## UC01 - Exibir lista de medicamentos

```mermaid
sequenceDiagram
    participant U as Usuário
    participant HS as HomeScreen
    participant HC as HomeController
    participant PR as PrescriptionsDao
    participant DB as AppDatabase
    
    U->>HS: Abre aplicativo
    HS->>HC: LoadMedications()
    HC->>PR: watchAllPrescriptionsForUser(userId)
    PR->>DB: SELECT * FROM prescriptions WHERE user_id = ? ORDER BY first_dose_time ASC
    DB-->>PR: List<Prescription>
    PR-->>HC: Stream<List<Prescription>>
    HC-->>HS: medications updated
    HS->>HS: BuildMedicationList()
    alt Lista não vazia
        HS-->>U: Exibe cartões de medicamentos
    else Lista vazia
        HS->>HS: ShowEmptyState()
        HS-->>U: Exibe estado vazio
    end
```

## UC02 - Cadastrar novo medicamento

```mermaid
sequenceDiagram
    participant U as Usuário
    participant AMW as AddMedicationWizard
    participant AMC as AddMedicationController
    participant PR as PrescriptionsDao
    participant DB as AppDatabase
    
    U->>AMW: Toca "Adicionar Medicamento"
    AMW->>AMC: initialize()
    AMC->>AMC: currentStep = 0
    
    loop Para cada tela do wizard (0-5)
        AMW->>AMC: BuildStepContent(step)
        AMC-->>AMW: Retorna formulário da tela
        AMW-->>U: Exibe formulário
        U->>AMW: Preenche dados
        AMW->>AMC: ValidateCurrentStep()
        AMC-->>AMW: validation result
        alt Dados válidos
            U->>AMW: Toca "Próximo"
            AMW->>AMC: NextStep()
            AMC->>AMC: currentStep++
        else Dados inválidos
            AMW-->>U: Exibe erros de validação
        end
    end
    
    U->>AMW: Toca "Concluir"
    AMW->>AMC: SaveMedication()
    AMC->>AMC: ValidateData()
    AMC->>PR: addPrescription(companion)
    PR->>DB: INSERT INTO prescriptions (name, dose_description, type, stock, user_id, first_dose_time, interval_value, interval_unit, is_continuous, duration_treatment, unit_treatment, notes, image_path) VALUES (...)
    DB-->>PR: prescription_id
    PR-->>AMC: prescription_id
    AMC-->>AMW: true (sucesso)
    AMW-->>U: Navega para HomeScreen
```

## UC03 - Excluir medicamento

```mermaid
sequenceDiagram
    participant U as Usuário
    participant HS as HomeScreen
    participant HC as HomeController
    participant PR as PrescriptionsDao
    participant DB as AppDatabase
    
    U->>HS: Swipe left no cartão
    HS->>HS: Revela ícone de exclusão
    U->>HS: Toca ícone de lixeira
    HS->>HS: Exibe diálogo de confirmação
    U->>HS: Confirma exclusão
    HS->>HC: DeleteMedication(id)
    HC->>PR: deletePrescription(id)
    PR->>DB: DELETE FROM prescriptions WHERE id = ?
    DB-->>PR: affected_rows
    PR-->>HC: affected_rows > 0
    alt Exclusão bem-sucedida
        HC-->>HS: true
        HS->>HS: Remove cartão da lista
        HS-->>U: Lista atualizada
    else Falha na exclusão
        HC-->>HS: false
        HS->>HS: Exibe SnackBar erro
        HS-->>U: "Erro ao excluir medicamento"
    end
```

## UC04 - Editar medicamento

```mermaid
sequenceDiagram
    participant U as Usuário
    participant HS as HomeScreen
    participant EMC as EditMedicationController
    participant AMW as AddMedicationWizard
    participant PR as PrescriptionsDao
    participant DB as AppDatabase
    
    U->>HS: Seleciona medicamento
    U->>HS: Toca "Editar"
    HS->>EMC: LoadMedicationData(id)
    EMC->>PR: getPrescriptionById(id)
    PR->>DB: SELECT * FROM prescriptions WHERE id = ?
    DB-->>PR: Prescription
    PR-->>EMC: Prescription
    EMC->>EMC: originalMedication = prescription
    EMC->>EMC: Preenche formData
    EMC-->>AMW: Dados carregados
    
    loop Para cada tela do wizard
        AMW->>EMC: BuildStepContent(step)
        EMC-->>AMW: Formulário pré-preenchido
        U->>AMW: Modifica dados
        AMW->>EMC: ValidateChanges()
        EMC->>EMC: hasChanges = true
        U->>AMW: Toca "Próximo/Anterior"
    end
    
    U->>AMW: Toca "Salvar alterações"
    AMW->>EMC: SaveChanges()
    EMC->>EMC: ValidateChanges()
    EMC->>PR: updatePrescription(companion)
    PR->>DB: UPDATE prescriptions SET name=?, dose_description=?, type=?, stock=?, interval_value=?, interval_unit=?, is_continuous=?, duration_treatment=?, unit_treatment=?, first_dose_time=?, notes=?, image_path=?, updated_at=? WHERE id=?
    DB-->>PR: affected_rows
    PR-->>EMC: success
    EMC-->>AMW: true
    AMW-->>U: Navega para HomeScreen
```

## UC05 - Gerenciar perfis

```mermaid
sequenceDiagram
    participant U as Usuário
    participant PS as ProfileScreen
    participant PC as ProfileController
    participant UD as UsersDao
    participant DB as AppDatabase
    participant Auth as Sistema Autenticação
    
    U->>PS: Acessa "Gerenciar perfis"
    PS->>PC: LoadProfiles()
    PC->>UD: getAllUsers()
    UD->>DB: SELECT * FROM users ORDER BY created_at DESC
    DB-->>UD: List<User>
    UD-->>PC: List<User>
    PC-->>PS: profiles updated
    PS->>PS: BuildProfileList()
    PS-->>U: Exibe lista de perfis
    
    alt Criar perfil
        U->>PS: Toca "Adicionar perfil"
        PS->>PS: ShowProfileForm(null)
        PS-->>U: Exibe formulário
        U->>PS: Preenche nome e foto
        U->>PS: Toca "Salvar"
        PS->>PC: CreateProfile(profileData)
        PC->>UD: addUser(companion)
        UD->>DB: INSERT INTO users (name, created_at) VALUES (?, ?)
        DB-->>UD: user_id
        UD-->>PC: user_id
        PC-->>PS: true
        PS-->>U: Perfil criado
        
    else Editar perfil
        U->>PS: Seleciona perfil
        U->>PS: Toca "Editar"
        PS->>PS: ShowProfileForm(profile)
        U->>PS: Modifica dados
        U->>PS: Toca "Salvar"
        PS->>PC: UpdateProfile(profile, newData)
        PC->>UD: updateUser(companion)
        UD->>DB: UPDATE users SET name=?, updated_at=? WHERE id=?
        DB-->>UD: affected_rows
        UD-->>PC: success
        PC-->>PS: true
        PS-->>U: Perfil atualizado
        
    else Excluir perfil
        U->>PS: Seleciona perfil
        U->>PS: Toca "Excluir"
        PS->>PC: DeleteProfile(id)
        PC->>Auth: Solicita autenticação biométrica/PIN
        Auth-->>PC: Resultado autenticação
        alt Autenticação bem-sucedida
            PC->>UD: deleteUser(id)
            UD->>DB: DELETE FROM users WHERE id = ? (CASCADE)
            DB-->>UD: affected_rows
            UD-->>PC: success
            PC-->>PS: true
            PS-->>U: Perfil removido
        else Falha na autenticação
            PC-->>PS: false
            PS->>PS: Exibe SnackBar
            PS-->>U: "Autenticação necessária"
        end
    end
```

## UC06 - Marcar dose como tomada

```mermaid
sequenceDiagram
    participant U as Usuário
    participant HS as HomeScreen
    participant HC as HomeController
    participant DED as DoseEventsDao
    participant DB as AppDatabase
    
    U->>HS: Visualiza medicamento com dose pendente
    U->>HS: Toca "Marcar como tomada"
    HS->>HC: MarkDoseAsTaken(prescriptionId)
    HC->>DED: Busca próximo evento pendente
    DED->>DB: SELECT * FROM dose_events WHERE prescription_id = ? AND status = 0 ORDER BY scheduled_time ASC LIMIT 1
    DB-->>DED: DoseEvent
    DED-->>HC: DoseEvent
    HC->>DED: updateDoseEventStatus(id, DoseStatus.tomada, DateTime.now())
    DED->>DB: UPDATE dose_events SET status = 1, taken_time = ?, updated_at = ? WHERE id = ?
    DB-->>DED: affected_rows
    DED-->>HC: success
    HC->>HC: Atualiza estado do medicamento
    HC-->>HS: Estado atualizado
    HS->>HS: Atualiza interface visual
    HS-->>U: Dose marcada como tomada
```

## UC07 - Marcar dose como pulada

```mermaid
sequenceDiagram
    participant U as Usuário
    participant HS as HomeScreen
    participant HC as HomeController
    participant DED as DoseEventsDao
    participant DB as AppDatabase
    
    U->>HS: Visualiza medicamento com dose pendente
    U->>HS: Toca "Marcar como pulada"
    HS->>HS: Exibe diálogo opcional para motivo
    U->>HS: Confirma ação
    HS->>HC: MarkDoseAsSkipped(prescriptionId)
    HC->>DED: Busca próximo evento pendente
    DED->>DB: SELECT * FROM dose_events WHERE prescription_id = ? AND status = 0 ORDER BY scheduled_time ASC LIMIT 1
    DB-->>DED: DoseEvent
    DED-->>HC: DoseEvent
    HC->>DED: updateDoseEventStatus(id, DoseStatus.pulada, null)
    DED->>DB: UPDATE dose_events SET status = 2, updated_at = ? WHERE id = ?
    DB-->>DED: affected_rows
    DED-->>HC: success
    HC->>HC: Atualiza estado do medicamento
    HC-->>HS: Estado atualizado
    HS->>HS: Atualiza interface visual
    HS-->>U: Dose marcada como pulada
```

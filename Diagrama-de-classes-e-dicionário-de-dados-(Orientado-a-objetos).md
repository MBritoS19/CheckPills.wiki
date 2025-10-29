

# 2. Diagrama de Classes e Dicionário de Dados (Orientado a Objetos)

## 2.1. Diagrama de Classes (Padrão UML)

```mermaid
classDiagram
    %% Entidades
    class Prescription {
        -int id
        -String name
        -String type
        -String doseDescription
        -int stock
        -DateTime firstDoseTime
        -int intervalValue
        -String intervalUnit
        -int? durationTreatment
        -bool isContinuous
        -int userId
        -bool enableNotifications
        -int? notifyMinutesBefore
        -bool notifyOnTime
        -int? notifyAfterMinutes
        -String? notes
        -String? imagePath
        -DateTime createdAt
        -DateTime updatedAt
        +validateData() bool
        +formatDoseTime() String
        +getNextDoseTime() DateTime
    }

    class Profile {
        -int id
        -String name
        -DateTime createdAt
        +validateName(String name) bool
        +getDisplayName() String
        +getMedications() List~Prescription~
        +getMedicationCount() int
    }

    class DoseEvent {
        -int id
        -int prescriptionId
        -DateTime scheduledTime
        -DateTime? takenTime
        -DoseStatus status
        -DateTime createdAt
        -DateTime updatedAt
        +markAsTaken(DateTime takenTime) bool
        +markAsSkipped() bool
        +isOverdue() bool
    }

    class Settings {
        -int userId
        -String? standardPillType
        -int themeMode
        -int refillReminder
        -DateTime createdAt
        -DateTime updatedAt
        +updateSettings(Map newSettings) bool
        +getThemeMode() int
    }

    %% Repositórios
    class PrescriptionRepository {
        -AppDatabase database
        +watchAllPrescriptionsForUser(int userId) Stream~List~Prescription~~
        +getPrescriptionById(int id) Future~Prescription~
        +addPrescription(PrescriptionsCompanion companion) Future~int~
        +updatePrescription(PrescriptionsCompanion companion) Future~bool~
        +deletePrescription(int id) Future~int~
        +updateStock(int id, int newStock) Future~void~
    }

    class ProfileRepository {
        -AppDatabase database
        +getAllUsers() Future~List~Profile~~
        +watchAllUsers() Stream~List~Profile~~
        +addUser(UsersCompanion entry) Future~int~
        +updateUser(UsersCompanion entry) Future~bool~
        +deleteUser(int id) Future~int~
    }

    class DoseEventRepository {
        -AppDatabase database
        +watchDoseEventsForDay(int userId, DateTime date) Stream~List~DoseEventWithPrescription~~
        +watchAllDoseEvents(int userId) Stream~List~DoseEventWithPrescription~~
        +updateDoseEvent(int id, DoseEventsCompanion entry) Future~void~
        +updateDoseEventStatus(int id, DoseStatus status, DateTime? takenTime) Future~void~
        +addDoseEvent(DoseEventsCompanion companion) Future~void~
        +countFutureDoseEvents(int prescriptionId) Future~int~
        +getLastDoseEventForPrescription(int prescriptionId) Future~DoseEvent?~
        +deleteFutureDoseEventsForPrescription(int prescriptionId) Future~void~
    }

    class SettingsRepository {
        -AppDatabase database
        +watchSettingsForUser(int userId) Stream~Settings?~
        +getSettingsForUser(int userId) Future~Settings?~
        +updateSettingsForUser(UserSettingsCompanion entry) Future~void~
    }

    %% Providers
    class UserProvider {
        -AppDatabase database
        -Profile? activeUser
        -List~Profile~ allUsers
        -bool isInitialized
        -Completer initializationCompleter
        +selectUser(Profile user) Future~void~
        +addUser(String name) Future~void~
        +deleteUser(int userId) Future~void~
        +updateUser(UsersCompanion updatedUser) Future~void~
    }

    class UserSettingsProvider {
        -AppDatabase database
        -UserProvider userProvider
        -Settings? settings
        +updateSettings(UserSettingsCompanion newSettings) Future~void~
    }

    class MedicationProvider {
        -AppDatabase database
        -UserProvider userProvider
        -List~Prescription~ prescriptionList
        -List~DoseEventWithPrescription~ doseEventsForDay
        -Map~DateTime,List~DoseEventWithPrescription~~ eventsByDay
        +fetchDoseEventsForDay(DateTime date) void
        +addPrescription(PrescriptionsCompanion prescription) Future~void~
        +updatePrescription(int id, PrescriptionsCompanion updated) Future~void~
        +deletePrescription(int id) Future~void~
        +toggleDoseStatus(DoseEventWithPrescription doseData) Future~bool~
        +skipDoseAndReschedule(DoseEventWithPrescription doseData) Future~void~
        +undoSkipDose(DoseEventWithPrescription doseData) Future~void~
        +rescheduleSingleDose(int doseId, DateTime newTime) Future~void~
        +markDoseAsSkipped(int doseId) Future~void~
        +updatePrescriptionStock(int prescriptionId, int newStock) Future~void~
        +stopTrackingStock(int prescriptionId) Future~void~
    }

    %% Serviços
    class NotificationService {
        -FlutterLocalNotificationsPlugin plugin
        +init() Future~void~
        +requestPermissions() Future~void~
        +scheduleNotification(int id, String title, String body, DateTime date) Future~void~
        +cancelNotification(int id) Future~void~
        +cancelAllNotificationsForPrescription(int prescriptionId) Future~void~
    }

    %% Relacionamentos entre entidades
    Profile "1" --> "0..*" Prescription : possui
    Prescription "1" --> "0..*" DoseEvent : gera
    Settings "1" --> "1" Profile : configura para

    %% Relacionamentos repositórios -> entidades
    PrescriptionRepository ..> Prescription : gerencia
    ProfileRepository ..> Profile : gerencia
    DoseEventRepository ..> DoseEvent : gerencia
    SettingsRepository ..> Settings : gerencia

    %% Relacionamentos providers -> repositórios
    UserProvider --> ProfileRepository : usa
    UserProvider --> SettingsRepository : usa
    UserSettingsProvider --> SettingsRepository : usa
    UserSettingsProvider --> UserProvider : observa
    MedicationProvider --> PrescriptionRepository : usa
    MedicationProvider --> DoseEventRepository : usa
    MedicationProvider --> UserProvider : observa
```

## 2.2. Descrição das Classes

### 2.2.1. Classe Prescription (Entidade)

**Descrição:** Representa um medicamento cadastrado no sistema com todas as informações necessárias para gerenciamento do tratamento. Encapsula dados sobre identificação do medicamento, dosagem, horários de administração, duração do tratamento, estoque disponível, configurações individuais de notificação e associação com perfil de usuário. É a entidade central do domínio, relacionando-se com Profile (muitos medicamentos para um perfil) e DoseEvent (um medicamento gera múltiplos eventos de dose).

**Responsabilidades:**
- Armazenar dados completos do medicamento incluindo configurações de notificação
- Validar consistência dos dados (nome não vazio, estoque não negativo, intervalos válidos)
- Formatar informações para exibição (horários, datas, descrições)
- Calcular próxima dose baseado em intervalo e primeira dose
- Gerenciar configurações de notificação através de campos booleanos e numéricos

**Atributos principais:**
- `enableNotifications`: Controla se notificações estão ativas para este medicamento
- `notifyMinutesBefore`: Minutos de antecedência para notificar (opcional)
- `notifyOnTime`: Se deve notificar no horário exato
- `notifyAfterMinutes`: Minutos de atraso permitidos para notificar (opcional)
- `stock`: -1 indica que estoque não é controlado, >= 0 indica quantidade atual
- `intervalValue`: 0 indica dose única, > 0 indica tratamento recorrente

### 2.2.2. Classe Profile (User) (Entidade)

**Descrição:** Representa um perfil de usuário no sistema, permitindo organização de medicamentos por pessoa. Cada perfil possui identificação básica (nome obrigatório) e pode estar associado a múltiplos medicamentos. Facilita cenários onde uma pessoa gerencia medicamentos de várias outras pessoas (cuidador familiar, profissional de saúde). No primeiro acesso, o sistema cria automaticamente um perfil padrão chamado "Perfil Principal" que pode ser renomeado ou substituído pelo usuário durante o onboarding.

**Responsabilidades:**
- Armazenar informações básicas de identificação do perfil (nome)
- Validar nome conforme regras de negócio (1-30 caracteres)
- Fornecer acesso aos medicamentos associados através do relacionamento com Prescription
- Manter contagem de medicamentos para exibição em listas
- Servir como unidade de organização principal do sistema

**Atributos principais:**
- `id`: Identificador único autoincremental
- `name`: Nome do perfil (1-30 caracteres, validado na aplicação)
- `createdAt`: Timestamp de criação automático

### 2.2.3. Classe DoseEvent (Entidade)

**Descrição:** Representa um evento individual de administração de dose de medicamento. Registra dose agendada com horário planejado, status atual (pendente=0/tomada=1/pulada=2), horário real de administração quando aplicável. Permite rastreamento completo de adesão ao tratamento, análise de padrões de administração e identificação de doses atrasadas. Cada evento está vinculado a uma prescrição específica através de prescription_id.

**Responsabilidades:**
- Armazenar informações de eventos de doses com timestamps precisos
- Gerenciar transições de status (pendente -> tomada/pulada, ou reverter para pendente)
- Calcular se dose está atrasada comparando scheduled_time com tempo atual
- Registrar timestamps ISO-8601 para análise de adesão
- Manter relacionamento com prescrição através de chave estrangeira

**Atributos principais:**
- `status`: Enum com valores 0 (pendente), 1 (tomada), 2 (pulada)
- `scheduledTime`: Horário planejado calculado pela aplicação
- `takenTime`: Horário real de administração (null se não tomada)
- `prescriptionId`: Chave estrangeira para Prescription com CASCADE DELETE

### 2.2.4. Classe Settings (UserSetting) (Entidade)

**Descrição:** Armazena configurações personalizadas para cada perfil de usuário. Inclui preferências de interface (modo de tema representado por inteiro), configurações de lembretes (dias para alerta de estoque baixo), e valores padrão para facilitar cadastros futuros. Relacionamento 1:1 obrigatório com Profile implementado através de chave primária que é também chave estrangeira (userId). Cada perfil possui exatamente uma configuração associada criada automaticamente ao criar o perfil.

**Responsabilidades:**
- Armazenar configurações globais do perfil ativo
- Fornecer acesso rápido ao modo de tema atual (0=system, 1=light, 2=dark)
- Gerenciar limiar de alerta de estoque (refillReminder)
- Manter valores padrão para facilitar cadastros (standardPillType)
- Garantir persistência de preferências entre sessões

**Atributos principais:**
- `userId`: Chave primária e estrangeira (relacionamento 1:1 com users)
- `themeMode`: 0 (sistema), 1 (claro), 2 (escuro)
- `refillReminder`: Dias para lembrete de reposição (padrão 5)
- `standardPillType`: Tipo padrão de medicamento (opcional)

### 2.2.5. Classe PrescriptionRepository (Repositório)

**Descrição:** Implementa padrão Repository para abstração de acesso a dados de medicamentos através do Drift ORM. Encapsula toda lógica de persistência e recuperação da tabela prescriptions do SQLite. Fornece interface clara para operações CRUD, consultas filtradas por perfil, e operações especializadas como atualização de estoque. Utiliza Streams para observação reativa de mudanças e Futures para operações assíncronas. Isola controladores/providers de detalhes de implementação do banco de dados.

**Responsabilidades:**
- Executar operações CRUD na tabela prescriptions através do Drift
- Fornecer consultas filtradas por perfil através de watchAllPrescriptionsForUser
- Gerenciar transações de banco quando necessário
- Converter entre objetos de domínio (Prescription) e companions do Drift (PrescriptionsCompanion)
- Expor Streams observáveis para atualização reativa da interface
- Implementar operação especializada updateStock para gerenciamento de estoque

### 2.2.6. Classe ProfileRepository (UsersDao) (Repositório)

**Descrição:** Repositório responsável por acesso a dados de perfis de usuário através da tabela users. Gerencia operações CRUD incluindo criação automática de configurações padrão na tabela user_settings ao inserir novo perfil. Fornece tanto Streams para observação reativa (watchAllUsers) quanto Futures para operações pontuais. Coordena exclusões em cascata através de constraints do banco de dados (CASCADE DELETE).

**Responsabilidades:**
- Executar operações CRUD na tabela users
- Fornecer observação reativa de lista completa de perfis via Stream
- Criar configurações padrão em user_settings ao adicionar novo perfil
- Gerenciar integridade referencial em exclusões através de CASCADE
- Fornecer contagem de medicamentos associados a perfis através de joins

**Métodos principais:**
- `watchAllUsers()`: Stream observável de todos os perfis
- `addUser(UsersCompanion)`: Insere perfil e retorna ID gerado
- `updateUser(UsersCompanion)`: Atualiza perfil existente
- `deleteUser(int id)`: Remove perfil e dados associados via CASCADE

### 2.2.7. Classe DoseEventRepository (DoseEventsDao) (Repositório)

**Descrição:** Repositório especializado em gerenciamento de eventos de doses através da tabela dose_events. Fornece consultas complexas para identificar doses pendentes, atrasadas, próximas doses de medicamentos específicos, e doses de um dia específico. Fundamental para funcionalidades de registro de administração, cálculo de adesão e geração de notificações. Realiza joins com prescriptions para retornar objetos DoseEventWithPrescription completos.

**Responsabilidades:**
- Executar operações CRUD na tabela dose_events
- Consultar doses de um dia específico com join em prescriptions (watchDoseEventsForDay)
- Listar todas as doses de um usuário ordenadas por horário (watchAllDoseEvents)
- Atualizar status de doses com timestamps precisos (updateDoseEventStatus)
- Contar eventos futuros para validações (countFutureDoseEvents)
- Obter última dose de uma prescrição (getLastDoseEventForPrescription)
- Remover doses futuras ao editar medicamento (deleteFutureDoseEventsForPrescription)

**Métodos principais:**
- `watchDoseEventsForDay(userId, date)`: Stream de doses do dia com prescrições
- `watchAllDoseEvents(userId)`: Stream de todas as doses do usuário
- `updateDoseEventStatus(id, status, takenTime)`: Atualiza status e timestamp

### 2.2.8. Classe SettingsRepository (UserSettingsDao) (Repositório)

**Descrição:** Repositório para acesso às configurações de usuário através da tabela user_settings. Sempre trabalha com relacionamento 1:1 com users (userId como PK e FK). Fornece Stream observável para atualização reativa e método de upsert (insertOnConflictUpdate) para garantir que configuração sempre exista. Cada perfil tem exatamente uma configuração associada.

**Responsabilidades:**
- Carregar e persistir configurações do perfil ativo
- Fornecer observação reativa via watchSettingsForUser
- Atualizar configurações individuais através de upsert
- Garantir criação de configurações padrão ao criar perfil
- Gerenciar relacionamento 1:1 com tabela users

**Mét
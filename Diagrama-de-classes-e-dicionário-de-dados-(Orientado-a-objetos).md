# 2. Diagrama de classes e dicionário de dados (orientado a objetos)

## 2.1. Diagrama de classes (padrão UML)

```mermaid
classDiagram
    class ShowcaseView
    class TutorialController
    class DoseEventCard
    class DoseDetailsModal
    class TutorialDoseCardPlaceholder

    %% Entidades
    class Prescription {
        -int id
        -String name
        -String type
        -String doseDescription
        -int stock
        -Time firstDoseTime
        -int intervalValue
        -String intervalUnit
        -int durationTreatment
        -bool isContinuous
        -int userId
        -String notificationConfig
        -String notes
        -String imagePath
        -DateTime createdAt
        -DateTime updatedAt
        +validateData() bool
        +formatDoseTime() String
        +getNextDoseTime() DateTime
    }

    class Profile {
        -int id
        -String name
        -String photoPath
        -DateTime createdAt
        -DateTime updatedAt
        +validateName(String name) bool
        +getDisplayName() String
        +getMedications() List~Prescription~
        +getMedicationCount() int
    }

    class DoseEvent {
        -int id
        -int prescriptionId
        -DateTime scheduledTime
        -DateTime takenTime
        -int status
        -String notes
        -DateTime createdAt
        -DateTime updatedAt
        +markAsTaken(DateTime takenTime) bool
        +markAsSkipped(String reason) bool
        +isOverdue() bool
    }

    class Settings {
        -int id
        -String standardPillType
        -String themeMode
        -int refillReminder
        -bool firstTimeSetupComplete
        -DateTime createdAt
        -DateTime updatedAt
        +updateSettings(Map newSettings) bool
        +getThemeMode() String
        +isFirstTimeSetup() bool
    }

    %% Repositórios
    class PrescriptionRepository {
        -AppDatabase database
        +getAll() Future~List~Prescription~~
        +getByProfile(int userId) Future~List~Prescription~~
        +getById(int id) Future~Prescription~
        +insert(Prescription prescription) Future~int~
        +update(Prescription prescription) Future~bool~
        +delete(int id) Future~bool~
        +getMedicationCount(int userId) Future~int~
    }

    class ProfileRepository {
        -AppDatabase database
        +getAll() Future~List~Profile~~
        +getById(int id) Future~Profile~
        +insert(Profile profile) Future~int~
        +update(Profile profile) Future~bool~
        +delete(int id) Future~bool~
        +authenticateForDeletion() Future~bool~
    }

    class DoseEventRepository {
        -AppDatabase database
        +getByPrescription(int prescriptionId) Future~List~DoseEvent~~
        +getNextPendingDose(int prescriptionId) Future~DoseEvent~
        +getPendingDoses() Future~List~DoseEvent~~
        +insert(DoseEvent doseEvent) Future~int~
        +updateStatus(int id, int status, DateTime takenTime) Future~bool~
    }

    class SettingsRepository {
        -AppDatabase database
        +get() Future~Settings~
        +update(Settings settings) Future~bool~
        +updateThemeMode(String themeMode) Future~bool~
        +completeFirstTimeSetup() Future~bool~
    }

    %% Controladores
    class HomeController {
        -List~Prescription~ medications
        -Profile activeProfile
        -List~Profile~ allProfiles
        -bool isLoading
        -String errorMessage
        -PrescriptionRepository prescriptionRepo
        -ProfileRepository profileRepo
        +loadMedications() Future~void~
        +loadMedicationsByProfile(int userId) Future~void~
        +changeActiveProfile(Profile profile) Future~void~
        +deleteMedication(int id) Future~bool~
        +generateShareText(List medications) String
    }

    class MedicationController {
        -int currentStep
        -Map~String, dynamic~ formData
        -bool isValidating
        -Profile selectedProfile
        -List~Profile~ availableProfiles
        -String notificationConfig
        -PrescriptionRepository prescriptionRepo
        -ProfileRepository profileRepo
        +nextStep() void
        +previousStep() void
        +validateCurrentStep() bool
        +saveMedication() Future~bool~
        +loadMedicationData(int id) Future~void~
        +setSelectedProfile(Profile profile) void
        +setNotificationConfig(String config) void
    }

    class ProfileController {
        -List~Profile~ profiles
        -Profile editingProfile
        -bool isLoading
        -String errorMessage
        -ProfileRepository profileRepo
        +loadProfiles() Future~void~
        +createProfile(Map profileData) Future~bool~
        +updateProfile(Profile profile, Map newData) Future~bool~
        +deleteProfile(int id) Future~bool~
        +getMedicationCount(int userId) Future~int~
    }

    class DoseController {
        -DoseEventRepository doseEventRepo
        -PrescriptionRepository prescriptionRepo
        +markDoseAsTaken(int prescriptionId) Future~bool~
        +markDoseAsSkipped(int prescriptionId, String reason) Future~bool~
        +loadPendingDoses() Future~List~DoseEvent~~
    }

    class SettingsController {
        -Settings currentSettings
        -bool isLoading
        -SettingsRepository settingsRepo
        +loadSettings() Future~void~
        +updateTheme(String themeMode) Future~bool~
        +completeFirstTimeSetup() Future~bool~
        +updateNotificationPreferences(bool enabled) Future~bool~
    }

    class OnboardingController {
        -int currentPage
        -bool setupComplete
        -SettingsRepository settingsRepo
        -ProfileRepository profileRepo
        +nextPage() void
        +previousPage() void
        +skipToSetup() void
        +completeInitialSetup(Map profileData) Future~bool~
    }

    %% Providers
    class ThemeProvider {
        -String themeMode
        +setThemeMode(String mode) void
        +getThemeMode() String
        +notifyListeners() void
    }

    class NotificationManager {
        -FlutterLocalNotificationsPlugin plugin
        +scheduleNotifications(Prescription prescription, String config) Future~void~
        +cancelNotifications(int prescriptionId) Future~void~
        +initialize() Future~void~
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

    %% Relacionamentos controladores -> repositórios
    HomeController --> PrescriptionRepository : usa
    HomeController --> ProfileRepository : usa
    MedicationController --> PrescriptionRepository : usa
    MedicationController --> ProfileRepository : usa
    ProfileController --> ProfileRepository : usa
    DoseController --> DoseEventRepository : usa
    DoseController --> PrescriptionRepository : usa
    SettingsController --> SettingsRepository : usa
    OnboardingController --> SettingsRepository : usa
    OnboardingController --> ProfileRepository : usa

    %% Relacionamentos controladores -> providers
    SettingsController --> ThemeProvider : atualiza
    MedicationController --> NotificationManager : agenda
```

## 2.2. Descrição das classes

### 2.2.1. Classe Prescription (Entidade)

**Descrição:** Representa um medicamento cadastrado no sistema com todas as informações necessárias para gerenciamento do tratamento. Encapsula dados sobre identificação do medicamento, dosagem, horários de administração, duração do tratamento, estoque disponível e associação com perfil de usuário. É a entidade central do domínio, relacionando-se com Profile (muitos medicamentos para um perfil) e DoseEvent (um medicamento gera múltiplos eventos de dose).

**Responsabilidades:**
- Armazenar dados completos do medicamento
- Validar consistência dos dados (nome não vazio, estoque não negativo, etc)
- Formatar informações para exibição (horários, datas)
- Calcular próxima dose baseado em intervalo e primeira dose

### 2.2.2. Classe Profile (Entidade)

**Descrição:** Representa um perfil de usuário no sistema, permitindo organização de medicamentos por pessoa. Cada perfil possui identificação básica (nome, foto opcional) e pode estar associado a múltiplos medicamentos. Facilita cenários onde uma pessoa gerencia medicamentos de várias outras pessoas (cuidador familiar, profissional de saúde).

**Responsabilidades:**
- Armazenar informações básicas de identificação do perfil
- Validar nome conforme regras de negócio
- Fornecer acesso aos medicamentos associados
- Manter contagem de medicamentos para exibição em listas

### 2.2.3. Classe DoseEvent (Entidade)

**Descrição:** Representa um evento individual de administração de dose de medicamento. Registra dose agendada com horário planejado, status atual (pendente/tomada/pulada), horário real de administração quando aplicável, e notas opcionais. Permite rastreamento completo de adesão ao tratamento e histórico de administrações.

**Responsabilidades:**
- Armazenar informações de eventos de doses
- Gerenciar transições de status (pendente -> tomada/pulada)
- Calcular se dose está atrasada comparando scheduled_time com tempo atual
- Registrar timestamps precisos para análise de adesão

### 2.2.4. Classe Settings (Entidade)

**Descrição:** Armazena configurações globais do aplicativo em padrão Singleton (sempre um único registro com id=1). Inclui preferências de interface como tema visual, configurações de lembretes, valores padrão para novos cadastros e flag de conclusão do onboarding. Garante persistência de preferências do usuário entre sessões.

**Responsabilidades:**
- Armazenar configurações globais do aplicativo
- Fornecer acesso rápido ao modo de tema atual
- Gerenciar flag de primeira utilização
- Manter valores padrão para facilitar cadastros futuros

### 2.2.5. Classe PrescriptionRepository (Repositório)

**Descrição:** Implementa padrão Repository para abstração de acesso a dados de medicamentos. Encapsula toda lógica de persistência e recuperação da tabela prescriptions do SQLite através do Drift ORM. Fornece interface clara para operações CRUD e consultas especializadas, isolando controladores de detalhes de implementação do banco de dados.

**Responsabilidades:**
- Executar operações CRUD na tabela prescriptions
- Fornecer consultas filtradas por perfil
- Gerenciar transações de banco quando necessário
- Converter entre objetos de domínio e registros de banco

### 2.2.6. Classe ProfileRepository (Repositório)

**Descrição:** Repositório responsável por acesso a dados de perfis de usuário. Gerencia operações na tabela users incluindo funcionalidade especializada de autenticação local para exclusão segura de perfis. Coordena exclusões em cascata através de constraints do banco de dados.

**Responsabilidades:**
- Executar operações CRUD na tabela users
- Solicitar autenticação biométrica/PIN para operações sensíveis
- Fornecer contagem de medicamentos associados a perfis
- Gerenciar integridade referencial em exclusões

### 2.2.7. Classe DoseEventRepository (Repositório)

**Descrição:** Repositório especializado em gerenciamento de eventos de doses. Fornece consultas complexas para identificar doses pendentes, atrasadas, próximas doses de medicamentos específicos. Fundamental para funcionalidades de registro de administração e geração de notificações.

**Responsabilidades:**
- Executar operações CRUD na tabela dose_events
- Consultar próxima dose pendente de medicamento específico
- Listar doses pendentes globalmente ou por medicamento
- Atualizar status de doses com timestamps precisos

### 2.2.8. Classe SettingsRepository (Repositório)

**Descrição:** Repositório singleton para acesso às configurações globais. Sempre trabalha com registro único (id=1) da tabela user_settings. Fornece métodos especializados para atualização de configurações específicas sem necessidade de carregar/salvar objeto completo.

**Responsabilidades:**
- Carregar e persistir configurações globais
- Atualizar configurações individuais (tema, etc)
- Gerenciar flag de primeira utilização
- Garantir singleton (sempre um registro)

### 2.2.9. Classe HomeController (Controlador)

**Descrição:** Controlador principal da tela inicial do aplicativo. Gerencia estado de lista de medicamentos do perfil ativo, coordena mudança de perfis, executa operações de exclusão e gera textos para compartilhamento. Ponte entre interface HomeScreen e repositórios de dados.

**Responsabilidades:**
- Carregar e manter lista de medicamentos em memória
- Gerenciar perfil atualmente ativo
- Coordenar mudança entre perfis
- Executar exclusão de medicamentos com feedback
- Gerar texto formatado para compartilhamento

### 2.2.10. Classe MedicationController (Controlador)

**Descrição:** Controlador responsável por fluxo de cadastro e edição de medicamentos através do wizard de múltiplas etapas. Gerencia navegação entre telas, validação progressiva de dados, e persistência final. Mantém estado temporário em formData durante o fluxo.

**Responsabilidades:**
- Gerenciar navegação no wizard (próximo/anterior)
- Validar dados de cada etapa antes de avançar
- Manter dados temporários durante fluxo
- Persistir medicamento completo ao final
- Carregar dados para edição e aplicar alterações

### 2.2.11. Classe ProfileController (Controlador)

**Descrição:** Controlador dedicado ao gerenciamento de perfis. Coordena operações CRUD de perfis incluindo fluxo de autenticação para exclusão. Fornece informações auxiliares como contagem de medicamentos para exibição na interface.

**Responsabilidades:**
- Carregar e manter lista de perfis
- Coordenar criação/edição/exclusão de perfis
- Solicitar autenticação para operações sensíveis
- Fornecer contagem de medicamentos por perfil
- Gerenciar edição de perfil com validação

### 2.2.12. Classe DoseController (Controlador)

**Descrição:** Controlador especializado em operações relacionadas a doses de medicamentos. Coordena marcação de doses como tomadas ou puladas, carrega doses pendentes para exibição. Trabalha em conjunto com NotificationManager para sincronização de notificações.

**Responsabilidades:**
- Marcar doses como tomadas com timestamp atual
- Marcar doses como puladas com motivo opcional
- Carregar lista de doses pendentes
- Coordenar com repositórios para persistência de status

### 2.2.13. Classe SettingsController (Controlador)

**Descrição:** Controlador de configurações do aplicativo. Gerencia carregamento e atualização de preferências globais, coordena mudanças de tema através do ThemeProvider, e controla flag de conclusão do onboarding.

**Responsabilidades:**
- Carregar configurações atuais
- Atualizar tema e propagar mudança via ThemeProvider
- Marcar onboarding como completo
- Atualizar preferências de notificações globais

### 2.2.14. Classe OnboardingController (Controlador)

**Descrição:** Controlador do fluxo de primeira utilização. Gerencia navegação entre páginas explicativas, permite skip, e coordena setup inicial obrigatório incluindo criação do primeiro perfil. Marca conclusão do onboarding persistindo flag no banco.

**Responsabilidades:**
- Gerenciar navegação no PageView do onboarding
- Permitir skip para setup inicial
- Coordenar criação de primeiro perfil
- Marcar onboarding como completo
- Validar setup inicial antes de liberar acesso

### 2.2.15. Classe ThemeProvider (Provider)

**Descrição:** Provider global que gerencia estado do tema visual do aplicativo. Implementa ChangeNotifier para notificar toda árvore de widgets sobre mudanças de tema. Coordena com MaterialApp para aplicar ThemeData apropriado.

**Responsabilidades:**
- Manter modo de tema atual em memória
- Notificar widgets sobre mudanças (notifyListeners)
- Fornecer ThemeData apropriado para MaterialApp
- Responder a mudanças de tema do sistema quando modo = 'system'

### 2.2.16. Classe NotificationManager (Manager)

**Descrição:** Gerenciador de notificações locais do aplicativo. Encapsula toda lógica de interação com flutter_local_notifications, cálculo de horários de notificação baseado em configurações individuais de medicamentos, e agendamento no sistema operacional.

**Responsabilidades:**
- Inicializar plugin de notificações
- Agendar notificações baseado em configuração JSON
- Calcular horários com offsets (adiantamento/atraso)
- Cancelar notificações de medicamentos excluídos
- Lidar com permissões de notificação

---

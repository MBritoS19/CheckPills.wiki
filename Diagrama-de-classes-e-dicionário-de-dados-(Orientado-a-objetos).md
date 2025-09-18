# 3 DIAGRAMA DE CLASSES E DICIONÁRIO DE DADOS (ORIENTADO A OBJETOS)

## 3.1 Diagrama de Classes

*Observação: A imagem do diagrama de classes UML deve ser inserida aqui, mostrando as relações entre todas as classes do sistema, incluindo a integração completa com a classe Profile e suas associações.*

O sistema utiliza uma arquitetura em camadas com as seguintes classes principais:

**Prescription (Entidade):** Representa um medicamento cadastrado no sistema. Contém todos os atributos relacionados ao medicamento como nome, tipo, dosagem, horários e duração do tratamento. Possui associação com Profile através de profileId.

**Profile (Entidade):** Representa um perfil de usuário no sistema. Contém informações pessoais como nome e foto, permitindo que múltiplas pessoas tenham seus medicamentos gerenciados separadamente. Possui relacionamento 1:N com Prescription.

**DoseEvent (Entidade):** Representa um evento de administração de dose de medicamento. Registra informações sobre doses agendadas, tomadas ou puladas, permitindo rastreamento da adesão ao tratamento. Possui associação com Prescription.

**Settings (Entidade):** Armazena configurações globais do aplicativo, incluindo preferências de interface, notificações e valores padrão.

## 3.2 Dicionário de Dados (Orientado a Objetos)

### 3.2.1 Classe Prescription

Classe que representa um medicamento cadastrado no sistema, contendo todas as informações necessárias para controle de tratamento e associação com perfil.

**Atributos**

| Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|------|------|----------|---------|-------------------|-----------|-----------|
| id | int | Não | Sim | PK, Auto-increment | - | Identificador único do medicamento |
| name | String | Não | Sim | - | Mínimo 1 caractere, máximo 100 caracteres | Nome comercial ou genérico do medicamento |
| type | String | Não | Sim | - | Enum: comprimido, injeção, gotas, líquido, inalação, pó, outros | Forma farmacêutica do medicamento |
| doseDescription | String | Não | Sim | - | Texto livre | Quantidade administrada por dose |
| stock | int | Não | Sim | - | Valor >= 0 | Quantidade de doses disponíveis em estoque |
| firstDoseTime | Time | Sim | Sim | - | Formato HH:MM | Horário previsto para primeira dose |
| doseInterval | String | Não | Sim | - | - | Intervalo de tempo entre doses |
| durationDays | int | Sim | Sim | - | Valor >= 0 ou nulo | Duração do tratamento em dias |
| isContinuous | bool | Não | Sim | - | Default false | Indica se é tratamento contínuo |
| profileId | int | Sim | Sim | FK | Referencia Profile.id | ID do perfil associado |
| createdAt | DateTime | Não | Sim | - | Auto-gerado | Data e hora de criação do registro |
| updatedAt | DateTime | Não | Sim | - | Auto-atualizado | Data e hora da última modificação |

**Métodos**

**public bool ValidateData()**
Valida todos os campos do medicamento conforme regras de negócio

**Entrada**
* Nenhuma - utiliza atributos da própria instância

**Retorno**
* bool: true se dados válidos, false se inválidos

**public String FormatDoseTime()**
Formata o horário da dose para exibição na interface

**Entrada**
* Nenhuma - utiliza firstDoseTime da instância

**Retorno**
* String: horário formatado no padrão HH:MM ou "Não definido"

### 3.2.2 Classe Profile

Classe que representa um perfil de usuário no sistema, permitindo organização de medicamentos por pessoa.

**Atributos**

| Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|------|------|----------|---------|-------------------|-----------|-----------|
| id | int | Não | Sim | PK, Auto-increment | - | Identificador único do perfil |
| name | String | Não | Sim | - | Mínimo 1 caractere, máximo 50 caracteres | Nome da pessoa do perfil |
| photoPath | String | Sim | Sim | - | Caminho válido no sistema de arquivos | Caminho local da foto do perfil |
| createdAt | DateTime | Não | Sim | - | Auto-gerado | Data e hora de criação |
| updatedAt | DateTime | Não | Sim | - | Auto-atualizado | Data e hora da última atualização |

**Métodos**

**public bool ValidateName(String name)**
Valida se o nome do perfil está conforme as regras

**Entrada**
* name: String, Nome do perfil a ser validado

**Retorno**
* bool: true se nome válido, false se inválido

**public String GetDisplayName()**
Retorna o nome formatado para exibição na interface

**Entrada**
* Nenhuma

**Retorno**
* String: nome formatado para exibição

**public List<Prescription> GetMedications()**
Retorna lista de medicamentos associados ao perfil

**Entrada**
* Nenhuma

**Retorno**
* List<Prescription>: medicamentos do perfil

### 3.2.3 Classe DoseEvent

Classe que registra eventos de administração de doses de medicamentos, permitindo rastreamento da adesão.

**Atributos**

| Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|------|------|----------|---------|-------------------|-----------|-----------|
| id | int | Não | Sim | PK, Auto-increment | - | Identificador único do evento |
| prescriptionId | int | Não | Sim | FK | Referencia Prescription.id | ID do medicamento relacionado |
| scheduledTime | DateTime | Não | Sim | - | - | Data e hora agendada para dose |
| takenTime | DateTime | Sim | Sim | - | - | Data e hora real da administração |
| status | String | Não | Sim | - | Enum: pendente, tomada, pulada | Status atual da dose |
| createdAt | DateTime | Não | Sim | - | Auto-gerado | Data e hora de criação |
| updatedAt | DateTime | Não | Sim | - | Auto-atualizado | Data e hora da última atualização |

**Métodos**

**public bool MarkAsTaken(DateTime takenTime)**
Marca a dose como tomada no horário especificado

**Entrada**
* takenTime: DateTime, Horário em que a dose foi administrada

**Retorno**
* bool: true se operação bem-sucedida, false se erro

**public bool MarkAsSkipped()**
Marca a dose como pulada

**Entrada**
* Nenhuma

**Retorno**
* bool: true se operação bem-sucedida, false se erro

### 3.2.4 Classe Settings

Classe que armazena configurações globais do aplicativo.

**Atributos**

| Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição |
|------|------|----------|---------|-------------------|-----------|-----------|
| id | int | Não | Sim | PK, sempre 1 | Singleton | Identificador único sempre 1 |
| userName | String | Sim | Sim | - | Máximo 50 caracteres | Nome do usuário principal |
| standardPillType | String | Não | Sim | - | Default "comprimido" | Tipo padrão para novos medicamentos |
| darkMode | bool | Não | Sim | - | Default false | Indica se modo escuro está ativo |
| notificationReminder | bool | Não | Sim | - | Default true | Controle de notificações |
| createdAt | DateTime | Não | Sim | - | Auto-gerado | Data e hora de criação |
| updatedAt | DateTime | Não | Sim | - | Auto-atualizado | Data e hora da última atualização |

**Métodos**

**public bool UpdateSettings(Map<String, dynamic> newSettings)**
Atualiza configurações do sistema

**Entrada**
* newSettings: Map<String, dynamic>, Mapa com novas configurações

**Retorno**
* bool: true se atualização bem-sucedida, false se erro

### 3.2.5 Classe PrescriptionRepository

Classe responsável pela persistência e recuperação de dados de medicamentos no banco SQLite.

**Métodos**

**public Future<List<Prescription>> GetAll()**
Recupera todos os medicamentos ordenados por horário

**Entrada**
* Nenhuma

**Retorno**
* Future<List<Prescription>>: lista de medicamentos ordenada

**public Future<List<Prescription>> GetByProfile(int profileId)**
Recupera medicamentos de um perfil específico

**Entrada**
* profileId: int, ID do perfil

**Retorno**
* Future<List<Prescription>>: lista de medicamentos do perfil

**public Future<int> Insert(Prescription prescription)**
Insere novo medicamento na base de dados

**Entrada**
* prescription: Prescription, Objeto com dados do medicamento

**Retorno**
* Future<int>: ID do registro inserido ou -1 em caso de erro

**public Future<bool> Update(Prescription prescription)**
Atualiza medicamento existente

**Entrada**
* prescription: Prescription, Objeto com dados atualizados

**Retorno**
* Future<bool>: true se atualização bem-sucedida, false se erro

**public Future<bool> Delete(int id)**
Remove medicamento por ID

**Entrada**
* id: int, ID do medicamento a ser removido

**Retorno**
* Future<bool>: true se exclusão bem-sucedida, false se erro

### 3.2.6 Classe ProfileRepository

Classe responsável pela persistência e recuperação de dados de perfis.

**Métodos**

**public Future<List<Profile>> GetAll()**
Recupera todos os perfis ordenados por data de criação

**Entrada**
* Nenhuma

**Retorno**
* Future<List<Profile>>: lista de todos os perfis

**public Future<int> Insert(Profile profile)**
Insere novo perfil na base de dados

**Entrada**
* profile: Profile, Objeto com dados do perfil

**Retorno**
* Future<int>: ID do perfil inserido ou -1 em caso de erro

**public Future<bool> Update(Profile profile)**
Atualiza perfil existente

**Entrada**
* profile: Profile, Objeto com dados atualizados

**Retorno**
* Future<bool>: true se atualização bem-sucedida, false se erro

**public Future<bool> Delete(int id)**
Remove perfil e medicamentos associados

**Entrada**
* id: int, ID do perfil a ser removido

**Retorno**
* Future<bool>: true se exclusão bem-sucedida, false se erro

**public Future<bool> AuthenticateForDeletion()**
Realiza autenticação local para exclusão de perfil

**Entrada**
* Nenhuma

**Retorno**
* Future<bool>: true se autenticação bem-sucedida, false se falhou

### 3.2.7 Classe HomeController

Classe controladora da tela inicial, gerenciando a lógica de negócio da listagem de medicamentos por perfil.

**Atributos**

| Nome | Tipo | Descrição |
|------|------|-----------|
| medications | List<Prescription> | Lista atual de medicamentos carregados |
| activeProfile | Profile | Perfil atualmente selecionado |
| allProfiles | List<Profile> | Lista de todos os perfis disponíveis |
| isLoading | bool | Indica se dados estão sendo carregados |
| errorMessage | String | Mensagem de erro atual, se houver |

**Métodos**

**public Future<void> LoadMedications()**
Carrega lista de medicamentos do perfil ativo

**Entrada**
* Nenhuma

**Retorno**
* Future<void>: operação assíncrona

**public Future<void> LoadMedicationsByProfile(int profileId)**
Carrega medicamentos de perfil específico

**Entrada**
* profileId: int, ID do perfil

**Retorno**
* Future<void>: operação assíncrona

**public Future<void> ChangeActiveProfile(Profile profile)**
Altera o perfil ativo e recarrega medicamentos

**Entrada**
* profile: Profile, Novo perfil ativo

**Retorno**
* Future<void>: operação assíncrona

**public Future<bool> DeleteMedication(int id)**
Remove medicamento da lista e base de dados

**Entrada**
* id: int, ID do medicamento a ser removido

**Retorno**
* Future<bool>: true se exclusão bem-sucedida, false se erro

### 3.2.8 Classe AddMedicationController

Classe controladora do fluxo de cadastro de medicamentos via wizard.

**Atributos**

| Nome | Tipo | Descrição |
|------|------|-----------|
| currentStep | int | Índice da tela atual do wizard (0-6) |
| formData | Map<String, dynamic> | Dados coletados em todas as telas |
| isValidating | bool | Indica se dados estão sendo validados |
| selectedProfile | Profile | Perfil selecionado para o medicamento |
| availableProfiles | List<Profile> | Lista de perfis disponíveis |

**Métodos**

**public void NextStep()**
Avança para próxima tela do wizard

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

**public void PreviousStep()**
Retorna para tela anterior do wizard

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

**public bool ValidateCurrentStep()**
Valida dados da tela atual

**Entrada**
* Nenhuma

**Retorno**
* bool: true se dados válidos, false se inválidos

**public Future<bool> SaveMedication()**
Persiste medicamento na base de dados com perfil associado

**Entrada**
* Nenhuma

**Retorno**
* Future<bool>: true se salvamento bem-sucedido, false se erro

**public void SetSelectedProfile(Profile profile)**
Define o perfil de destino do medicamento

**Entrada**
* profile: Profile, Perfil selecionado

**Retorno**
* void: não retorna valor

### 3.2.9 Classe EditMedicationController

Classe controladora do fluxo de edição de medicamentos existentes.

**Atributos**

| Nome | Tipo | Descrição |
|------|------|-----------|
| originalMedication | Prescription | Dados originais do medicamento |
| currentStep | int | Índice da tela atual do wizard |
| formData | Map<String, dynamic> | Dados modificados |
| hasChanges | bool | Indica se houve alterações nos dados |
| availableProfiles | List<Profile> | Lista de perfis disponíveis |
| selectedProfile | Profile | Perfil atualmente selecionado |

**Métodos**

**public Future<void> LoadMedicationData(int id)**
Carrega dados do medicamento para edição

**Entrada**
* id: int, ID do medicamento a ser editado

**Retorno**
* Future<void>: operação assíncrona

**public bool ValidateChanges()**
Valida alterações realizadas

**Entrada**
* Nenhuma

**Retorno**
* bool: true se alterações válidas, false se inválidas

**public Future<bool> SaveChanges()**
Persiste alterações na base de dados

**Entrada**
* Nenhuma

**Retorno**
* Future<bool>: true se salvamento bem-sucedido, false se erro

**public void ChangeProfile(Profile newProfile)**
Altera o perfil associado ao medicamento

**Entrada**
* newProfile: Profile, Novo perfil para o medicamento

**Retorno**
* void: não retorna valor

### 3.2.10 Classe ProfileController

Classe controladora do gerenciamento de perfis de usuário.

**Atributos**

| Nome | Tipo | Descrição |
|------|------|-----------|
| profiles | List<Profile> | Lista atual de perfis |
| editingProfile | Profile | Perfil em edição, se houver |
| isLoading | bool | Indica se dados estão sendo carregados |
| errorMessage | String | Mensagem de erro atual, se houver |

**Métodos**

**public Future<void> LoadProfiles()**
Carrega lista de perfis da base de dados

**Entrada**
* Nenhuma

**Retorno**
* Future<void>: operação assíncrona

**public Future<bool> CreateProfile(Map<String, dynamic> profileData)**
Cria novo perfil

**Entrada**
* profileData: Map<String, dynamic>, Dados do novo perfil

**Retorno**
* Future<bool>: true se criação bem-sucedida, false se erro

**public Future<bool> UpdateProfile(Profile profile, Map<String, dynamic> newData)**
Atualiza perfil existente

**Entrada**
* profile: Profile, Perfil a ser atualizado
* newData: Map<String, dynamic>, Novos dados do perfil

**Retorno**
* Future<bool>: true se atualização bem-sucedida, false se erro

**public Future<bool> DeleteProfile(int id)**
Remove perfil com autenticação

**Entrada**
* id: int, ID do perfil a ser removido

**Retorno**
* Future<bool>: true se exclusão bem-sucedida, false se erro

**public Future<int> GetMedicationCount(int profileId)**
Retorna quantidade de medicamentos associados ao perfil

**Entrada**
* profileId: int, ID do perfil

**Retorno**
* Future<int>: número de medicamentos do perfil

### 3.2.11 Classe HomeScreen

Classe de interface da tela inicial que exibe lista de medicamentos por perfil.

**Métodos**

**public void BuildMedicationList()**
Constrói lista de widgets de medicamentos do perfil ativo

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

**public void ShowEmptyState()**
Exibe estado vazio quando não há medicamentos no perfil

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

**public void BuildProfileSelector()**
Constrói seletor de perfis na interface

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

### 3.2.12 Classe AddMedicationWizard

Classe de interface do fluxo de cadastro de medicamentos em wizard.

**Métodos**

**public void BuildStepContent(int step)**
Constrói conteúdo da tela atual do wizard

**Entrada**
* step: int, Índice da tela atual

**Retorno**
* void: não retorna valor

**public void ValidateAndProceed()**
Valida dados da tela atual e prossegue

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

**public void BuildProfileSelectionStep()**
Constrói tela de seleção de perfil (primeira tela)

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

### 3.2.13 Classe ProfileScreen

Classe de interface do gerenciamento de perfis.

**Métodos**

**public void BuildProfileList()**
Constrói lista de widgets de perfis com contagem de medicamentos

**Entrada**
* Nenhuma

**Retorno**
* void: não retorna valor

**public void ShowProfileForm(Profile profile)**
Exibe formulário de perfil para criação ou edição

**Entrada**
* profile: Profile, Perfil a ser editado ou null para novo

**Retorno**
* void: não retorna valor

**public void ShowDeleteConfirmation(Profile profile, int medicationCount)**
Exibe diálogo de confirmação de exclusão com contagem de medicamentos

**Entrada**
* profile: Profile, Perfil a ser excluído
* medicationCount: int, Número de medicamentos associados

**Retorno**
* void: não retorna valor

### 3.2.14 Classe DatabaseManager

Classe responsável pelo gerenciamento do banco de dados SQLite através do Drift.

**Métodos**

**public Future<void> Initialize()**
Inicializa conexão com banco de dados

**Entrada**
* Nenhuma

**Retorno**
* Future<void>: operação assíncrona

**public Future<void> Migrate(int toVersion)**
Executa migrações de schema para versão especificada

**Entrada**
* toVersion: int, Versão de destino da migração

**Retorno**
* Future<void>: operação assíncrona

**public Future<void> Close()**
Fecha conexão com banco de dados

**Entrada**
* Nenhuma

**Retorno**
* Future<void>: operação assíncrona

---
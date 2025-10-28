# 1. Diagrama de casos de uso

Os casos de uso descrevem o comportamento básico do sistema no contexto de gerenciamento de medicamentos por múltiplos perfis de usuários.

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle

actor "Usuário" as Usuario

rectangle "Sistema de Gerenciamento de Medicamentos" {
  usecase "Gerenciar medicamentos" as UC01
  usecase "Gerenciar perfis" as UC02
  usecase "Gerenciar doses" as UC03
  usecase "Configurar aplicativo" as UC04
  usecase "Visualizar onboarding" as UC05
}

Usuario --> UC01
Usuario --> UC02
Usuario --> UC03
Usuario --> UC04
Usuario --> UC05

@enduml
```

## 1.1. Atores

### Usuário

Pessoa que utiliza o aplicativo móvel para gerenciar medicamentos. Pode ser um paciente que gerencia seus próprios medicamentos, um cuidador responsável por administrar medicamentos de outras pessoas (familiares, pacientes sob cuidado), ou um profissional de saúde que acompanha tratamentos. O usuário possui acesso irrestrito a todas as funcionalidades do sistema, incluindo criação de múltiplos perfis, cadastro de medicamentos, registro de doses administradas, configuração de notificações e personalização da interface. Não existem níveis de permissão ou restrições de acesso dentro do aplicativo.

## 1.2. Descrição dos casos de uso

### UC01 - Gerenciar medicamentos

**Objetivo:** Permitir ao usuário cadastrar, visualizar, editar, excluir e compartilhar informações de medicamentos associados a perfis específicos.

**Descrição:** Este caso de uso engloba todas as operações relacionadas ao gerenciamento do ciclo de vida dos medicamentos no sistema. O usuário pode adicionar novos medicamentos informando dados como nome, tipo, dosagem, horários de administração, duração do tratamento e configurações de notificação, sempre associando a um perfil específico. Pode visualizar a lista completa de medicamentos organizados por perfil, editar informações de medicamentos existentes (incluindo alteração do perfil associado), excluir medicamentos que não são mais necessários e gerar textos formatados para compartilhamento via aplicativos de mensagem.

**Atores:** Usuário

**Pré-condição:** O aplicativo está instalado e iniciado. Para cadastrar medicamentos, deve existir ao menos um perfil no sistema.

**Pós-condição:** Medicamentos são criados, atualizados, removidos ou compartilhados conforme solicitado, com todas as informações persistidas no banco de dados SQLite local e refletidas imediatamente na interface.

**Fluxo principal:**
1. Usuário acessa a tela inicial do aplicativo
2. Sistema exibe lista de medicamentos do perfil ativo
3. Usuário seleciona ação desejada (adicionar, editar, excluir, compartilhar)
4. Sistema executa operação e atualiza interface

**Fluxos alternativos:**
- Se não houver perfis cadastrados ao tentar adicionar medicamento, sistema solicita criação de perfil primeiro
- Se não houver medicamentos cadastrados, sistema exibe estado vazio com sugestão de adicionar primeiro medicamento

### UC02 - Gerenciar perfis

**Objetivo:** Permitir ao usuário criar, visualizar, editar e excluir perfis de pessoas para organizar medicamentos de forma separada.

**Descrição:** Este caso de uso permite a gestão completa de perfis no sistema. O usuário pode criar novos perfis informando nome e opcionalmente uma foto, visualizar lista de todos os perfis com contagem de medicamentos associados, editar informações de perfis existentes e excluir perfis que não são mais necessários. A exclusão de perfil requer autenticação biométrica ou PIN do dispositivo como medida de segurança, e remove automaticamente todos os medicamentos associados ao perfil através de CASCADE DELETE.

**Atores:** Usuário

**Pré-condição:** O aplicativo está instalado e iniciado com acesso ao sistema de autenticação local do dispositivo.

**Pós-condição:** Perfis são criados, atualizados ou removidos conforme solicitado. No caso de exclusão, todos os medicamentos associados são removidos permanentemente do banco de dados.

**Fluxo principal:**
1. Usuário acessa tela de gerenciamento de perfis
2. Sistema exibe lista de perfis existentes
3. Usuário seleciona ação (criar, editar, excluir)
4. Sistema executa operação solicitada
5. Se exclusão, sistema solicita autenticação local
6. Após autenticação bem-sucedida, sistema remove perfil e medicamentos associados

**Fluxos alternativos:**
- Se autenticação falhar na exclusão, operação é cancelada e perfil mantido
- Se não houver perfis, sistema exibe estado vazio com opção de criar primeiro perfil

### UC03 - Gerenciar doses

**Objetivo:** Permitir ao usuário registrar administração de doses como tomadas ou puladas para controle de adesão ao tratamento.

**Descrição:** Este caso de uso permite o registro de eventos de doses de medicamentos. O usuário pode marcar doses pendentes como tomadas (registrando o horário real de administração) ou como puladas (quando decide intencionalmente não tomar). Não é necessário selecionar perfil previamente, pois cada medicamento já possui perfil associado e o sistema identifica automaticamente o contexto. O registro permite rastreamento preciso da adesão ao tratamento e gera histórico completo de administrações.

**Atores:** Usuário

**Pré-condição:** Deve existir ao menos um medicamento cadastrado com dose pendente (status 'pendente' na tabela dose_events).

**Pós-condição:** O evento de dose é atualizado no banco de dados com novo status ('tomada' ou 'pulada') e timestamp apropriado. Interface é atualizada para refletir o novo estado do medicamento.

**Fluxo principal:**
1. Sistema identifica medicamentos com doses pendentes
2. Usuário visualiza lista de medicamentos na tela inicial
3. Para medicamento com dose pendente, usuário seleciona ação (marcar como tomada ou pulada)
4. Sistema atualiza evento de dose no banco de dados
5. Interface é atualizada mostrando novo status

**Fluxos alternativos:**
- Ao marcar como pulada, sistema pode exibir diálogo opcional para registrar motivo
- Se não houver doses pendentes, opções de marcação não são exibidas

### UC04 - Configurar aplicativo

**Objetivo:** Permitir ao usuário personalizar configurações do aplicativo incluindo tema visual e preferências de notificação.

**Descrição:** Este caso de uso permite personalização da experiência do usuário. O usuário pode escolher entre três modos de tema (baseado no sistema operacional, claro ou escuro), configurar preferências globais de notificações e definir valores padrão para novos cadastros. Ao cadastrar ou editar medicamentos, pode configurar individualmente como deseja ser notificado sobre cada dose (não notificar, notificar no horário exato, com adiantamento em minutos ou permitindo atraso em minutos). Todas as configurações são persistidas e aplicadas imediatamente.

**Atores:** Usuário

**Pré-condição:** O aplicativo está instalado e o usuário tem acesso à tela de configurações.

**Pós-condição:** Configurações são salvas no banco de dados (tabela user_settings) e aplicadas imediatamente na interface. Tema visual é alterado sem necessidade de reiniciar aplicativo.

**Fluxo principal:**
1. Usuário acessa tela de configurações
2. Sistema exibe configurações atuais
3. Usuário altera configuração desejada (tema, notificações, etc)
4. Sistema valida e salva alteração
5. Alteração é aplicada imediatamente na interface

**Fluxos alternativos:**
- Para configurações de notificação por medicamento, fluxo ocorre durante cadastro/edição
- Se falha ao salvar, sistema mantém configuração anterior e exibe mensagem de erro

### UC05 - Visualizar onboarding

**Objetivo:** Apresentar ao novo usuário as funcionalidades principais do aplicativo na primeira utilização e realizar configuração inicial obrigatória.

**Descrição:** Este caso de uso é executado automaticamente na primeira inicialização do aplicativo no dispositivo. Apresenta sequência de telas explicativas sobre as principais funcionalidades (gerenciar medicamentos, criar perfis, configurar notificações, personalizar tema), permitindo que usuário navegue entre telas ou pule toda a sequência. Ao final, exige cadastro inicial obrigatório de pelo menos um perfil padrão antes de permitir acesso às funcionalidades principais. Após conclusão, flag de primeira utilização é marcada como completa no banco de dados.

**Atores:** Usuário

**Pré-condição:** É a primeira inicialização do aplicativo no dispositivo (flag first_time_setup_complete = false na tabela user_settings).

**Pós-condição:** Flag de primeira utilização marcada como true no banco de dados. Pelo menos um perfil criado. Usuário direcionado para tela inicial pronto para usar o aplicativo.

**Fluxo principal:**
1. Aplicativo é iniciado pela primeira vez
2. Sistema verifica flag de primeira utilização
3. Sistema exibe tela de boas-vindas
4. Sistema apresenta sequência de telas com funcionalidades
5. Usuário pode navegar com botões ou pular sequência
6. Sistema exibe tela de cadastro inicial obrigatório
7. Usuário preenche dados e cria primeiro perfil
8. Sistema marca onboarding como completo
9. Sistema direciona para tela inicial

**Fluxos alternativos:**
- Se usuário fechar aplicativo durante onboarding, processo reinicia na próxima abertura
- Usuário não pode pular cadastro inicial, apenas a explicação de funcionalidades

---

# Documentação do Sistema - CheckPills

## Projeto e Desenvolvimento de Sistemas II
**Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas

---

# 1. Diagrama de Casos de Uso

Os casos de uso descrevem o comportamento básico do sistema no contexto de gerenciamento de medicamentos por múltiplos perfis de usuários.

```mermaid
graph LR
    U((Usuário))
    
    subgraph Sistema["Sistema de Gerenciamento de Medicamentos"]
        UC1[Gerenciar medicamentos]
        UC2[Gerenciar perfis]
        UC3[Gerenciar doses]
        UC4[Configurar aplicativo]
        UC5[Visualizar onboarding]
    end
    
    U --> UC1
    U --> UC2
    U --> UC3
    U --> UC4
    U --> UC5
```

## 1.1. Atores

### Usuário

Pessoa que utiliza o aplicativo móvel para gerenciar medicamentos. Pode ser um paciente que gerencia seus próprios medicamentos, um cuidador responsável por administrar medicamentos de outras pessoas (familiares, pacientes sob cuidado), ou um profissional de saúde que acompanha tratamentos. O usuário possui acesso irrestrito a todas as funcionalidades do sistema, incluindo criação de múltiplos perfis, cadastro de medicamentos, registro de doses administradas, configuração de notificações e personalização da interface. Não existem níveis de permissão ou restrições de acesso dentro do aplicativo.

## 1.2. Descrição dos Casos de Uso

### 1.2.1. UC01 - Gerenciar Medicamentos

| Campo | Descrição |
|-------|-----------|
| **Objetivo** | Permitir ao usuário cadastrar, visualizar, editar, excluir e compartilhar informações de medicamentos associados a perfis específicos. |
| **Descrição** | Este caso de uso engloba todas as operações relacionadas ao gerenciamento do ciclo de vida dos medicamentos no sistema. O usuário pode adicionar novos medicamentos informando dados como nome, tipo, dosagem, horários de administração, duração do tratamento e configurações de notificação, sempre associando a um perfil específico. Pode visualizar a lista completa de medicamentos organizados por perfil, editar informações de medicamentos existentes (incluindo alteração do perfil associado), excluir medicamentos que não são mais necessários e gerar textos formatados para compartilhamento via aplicativos de mensagem. |
| **Atores** | Usuário |
| **Pré-condição** | O aplicativo está instalado e iniciado. Para cadastrar medicamentos, deve existir ao menos um perfil no sistema (criado automaticamente no primeiro acesso se necessário). |
| **Pós-condição** | Medicamentos são criados, atualizados, removidos ou compartilhados conforme solicitado, com todas as informações persistidas no banco de dados SQLite local e refletidas imediatamente na interface. |
| **Fluxo principal** | 1. Usuário acessa a tela inicial do aplicativo<br>2. Sistema exibe lista de medicamentos do perfil ativo<br>3. Usuário seleciona ação desejada (adicionar, editar, excluir, compartilhar)<br>4. Sistema executa operação e atualiza interface |
| **Fluxos alternativos** | - Se não houver perfis cadastrados, sistema cria perfil padrão "Perfil Principal" automaticamente<br>- Se não houver medicamentos cadastrados, sistema exibe estado vazio com sugestão de adicionar primeiro medicamento |

### 1.2.2. UC02 - Gerenciar Perfis

| Campo | Descrição |
|-------|-----------|
| **Objetivo** | Permitir ao usuário criar, visualizar, editar e excluir perfis de pessoas para organizar medicamentos de forma separada. |
| **Descrição** | Este caso de uso permite a gestão completa de perfis no sistema. O usuário pode criar novos perfis informando nome obrigatório (1-30 caracteres), visualizar lista de todos os perfis com indicação do perfil ativo, editar nomes de perfis existentes e excluir perfis que não são mais necessários. A exclusão de perfil requer autenticação biométrica (Touch ID, Face ID, impressão digital) ou PIN do dispositivo como medida de segurança, e remove automaticamente todos os medicamentos associados ao perfil através de CASCADE DELETE. O sistema cria automaticamente um "Perfil Principal" no primeiro acesso caso não existam perfis. |
| **Atores** | Usuário |
| **Pré-condição** | O aplicativo está instalado e iniciado com acesso ao sistema de autenticação local do dispositivo (biometria ou PIN configurados). |
| **Pós-condição** | Perfis são criados, atualizados ou removidos conforme solicitado. No caso de exclusão, todos os medicamentos associados são removidos permanentemente do banco de dados. Sempre deve existir ao menos um perfil no sistema. |
| **Fluxo principal** | 1. Usuário acessa tela de gerenciamento de perfis através do menu de configurações<br>2. Sistema exibe lista de perfis existentes com indicação visual do perfil ativo<br>3. Usuário seleciona ação (criar, renomear, excluir)<br>4. Sistema executa operação solicitada<br>5. Se exclusão e existir mais de um perfil, sistema solicita autenticação local<br>6. Após autenticação bem-sucedida, sistema remove perfil e medicamentos associados via CASCADE |
| **Fluxos alternativos** | - Se autenticação falhar na exclusão, operação é cancelada e perfil mantido<br>- Se for o último perfil, exclusão é bloqueada pela interface (botão desabilitado)<br>- Se não houver perfis no primeiro acesso, sistema cria "Perfil Principal" automaticamente no onboarding<br>- Se dispositivo não possui biometria configurada, erro específico é exibido |

### 1.2.3. UC03 - Gerenciar Doses

| Campo | Descrição |
|-------|-----------|
| **Objetivo** | Permitir ao usuário registrar administração de doses como tomadas, puladas ou reagendar doses para controle de adesão ao tratamento. |
| **Descrição** | Este caso de uso permite o registro de eventos de doses de medicamentos. O usuário pode marcar doses pendentes como tomadas (registrando o horário real de administração), como puladas (quando decide intencionalmente não tomar), desfazer o status de doses já marcadas, ou reagendar doses únicas. O sistema identifica automaticamente o perfil associado a cada medicamento, não sendo necessário seleção prévia. Doses atrasadas são destacadas visualmente. O sistema gerencia automaticamente o estoque quando disponível. |
| **Atores** | Usuário |
| **Pré-condição** | Deve existir ao menos um medicamento cadastrado com doses agendadas (status 'pendente', 'tomada' ou 'pulada' na tabela dose_events). |
| **Pós-condição** | O evento de dose é atualizado no banco de dados com novo status e timestamp apropriado. Se marcada como tomada, estoque é decrementado (se controlado). Interface é atualizada para refletir o novo estado do medicamento. Alertas de estoque baixo são exibidos quando aplicável. |
| **Fluxo principal** | 1. Sistema identifica medicamentos com doses agendadas para o dia selecionado<br>2. Usuário visualiza lista ordenada (doses atrasadas primeiro, depois pendentes, depois completas)<br>3. Para dose pendente, usuário toca no ícone de status ou no card<br>4. Sistema atualiza status da dose no banco de dados<br>5. Se marcada como tomada, sistema decrementa estoque (se controlado)<br>6. Sistema verifica limiar de reposição e exibe alerta se necessário<br>7. Interface é atualizada mostrando novo status |
| **Fluxos alternativos** | - Ao marcar como pulada, sistema pode solicitar motivo opcional<br>- Se dose única for pulada, sistema oferece reagendamento ou marcação como "não tomada"<br>- Para doses recorrentes puladas, sistema adiciona dose extra no final do tratamento<br>- Usuário pode desfazer status de doses tomadas ou puladas<br>- Se estoque zerado, sistema bloqueia marcação como tomada e oferece adicionar estoque<br>- Se estoque baixo após marcar como tomada, sistema exibe alerta configurável |

### 1.2.4. UC04 - Configurar Aplicativo

| Campo | Descrição |
|-------|-----------|
| **Objetivo** | Permitir ao usuário personalizar configurações do aplicativo incluindo tema visual, preferências de notificação e lembretes de estoque. |
| **Descrição** | Este caso de uso permite personalização da experiência do usuário. O usuário pode escolher entre três modos de tema (baseado no sistema operacional com valor 0, claro com valor 1 ou escuro com valor 2), editar nome do perfil ativo, acessar gerenciamento completo de perfis, e configurar limiar de lembrete de reposição de estoque (quando o sistema deve alertar sobre estoque baixo). Ao cadastrar ou editar medicamentos, pode configurar individualmente se e como deseja ser notificado sobre cada dose através de campos específicos (enableNotifications, notifyMinutesBefore, notifyOnTime, notifyAfterMinutes). Todas as configurações são persistidas na tabela user_settings e aplicadas imediatamente. |
| **Atores** | Usuário |
| **Pré-condição** | O aplicativo está instalado e o usuário tem acesso à tela de configurações. Existe ao menos um perfil cadastrado. |
| **Pós-condição** | Configurações são salvas no banco de dados (tabela user_settings associada ao perfil ativo) e aplicadas imediatamente na interface. Tema visual é alterado sem necessidade de reiniciar aplicativo através do provider reativo. |
| **Fluxo principal** | 1. Usuário toca em "Configurações" na barra de navegação inferior<br>2. Sistema carrega configurações do perfil ativo da tabela user_settings<br>3. Sistema renderiza seções: Perfil (nome, gerenciar perfis), Aparência (tema), Lembretes (estoque)<br>4. Usuário altera configuração desejada<br>5. Sistema valida e salva alteração na tabela user_settings<br>6. Alteração é aplicada imediatamente via UserSettingsProvider<br>7. Para tema, ThemeProvider é notificado e MaterialApp reconstrói |
| **Fluxos alternativos** | - Para configurações de notificação por medicamento, fluxo ocorre durante cadastro/edição no AddMedicationScreen<br>- Se falha ao salvar, sistema mantém configuração anterior e exibe SnackBar de erro<br>- Ao editar nome do perfil, validação de 1-30 caracteres é aplicada<br>- Se tema for 'system' (valor 0), app muda automaticamente quando usuário altera nas configurações do dispositivo |

### 1.2.5. UC05 - Visualizar Onboarding

| Campo | Descrição |
|-------|-----------|
| **Objetivo** | Apresentar ao novo usuário as funcionalidades principais do aplicativo na primeira utilização e realizar configuração inicial obrigatória. |
| **Descrição** | Este caso de uso é executado automaticamente na primeira inicialização do aplicativo no dispositivo. Apresenta sequência de 4 telas: 3 telas explicativas sobre funcionalidades (boas-vindas, cadastro de medicamentos, lembretes) e 1 tela de cadastro obrigatório do nome do primeiro perfil. O usuário pode navegar entre as telas explicativas ou pular para a tela final, mas não pode pular o cadastro do nome. Após conclusão, flag 'onboarding_concluido' é marcada como true no SharedPreferences, o perfil "Perfil Principal" padrão é removido (se existir), o novo perfil com nome fornecido é criado na tabela users com configurações padrão na tabela user_settings, e o usuário é direcionado para a HomeScreen. O tutorial interativo da HomeScreen é exibido logo após através do ShowcaseView. |
| **Atores** | Usuário |
| **Pré-condição** | É a primeira inicialização do aplicativo no dispositivo (flag 'onboarding_concluido' = false no SharedPreferences). Banco SQLite criado e inicializado. |
| **Pós-condição** | Flag 'onboarding_concluido' marcada como true no SharedPreferences. Perfil "Perfil Principal" removido se existia. Pelo menos um perfil criado na tabela users com nome fornecido pelo usuário. Registro correspondente criado na tabela user_settings com valores padrão (themeMode=0, refillReminder=5). Usuário direcionado para HomeScreen onde tutorial interativo será exibido. |
| **Fluxo principal** | 1. Aplicativo iniciado pela primeira vez<br>2. AppInitializer verifica flag 'onboarding_concluido' no SharedPreferences<br>3. Se false, sistema exibe OnboardingScreen com PageView de 4 páginas<br>4. Página 1: Boas-vindas com ícone e título "Bem-vindo ao CheckPills!"<br>5. Página 2: Explicação sobre cadastro de medicamentos<br>6. Página 3: Explicação sobre lembretes/notificações<br>7. Página 4: Formulário obrigatório para nome do primeiro perfil (validação 1-30 caracteres)<br>8. Usuário preenche nome e confirma<br>9. Sistema remove "Perfil Principal" se existir<br>10. Sistema cria novo perfil com addUser(nome)<br>11. Sistema marca 'onboarding_concluido' = true<br>12. Sistema chama callback onFinish() que atualiza AppInitializer<br>13. AppInitializer navega para MainScreen/HomeScreen<br>14. Tutorial interativo (ShowcaseView) inicia automaticamente |
| **Fluxos alternativos** | - Usuário pode navegar entre páginas 1-3 com botões voltar/avançar ou pular direto para página 4<br>- Não pode pular página 4 (cadastro de nome)<br>- Se usuário fechar app durante onboarding (antes de salvar flag), processo reinicia na próxima abertura<br>- Botão "Voltar" desabilitado na página 1<br>- Botão "Avançar" desabilitado na página 4 até nome válido ser inserido<br>- Se falha ao criar perfil, usuário permanece em OnboardingScreen impedido de continuar com mensagem de erro |


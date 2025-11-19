# 1. Diagrama de Casos de Uso

Os casos de uso descrevem as interações do usuário com o sistema CheckPills para gerenciamento de medicamentos por múltiplos perfis.

```mermaid
flowchart TB
    %% Estilo geral
    classDef titulo fill=#1e1e1e,stroke=#fff,stroke-width=1px,color=#fff,font-size=16px,font-weight=bold;
    classDef caso fill=#2b2b2b,stroke=#6a6a6a,stroke-width=1px,color=#fff,rx=6,ry=6;

    Usuario((Usuário))
    class Usuario titulo;

    %% --- Módulos ---
    
    subgraph Medicamentos[Gerenciamento de Medicamentos]
        direction TB
        UC01[UC01: Cadastrar Medicamento]
        UC02[UC02: Editar Medicamento]
        UC03[UC03: Excluir Medicamento]
        UC04[UC04: Visualizar Lista de Medicamentos]
        UC05[UC05: Compartilhar Informações]
    end

    subgraph Perfis[Gerenciamento de Perfis]
        direction TB
        UC06[UC06: Criar Perfil]
        UC07[UC07: Editar Perfil]
        UC08[UC08: Excluir Perfil]
        UC09[UC09: Trocar Perfil Ativo]
    end

    subgraph Doses[Acompanhamento de Doses]
        direction TB
        UC10[UC10: Marcar Dose Tomada]
        UC11[UC11: Marcar Dose Pulada]
        UC12[UC12: Reagendar Dose]
    end

    subgraph Config[Configurações e Personalização]
        direction TB
        UC13[UC13: Configurar Tema]
        UC14[UC14: Configurar Lembretes de Estoque]
        UC15[UC15: Visualizar Onboarding]
    end

    subgraph Sistema[Funções do Sistema]
        direction TB
        UC16[UC16: Relatório de Histórico]
        UC17[UC17: Criar Backup]
        UC18[UC18: Restaurar Backup]
        UC19[UC19: Reinicializar Aplicativo]
    end

    %% Ligações
    Usuario --> UC01
    Usuario --> UC02
    Usuario --> UC03
    Usuario --> UC04
    Usuario --> UC05

    Usuario --> UC06
    Usuario --> UC07
    Usuario --> UC08
    Usuario --> UC09

    Usuario --> UC10
    Usuario --> UC11
    Usuario --> UC12

    Usuario --> UC13
    Usuario --> UC14
    Usuario --> UC15

    Usuario --> UC16
    Usuario --> UC17
    Usuario --> UC18
    Usuario --> UC19

    %% Relações
    UC02 -.->|extends| UC01
    UC03 -.->|requires| UC04
    UC05 -.->|requires| UC04
    UC08 -.->|requires| UC09
    UC10 -.->|requires| UC04
    UC11 -.->|requires| UC04
    UC12 -.->|extends| UC11

    %% Classes
    class UC01,UC02,UC03,UC04,UC05 caso;
    class UC06,UC07,UC08,UC09 caso;
    class UC10,UC11,UC12 caso;
    class UC13,UC14,UC15 caso;
    class UC16,UC17,UC18,UC19 caso;
```

## 1.1. Atores

### Usuário

Pessoa que utiliza o aplicativo móvel para gerenciar medicamentos. Pode representar:
- **Paciente individual**: Gerencia seus próprios medicamentos
- **Cuidador familiar**: Administra medicamentos de familiares (crianças, idosos, dependentes)
- **Profissional de saúde**: Acompanha tratamentos de pacientes sob seus cuidados

O usuário possui acesso completo a todas as funcionalidades do sistema sem restrições de permissão. Pode criar múltiplos perfis para organizar medicamentos de diferentes pessoas.

## 1.2. Casos de Uso Principais

### 1.2.1. Grupo: Gerenciamento de Medicamentos

**UC01 - Cadastrar Medicamento**
- Adicionar novo medicamento ao perfil ativo
- Informar nome, tipo, dosagem, horários, duração
- Configurar notificações individuais

**UC02 - Editar Medicamento** (extends UC01)
- Modificar informações de medicamento existente
- Utiliza mesma interface do cadastro

**UC03 - Excluir Medicamento** (requires UC04)
- Remover medicamento permanentemente
- Exige confirmação do usuário

**UC04 - Visualizar Lista de Medicamentos**
- Exibir medicamentos do perfil ativo
- Ordenar doses por prioridade (atrasadas, pendentes, tomadas)

**UC05 - Compartilhar Informações de Medicamento** (requires UC04)
- Gerar texto formatado com detalhes do medicamento
- Copiar para área de transferência ou compartilhar via apps

### 1.2.2. Grupo: Gerenciamento de Perfis

**UC06 - Criar Perfil**
- Adicionar novo perfil com nome único
- Sistema cria configurações padrão automaticamente

**UC07 - Editar Perfil**
- Alterar nome de perfil existente
- Validação de comprimento (1-30 caracteres)

**UC08 - Excluir Perfil** (requires UC09)
- Remover perfil e medicamentos associados
- Requer autenticação biométrica ou PIN
- Bloqueia exclusão do último perfil

**UC09 - Trocar Perfil Ativo**
- Selecionar perfil para visualização
- Recarrega medicamentos e doses

### 1.2.3. Grupo: Gerenciamento de Doses

**UC10 - Marcar Dose como Tomada** (requires UC04)
- Registrar administração de dose
- Atualiza estoque automaticamente
- Exibe alertas de estoque baixo quando aplicável

**UC11 - Marcar Dose como Pulada** (requires UC04)
- Registrar dose não administrada intencionalmente
- Para doses recorrentes: adiciona dose extra no final
- Para doses únicas: oferece reagendamento

**UC12 - Reagendar Dose** (extends UC11)
- Alterar horário de dose única
- Disponível durante marcação como pulada

### 1.2.4. Grupo: Configurações

**UC13 - Configurar Tema**
- Escolher modo de tema (sistema/claro/escuro)
- Aplicação imediata sem reiniciar

**UC14 - Configurar Lembretes de Estoque**
- Definir limiar para alerta de reposição
- Valores entre 1 e 30 doses

**UC15 - Visualizar Onboarding**
- Apresentar tutorial na primeira utilização
- Cadastrar primeiro perfil obrigatoriamente

### 1.2.5. Grupo: Manutenção e Relatórios (Incremento 4)

**UC16 - Visualizar Relatório de Histórico**
- Exibir histórico completo de doses passadas
- Filtrar por perfil e período
- Mostrar estatísticas de adesão

**UC17 - Criar Backup**
- Exportar todos os dados para arquivo JSON
- Salvar localmente ou compartilhar

**UC18 - Restaurar Backup**
- Importar dados de arquivo JSON
- Substituir todos os dados atuais

**UC19 - Reinicializar Aplicativo**
- Limpar todos os dados e configurações
- Voltar ao estado inicial (onboarding)

## 1.3. Relacionamentos Entre Casos de Uso

**<<extends>>**: Caso de uso opcional que estende funcionalidade base
- UC02 (Editar) estende UC01 (Cadastrar) - mesma interface, dados pré-preenchidos
- UC12 (Reagendar) estende UC11 (Pular) - funcionalidade adicional para doses únicas

**<<requires>>**: Caso de uso que depende de outro para funcionar
- UC03 (Excluir) requer UC04 (Visualizar) - medicamento deve estar visível
- UC05 (Compartilhar) requer UC04 (Visualizar) - medicamento deve estar selecionado
- UC08 (Excluir Perfil) requer UC09 (Trocar) - não pode excluir perfil ativo
- UC10/UC11 (Marcar Doses) requer UC04 (Visualizar) - dose deve estar listada

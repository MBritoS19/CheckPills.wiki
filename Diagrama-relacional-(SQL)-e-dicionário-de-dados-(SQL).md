# 3. Diagrama Entidade-Relacionamento (DER) e Dicionário SQL

## 3.1. Sistema Gerenciador de Banco de Dados

**SGBD utilizado:** SQLite versão 3.39.0 ou superior

**ORM:** Drift (antigo Moor) versão 2.14.0+ para Flutter/Dart

**Versão atual do schema:** 7

**Localização do banco:** Armazenamento privado do aplicativo (ApplicationDocumentsDirectory no iOS e Android)

**Estratégia de migração:** Drift MigrationStrategy com onUpgrade callbacks para evolução de schema sem perda de dados

**Integridade referencial:** Foreign keys habilitadas (PRAGMA foreign_keys = ON) com constraints ON DELETE CASCADE configuradas

**Histórico de migrações:**
- Versão 6: Adição de campo themeMode, remoção de dark_mode
- Versão 7: Adição de campos enableNotifications, notifyMinutesBefore, notifyOnTime, notifyAfterMinutes na tabela prescriptions

## 3.2. Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    users ||--|| user_settings : "1:1 ON DELETE CASCADE"
    users ||--o{ prescriptions : "1:N ON DELETE CASCADE"
    prescriptions ||--o{ dose_events : "1:N ON DELETE CASCADE"

    users {
        INTEGER id PK "AUTO INCREMENT, Identificador único"
        TEXT name "NOT NULL, Nome da pessoa (1-30 chars validado na app)"
        TEXT created_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
    }

    user_settings {
        INTEGER user_id PK,FK "REFERENCES users(id) ON DELETE CASCADE"
        TEXT standard_pill_type "NULLABLE, Tipo padrão (comprimido, injeção, etc)"
        INTEGER theme_mode "NOT NULL, DEFAULT 0, CHECK IN (0,1,2)"
        INTEGER refill_reminder "NOT NULL, DEFAULT 5, CHECK >= 1 AND <= 30"
        TEXT created_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
        TEXT updated_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
    }

    prescriptions {
        INTEGER id PK "AUTO INCREMENT, Identificador único"
        INTEGER user_id FK "NOT NULL, REFERENCES users(id) ON DELETE CASCADE"
        TEXT name "NOT NULL, Nome do medicamento (1-100 chars)"
        TEXT dose_description "NOT NULL, Descrição da dosagem"
        TEXT type "NOT NULL, Tipo (comprimido, injeção, gotas, etc)"
        INTEGER stock "NOT NULL, CHECK >= -1, -1=não controlar"
        INTEGER interval_value "NOT NULL, DEFAULT 8, 0=dose única"
        TEXT interval_unit "NOT NULL, DEFAULT 'Horas'"
        BOOLEAN is_continuous "NOT NULL, Tratamento contínuo"
        INTEGER duration_treatment "NULLABLE, Duração do tratamento"
        TEXT unit_treatment "NULLABLE, Unidade (Dias, Semanas, Meses, Anos)"
        TEXT first_dose_time "NOT NULL, Timestamp ISO-8601"
        TEXT notes "NULLABLE, Observações adicionais"
        TEXT image_path "NULLABLE, Caminho local da imagem"
        BOOLEAN enable_notifications "NOT NULL, DEFAULT TRUE"
        INTEGER notify_minutes_before "NULLABLE, Minutos de antecedência"
        BOOLEAN notify_on_time "NOT NULL, DEFAULT TRUE"
        INTEGER notify_after_minutes "NULLABLE, Minutos de atraso permitidos"
        TEXT created_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
        TEXT updated_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
    }

    dose_events {
        INTEGER id PK "AUTO INCREMENT, Identificador único"
        INTEGER prescription_id FK "NOT NULL, REFERENCES prescriptions(id) ON DELETE CASCADE"
        TEXT scheduled_time "NOT NULL, Horário agendado ISO-8601"
        TEXT taken_time "NULLABLE, Horário real de administração"
        INTEGER status "NOT NULL, DEFAULT 0, CHECK IN (0,1,2)"
        TEXT created_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
        TEXT updated_at "NOT NULL, DEFAULT CURRENT_TIMESTAMP"
    }
```

## 3.3. Descrição das Tabelas

**Tabela users:** Armazena os perfis de usuário do sistema. Representa as diferentes pessoas que podem ter medicamentos gerenciados no aplicativo (familiares, pacientes sob cuidado). É a tabela central que referencia todas as outras através de chaves estrangeiras. Cada registro representa uma pessoa única com identificação básica. Sistema cria automaticamente perfil "Perfil Principal" no primeiro acesso.

**Tabela user_settings:** Mantém as configurações personalizadas para cada usuário, incluindo preferências de interface (modo de tema representado por inteiro 0/1/2), tipo de medicamento padrão para novos cadastros, configurações de lembrete de reposição de estoque. Relacionamento 1:1 obrigatório com tabela users implementado através de chave primária que é também chave estrangeira. Criada automaticamente com valores padrão ao criar perfil.

**Tabela prescriptions:** Armazena os dados principais dos medicamentos cadastrados por cada usuário. Contém informações completas sobre nome, tipo, dosagem, estoque disponível (valor -1 indica não controlar), intervalos de administração (intervalValue=0 indica dose única), duração dos tratamentos e configurações individuais de notificação através de campos booleanos e numéricos. Suporta tanto tratamentos com duração definida quanto uso contínuo.

**Tabela dose_events:** Registra o histó rico detalhado de doses administradas (ou não administradas) para cada medicamento. Cada registro representa um evento individual de dose com status enum (0=pendente, 1=tomada, 2=pulada), horário agendado calculado pela aplicação, e horário real de administração quando aplicável. Permite rastreamento preciso de adesão ao tratamento e identificação de doses atrasadas.

## 3.4. Dicionário de Dados SQL

### 3.4.1. Tabela users

**Descrição da tabela:** Armazena os perfis de usuário do sistema. Representa as diferentes pessoas que podem ter medicamentos gerenciados no aplicativo (familiares, pacientes sob cuidado). É a tabela central que referencia todas as outras através de chaves estrangeiras. Cada registro representa uma pessoa única com identificação básica.

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Identificador único auto-gerado. Inicia em 1 e incrementa automaticamente. Utilizado como foreign key em outras tabelas. |
| name | TEXT | Não | - | Nome da pessoa do perfil. NOT NULL. Comprimento validado entre 1 e 30 caracteres na aplicação (LengthLimitingTextInputFormatter). Usado para identificação visual em toda interface. Aceita Unicode (UTF-8) para suporte a caracteres acentuados. |
| created_at | TEXT | Não | - | Timestamp de criação do registro em formato ISO-8601 (YYYY-MM-DD HH:MM:SS.SSS). DEFAULT CURRENT_TIMESTAMP. Gerado automaticamente pelo SQLite. Imutável após criação. Usado para ordenação por data de cadastro. |

**Constraints:**
- PRIMARY KEY (id)
- NOT NULL em name

**Índices:**
- PRIMARY KEY cria índice único automaticamente em id
- Índice recomendado: CREATE INDEX idx_users_name ON users(name) para buscas por nome

### 3.4.2. Tabela user_settings

**Descrição da tabela:** Mantém as configurações personalizadas para cada usuário, incluindo preferências de interface (modo de tema representado por inteiro), tipo de medicamento padrão para novos cadastros, configurações de lembrete de reposição, e flag indicando se onboarding foi completado. Relacionamento 1:1 obrigatório com tabela users implementado através de chave primária que é também chave estrangeira.

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| user_id | INTEGER | Não | PK/FK | PRIMARY KEY e FOREIGN KEY referenciando users(id). Relacionamento 1:1. ON DELETE CASCADE garante que exclusão de usuário remove configurações automaticamente. Valor deve existir em users.id. |
| standard_pill_type | TEXT | Sim | - | Tipo padrão de medicamento usado ao cadastrar novo medicamento. NULLABLE. Valores esperados: 'Comprimido', 'Cápsula', 'Injeção', 'Gotas', 'Líquido', 'Xarope', 'Inalação', 'Pó', 'Outros'. Se NULL, aplicação usa 'Comprimido' como default. |
| theme_mode | INTEGER | Não | - | Modo de tema visual do aplicativo. NOT NULL. DEFAULT 0. Valores permitidos pela constraint CHECK: 0 (system - segue SO), 1 (light - tema claro), 2 (dark - tema escuro). Aplicado globalmente via UserSettingsProvider que notifica MaterialApp. |
| refill_reminder | INTEGER | Não | - | Dias de antecedência para lembrete de reposição de estoque. NOT NULL. DEFAULT 5. Valor entre 1 e 30 (validado por CHECK constraint). Quando stock de medicamento atinge este threshold, alerta é exibido ao marcar dose como tomada. |
| created_at | TEXT | Não | - | Timestamp de criação em formato ISO-8601. DEFAULT CURRENT_TIMESTAMP. Gerado automaticamente. Imutável. |
| updated_at | TEXT | Não | - | Timestamp da última atualização em formato ISO-8601. DEFAULT CURRENT_TIMESTAMP. Atualizado manualmente pela aplicação em cada UPDATE. |

**Constraints:**
- PRIMARY KEY (user_id)
- FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
- CHECK (theme_mode IN (0, 1, 2))
- CHECK (refill_reminder >= 1 AND refill_reminder <= 30)

### 3.4.3. Tabela prescriptions

**Descrição da tabela:** Armazena os dados principais dos medicamentos cadastrados por cada usuário. Contém informações completas sobre nome, tipo, dosagem, estoque disponível, intervalos de administração, duração dos tratamentos e configurações individuais de notificação. Suporta tanto tratamentos com duração definida (ex: antibiótico por 7 dias) quanto uso contínuo (ex: medicamento para hipertensão). Cada medicamento é obrigatoriamente associado a um perfil (user_id).

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Identificador único auto-gerado. Referenciado por dose_events.prescription_id. |
| user_id | INTEGER | Não | FK | FOREIGN KEY referenciando users(id). NOT NULL. ON DELETE CASCADE remove medicamento quando perfil é excluído. Índice automático criado para performance. |
| name | TEXT | Não | - | Nome comercial ou genérico do medicamento. NOT NULL. Comprimento validado 1-100 caracteres na aplicação (maxLength=50 no TextFormField mas campo suporta até 100). Exemplos: "Paracetamol 500mg", "Losartana". |
| dose_description | TEXT | Não | - | Descrição textual da quantidade por dose. NOT NULL. Formato: "{quantidade} {unidade}". Exemplos: "1 comprimido", "10 ml", "2 gotas". Construído pela aplicação combinando doseQuantityController e selectedDoseUnit. |
| type | TEXT | Não | - | Forma farmacêutica do medicamento. NOT NULL. Valores esperados: 'Comprimido', 'Cápsula', 'Injeção', 'Gotas', 'Líquido', 'Xarope', 'Inalação', 'Pó', 'Outros'. Se 'Outros', campo armazena texto customizado do customTypeController. Usado para exibir ícone apropriado na interface. |
| stock | INTEGER | Não | - | Quantidade de doses disponíveis em estoque. NOT NULL. CHECK (stock >= -1) garante valor válido. -1 = não controlar estoque (stopTrackingStock). >= 0 = quantidade atual. Decrementado automaticamente ao marcar dose como tomada. |
| interval_value | INTEGER | Não | - | Valor numérico do intervalo entre doses. NOT NULL. DEFAULT 8. 0 = dose única (_isSingleDose=true). > 0 = tratamento recorrente. Usado com interval_unit para calcular próximas doses. Máximo 3 dígitos (validado por maxLength=3). |
| interval_unit | TEXT | Não | - | Unidade de tempo do intervalo. NOT NULL. DEFAULT 'Horas'. Valores: 'Horas', 'Dias', 'Semanas', 'Meses'. Combinado com interval_value (ex: 8 Horas, 1 Dias). |
| is_continuous | BOOLEAN | Não | - | Indica se tratamento é contínuo sem data de término. NOT NULL. DEFAULT 0 (false). Valores: 0 = tratamento com duração definida, 1 = uso contínuo. Se 1, campos duration_treatment e unit_treatment são NULL/ignorados. |
| duration_treatment | INTEGER | Sim | - | Duração total do tratamento. NULLABLE (obrigatório se is_continuous = 0). Valor numérico positivo. Usado com unit_treatment. Exemplo: 7 (para 7 dias de antibiótico). Máximo 3 dígitos. |
| unit_treatment | TEXT | Sim | - | Unidade da duração. NULLABLE. Valores esperados: 'Dias', 'Semanas', 'Meses', 'Anos'. Combinado com duration_treatment. Exemplo: 'Dias' com duration_treatment=7 significa 7 dias. |
| first_dose_time | TEXT | Não | - | Timestamp da primeira dose do tratamento em formato ISO-8601 completo. NOT NULL. Usado como base para calcular todas doses subsequentes através de _calculateNextDoseTime. Exemplo: '2024-11-19 08:00:00'. Construído combinando _selectedFirstDoseDate com _selectedHour/_selectedMinute. |
| notes | TEXT | Sim | - | Observações adicionais sobre o medicamento. NULLABLE. Texto livre. Máximo 500 caracteres (validado por maxLength=500). Exemplo: "Tomar com alimento", "Evitar dirigir". |
| image_path | TEXT | Sim | - | Caminho local absoluto para imagem do medicamento. NULLABLE. Path no filesystem do device armazenado em ApplicationDocumentsDirectory. Exemplo: "/data/user/0/.../app_flutter/image_123.jpg". Gerenciado por _pickAndSaveImage usando image_picker. |
| enable_notifications | BOOLEAN | Não | - | Controla se notificações estão ativas para este medicamento. NOT NULL. DEFAULT TRUE. Adicionado na versão 7 do schema. |
| notify_minutes_before | INTEGER | Sim | - | Minutos de antecedência para notificar. NULLABLE. Se preenchido, notificação enviada X minutos antes de scheduled_time. Exemplo: 15 = notificar 15min antes. Adicionado na versão 7. |
| notify_on_time | BOOLEAN | Não | - | Se deve notificar no horário exato. NOT NULL. DEFAULT TRUE. Se true, notificação enviada em scheduled_time. Adicionado na versão 7. |
| notify_after_minutes | INTEGER | Sim | - | Minutos de atraso permitidos para notificar. NULLABLE. Se preenchido, notificação enviada X minutos após scheduled_time se dose ainda pendente. Exemplo: 30 = notificar 30min depois. Adicionado na versão 7. |
| created_at | TEXT | Não | - | Timestamp de criação em formato ISO-8601. NOT NULL. DEFAULT CURRENT_TIMESTAMP. Gerado automaticamente. |
| updated_at | TEXT | Não | - | Timestamp da última atualização em formato ISO-8601. NOT NULL. DEFAULT CURRENT_TIMESTAMP. Atualizado manualmente pela aplicação com DateTime.now() em cada UPDATE. |

**Constraints:**
- PRIMARY KEY (id)
- FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
- CHECK (stock >= -1)
- CHECK (interval_value >= 0)
- CHECK (is_continuous IN (0, 1))
- CHECK (enable_notifications IN (0, 1))
- CHECK (notify_on_time IN (0, 1))

**Índices:**
```sql
CREATE INDEX idx_prescriptions_user_id ON prescriptions(user_id);
CREATE INDEX idx_prescriptions_first_dose_time ON prescriptions(first_dose_time);
```

### 3.4.4. Tabela dose_events

**Descrição da tabela:** Registra o histórico detalhado de doses administradas (ou não administradas) para cada medicamento. Cada registro representa um evento individual de dose, seja ela pendente (ainda não chegou o horário ou horário passou mas não foi registrada), tomada (usuário confirmou administração com timestamp real), ou pulada (usuário optou intencionalmente por não tomar). Permite rastreamento preciso de adesão ao tratamento, análise de padrões de administração, identificação de doses atrasadas e geração de relatórios de compliance.

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Identificador único auto-gerado para cada evento de dose. |
| prescription_id | INTEGER | Não | FK | FOREIGN KEY referenciando prescriptions(id). NOT NULL. ON DELETE CASCADE remove eventos quando medicamento é excluído. Múltiplos eventos podem referenciar mesmo medicamento. Índice automático para performance. |
| scheduled_time | TEXT | Não | - | Timestamp ISO-8601 do horário agendado para administração. NOT NULL. Calculado pela aplicação em _generateAndInsertDoseEvents baseado em first_dose_time e interval do medicamento usando _calculateNextDoseTime. Exemplo: '2024-11-19 14:00:00'. Imutável após criação exceto via rescheduleSingleDose. |
| taken_time | TEXT | Sim | - | Timestamp ISO-8601 do horário real de administração. NULLABLE (NULL se não tomada ou pulada). Preenchido quando usuário marca dose como tomada através de toggleDoseStatus. Captura DateTime.now() no momento da ação. Usado para calcular atraso/adiantamento. |
| status | INTEGER | Não | - | Status atual da dose como enum DoseStatus. NOT NULL. DEFAULT 0. Constraint CHECK garante valores válidos: 0 = pendente (DoseStatus.pendente), 1 = tomada (DoseStatus.tomada), 2 = pulada (DoseStatus.pulada). Usado para filtrar e ordenar doses na interface. |
| created_at | TEXT | Não | - | Timestamp de criação do registro em formato ISO-8601. NOT NULL. DEFAULT CURRENT_TIMESTAMP. Gerado automaticamente. |
| updated_at | TEXT | Não | - | Timestamp da última atualização em formato ISO-8601. NOT NULL. DEFAULT CURRENT_TIMESTAMP. Atualizado manualmente com DateTime.now() quando status muda através de updateDoseEventStatus. |

**Constraints:**
- PRIMARY KEY (id)
- FOREIGN KEY (prescription_id) REFERENCES prescriptions(id) ON DELETE CASCADE
- CHECK (status IN (0, 1, 2))

**Índices:**
```sql
CREATE INDEX idx_dose_events_prescription_id ON dose_events(prescription_id);
CREATE INDEX idx_dose_events_scheduled_time ON dose_events(scheduled_time);
CREATE INDEX idx_dose_events_status_scheduled ON dose_events(status, scheduled_time);
```

## 3.5. Relacionamentos e Integridade Referencial

### 3.5.1. users ↔ user_settings (1:1)

**Tipo:** Relacionamento obrigatório um-para-um  
**Cardinalidade:** Cada user possui exatamente um user_settings, cada user_settings pertence a exatamente um user  
**Implementação:** user_settings.user_id é PRIMARY KEY e FOREIGN KEY simultaneamente  
**Ação de exclusão:** ON DELETE CASCADE - excluir user remove automaticamente suas configurações  
**Finalidade:** Garantir que cada perfil tem configurações personalizadas sem permitir configurações órfãs  
**Criação:** Configurações criadas automaticamente ao adicionar perfil via addUser com valores padrão (themeMode=0, refillReminder=5)

### 3.5.2. users ↔ prescriptions (1:N)

**Tipo:** Relacionamento obrigatório um-para-muitos  
**Cardinalidade:** Cada user pode ter zero ou mais prescriptions, cada prescription pertence a exatamente um user  
**Implementação:** prescriptions.user_id FOREIGN KEY referenciando users.id, NOT NULL garante associação obrigatória  
**Ação de exclusão:** ON DELETE CASCADE - excluir user remove automaticamente todos seus medicamentos  
**Finalidade:** Organizar medicamentos por perfil, permitir gestão multi-usuário  
**Índice:** idx_prescriptions_user_id para otimizar consultas filtradas por perfil

### 3.5.3. prescriptions ↔ dose_events (1:N)

**Tipo:** Relacionamento obrigatório um-para-muitos  
**Cardinalidade:** Cada prescription pode ter zero ou mais dose_events, cada dose_event pertence a exatamente uma prescription  
**Implementação:** dose_events.prescription_id FOREIGN KEY referenciando prescriptions.id, NOT NULL obrigatório  
**Ação de exclusão:** ON DELETE CASCADE - excluir prescription remove automaticamente todo histórico de doses  
**Finalidade:** Rastrear histórico completo de administrações, permitir análise de adesão  
**Índice:** idx_dose_events_prescription_id para otimizar consultas de doses por medicamento

---

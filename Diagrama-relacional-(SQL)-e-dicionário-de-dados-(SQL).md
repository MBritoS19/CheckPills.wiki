# DIAGRAMA ENTIDADE-RELACIONAMENTO (DER) E DICIONÁRIO SQL

## 4.1 Diagrama entidade-relacionamento

erDiagram
    USERS {
        INTEGER id PK "PRIMARY KEY AUTOINCREMENT"
        TEXT name "NOT NULL"
        DATETIME created_at "DEFAULT CURRENT_TIMESTAMP"
    }
    
    USER_SETTINGS {
        INTEGER user_id PK,FK "REFERENCES users(id) CASCADE"
        TEXT standard_pill_type "NULLABLE"
        BOOLEAN dark_mode "DEFAULT FALSE"
        INTEGER refill_reminder "DEFAULT 5"
        DATETIME created_at "DEFAULT CURRENT_TIMESTAMP"
        DATETIME updated_at "DEFAULT CURRENT_TIMESTAMP"
    }
    
    PRESCRIPTIONS {
        INTEGER id PK "PRIMARY KEY AUTOINCREMENT"
        INTEGER user_id FK "REFERENCES users(id) CASCADE"
        TEXT name "NOT NULL"
        TEXT dose_description "NOT NULL"
        TEXT type "NOT NULL"
        INTEGER stock "NOT NULL"
        INTEGER interval_value "DEFAULT 8"
        TEXT interval_unit "DEFAULT 'Horas'"
        BOOLEAN is_continuous "NOT NULL"
        INTEGER duration_treatment "NULLABLE"
        TEXT unit_treatment "NULLABLE"
        DATETIME first_dose_time "NOT NULL"
        TEXT notes "NULLABLE"
        TEXT image_path "NULLABLE"
        DATETIME created_at "DEFAULT CURRENT_TIMESTAMP"
        DATETIME updated_at "DEFAULT CURRENT_TIMESTAMP"
    }
    
    DOSE_EVENTS {
        INTEGER id PK "PRIMARY KEY AUTOINCREMENT"
        INTEGER prescription_id FK "REFERENCES prescriptions(id) CASCADE"
        DATETIME scheduled_time "NOT NULL"
        DATETIME taken_time "NULLABLE"
        INTEGER status "DEFAULT 0 CHECK(status IN (0,1,2))"
        DATETIME created_at "DEFAULT CURRENT_TIMESTAMP"
        DATETIME updated_at "DEFAULT CURRENT_TIMESTAMP"
    }
    
    USERS ||--o{ PRESCRIPTIONS : "possui"
    USERS ||--o| USER_SETTINGS : "configura"
    PRESCRIPTIONS ||--o{ DOSE_EVENTS : "gera"

## 4.2 Descrição das entidades

O sistema utiliza **SQLite** como Sistema de Gerenciamento de Banco de Dados (SGBD) para armazenamento local nos dispositivos móveis. O schema foi implementado usando **Drift ORM** versão 2.14.0+ para Flutter.

**Tabela users:** Armazena os perfis de usuário do sistema. Representa as diferentes pessoas que podem ter medicamentos gerenciados no aplicativo (familiares, pacientes). É a tabela central que referencia todas as outras através de chaves estrangeiras.

**Tabela user_settings:** Mantém as configurações personalizadas para cada usuário, incluindo preferências de interface (modo escuro), tipo de medicamento padrão e configurações de lembrete. Relacionamento 1:1 com users.

**Tabela prescriptions:** Armazena os dados principais dos medicamentos cadastrados por usuário. Contém informações sobre nome, tipo, dosagem, estoque, intervalos de administração e duração dos tratamentos. Suporta tanto tratamentos com duração definida quanto uso contínuo.

**Tabela dose_events:** Registra o histórico detalhado de doses administradas para cada medicamento, permitindo rastreamento preciso da adesão ao tratamento. Cada evento representa uma dose específica com timestamps de agendamento e administração real.

## 4.3 Dicionário de dados SQLite 

### 4.3.1 Tabela users

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Identificador único do usuário/perfil |
| name | TEXT | Não | - | Nome da pessoa. NOT NULL. Usado para identificação visual |
| created_at | TEXT | Não | - | Data/hora de criação. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |

**Propósito:** Representa perfis de usuário no sistema, permitindo gerenciamento de medicamentos para múltiplas pessoas.

### 4.3.2 Tabela user_settings

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| user_id | INTEGER | Não | PK/FK | REFERENCES users(id) ON DELETE CASCADE. Chave primária e estrangeira |
| standard_pill_type | TEXT | Sim | - | Tipo padrão de medicamento para novos cadastros. NULLABLE |
| dark_mode | BOOLEAN | Não | - | Modo escuro ativo. 0 = false, 1 = true. DEFAULT 0 |
| refill_reminder | INTEGER | Não | - | Dias antes do fim do estoque para lembrete. DEFAULT 5 |
| created_at | TEXT | Não | - | Data/hora de criação. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |

**Propósito:** Armazena configurações personalizadas por usuário, incluindo preferências de interface e valores padrão.

### 4.3.3 Tabela prescriptions

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Identificador único do medicamento |
| user_id | INTEGER | Não | FK | REFERENCES users(id) ON DELETE CASCADE. Usuário proprietário |
| name | TEXT | Não | - | Nome do medicamento. NOT NULL. Ex: "Paracetamol 500mg" |
| dose_description | TEXT | Não | - | Descrição da dosagem. NOT NULL. Ex: "1 comprimido", "10ml" |
| type | TEXT | Não | - | Tipo do medicamento. NOT NULL. Ex: "comprimido", "xarope" |
| stock | INTEGER | Não | - | Quantidade de doses em estoque. NOT NULL. CHECK (stock >= 0) |
| interval_value | INTEGER | Não | - | Valor numérico do intervalo. DEFAULT 8 |
| interval_unit | TEXT | Não | - | Unidade do intervalo. DEFAULT 'Horas'. Ex: "Horas", "Dias" |
| is_continuous | BOOLEAN | Não | - | Tratamento contínuo. 0 = false, 1 = true. NOT NULL |
| duration_treatment | INTEGER | Sim | - | Duração do tratamento. NULLABLE se is_continuous = true |
| unit_treatment | TEXT | Sim | - | Unidade da duração. Ex: "dias", "semanas". NULLABLE |
| first_dose_time | TEXT | Não | - | Horário da primeira dose. Formato ISO-8601. NOT NULL |
| notes | TEXT | Sim | - | Observações adicionais. NULLABLE |
| image_path | TEXT | Sim | - | Caminho da imagem do medicamento. NULLABLE |
| created_at | TEXT | Não | - | Data/hora de criação. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |

**Propósito:** Tabela central que armazena informações completas dos medicamentos cadastrados por cada usuário.

### 4.3.4 Tabela dose_events

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Identificador único do evento |
| prescription_id | INTEGER | Não | FK | REFERENCES prescriptions(id) ON DELETE CASCADE. Medicamento relacionado |
| scheduled_time | TEXT | Não | - | Horário agendado para dose. Formato ISO-8601. NOT NULL |
| taken_time | TEXT | Sim | - | Horário real da administração. Formato ISO-8601. NULLABLE |
| status | INTEGER | Não | - | Status da dose: 0=pendente, 1=tomada, 2=pulada. DEFAULT 0. CHECK (status IN (0,1,2)) |
| created_at | TEXT | Não | - | Data/hora de criação do evento. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601. DEFAULT CURRENT_TIMESTAMP |

**Propósito:** Registra o histórico detalhado de administração de doses para controle de adesão ao tratamento.

## 4.4 Relacionamentos e Integridade Referencial

### 4.4.1 users ← user_settings (1:1)
- **Tipo:** Relacionamento opcional um-para-um
- **Chave estrangeira:** user_settings.user_id → users.id
- **Ação de exclusão:** CASCADE (excluir usuário remove configurações)
- **Finalidade:** Cada usuário pode ter configurações personalizadas

### 4.4.2 users ← prescriptions (1:N)
- **Tipo:** Relacionamento um-para-muitos
- **Chave estrangeira:** prescriptions.user_id → users.id
- **Ação de exclusão:** CASCADE (excluir usuário remove todos medicamentos)
- **Finalidade:** Usuário pode ter múltiplos medicamentos

### 4.4.3 prescriptions ← dose_events (1:N)
- **Tipo:** Relacionamento um-para-muitos
- **Chave estrangeira:** dose_events.prescription_id → prescriptions.id
- **Ação de exclusão:** CASCADE (excluir medicamento remove histórico de doses)
- **Finalidade:** Cada medicamento pode ter múltiplos eventos de dose

## 4.5 Índices e Performance

### 4.5.1 Índices Implícitos (SQLite)
- PRIMARY KEY em todas as tabelas cria índice único automaticamente
- FOREIGN KEY constraints criam índices automaticamente para performance

### 4.5.2 Índices Recomendados
```sql
-- Índice para consultas frequentes por usuário
CREATE INDEX idx_prescriptions_user_id ON prescriptions(user_id);

-- Índice para consultas de dose por medicamento
CREATE INDEX idx_dose_events_prescription_id ON dose_events(prescription_id);

-- Índice para consultas de doses por data
CREATE INDEX idx_dose_events_scheduled_time ON dose_events(scheduled_time);

-- Índice para consultas de doses pendentes
CREATE INDEX idx_dose_events_status_scheduled ON dose_events(status, scheduled_time);
```

## 4.6 Constraints e Validações

### 4.6.1 Check Constraints
```sql
-- Validação de status em dose_events
CHECK (status IN (0, 1, 2))

-- Validação de estoque não negativo
CHECK (stock >= 0)

-- Validação de modo escuro booleano
CHECK (dark_mode IN (0, 1))

-- Validação de tratamento contínuo booleano  
CHECK (is_continuous IN (0, 1))
```

### 4.6.2 Triggers (Implementados via Drift)
- **updated_at:** Atualizado automaticamente em UPDATE
- **created_at:** Definido automaticamente em INSERT
- **Validação de dados:** Implementada na camada de aplicação via Dart

## 4.7 Schema Version e Migrações

**Versão atual do schema:** 5
**ORM utilizado:** Drift 2.14.0+
**Estratégia de migração:** Drift MigrationStrategy
**Backup:** Dados mantidos durante migrações automáticas
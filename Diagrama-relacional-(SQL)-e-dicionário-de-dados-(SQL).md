## 4 DIAGRAMA RELACIONAL (SQLite) E DICIONÁRIO DE DADOS (SQL)

<img width="346" height="551" alt="WhatsApp Image 2025-09-03 at 16 43 16" src="https://github.com/user-attachments/assets/b66b4ad6-25c8-4684-8e4c-86f3cf9d8629" />

### 4.1 Descrição das Tabelas

O sistema utiliza **SQLite** como Sistema de Gerenciamento de Banco de Dados (SGBD) para armazenamento local nos dispositivos móveis.

**Tabela profiles:** Armazena informações dos perfis de usuário, permitindo organização de medicamentos por pessoa. É a tabela pai no relacionamento com prescriptions. Contém dados básicos como nome e foto para identificação visual.

**Tabela prescriptions:** Armazena os dados principais dos medicamentos cadastrados pelo usuário. É a tabela central do sistema, contendo informações sobre nome, tipo, dosagem, estoque, horários e duração dos tratamentos. Possui chave estrangeira profile_id que referencia a tabela profiles, permitindo associação de medicamentos a pessoas específicas.

**Tabela dose_events:** Registra o histórico de doses administradas, permitindo rastreamento da adesão ao tratamento. Cada evento representa uma dose específica de um medicamento, com timestamps de agendamento e administração real. Relaciona-se com prescriptions através de prescription_id.

**Tabela settings:** Mantém as configurações globais do aplicativo por usuário, incluindo preferências de interface (modo escuro), notificações e valores padrão para novos cadastros. Permite personalização da experiência do usuário.

### 4.2 Dicionário de Dados (SQLite)

#### 4.2.1 Tabela profiles

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| name | TEXT | Não | - | Nome da pessoa do perfil. NOT NULL. Máximo 50 caracteres |
| photo_path | TEXT | Sim | - | Caminho local da foto do perfil. Pode ser NULL |
| created_at | TEXT | Não | - | Data/hora de criação. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS') |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS') |

#### 4.2.2 Tabela prescriptions

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| name | TEXT | Não | - | Nome do medicamento. NOT NULL. Máximo 100 caracteres |
| dose_description | TEXT | Não | - | Descrição da dosagem por dose. NOT NULL. Ex: "500 mg", "1 comprimido" |
| type | TEXT | Não | - | Tipo do medicamento. CHECK (type IN ('comprimido', 'injeção', 'gotas', 'líquido', 'inalação', 'pó', 'outros')) |
| stock | INTEGER | Não | - | Quantidade de doses em estoque. CHECK (stock >= 0) |
| dose_interval | TEXT | Não | - | Intervalo entre doses. NOT NULL. Ex: "8 horas", "12 horas" |
| is_continuous | INTEGER | Não | - | Indica uso contínuo. 0 = false, 1 = true. DEFAULT 0 |
| duration_treatment | INTEGER | Sim | - | Duração do tratamento em dias. CHECK (duration_treatment >= 0 OR duration_treatment IS NULL) |
| unit_treatment | TEXT | Sim | - | Unidade do tratamento. Ex: "dias", "semanas" |
| first_dose_time | TEXT | Sim | - | Horário da primeira dose. Formato 'HH:MM'. Ex: "08:00" |
| notes | TEXT | Sim | - | Observações adicionais sobre o medicamento |
| profile_id | INTEGER | Sim | FK | FOREIGN KEY REFERENCES profiles(id) ON DELETE CASCADE. Associação com perfil |
| created_at | TEXT | Não | - | Data/hora de criação. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS') |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS') |

#### 4.2.3 Tabela dose_events

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| prescription_id | INTEGER | Não | FK | FOREIGN KEY REFERENCES prescriptions(id) ON DELETE CASCADE |
| scheduled_time | TEXT | Não | - | Horário agendado para dose. Formato ISO-8601 |
| taken_time | TEXT | Sim | - | Horário real da administração. Formato ISO-8601 |
| status | TEXT | Não | - | Status da dose. CHECK (status IN ('pendente', 'tomada', 'pulada')) |
| created_at | TEXT | Não | - | Data/hora de criação do evento. Formato ISO-8601 |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601 |

#### 4.2.4 Tabela settings

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| user_name | TEXT | Sim | - | Nome do usuário para personalização |
| standard_pill_type | TEXT | Não | - | Tipo padrão de medicamento para novos cadastros. DEFAULT 'comprimido' |
| dark_mode | INTEGER | Não | - | Modo escuro ativo. 0 = false, 1 = true. DEFAULT 0 |
| notification_reminder | INTEGER | Não | - | Lembretes de medicamento ativos. 0 = false, 1 = true. DEFAULT 1 |
| created_at | TEXT | Não | - | Data/hora de criação. Formato ISO-8601 |
| updated_at | TEXT | Não | - | Data/hora da última atualização. Formato ISO-8601 |

---
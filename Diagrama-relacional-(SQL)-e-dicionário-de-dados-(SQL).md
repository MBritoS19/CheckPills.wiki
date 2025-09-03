## 4 DIAGRAMA RELACIONAL (SQL) E DICIONÁRIO DE DADOS (SQL)

### 4.1 Diagrama relacional

<img width="346" height="551" alt="WhatsApp Image 2025-09-03 at 16 43 16" src="https://github.com/user-attachments/assets/b66b4ad6-25c8-4684-8e4c-86f3cf9d8629" />

### 4.2 Dicionário de dados (SQL)

#### 4.2.1 Tabela prescriptions

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| name | TEXT | Não | - | Nome do medicamento. Não pode ser NULL |
| dose_description | TEXT | Não | - | Descrição da dosagem por dose. Não pode ser NULL. Ex: "500 mg", "1 comprimido" |
| type | TEXT | Não | - | Tipo do medicamento. Restrito aos valores: 'comprimido', 'injeção', 'gotas', 'líquido', 'inalação', 'pó', 'outros'. Usa CHECK para garantir validade |
| stock | INTEGER | Não | - | Quantidade de doses em estoque. Deve ser >= 0 (CHECK) |
| dose_interval | TEXT | Não | - | Intervalo entre doses. Não pode ser NULL. Ex: "8 horas", "12 horas" |
| is_continuous | INTEGER | Não | - | Indica uso contínuo. 0 = false, 1 = true (SQLite não tem BOOLEAN nativo). Valor padrão: 0 |
| duration_treatment | INTEGER | Sim | - | Duração do tratamento em dias. Deve ser >= 0 se não NULL (CHECK). Pode ser NULL |
| unit_treatment | TEXT | Sim | - | Unidade do tratamento. Pode ser NULL. Ex: "dias", "semanas" |
| first_dose_time | TEXT | Sim | - | Horário da primeira dose. Formato 'HH:MM'. Pode ser NULL. Ex: "08:00" |
| notes | TEXT | Sim | - | Observações adicionais. Pode ser NULL |
| created_at | TEXT | Não | - | Data e hora de criação. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS'). Não pode ser NULL |
| updated_at | TEXT | Não | - | Data e hora da última atualização. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS'). Não pode ser NULL |

#### 4.2.2 Tabela settings

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| user_name | TEXT | Sim | - | Nome do usuário. Pode ser NULL |
| standard_pill_type | TEXT | Não | - | Tipo padrão de medicamento. Não pode ser NULL. Valor padrão: 'Comprimido' |
| dark_mode | INTEGER | Não | - | Modo escuro ativo. 0 = false, 1 = true. Valor padrão: 0 |
| notification_reminder | INTEGER | Não | - | Lembretes ativos. 0 = false, 1 = true. Valor padrão: 1 |
| created_at | TEXT | Não | - | Data e hora de criação. Formato ISO-8601. Não pode ser NULL |
| updated_at | TEXT | Não | - | Data e hora da última atualização. Formato ISO-8601. Não pode ser NULL |

#### 4.2.3 Tabela dose_events

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/Observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| prescription_id | INTEGER | Não | FK | FOREIGN KEY REFERENCES prescriptions(id). Não pode ser NULL |
| scheduled_time | TEXT | Não | - | Horário agendado. Formato ISO-8601. Não pode ser NULL |
| taken_time | TEXT | Sim | - | Horário da tomada real. Formato ISO-8601. Pode ser NULL |
| status | TEXT | Não | - | Status da dose. Valores: 'pendente', 'tomada', 'pulada'. Não pode ser NULL. Usa CHECK |
| created_at | TEXT | Não | - | Data e hora de criação. Formato ISO-8601. Não pode ser NULL |
| updated_at | TEXT | Não | - | Data e hora da última atualização. Formato ISO-8601. Não pode ser NULL |
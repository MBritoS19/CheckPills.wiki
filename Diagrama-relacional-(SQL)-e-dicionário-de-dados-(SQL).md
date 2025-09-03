## 4 DIAGRAMA RELACIONAL (SQL) E DICIONÁRIO DE DADOS (SQL)

### 4.1 Diagrama relacional

TEM QUE INSERIR AQUI

### 4.2 Dicionário de dados (SQL)

| Campo (Coluna) | Tipo | Nulável | Chave | Regras/observações |
|----------------|------|---------|-------|-------------------|
| id | INTEGER | Não | PK | PRIMARY KEY AUTOINCREMENT. Chave primária com auto incremento |
| nome | TEXT | Não | - | Nome do medicamento. Não pode ser NULL |
| tipo | TEXT | Não | - | Tipo do medicamento. Restrito aos valores: 'comprimido', 'injeção', 'gotas', 'líquido', 'inalação', 'pó', 'outros'. Usa CHECK para garantir validade |
| dosagem_por_dose | TEXT | Não | - | Descrição da quantidade por dose. Não pode ser NULL. Ex: "500 mg", "1 comprimido" |
| doses_em_estoque | INTEGER | Não | - | Quantidade de doses disponíveis. Deve ser >= 0 (CHECK) |
| primeiro_horario | TEXT | Sim | - | Horário da primeira dose. Formato 'HH:MM'. Pode ser NULL. Ex: "08:00" |
| intervalo_entre_doses | TEXT | Não | - | Intervalo entre as doses. Não pode ser NULL. Ex: "8 horas", "12 horas" |
| duracao_dias | INTEGER | Sim | - | Duração do tratamento em dias. Deve ser >= 0 se não NULL (CHECK). Pode ser NULL |
| uso_constante | INTEGER | Não | - | Indica uso contínuo. 0 = false, 1 = true (SQLite não tem BOOLEAN nativo). Valor padrão: 0 |
| criado_em | TEXT | Não | - | Data e hora de criação. Formato ISO-8601 ('YYYY-MM-DD HH:MM:SS'). Não pode ser NULL. Ex: "2025-09-01 20:56:00" |
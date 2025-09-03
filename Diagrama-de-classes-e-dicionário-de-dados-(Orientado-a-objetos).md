## 3 DIAGRAMA DE CLASSES E DICIONÁRIO DE DADOS (ORIENTADO A OBJETOS)

### 3.1 Diagrama de Classes

<img width="1084" height="1280" alt="WhatsApp Image 2025-09-03 at 15 36 24" src="https://github.com/user-attachments/assets/0659e5e5-78a6-4c19-8bd2-52f67105257f" />

### 3.2 Dicionário de Dados (Orientado a Objetos)

| Atributo | Tipo | Obrigatório | Descrição | Exemplo | Observações |
|----------|------|-------------|-----------|---------|-------------|
| id | int | Sim | Identificador único do registro (chave primária) | 1 | Gerado automaticamente pelo banco de dados (AUTOINCREMENT) |
| nome | String | Sim | Nome comercial ou genérico do medicamento | "Paracetamol" | Campo de texto livre, mas deve ser validado para não ser vazio |
| tipo | String | Sim | Forma farmacêutica do medicamento | "Comprimido" | Deve ser restrito a valores pré-definidos: comprimido, injeção, gotas, líquido, inalação, pó, outros |
| dosagemPorDose | String | Sim | Quantidade administrada por dose | "500 mg", "1 comprimido" | Campo de texto livre para flexibilidade na descrição |
| dosesEmEstoque | int | Sim | Quantidade total de doses disponíveis para uso | 20 | Deve ser um número inteiro maior ou igual a zero |
| primeiroHorario | Time? | Não | Horário previsto para a primeira dose | "08:00" | Formato HH:MM. Pode ser nulo se o usuário não definir um horário |
| intervaloEntreDoses | String | Sim | Tempo entre uma dose e outra | "8 horas", "12 horas" | Representado como texto para exibição, mas deve ser parseado para Duration para cálculos |
| duracaoDias | int? | Não | Número de dias que o tratamento deve durar | 7 | Deve ser nulo se usoConstante for verdadeiro |
| usoConstante | bool | Sim | Indica se o tratamento é de uso contínuo (sem data de término definida) | TRUE | Se verdadeiro, o campo duracaoDias deve ser ignorado |
| criadoEm | DateTime | Sim | Data e hora de criação do registro | 2025-09-01T20:56:00Z | Deve ser gerado automaticamente no momento do cadastro |
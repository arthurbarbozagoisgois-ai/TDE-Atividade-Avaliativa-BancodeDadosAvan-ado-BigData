# Dicionário de Dados — Clínica Médica (`clinica_db`)

MySQL 8.0+ · InnoDB · `utf8mb4` / `utf8mb4_0900_ai_ci` · 14 tabelas.
Legenda: **PK** chave primária · **FK** chave estrangeira · **UQ** único · **NN** NOT NULL · **AI** AUTO_INCREMENT.
Regras de negócio (RN-xx) estão descritas no `README.md` e implementadas em `sql/04_rotinas.sql` e `sql/05_triggers.sql`.

## Mapa de relacionamentos e `ON DELETE`

| Tabela filha | FK | Tabela pai | ON DELETE | Justificativa |
|---|---|---|---|---|
| medico_especialidade | id_medico | medico | CASCADE | O vínculo não existe sem o médico (e a FK de consulta impede apagar médico com histórico). |
| medico_especialidade | id_especialidade | especialidade | RESTRICT | Não se apaga especialidade em uso. |
| paciente | id_convenio | convenio | RESTRICT | Convênio é inativado, nunca apagado; evita quebrar a regra convênio↔carteirinha (RN-02). |
| consulta | id_paciente | paciente | RESTRICT | Histórico clínico/financeiro não se apaga. |
| consulta | (id_medico, id_especialidade) | medico_especialidade | RESTRICT | Garante que o médico só atende em especialidade em que é titulado. |
| consulta | id_sala | sala | RESTRICT | Mantém o histórico de onde ocorreu o atendimento. |
| consulta_procedimento | id_consulta | consulta | CASCADE | Itens pertencem à consulta (apagados no cancelamento). |
| consulta_procedimento | id_procedimento | procedimento | RESTRICT | Preserva o catálogo usado em faturamento. |
| prontuario | id_consulta | consulta | RESTRICT | Documento clínico não se apaga (RN-15). |
| prescricao | id_consulta | consulta | CASCADE | Prescrição é parte da consulta (que, realizada, já é indeletável por trigger). |
| prescricao | id_medicamento | medicamento | RESTRICT | Preserva o catálogo. |
| pagamento | id_consulta | consulta | RESTRICT | Registro financeiro não se apaga. |
| auditoria_consulta | — (sem FK) | — | — | O log deve sobreviver à linha auditada (desnormalização intencional). |

Todas as FKs usam `ON UPDATE RESTRICT` (chaves substitutas nunca mudam).

---

## 1. especialidade
Áreas de atuação médica e o preço de tabela da consulta.

| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_especialidade | INT UNSIGNED | PK, AI | Identificador. |
| nome | VARCHAR(80) | NN, UQ | Nome da especialidade. |
| descricao | VARCHAR(255) | NULL | Texto livre. |
| valor_consulta_base | DECIMAL(10,2) | NN, DEFAULT 0, CHECK ≥ 0 | Preço de tabela; copiado para `consulta.valor_consulta` no agendamento. |
| ativa | TINYINT(1) | NN, DEFAULT 1 | 0 = não aceita novos agendamentos. |

## 2. medico
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_medico | INT UNSIGNED | PK, AI | Identificador. |
| nome | VARCHAR(120) | NN | Nome completo. |
| crm | VARCHAR(10) | NN, CHECK `^[0-9]{4,10}$`, UQ(crm, uf_crm) | Número do CRM (só dígitos). |
| uf_crm | CHAR(2) | NN | UF do conselho; o CRM é único por UF. |
| email | VARCHAR(120) | NN, UQ, CHECK formato | E-mail profissional. |
| telefone | VARCHAR(20) | NULL | Contato. |
| data_admissao | DATE | NN | Entrada na clínica. |
| ativo | TINYINT(1) | NN, DEFAULT 1 | RN-03: não pode ser 0 com consultas AGENDADA/CONFIRMADA. RN-05: inativo não recebe agendamento. |

## 3. medico_especialidade (N:N)
Resolve médico × especialidade. Atributos próprios: RQE, titulação e se é a principal.

| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_medico | INT UNSIGNED | PK, FK→medico | |
| id_especialidade | INT UNSIGNED | PK, FK→especialidade | |
| rqe | VARCHAR(20) | NULL | Registro de Qualificação de Especialista. |
| data_titulacao | DATE | NN | Data do título na especialidade. |
| principal | TINYINT(1) | NN, DEFAULT 0 | 1 = especialidade principal do médico. |

## 4. convenio
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_convenio | INT UNSIGNED | PK, AI | |
| nome | VARCHAR(100) | NN, UQ | |
| cnpj | CHAR(14) | NN, UQ, CHECK `^[0-9]{14}$` | Só dígitos. |
| percentual_cobertura | DECIMAL(5,2) | NN, CHECK 0–100 | % do total pago pelo convênio (RN-11). 100 = paciente não paga. |
| ativo | TINYINT(1) | NN, DEFAULT 1 | Convênio é inativado, não excluído. |

## 5. paciente
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_paciente | INT UNSIGNED | PK, AI | |
| nome | VARCHAR(120) | NN | Normalizado com TRIM (trigger). |
| cpf | CHAR(11) | NN, UQ, CHECK `^[0-9]{11}$` | Só dígitos; dado sensível (a view mascara). |
| data_nascimento | DATE | NN | RN-01: não pode ser futura (trigger; CHECK não aceita `CURDATE()`). |
| sexo | ENUM('F','M','O') | NN | |
| email | VARCHAR(120) | NULL, UQ | Minúsculas (trigger). |
| telefone | VARCHAR(20) | NULL | |
| id_convenio | INT UNSIGNED | NULL, FK→convenio | NULL = particular. |
| numero_carteirinha | VARCHAR(30) | NULL | RN-02: preenchido **se e somente se** houver convênio (CHECK). |
| data_cadastro | DATETIME | NN, DEFAULT CURRENT_TIMESTAMP | |
| ativo | TINYINT(1) | NN, DEFAULT 1 | RN-03 / RN-05. |

## 6. sala
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_sala | INT UNSIGNED | PK, AI | |
| numero | VARCHAR(10) | NN, UQ | Ex.: S01. |
| andar | TINYINT | NN, DEFAULT 1 | |
| descricao | VARCHAR(100) | NULL | |
| ativa | TINYINT(1) | NN, DEFAULT 1 | RN-05. |

## 7. procedimento (catálogo)
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_procedimento | INT UNSIGNED | PK, AI | |
| codigo | VARCHAR(20) | NN, UQ | Ex.: PRC001. |
| nome | VARCHAR(120) | NN | |
| valor_base | DECIMAL(10,2) | NN, CHECK > 0 | Preço de tabela vigente. |
| duracao_min | SMALLINT UNSIGNED | NN, DEFAULT 15, CHECK 1–480 | |
| ativo | TINYINT(1) | NN, DEFAULT 1 | |

## 8. medicamento (catálogo)
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_medicamento | INT UNSIGNED | PK, AI | |
| nome_comercial | VARCHAR(100) | NN, UQ(nome_comercial, apresentacao) | |
| principio_ativo | VARCHAR(100) | NN | |
| apresentacao | VARCHAR(60) | NN | Ex.: Caixa 30 comp. |
| controlado | TINYINT(1) | NN, DEFAULT 0 | RN-14: prescrição exige CID-10 no prontuário. |
| ativo | TINYINT(1) | NN, DEFAULT 1 | RN-14: inativo não é prescrito. |

## 9. consulta
Evento central do sistema.

| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_consulta | BIGINT UNSIGNED | PK, AI | |
| id_paciente | INT UNSIGNED | NN, FK→paciente | |
| id_medico | INT UNSIGNED | NN, FK composta→medico_especialidade | |
| id_especialidade | INT UNSIGNED | NN, FK composta→medico_especialidade | Especialidade pela qual o médico atende. |
| id_sala | INT UNSIGNED | NN, FK→sala | |
| data_hora_inicio | DATETIME | NN | RN-04: novo agendamento não pode estar no passado. |
| data_hora_fim | DATETIME | NN, CHECK fim > início e ≤ início + 8h | RN-06: sem sobreposição (médico/sala/paciente). O limite de 8h permite busca de conflito por intervalo curto. |
| status | ENUM('AGENDADA','CONFIRMADA','REALIZADA','CANCELADA','FALTOU') | NN, DEFAULT 'AGENDADA' | RN-07: REALIZADA, CANCELADA e FALTOU são finais. |
| tipo | ENUM('PRIMEIRA','RETORNO') | NN, DEFAULT 'PRIMEIRA' | RN-08. |
| valor_consulta | DECIMAL(10,2) | NN, CHECK ≥ 0 | **Snapshot** do preço no agendamento; RETORNO em até 30 dias = 0. |
| motivo_cancelamento | VARCHAR(255) | NULL, CHECK obrigatório se CANCELADA | RN-09. |
| observacoes | VARCHAR(500) | NULL | |
| criado_em | DATETIME | NN, DEFAULT CURRENT_TIMESTAMP | |
| atualizado_em | DATETIME | NN, DEFAULT CURRENT_TIMESTAMP ON UPDATE | |

## 10. consulta_procedimento (N:N)
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_consulta | BIGINT UNSIGNED | PK, FK→consulta | |
| id_procedimento | INT UNSIGNED | PK, FK→procedimento | |
| quantidade | SMALLINT UNSIGNED | NN, DEFAULT 1, CHECK 1–100 | |
| valor_unitario | DECIMAL(10,2) | NN, CHECK > 0 | **Snapshot** do `valor_base` (RN-10). Só se inclui com a consulta AGENDADA/CONFIRMADA. |

## 11. prontuario (1:1 com consulta)
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_consulta | BIGINT UNSIGNED | PK, FK→consulta | Uma consulta tem no máximo um prontuário. |
| queixa_principal | VARCHAR(500) | NN | |
| diagnostico | VARCHAR(1000) | NN | |
| cid10 | VARCHAR(8) | NULL, CHECK `^[A-Z][0-9]{2}([.][0-9A-Z]{1,4})?$` | Ex.: G44.2. |
| conduta | TEXT | NULL | |
| registrado_em | DATETIME | NN, DEFAULT CURRENT_TIMESTAMP | RN-15: não pode ser excluído. |

## 12. prescricao (N:N)
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_consulta | BIGINT UNSIGNED | PK, FK→consulta | RN-14: só consulta REALIZADA. |
| id_medicamento | INT UNSIGNED | PK, FK→medicamento | |
| posologia | VARCHAR(255) | NN | |
| duracao_dias | SMALLINT UNSIGNED | NN, CHECK 1–365 | |
| quantidade_caixas | TINYINT UNSIGNED | NN, DEFAULT 1, CHECK 1–10 | |

## 13. pagamento
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_pagamento | BIGINT UNSIGNED | PK, AI | |
| id_consulta | BIGINT UNSIGNED | NN, FK→consulta | RN-12: só consulta REALIZADA; soma de PENDENTE+PAGO ≤ total. |
| forma | ENUM('DINHEIRO','PIX','CARTAO_CREDITO','CARTAO_DEBITO','CONVENIO') | NULL | NULL enquanto a parte do paciente está pendente. |
| valor | DECIMAL(10,2) | NN, CHECK > 0 | Imutável após criado (trigger). |
| status | ENUM('PENDENTE','PAGO','ESTORNADO','CANCELADO') | NN, DEFAULT 'PENDENTE' | RN-13: PENDENTE→PAGO/CANCELADO; PAGO→ESTORNADO. |
| data_pagamento | DATETIME | NULL | CHECK: obrigatória (com `forma`) quando PAGO; preenchida pelo trigger. |
| criado_em | DATETIME | NN, DEFAULT CURRENT_TIMESTAMP | |

Uma consulta pode ter até 2 cobranças: parte do paciente e parte do convênio (somam exatamente o total).

## 14. auditoria_consulta
| Coluna | Tipo | Chave/Restrição | Descrição / regra |
|---|---|---|---|
| id_auditoria | BIGINT UNSIGNED | PK, AI | |
| id_consulta | BIGINT UNSIGNED | NN (sem FK) | Consulta auditada. |
| status_anterior | ENUM (mesmos de consulta) | NULL | NULL na criação. |
| status_novo | ENUM (mesmos de consulta) | NN | |
| usuario_db | VARCHAR(100) | NN | `CURRENT_USER()` de quem mudou (RN-16). |
| data_evento | DATETIME(3) | NN, DEFAULT CURRENT_TIMESTAMP(3) | Milissegundos. |

---

## Índices (além de PK, UNIQUE e dos criados automaticamente para FKs)

| Índice | Tabela | Colunas | Por quê |
|---|---|---|---|
| idx_consulta_status_data | consulta | (status, data_hora_inicio) | Igualdade em status + intervalo de data: faltas, agenda futura. |
| idx_consulta_medico_data | consulta | (id_medico, data_hora_inicio) | Agenda do médico e conflito de horário. |
| idx_consulta_sala_data | consulta | (id_sala, data_hora_inicio) | Conflito de sala. |
| idx_consulta_paciente_status_data | consulta | (id_paciente, status, data_hora_inicio) | Histórico do paciente; cobertura para NOT EXISTS. |
| idx_pagamento_status_consulta | pagamento | (status, id_consulta) | Localiza cobranças PENDENTES e liga à consulta. |
| idx_paciente_nome | paciente | (nome) | Busca por prefixo (`LIKE 'Ana%'`). |
| idx_prontuario_cid10 | prontuario | (cid10) | Agrupamento/filtro por diagnóstico. |
| idx_auditoria_consulta_data | auditoria_consulta | (id_consulta, data_evento) | Linha do tempo de uma consulta. |
| idx_medicamento_principio | medicamento | (principio_ativo) | Busca por princípio ativo. |

## Objetos programáveis

- **Views:** `vw_consulta_detalhe`, `vw_agenda_futura`, `vw_faturamento_mensal`, `vw_paciente_resumo`, `vw_pendencias_financeiras`.
- **Funções:** `fn_idade`, `fn_faixa_etaria`, `fn_total_consulta`, `fn_valor_paciente`, `fn_valor_convenio`.
- **Procedures:** `sp_agendar_consulta`, `sp_confirmar_consulta`, `sp_cancelar_consulta`, `sp_adicionar_procedimento`, `sp_registrar_atendimento`, `sp_baixar_pagamento`, `sp_prescrever_medicamento`, `sp_historico_paciente`, `sp_faturamento_periodo`, `sp_validar_conflito_agenda` (interna).
- **Triggers:** `trg_paciente_bi/bu`, `trg_medico_bu`, `trg_consulta_bi/bu/ai/au/bd`, `trg_cp_bi`, `trg_prontuario_bd`, `trg_prescricao_bi`, `trg_pagamento_bi/bu`.

# Documento de Requisitos — FlyHigh

## 1. Introdução

A plataforma **FlyHigh** tem como objetivo facilitar a busca, comparação e reserva de passagens aéreas entre diferentes agências de viagem.

Esse sistema resolve o problema dos viajantes precisarem acessar vários sites para comparar preços e opções de voos. O **FlyHigh** centraliza essas informações e oferece uma experiência simples, rápida e segura.

### 1.1 Subsistemas e Usuários

| Subsistema | Descrição | Usuários |
|------------|----------|---------|
| SUB1 - Plataforma do Viajante | Busca, comparação e compra de voos | Viajantes |
| SUB2 - Gestão da Agência | Gerenciamento de voos e reservas | Administrador da Agência |

---

## 2. Requisitos Funcionais



### SUB1 — Viajante

| ID | História | Critérios de Aceitação | Dependências | Fonte | Estimativa |
|----|---------|----------------------|-------------|-------|-----------|
| US-SUB1-001 | Como viajante, quero pesquisar voos para encontrar opções | Inserir origem/destino/data e retornar resultados | Nenhuma | Viajante | 5 |
| US-SUB1-002 | Como viajante, quero filtrar voos para refinar busca | Filtrar por preço, horário e escalas | US-SUB1-001 | Viajante | 3 |
| US-SUB1-003 | Como viajante, quero comparar voos para escolher melhor opção | Exibir comparação | US-SUB1-001 | Viajante | 5 |
| US-SUB1-004 | Como viajante, quero ver detalhes do voo | Mostrar duração e bagagem | Nenhuma | Viajante | 3 |
| US-SUB1-005 | Como viajante, quero selecionar voo para compra | Botão funcional | Nenhuma | Viajante | 2 |
| US-SUB1-006 | Como viajante, quero informar dados dos passageiros | Validação de dados | US-SUB1-005 | Viajante | 5 |
| US-SUB1-007 | Como viajante, quero adicionar serviços extras | Seleção de extras | US-SUB1-005 | Viajante | 3 |
| US-SUB1-008 | Como viajante, quero pagar online | Integração pagamento | US-SUB1-006 | Viajante | 8 |
| US-SUB1-009 | Como viajante, quero receber confirmação | Envio de e-mail | US-SUB1-008 | Viajante | 3 |
| US-SUB1-010 | Como viajante, quero cancelar reserva | Aplicar regras | US-SUB1-009 | Viajante | 5 |

---

### SUB2 — Agência

| ID | História | Critérios de Aceitação | Dependências | Fonte | Estimativa |
|----|---------|----------------------|-------------|-------|-----------|
| US-SUB2-001 | Como admin, quero cadastrar agência | Cadastro válido | Nenhuma | Agência | 3 |
| US-SUB2-002 | Como admin, quero cadastrar voos | Inserção correta | US-SUB2-001 | Agência | 5 |
| US-SUB2-003 | Como admin, quero definir preços | Campo de preço funcional | US-SUB2-002 | Agência | 3 |
| US-SUB2-004 | Como admin, quero configurar taxas | Taxa aplicada | US-SUB2-001 | Agência | 2 |
| US-SUB2-005 | Como admin, quero visualizar vendas | Exibir relatórios | Nenhuma | Agência | 5 |
| US-SUB2-006 | Como admin, quero gerenciar reservas | Listagem e ações | Nenhuma | Agência | 5 |
| US-SUB2-007 | Como admin, quero cancelar reservas | Cancelamento válido | US-SUB2-006 | Agência | 3 |
| US-SUB2-008 | Como admin, quero atualizar voos | Atualização refletida | US-SUB2-002 | Agência | 3 |
| US-SUB2-009 | Como admin, quero acesso restrito | Apenas dados próprios | Login | Agência | 5 |
| US-SUB2-010 | Como admin, quero ver relatórios | Dados exibidos | Nenhuma | Agência | 5 |

---

### 2.2 Estimativa de Tamanho

Foi utilizada a metodologia **Story Points (Fibonacci)**.

**Justificativa:**
- Adequada para projetos ágeis, porque é mais simples
- Considera complexidade e esforço
- Facilita planejamento em Scrum

---

### 2.3 Priorização MoSCoW

| ID | Subsistema | Prioridade | Justificativa |
|----|-----------|-----------|--------------|
| US-SUB1-001 | Viajante | M | Base do sistema |
| US-SUB1-002 | Viajante | M | Essencial |
| US-SUB1-003 | Viajante | M | Diferencial |
| US-SUB1-004 | Viajante | S | Apoio à decisão |
| US-SUB1-005 | Viajante | M | Fluxo principal |
| US-SUB1-006 | Viajante | M | Obrigatório |
| US-SUB1-007 | Viajante | C | Extra |
| US-SUB1-008 | Viajante | M | Compra |
| US-SUB1-009 | Viajante | S | Confirmação |
| US-SUB1-010 | Viajante | S | Suporte |
| US-SUB2-001 | Agência | M | Entrada |
| US-SUB2-002 | Agência | M | Operação |
| US-SUB2-003 | Agência | M | Receita |
| US-SUB2-004 | Agência | S | Complemento |
| US-SUB2-005 | Agência | S | Gestão |
| US-SUB2-006 | Agência | M | Operação |
| US-SUB2-007 | Agência | S | Atendimento |
| US-SUB2-008 | Agência | M | Consistência |
| US-SUB2-009 | Agência | M | Segurança |
| US-SUB2-010 | Agência | C | Estratégico |

---

## 3. Requisitos Não Funcionais

### NF-SUB1-001 — Tempo de Resposta

| Campo | Descrição |
|------|----------|
| ID | NF-SUB1-001 |
| Título | Tempo de Resposta |
| Descrição | Responder em até 2 segundos |
| Entrada | Busca de voos |
| Processamento | Consulta no sistema |
| Saída | Lista de voos |
| Restrições | Alta carga |
| Critérios | ≤ 2 segundos |

---

### NF-SUB1-002 — Segurança

| Campo | Descrição |
|------|----------|
| ID | NF-SUB1-002 |
| Título | Segurança de Dados |
| Descrição | Proteção de dados dos usuários |
| Entrada | Cadastro/login |
| Processamento | Criptografia |
| Saída | Dados protegidos |
| Restrições | LGPD |
| Critérios | Dados seguros |

---

### NF-SUB2-001 — Controle de Acesso

| Campo | Descrição |
|------|----------|
| ID | NF-SUB2-001 |
| Título | Controle de Acesso |
| Descrição | Acesso restrito por agência |
| Entrada | Login |
| Processamento | Validação |
| Saída | Acesso controlado |
| Critérios | Isolamento garantido |

---

### NF-GERAL-001 — Disponibilidade

| Campo | Descrição |
|------|----------|
| ID | NF-GERAL-001 |
| Título | Disponibilidade |
| Descrição | Sistema disponível 99,9% |
| Critérios | Monitoramento contínuo |

---

### NF-GERAL-002 — Escalabilidade

| Campo | Descrição |
|------|----------|
| ID | NF-GERAL-002 |
| Título | Escalabilidade |
| Descrição | Suportar até 10.000 usuários/mês |
| Critérios | Sem degradação |

---

### NF-GERAL-003 — Usabilidade

| Campo | Descrição |
|------|----------|
| ID | NF-GERAL-003 |
| Título | Usabilidade |
| Descrição | Interface simples |
| Critérios | Uso sem treinamento |

---

### NF-GERAL-004 — Manutenibilidade

| Campo | Descrição |
|------|----------|
| ID | NF-GERAL-004 |
| Título | Manutenibilidade |
| Descrição | Código modular |
| Critérios | Documentação atualizada |

---

## 3.2 Diferenciação por Usuário

| Usuário  | Requisito        |
| -------- | ---------------- |
| Viajante | Alta usabilidade |
| Agência  | Alta segurança   |
#### Viajante  
Para o viajante, o mais importante é:  
- Sistema rápido (buscar voos sem demora)  
- Fácil de usar (interface simples)  
- Disponível sempre (acesso a qualquer hora)  
- Seguro (proteger dados pessoais e pagamento)  
  
#### Administrador da Agência  
Para o administrador, o mais importante é:  
- Segurança mais forte (acesso apenas à sua própria agência)  
- Controle das informações (voos, preços e reservas corretos)  
- Organização (gerenciar reservas e dados com confiança)
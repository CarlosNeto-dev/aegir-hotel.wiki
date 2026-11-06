# Requisitos Funcionais

[Início](../00-main/Home) · [English](../../en/homeworks/01-requirements/EN-01-Functional-Requirements)

## Contexto

O dono do Aegir Hotel percebeu que sua equipe de atendimento estava sobrecarregada com um grande volume de solicitações de reservas. Ele pediu uma plataforma web de reservas que permita aos hóspedes consultar acomodações, reservar e pagar de forma autônoma, e que dê ao recepcionista ferramentas para gerenciar as reservas e o fluxo de hóspedes.

## Resumo

| ID | Nome | Prioridade | Caso de uso |
|---|---|---|---|
| RF-001 | Catálogo de Acomodações | Importante | C-004 |
| RF-002 | Reserva de Acomodação | Importante | C-005 |
| RF-003 | Pagamento via PIX | Importante | C-006 |
| RF-004 | Consulta de Reservas | Importante | C-008 |
| RF-005 | Cadastro de Cliente | Importante | C-001 |
| RF-006 | Autenticação | Importante | C-002 |
| RF-007 | Recuperação de Senha | Desejável | C-003 |
| RF-008 | Confirmação de Reserva | Desejável | C-007 |
| RF-009 | Cancelamento de Reserva | Desejável | C-009 |
| RF-010 | Consulta de Reservas pelo Recepcionista | Desejável | C-010 |
| RF-011 | Confirmação de Reserva pelo Recepcionista | Desejável | C-011 |
| RF-012 | Cancelamento de Reserva pelo Recepcionista | Desejável | C-012 |
| RF-013 | Check-in | Desejável | C-013 |
| RF-014 | Check-out | Desejável | C-014 |
| RF-015 | Consulta de Acomodações via Agente IA | Essencial | C-015 |
| RF-016 | Consulta de Políticas via Agente IA | Essencial | C-016 |
| RF-017 | Guia Turístico via Agente IA | Essencial | C-017 |
| RF-018 | Citação de Fontes | Essencial | — |
| RF-019 | Escalonamento Humano | Essencial | C-018 |

## Legenda de prioridade

Do mais alto para o mais baixo:

| Nível | Significado |
|---|---|
| Importante | Fundamental. Sem ele o sistema não pode ir para produção, e não aceita solução provisória |
| Desejável | Faz parte do escopo, mas não impede a entrada em produção. Pode ser feito depois ou contornado por um tempo |
| Essencial | A menor prioridade. O sistema cumpre seu objetivo sem ele, e ele fica para o futuro, se for possível |

## Detalhamento

### RF-001: Catálogo de Acomodações

O sistema deve exibir um catálogo de acomodações com descrição, fotos, capacidade e preço por diária.

**Prioridade:** Importante · **Caso de uso:** C-004

### RF-002: Reserva de Acomodação

O cliente deve poder reservar acomodações selecionando datas de check-in e check-out, com cálculo automático do valor da estadia, mediante disponibilidade.

**Prioridade:** Importante · **Caso de uso:** C-005

### RF-003: Pagamento via PIX

O cliente deve poder efetuar o pagamento da reserva via PIX.

**Prioridade:** Importante · **Caso de uso:** C-006

### RF-004: Consulta de Reservas

O cliente deve poder consultar suas reservas.

**Prioridade:** Importante · **Caso de uso:** C-008

### RF-005: Cadastro de Cliente

O cliente deve poder se registrar no sistema.

**Prioridade:** Importante · **Caso de uso:** C-001

### RF-006: Autenticação

O cliente deve poder se autenticar no sistema.

**Prioridade:** Importante · **Caso de uso:** C-002

### RF-007: Recuperação de Senha

Qualquer usuário, seja qual for o perfil, deve poder recuperar sua senha via e-mail.

**Prioridade:** Desejável · **Caso de uso:** C-003

### RF-008: Confirmação de Reserva

O sistema deve enviar confirmação de reserva por e-mail ao cliente.

**Prioridade:** Desejável · **Caso de uso:** C-007

### RF-009: Cancelamento de Reserva

O cliente deve poder cancelar suas reservas.

**Prioridade:** Desejável · **Caso de uso:** C-009

### RF-010: Consulta de Reservas pelo Recepcionista

O recepcionista deve poder visualizar as reservas dos hóspedes.

**Prioridade:** Desejável · **Caso de uso:** C-010

### RF-011: Confirmação de Reserva pelo Recepcionista

O recepcionista deve poder confirmar reservas dos hóspedes.

**Prioridade:** Desejável · **Caso de uso:** C-011

### RF-012: Cancelamento de Reserva pelo Recepcionista

O recepcionista deve poder cancelar reservas dos hóspedes.

**Prioridade:** Desejável · **Caso de uso:** C-012

### RF-013: Check-in

O recepcionista deve poder realizar o check-in dos hóspedes.

**Prioridade:** Desejável · **Caso de uso:** C-013

### RF-014: Check-out

O recepcionista deve poder realizar o check-out dos hóspedes.

**Prioridade:** Desejável · **Caso de uso:** C-014

### RF-015: Consulta de Acomodações via Agente IA

O agente de IA deve poder informar o cliente sobre as acomodações e amenidades do hotel.

**Prioridade:** Essencial · **Caso de uso:** C-015

### RF-016: Consulta de Políticas via Agente IA

O agente de IA deve poder informar o cliente sobre as políticas do hotel.

**Prioridade:** Essencial · **Caso de uso:** C-016

### RF-017: Guia Turístico via Agente IA

O agente de IA deve ser capaz de compartilhar com o cliente informações sobre atrações turísticas e serviços essenciais próximos ao hotel.

**Prioridade:** Essencial · **Caso de uso:** C-017

### RF-018: Citação de Fontes

O agente de IA deve fornecer referências para as fontes utilizadas em suas respostas.

**Prioridade:** Essencial · **Caso de uso:** —

### RF-019: Escalonamento Humano

O agente de IA deve poder escalar o atendimento para um atendente humano.

**Prioridade:** Essencial · **Caso de uso:** C-018
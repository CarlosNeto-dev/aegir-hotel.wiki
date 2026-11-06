# Diagrama de Casos de Uso

[Início](../00-main/Home) · [English](../../en/homeworks/02-diagrams/EN-03-Use-Case-Diagram)

> **Situação:** o diagrama está em revisão. Os atores e os casos de uso abaixo já estão definidos.

## Para que serve

O diagrama de casos de uso mostra **quem usa o sistema** (os atores) e **o que cada um consegue fazer** (os casos de uso). Ele não mostra como cada coisa funciona por dentro, só quem faz o quê.

## Como ler

| Elemento | Significado |
|---|---|
| Boneco | Ator: uma pessoa ou um sistema externo que usa a plataforma |
| Elipse | Caso de uso: uma ação completa que o ator consegue fazer |
| Retângulo | O limite do sistema: o que está dentro é a plataforma |
| `include` | Um caso de uso sempre executa o outro junto |
| `extend` | Um caso de uso pode acrescentar algo ao outro, só em certas situações |

## Diagrama

_O diagrama será adicionado aqui._

## Atores

| Ator | Descrição |
|---|---|
| Cliente | Hóspede que utiliza a plataforma para consultar acomodações, realizar reservas e efetuar pagamentos. |
| Recepcionista | Funcionário do hotel responsável por gerenciar reservas e o fluxo de hóspedes (check-in e check-out). |
| Sistema de Pagamento | Sistema externo que processa pagamentos via PIX. |
| Serviço de E-mail | Sistema externo responsável pelo envio de e-mails de confirmação de reserva e recuperação de senha. |
| Agente IA (Concierge) | Sistema de IA que atende o cliente via chat. |

## Casos de uso

| ID | Nome | Atores | Requisito |
|---|---|---|---|
| C-001 | Cadastrar-se no Sistema | Cliente | RF-005 |
| C-002 | Autenticar-se no Sistema | Cliente | RF-006 |
| C-003 | Recuperar Senha | Cliente, Recepcionista, Serviço de E-mail | RF-007 |
| C-004 | Consultar Catálogo de Acomodações | Cliente | RF-001 |
| C-005 | Reservar Acomodação | Cliente | RF-002 |
| C-006 | Realizar Pagamento | Cliente, Sistema de Pagamento | RF-003 |
| C-007 | Receber Confirmação de Reserva | Cliente, Serviço de E-mail | RF-008 |
| C-008 | Consultar Reservas | Cliente | RF-004 |
| C-009 | Cancelar Reserva | Cliente | RF-009 |
| C-010 | Consultar Reservas dos Hóspedes | Recepcionista | RF-010 |
| C-011 | Confirmar Reserva | Recepcionista | RF-011 |
| C-012 | Cancelar Reserva de Hóspede | Recepcionista | RF-012 |
| C-013 | Realizar Check-in | Recepcionista | RF-013 |
| C-014 | Realizar Check-out | Recepcionista | RF-014 |
| C-015 | Consultar Acomodações via Agente IA | Cliente, Agente IA | RF-015 |
| C-016 | Consultar Políticas do Hotel via Agente IA | Cliente, Agente IA | RF-016 |
| C-017 | Consultar Atrações Turísticas via Agente IA | Cliente, Agente IA | RF-017 |
| C-018 | Escalar Atendimento para Humano | Agente IA, Recepcionista | RF-019 |

## Detalhamento

### C-001: Cadastrar-se no Sistema

O cliente se registra na plataforma.

**Atores:** Cliente · **Requisito:** RF-005

### C-002: Autenticar-se no Sistema

O cliente faz login na plataforma.

**Atores:** Cliente · **Requisito:** RF-006

### C-003: Recuperar Senha

O usuário, seja qual for o perfil, solicita a recuperação de senha, e o sistema envia um e-mail com instruções para redefinição.

**Atores:** Cliente, Recepcionista, Serviço de E-mail · **Requisito:** RF-007

### C-004: Consultar Catálogo de Acomodações

O cliente navega pelo catálogo de acomodações, visualizando descrições, fotos, capacidade e preços.

**Atores:** Cliente · **Requisito:** RF-001

### C-005: Reservar Acomodação

O cliente seleciona uma acomodação, define as datas de check-in e check-out, e confirma a reserva mediante disponibilidade e cálculo automático do valor.

**Atores:** Cliente · **Requisito:** RF-002

### C-006: Realizar Pagamento

O cliente efetua o pagamento da reserva via PIX.

**Atores:** Cliente, Sistema de Pagamento · **Requisito:** RF-003

### C-007: Receber Confirmação de Reserva

Após a conclusão da reserva, o sistema envia um e-mail de confirmação ao cliente.

**Atores:** Cliente, Serviço de E-mail · **Requisito:** RF-008

### C-008: Consultar Reservas

O cliente consulta suas reservas e seus respectivos status.

**Atores:** Cliente · **Requisito:** RF-004

### C-009: Cancelar Reserva

O cliente cancela uma reserva existente.

**Atores:** Cliente · **Requisito:** RF-009

### C-010: Consultar Reservas dos Hóspedes

O recepcionista visualiza as reservas registradas na plataforma.

**Atores:** Recepcionista · **Requisito:** RF-010

### C-011: Confirmar Reserva

O recepcionista confirma uma reserva pendente.

**Atores:** Recepcionista · **Requisito:** RF-011

### C-012: Cancelar Reserva de Hóspede

O recepcionista cancela a reserva de um hóspede.

**Atores:** Recepcionista · **Requisito:** RF-012

### C-013: Realizar Check-in

O recepcionista registra a entrada do hóspede no hotel.

**Atores:** Recepcionista · **Requisito:** RF-013

### C-014: Realizar Check-out

O recepcionista registra a saída do hóspede do hotel.

**Atores:** Recepcionista · **Requisito:** RF-014

### C-015: Consultar Acomodações via Agente IA

O cliente consulta informações sobre acomodações e amenidades do hotel através do agente de IA.

**Atores:** Cliente, Agente IA · **Requisito:** RF-015

### C-016: Consultar Políticas do Hotel via Agente IA

O cliente consulta as políticas do hotel através do agente de IA.

**Atores:** Cliente, Agente IA · **Requisito:** RF-016

### C-017: Consultar Atrações Turísticas via Agente IA

O cliente solicita informações sobre atrações turísticas e serviços próximos ao hotel através do agente de IA.

**Atores:** Cliente, Agente IA · **Requisito:** RF-017

### C-018: Escalar Atendimento para Humano

O agente de IA transfere o atendimento para o recepcionista.

**Atores:** Agente IA, Recepcionista · **Requisito:** RF-019
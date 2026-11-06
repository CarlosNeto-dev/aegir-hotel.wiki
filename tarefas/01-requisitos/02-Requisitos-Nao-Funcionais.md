# Requisitos Não Funcionais

[Início](../00-main/Home) · [English](../../en/homeworks/01-requirements/EN-02-Non-Functional-Requirements)

Os requisitos não funcionais descrevem **como** o sistema deve se comportar: desempenho, segurança, disponibilidade e conformidade.

## Resumo

| ID | Nome | Tipo | Prioridade |
|---|---|---|---|
| RNF-001 | Tempo de Resposta do Agente | Desempenho | A definir |
| RNF-002 | Dados Reais | Confiabilidade | A definir |
| RNF-003 | Privacidade de Dados | Segurança | A definir |
| RNF-004 | Alta Disponibilidade | Disponibilidade | A definir |
| RNF-005 | Fallback de Provedor | Confiabilidade | A definir |
| RNF-006 | Escalabilidade | Desempenho | A definir |
| RNF-007 | Auditoria e Telemetria | Observabilidade | A definir |
| RNF-008 | Mobile First | Usabilidade | A definir |
| RNF-009 | Conformidade LGPD | Conformidade | A definir |
| RNF-010 | Expiração de Sessão do Chat | Segurança | A definir |

## Detalhamento

### RNF-001: Tempo de Resposta do Agente

**Tipo:** Desempenho

O agente de IA deve responder ao cliente em no máximo 5 segundos.

### RNF-002: Dados Reais

**Tipo:** Confiabilidade

O sistema deve utilizar dados reais para basear suas informações.

### RNF-003: Privacidade de Dados

**Tipo:** Segurança

O sistema deve restringir o acesso a dados pessoais conforme o princípio do menor privilégio.

### RNF-004: Alta Disponibilidade

**Tipo:** Disponibilidade

O sistema deve estar disponível 99,9% do tempo em um período de 365 dias.

### RNF-005: Fallback de Provedor

**Tipo:** Confiabilidade

O sistema deve ter um mecanismo de fallback caso o provedor de IA fique indisponível.

### RNF-006: Escalabilidade

**Tipo:** Desempenho

O sistema deve suportar 10.000 usuários simultâneos.

### RNF-007: Auditoria e Telemetria

**Tipo:** Observabilidade

O sistema deve registrar logs para auditoria e telemetria.

### RNF-008: Mobile First

**Tipo:** Usabilidade

A interface deve ser mobile first.

### RNF-009: Conformidade LGPD

**Tipo:** Conformidade

O sistema deve estar em conformidade com a LGPD.

### RNF-010: Expiração de Sessão do Chat

**Tipo:** Segurança

As sessões do chat com o agente de IA devem expirar após 30 minutos de inatividade.
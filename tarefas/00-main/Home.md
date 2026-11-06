# Aegir Hotel

O **Aegir** é um hotel fictício de luxo, de frente para o mar, no litoral da Bahia, em forma de U aberto para o mar. O site conta a história do hotel seção por seção, e cada foto abre o lugar em 3D.

O projeto é um trabalho de equipe da disciplina de Análise e Projeto de Sistemas da **UNIESP**. A plataforma permite que o hóspede consulte acomodações, faça reservas e pague por PIX sozinho, e dá ao recepcionista ferramentas para gerenciar reservas, check-in e check-out. Um agente de IA atende o cliente pelo chat, cita as fontes que usou e pode transferir o atendimento para um recepcionista.

[English version](../../en/homeworks/00-main/EN-Home)

## O hotel

- Edifício de 8 andares, com alas em degraus que descem até a praia.
- Pátio de 54 × 32 m com piscina de borda infinita.
- Suítes com vista para o mar, as dunas e o terraço.
- Spa com jardim, restaurante na praia, lobby e mirante com pérgola.
- 14 cenas em 3D: quartos, planta do térreo, maquete em escala 1:100 e fachada.

## Tecnologias

| Camada         | Tecnologias                                                                         |
| -------------- | ----------------------------------------------------------------------------------- |
| Front-end      | Next.js, React, TypeScript, Sass (SCSS Modules), GSAP, React Three Fiber e Three.js |
| Modelagem 3D   | Blender                                                                             |
| Back-end       | Python 3.15, FastAPI e Pydantic                                                     |
| Banco de dados | PostgreSQL 18, SQLAlchemy 2, Psycopg 3 e Alembic                                    |
| Autenticação   | JWT em cookies HttpOnly                                                             |
| Qualidade      | Vitest no front-end; pytest, Testcontainers, Ruff e basedpyright no back-end        |
| Infraestrutura | Docker, Docker Compose, GitHub Actions e GitHub Projects                            |

## Estado do projeto

| Área                                           | Situação           |
| ---------------------------------------------- | ------------------ |
| Requisitos                                     | Concluído          |
| Casos de uso (atores e descrições)             | Concluído          |
| Diagramas (casos de uso, classes e atividades) | Em revisão         |
| Modelo conceitual                              | Em elaboração      |
| Modelo lógico                                  | Em elaboração      |
| Front-end e 3D                                 | Em desenvolvimento |
| Back-end                                       | Em desenvolvimento |

## Por onde começar

1. [Requisitos Funcionais](../01-requisitos/01-Requisitos-Funcionais): o que o sistema faz.
2. [Requisitos Não Funcionais](../01-requisitos/02-Requisitos-Nao-Funcionais): como ele deve se comportar (desempenho, segurança, disponibilidade, LGPD).
3. Diagramas: [casos de uso](../02-diagramas/03-Diagrama-de-Casos-de-Uso), [classes](../02-diagramas/04-Diagrama-de-Classes) e [atividades](../02-diagramas/05-Diagrama-de-Atividades).
4. [Modelo conceitual](../03-modelagem/06-Modelo-Conceitual) e [modelo lógico](../03-modelagem/07-Modelo-Logico).

## Como ler os requisitos

Cada requisito tem um ID fixo:

- **RF-001**: requisito funcional.
- **RNF-001**: requisito não funcional.
- **C-001**: caso de uso, que aponta para os requisitos que atende.

A prioridade usa três níveis, **do mais alto para o mais baixo**:

| Nível      | Significado                                                                                                 |
| ---------- | ----------------------------------------------------------------------------------------------------------- |
| Importante | Fundamental. Sem ele o sistema não pode ir para produção, e não aceita solução provisória                   |
| Desejável  | Faz parte do escopo, mas não impede a entrada em produção. Pode ser feito depois ou contornado por um tempo |
| Essencial  | A menor prioridade. O sistema cumpre seu objetivo sem ele, e ele fica para o futuro, se for possível        |

## Como a documentação se conecta ao trabalho

Cada requisito vira uma issue com o mesmo ID no título, e o quadro do GitHub Projects mostra o andamento (Triage, Todo, In progress, In review e Done). Quando o Pull Request que resolve a issue é mergeado, o cartão vai para Done sozinho. Assim dá para ir de um requisito até a tarefa que o implementa, e de volta.

O fluxo completo de branches, issues, pull requests e releases está no [guia de contribuição](https://github.com/CarlosNeto-dev/aegir-hotel/blob/HEAD/.github/CONTRIBUTING.pt-BR.md).

## Equipe

| Pessoa             | Papel                            |
| ------------------ | -------------------------------- |
| Carlos Neto        | Líder do projeto, front-end e 3D |
| João Pedro Brunet  | Back-end                         |
| Vinícius Gonçalves | Back-end                         |
| Ian Fontanive      | Back-end                         |
| Jacques Nethow     | Back-end                         |

## Links

- [Repositório do Aegir Hotel](https://github.com/CarlosNeto-dev/aegir-hotel)
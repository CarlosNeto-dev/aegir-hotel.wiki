# Diagrama de Classes

[Início](../00-main/Home) · [English](../../en/homeworks/02-diagrams/EN-04-Class-Diagram)

> **Situação:** em revisão.

## Para que serve

O diagrama de classes mostra **as coisas que o sistema conhece** (as classes), **o que cada uma guarda** (atributos), **o que cada uma faz** (métodos) e **como elas se ligam**. É a ponte entre os requisitos e o código.

## Como ler

| Elemento | Significado |
|---|---|
| Caixa | Uma classe, com o nome em cima, os atributos no meio e os métodos embaixo |
| `-` antes do nome | Atributo ou método privado: só a própria classe usa |
| `+` antes do nome | Atributo ou método público: outras classes podem usar |
| Seta com triângulo vazio | Herança: a classe de baixo é um tipo da classe de cima |
| Linha simples | Associação: as duas classes se conhecem |
| Linha com losango cheio | Composição: a parte não existe sem o todo |
| `1`, `0..1`, `0..*` | Multiplicidade: quantos de um lado se ligam a quantos do outro |

## Diagrama

_O diagrama será adicionado aqui._

## Requisitos relacionados

Todas as classes devem poder ser rastreadas até pelo menos um requisito da página de [Requisitos Funcionais](../01-requisitos/01-Requisitos-Funcionais).
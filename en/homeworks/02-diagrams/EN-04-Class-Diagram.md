# Class Diagram

[Home](../00-main/EN-Home) · [Português](../../../tarefas/02-diagramas/04-Diagrama-de-Classes)

> **Status:** under review.

## Purpose

The class diagram shows **the things the system knows about** (classes), **what each one stores** (attributes), **what each one does** (methods) and **how they connect**. It bridges the requirements and the code.

## How to read it

| Element | Meaning |
|---|---|
| Box | A class, with the name on top, attributes in the middle and methods at the bottom |
| `-` before a name | Private attribute or method: only the class itself uses it |
| `+` before a name | Public attribute or method: other classes can use it |
| Arrow with a hollow triangle | Inheritance: the lower class is a subtype of the upper class |
| Plain line | Association: the two classes know each other |
| Line with a filled diamond | Composition: the part does not exist without the whole |
| `1`, `0..1`, `0..*` | Multiplicity: how many on one side link to how many on the other |

## Diagram

_The diagram will be added here._

## Related requirements

Every class should be traceable to at least one requirement on the [Functional Requirements](../01-requirements/EN-01-Functional-Requirements) page.
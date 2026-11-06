# Logical Model

[Home](../00-main/EN-Home) · [Português](../../../tarefas/03-modelagem/07-Modelo-Logico)

> **Status:** in progress.

## Purpose

The logical model answers the question **"how does this become tables?"**. It starts from the [conceptual model](EN-06-Conceptual-Model) and adds the details the database needs: attributes, data types and keys.

The project's database is **PostgreSQL**.

## How to read it

| Element | Meaning |
|---|---|
| Box | A table |
| `PK` | Primary key: identifies each row in the table, with no repeats |
| `FK` | Foreign key: points to the primary key of another table |
| `UK` | Unique value: cannot repeat in the table |
| `\|\|--o{` | One to many: one record on one side, zero or more on the other |

## Model

_The model will be added here._

## Tables

| Table | Description |
|---|---|
| _to be defined_ | |
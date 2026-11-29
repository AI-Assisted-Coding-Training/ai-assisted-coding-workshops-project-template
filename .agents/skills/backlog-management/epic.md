# Epic Template

```md
---
type: epic
project: <project name>
title: <title>
issue:
url:
---
*As the* <project name> <persona>
*I want* <goal>
*So that* <outcome>

## Background
...

## Materials
...

## Scope
...

## Out of Scope
...

## Dependencies
...
```

`issue` and `url` stay empty until [push.md](push.md) fills them.

## Sections

### Introduction — required

- **Persona**: who interacts with the system, e.g. Product Owner, Developer, API Consumer, Security Engineer
- **Goal**: what the epic gives the persona
- **Outcome**: why it matters to them

### Background — required

What the epic is about, what we are trying to do and why: a paragraph of 3–4 sentences, optionally followed by bullet points.

### Materials — optional

Links to internal documents or external references, each as a short summary followed by the URL, e.g. `FHIR Questionnaire resource definition: <https://hl7.org/fhir/R4/questionnaire.html>`.

### Scope — required

Bullet points of what is in scope and required to deliver the epic.

### Out of Scope — optional

Bullet points of what is explicitly out of scope.

### Dependencies — optional

Bullet points of dependencies on other teams, stakeholders or systems.

## Boundaries

An epic is business-oriented: it names no code files and no low-level implementation detail.

---
name: writing-skills
description: Use when creating new skills, editing existing skills, or verifying skills work before deployment.
---

# Writing Skills

## Objetivo
Ensinar a criar skills robustas, testadas e reutilizáveis, seguindo o ciclo RED-GREEN-REFACTOR.

## Quando utilizar
- Ao criar, editar ou revisar skills

## Quando não utilizar
- Para documentação de regras triviais

## Entradas necessárias
- Cenário de pressão real, objetivo da skill

## Instruções de execução
1. Crie cenário de pressão
2. Documente o comportamento sem a skill
3. Escreva a skill (SKILL.md)
4. Teste a skill em novos cenários
5. Refatore para cobrir racionalizações e loopholes
6. Versione em `/skills`

## Exemplo prático
**Cenário:** Agentes criam skills sem exemplos práticos
**Skill criada:** Inclui seção de exemplos obrigatória
**Validação:** Skills revisadas agora sempre trazem exemplos

## Critérios de validação
- Skill cobre o cenário de pressão
- Exemplo prático incluso
- Instruções claras e acionáveis

---
name: create-feature
description: Use when a new feature needs to be planned, broken down, and implemented according to project scope and acceptance criteria.
---

# Create Feature

## Objetivo
Orientar a implementação de novas funcionalidades de forma padronizada, garantindo clareza de escopo, decomposição em tarefas, design antes do código, testes e documentação.

## Quando utilizar
- Sempre que uma nova funcionalidade for solicitada ou planejada.

## Quando não utilizar
- Para correções pequenas ou ajustes triviais.

## Entradas necessárias
- Descrição da feature, requisitos e contexto do projeto.

## Instruções de execução
1. Leia o escopo e critérios de aceite.
2. Quebre em tarefas pequenas e testáveis.
3. Desenhe a solução (fluxo, interfaces).
4. Implemente incrementalmente.
5. Escreva e rode testes.
6. Atualize documentação.
7. Solicite code review.

## Exemplo prático
**Feature:** Adicionar modo escuro ao app
- Escopo: Tema escuro para todas as telas
- Tarefas: Criar contexto de tema, adaptar componentes, adicionar toggle
- Design: Definir cores, atualizar estilos globais
- Implementação: Implementar contexto, modificar componentes
- Testes: Verificar troca de tema, persistência
- Documentação: Atualizar README e changelog

## Critérios de validação
- Todas as tarefas concluídas
- Feature cobre requisitos e critérios de aceite
- Testes executados e documentados
- Documentação atualizada
- Revisão aprovada

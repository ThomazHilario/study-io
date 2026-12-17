---
name: code-review
description: Use when reviewing code changes (in change or pull request) to ensure quality, security, and adherence to project standards.
---

# Code Review

## Objetivo
Garantir qualidade, segurança e aderência aos padrões do projeto antes de integrar alterações ao código principal.

## Quando utilizar
- Antes de aprovar qualquer Pull Request.
- Ao revisar alterações em "change" (commits locais prontos para integração ou revisão).

## Quando não utilizar
- Para commits locais não destinados a revisão ou integração.

## Entradas necessárias
- Pull Request aberto ou alterações em "change".
- Contexto das alterações.

## Instruções de execução
- Verifique se o código segue o padrão do projeto
- Confirme se há testes cobrindo os casos relevantes
- Certifique-se de que não há dados sensíveis ou segredos
- Confira se a documentação foi atualizada
- Avalie se o PR ou change está pequeno e focado

## Exemplo prático
**Comentário de revisão:**
> O componente `Timer` está bem estruturado, mas faltam testes para o novo método `resetTimer`. Sugiro adicionar testes unitários e atualizar a documentação do componente.

## Critérios de validação
- Checklist de revisão preenchido
- Comentários claros e construtivos
- Nenhum dado sensível exposto
- Documentação e testes validados

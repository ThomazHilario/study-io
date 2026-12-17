---
name: log-analyzer
description: Use when analyzing logs to debug, monitor, or audit application behavior.
---

# Log Analyzer

## Objetivo
Analisar logs para identificar erros, gargalos ou comportamentos inesperados.

## Quando utilizar
- Ao investigar bugs, falhas ou lentidão.

## Quando não utilizar
- Para análise de métricas não relacionadas a logs.

## Entradas necessárias
- Logs relevantes do sistema ou aplicação.

## Instruções de execução
1. Colete logs relevantes.
2. Busque padrões de erro, warnings ou lentidão.
3. Relacione logs com eventos do sistema.
4. Gere um resumo com causas prováveis e ações sugeridas.

## Exemplo prático
**Log:**
`[2024-06-16 10:23:45] ERROR: Falha ao salvar nota - Disk quota exceeded`
**Análise:**
- Erro recorrente ao salvar notas
- Causa provável: espaço em disco insuficiente
- Ação sugerida: alertar usuário e liberar espaço

## Critérios de validação
- Causa raiz identificada
- Ação sugerida documentada
- Log analisado de forma objetiva

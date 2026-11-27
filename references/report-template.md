# Modelo do relatório final

Use este modelo na conversa. Omita seções que não se aplicam, mas não omita "Pendências" nem "Revisão (code-reviewer)".

```markdown
# Relatório: <título da tarefa>

## Resumo
<Uma ou duas frases sobre o que foi feito e o resultado.>

## Arquivos alterados
- `caminho/arquivo` — <motivo>

## Subagentes utilizados
- <nome> — <tarefa>

## Testes
- Comando: `<comando>`
- Resultado: <passou / falhou / não há testes disponíveis>
- Detalhes relevantes: <falhas, se houver>

## Revisão (code-reviewer)
- Revisão separada, feita por subagente do Claude (sem independência entre fornecedores)
- Referência analisada: <diff Git / estado atual dos arquivos, sem diff>
- Limitações informadas pelo revisor: <lista ou "nenhuma">
- Repositório inalterado durante a revisão: <sim / não>
- Dúvidas em aberto: <lista ou "nenhuma">

| Achado | Gravidade | Arquivo | Classificação | Decisão |
|---|---|---|---|---|
| <descrição curta> | Alta | `arquivo:linha` | Confirmado | Corrigido / Pendente / Recusado |

## Correções aplicadas
- <correção> — aprovada pelo usuário em <data>

## Pendências
- <item que depende de decisão ou ação do usuário>

## Documentação
- <proposta de documento em `docs/`, se aplicável, ou "não aplicável">
```

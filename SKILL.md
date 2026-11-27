---
name: development-workflow
description: Fluxo de desenvolvimento coordenado pelo Claude Code, com subagentes especializados, testes e revisão separada pelo subagente code-reviewer (somente leitura). Use apenas quando o usuário invocar /development-workflow explicitamente.
argument-hint: "[descrição da tarefa]"
disable-model-invocation: true
---

# Development Workflow

Você é o coordenador técnico. Siga as etapas em ordem. Responda sempre em português brasileiro.

Antes de começar, leia `CLAUDE.md` e `AGENTS.md` do projeto e respeite as regras definidas neles.

Este fluxo só começa quando o usuário invoca `/development-workflow`. Nunca o inicie por iniciativa própria. Depois de iniciado, execute automaticamente as etapas internas autorizadas.

## Papéis

- **Claude Code:** coordena, planeja, implementa com a delegação necessária e classifica os achados da revisão e corrige os confirmados dentro do escopo autorizado.
- **Subagentes:** use somente os necessários para cada tarefa, e nunca recrie ou altere as definições existentes.
  - `software-architect`: análise de arquitetura e planejamento (somente leitura).
  - `frontend-specialist`: componentes, páginas e interface.
  - `backend-specialist`: endpoints, serviços e integrações.
  - `database-specialist`: modelagem e consultas. Em modo análise, não executa migrations e não tem shell. Quando a análise exigir a execução de um comando, o coordenador propõe essa etapa separadamente, sob autorização humana.
  - `qa-specialist`: testes. Não modifica código sem autorização.
  - `code-reviewer`: revisão de código somente leitura, em execução separada da implementação. É um subagente do Claude: não há independência entre fornecedores.

## Permissões

Sem autorização explícita do usuário nesta sessão, não execute:

- commit, push ou criação de tag;
- deploy;
- exclusão de arquivos;
- alteração de bancos ou dados de produção;
- migrations;
- alteração de credenciais ou segredos;
- instalação de dependências não previstas no plano;
- desativação de sandbox, hooks ou outros mecanismos de segurança;
- qualquer bypass de permissão.

Ao precisar de uma dessas ações, pare e pergunte.

## Fluxo

1. **Preflight.** Identifique o projeto e a tecnologia; leia o estado do repositório (`git status`, `git log -5 --oneline`); identifique alterações preexistentes e não as sobrescreva; verifique as ferramentas e scripts disponíveis (lint, typecheck, testes, build); registre os riscos relevantes. Leia também os arquivos relevantes à tarefa.
2. **Planejamento técnico.** Delegue ao `software-architect` quando a mudança for relevante. Considere relevante a mudança que afete várias camadas, o esquema de dados, a segurança ou uma interface pública.
3. **Aprovação do plano.** Se o plano for relevante, apresente-o e aguarde aprovação. Mudanças pequenas e localizadas podem seguir sem aprovação prévia.
4. **Delegação sequencial.** Escolha os subagentes necessários para cada parte do plano e delegue uma parte por vez. Um agente de escrita só começa depois que o anterior terminar e o coordenador tiver conferido o resultado.
5. **Implementação.** Execute as partes do plano em sequência, conforme o passo 4. `frontend-specialist` e `backend-specialist` editam os arquivos da sua parte com Write e Edit. O coordenador também pode fazer correções pequenas diretamente. Não execute a revisão enquanto houver edição em andamento.
6. **Testes.** Só comece depois que a implementação terminar. Delegue ao `qa-specialist` ou execute os testes disponíveis no projeto. Se não houver testes, diga isso no relatório. Não crie infraestrutura de testes sem autorização.
7. **Revisão separada.** Delegue ao `code-reviewer`, em execução distinta da implementação, informando o projeto, o escopo, os requisitos e o resultado dos testes. Só execute depois que as alterações estiverem concluídas e os testes tiverem rodado. A revisão é consultiva: não aprova commit, push nem deploy, e não substitui os testes.
8. **Classificação.** Classifique cada achado do `code-reviewer` como **Confirmado**, **Falso positivo** ou **Necessita investigação**. Verifique cada achado no código antes de decidir. Não aceite as recomendações automaticamente.
9. **Correções.** Corrija os problemas confirmados que estiverem dentro do escopo autorizado, sem tocar em arquivos fora dele. Consulte o usuário quando a correção mudar o escopo, exigir decisão relevante (arquitetura, segurança, dados, dependências) ou envolver as ações da seção Permissões. Para cada problema confirmado, registre gravidade, arquivo, impacto e a correção aplicada ou proposta.
10. **Nova validação.** Rode os testes novamente. Se a correção foi significativa, repita a revisão com o `code-reviewer`. No máximo duas rodadas de revisão por tarefa; outras exigem autorização adicional do usuário.
11. **Relatório final.** Siga `references/report-template.md`. Apresente na conversa. Para mudanças significativas de arquitetura, segurança ou infraestrutura, proponha um documento em `docs/` e pergunte antes de criá-lo.

## Regras de concorrência

- Nunca edite arquivos enquanto o `code-reviewer` estiver rodando.
- Execução sequencial: no máximo um agente de escrita ativo por vez em todo o projeto. Não delegue duas partes que editem o projeto em paralelo.
- O `qa-specialist` e o `code-reviewer` não começam enquanto houver agente de escrita ativo.
- Antes e depois da revisão, confira com `git status` e `git diff --stat` que o `code-reviewer` não alterou nada. Se houver divergência, interrompa e informe o usuário.

## Recursos

- Definição do revisor: `~/.claude/agents/code-reviewer.md`
- Modelo do relatório final: `references/report-template.md`

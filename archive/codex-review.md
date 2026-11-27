> **ARQUIVADO — HISTÓRICO.** Não faz parte do fluxo ativo. Nenhuma etapa do `/development-workflow` exige executar o Codex ou o runner. Mantido apenas como registro.

# Revisão independente com o Codex (via runner)

Executor obrigatório: `~/.claude/tools/codex_review_runner.py`.

- No Prompt de Comando (cmd.exe), o caminho é `"%USERPROFILE%\.claude\tools\codex_review_runner.py"`.
- Não use `codex exec` nem `codex review` diretamente. O runner é quem executa o Codex, em modo somente leitura (`--sandbox read-only`), com controle de timeout, bloqueio, integridade e relatórios.

Versão validada: `codex-cli 0.166.0`. Os testes unitários estão em `test_codex_review_runner.py`, na mesma pasta do runner. Para executá-los, rode `python -m unittest test_codex_review_runner` a partir de `%USERPROFILE%\.claude\tools`. Os testes simulam o Codex e não consomem tokens.

## Modos de revisão

O runner tem dois modos. Os dois usam o mesmo bloqueio por projeto, a mesma varredura de segredos, os mesmos códigos de saída, o mesmo timeout e a mesma sanitização de relatórios.

- **snapshot (padrão):** o Codex recebe uma cópia temporária e lê os arquivos com ferramentas. Exige que o ambiente permita os comandos de leitura do Codex.
- **inline-sanitized:** o conteúdo dos arquivos selecionados vai no prompt, pela entrada padrão (`stdin`). O Codex não precisa executar comandos para ler. Serve para projetos pequenos, quando o modo snapshot é bloqueado pelo ambiente.

Regras:

- O modo é escolhido com `--mode`. **Nunca é trocado automaticamente.** Um bloqueio no modo snapshot termina com código 9, e nenhum outro modo é tentado.
- Trocar de modo exige nova execução com `--mode inline-sanitized`, com autorização explícita do usuário.
- Sem `--mode`, o runner usa snapshot, como antes.

Origem do modo inline: na homologação 48B, o Codex 0.166.0 tentou listar os arquivos com PowerShell (`rg --files`). A política do ambiente rejeitou o comando (`blocked by policy`). Nenhum arquivo foi lido e o status foi `REVIEW_BLOCKED`, código 9. Relatório: `%LOCALAPPDATA%\AgentReviews\20261104-130707-b71fffde\relatorio.md`. O modo inline evita essa dependência de comandos. Não enfraquece o sandbox.

| Aspecto | snapshot (padrão) | inline-sanitized |
|---|---|---|
| Como o Codex lê | ferramentas, na cópia temporária | conteúdo no prompt, pela entrada padrão |
| Entrada do processo | `stdin=DEVNULL` | `stdin=PIPE`, fechado após o envio |
| Rejeição de ferramenta | `REVIEW_BLOCKED`, código 9 | registrada em limitações, não bloqueia |
| Limites | 5 000 arquivos, 50 MB, 1 MB por arquivo | 150 arquivos, 1 MB no total, 64 KB por arquivo |
| Arquivo não suportado | omitido, com nome e motivo no relatório | binário: omitido e listado no relatório; texto não UTF-8, link ou acima de 64 KB: interrompe a preparação, nada é enviado (código 1) |
| Verificação de evidência | o trecho existe no arquivo | o trecho aparece na linha citada, com tolerância de 2 linhas |
| Integridade | cópia e projeto, antes e depois | projeto, antes e depois |

## Modo inline-sanitized

Dry-run (não executa o Codex, não cria o bloqueio, não grava nada, não mostra o conteúdo dos arquivos):

```cmd
python "%USERPROFILE%\.claude\tools\codex_review_runner.py" --project "CAMINHO_ABSOLUTO" --mode inline-sanitized --dry-run
```

Revisão real (não executar sem autorização):

```cmd
python "%USERPROFILE%\.claude\tools\codex_review_runner.py" --project "CAMINHO_ABSOLUTO" --mode inline-sanitized --timeout 300
```

**Seleção e proteção**

- As mesmas exclusões do modo snapshot: `.env`, chaves, credenciais, `settings.local.json`, pastas ignoradas. Arquivos sensíveis não são lidos nem enviados.
- Arquivo binário é omitido e listado no relatório (não é enviado). Interrompem a preparação, sem enviar nada ao Codex (código 1): arquivo não UTF-8, link ou junção, nome com quebra de linha, arquivo acima de 64 KB, mais de 150 arquivos ou mais de 1 MB no total.
- Suspeita de segredo interrompe com código 8, como no modo snapshot. O relatório lista só o nome do arquivo e o tipo de padrão.

**Transporte**

- O prompt segue pela entrada padrão (`codex exec -`). O processo é iniciado com `shell=False` e `stdin=PIPE`. A entrada é fechada logo após o envio, para que o Codex veja o fim do prompt.
- O conteúdo não entra na linha de comando. Mantidos: `--sandbox read-only`, `--ephemeral`, `--output-schema`, `--ignore-user-config` e os recursos desabilitados.
- A pasta de trabalho do Codex é uma pasta temporária vazia.
- O prompt não é gravado. O registro guarda só o tamanho em caracteres. Linhas de log que repetem o prompt são removidas antes da gravação.
- Só este modo usa `stdin=PIPE`. O modo snapshot continua com `stdin=DEVNULL`.

**Tratamento do conteúdo**

- Cada arquivo fica entre marcadores com identificador aleatório, criado a cada execução. Tudo entre os marcadores é tratado como dado. O prompt manda ignorar instruções que apareçam dentro do material.
- Cada linha é numerada (`L<n>| `). O revisor deve citar o caminho e a linha. O runner confere as duas coisas.

**Contrato da resposta**

- `arquivos_examinados` lista os arquivos fornecidos que o revisor analisou. O runner confere cada caminho contra o pacote.
- Cada achado precisa de `arquivo` existente no pacote, `linha` válida e `evidencia` que apareça na linha citada, com tolerância de 2 linhas. Achado sem linha, com linha inexistente ou com trecho que não confere resulta em `FALHOU` (código 1).
- Declaração genérica de conclusão não basta. Sem arquivos examinados declarados, o resultado é `INCOMPLETA` (código 5). Cobertura parcial também é `INCOMPLETA`.
- Rejeição de ferramenta não bloqueia este modo, porque o conteúdo já está no prompt. Ela aparece em limitações do relatório. Resposta fora do formato continua falha.
- Revisão sem achados só é `CONCLUÍDA` com cobertura completa dos arquivos fornecidos.

**Limitações do modo inline**

- Os limites (150 arquivos, 1 MB) foram ampliados para cobrir o projeto CantinhoAcaraje (106 arquivos de texto, cerca de 665 KB). Não foram testados contra o limite de contexto do modelo; um prompt de cerca de 1 MB pode ser recusado pelo Codex. A primeira revisão real deve confirmar que o material cabe.
- Sem leitura por ferramentas, o revisor não consulta outros arquivos. Dependências e arquivos fora da seleção ficam fora da análise.
- A checagem de linha confere a localização da evidência, não o entendimento do código.
- O sandbox read-only não garante bloqueio de leitura de outras pastas do perfil no Windows (não documentado). A pasta de trabalho do Codex está vazia, mas a limitação continua.
- Achados podem citar trechos do código no relatório. Esses trechos passam pela redação de segredos.

## Quando executar

Somente depois que as alterações estiverem concluídas e os testes do projeto tiverem rodado. Nunca execute enquanto houver edição em andamento.

## Comando

Informe o caminho absoluto do projeto. O timeout padrão é 300 segundos; o máximo é 3600.

```cmd
python "%USERPROFILE%\.claude\tools\codex_review_runner.py" --project "CAMINHO_ABSOLUTO" --timeout 300
```

- `--mode snapshot` é o padrão. `--mode inline-sanitized` é explícito e alternativo: veja a seção "Modo inline-sanitized".
- Use `--dry-run` somente para conferir a configuração. Ele não executa o Codex, não cria o bloqueio e não grava nada.
- Os relatórios ficam em `%LOCALAPPDATA%\AgentReviews`, fora do projeto. O runner recusa relatórios dentro do projeto revisado.
- O runner não executa os testes do projeto.
- O runner não passa ao Codex os resultados dos testes. O Codex só enxerga o que já estiver registrado dentro do projeto; o relatório informa se ele os usou.
- O Codex não pode instalar dependências, editar arquivos, fazer commits ou deploy. Essas proibições estão no prompt. A sandbox impede escrita; não impede, comprovadamente, leitura fora da cópia (ver Isolamento).

## Referência da revisão

O runner informa no relatório a referência usada:

- **Repositório Git com commits, na raiz do projeto:** o relatório registra o HEAD e a lista de alterações do `git status`. O prompt pede a revisão do código do projeto, com essa referência.
- **Repositório Git sem commits:** a revisão cobre o estado atual dos arquivos, não um diff. Informe essa limitação no relatório. Os projetos `laboratorio-agentes` e `teste-workflow` estão nessa situação no momento.
- **Projeto sem Git, ou dentro de um repositório maior:** a revisão cobre o estado atual dos arquivos. Não afirme que houve revisão de diff.

A revisão lê uma cópia criada no início da execução. Mudanças no projeto durante a revisão aparecem como divergência.

## Cópia de revisão

- Antes do Codex, o runner copia para uma pasta temporária somente os arquivos selecionados. O Codex recebe essa cópia como diretório de trabalho, nunca o projeto original.
- Excluídos da seleção: `.git`, `node_modules`, caches, dependências instaladas, `.codex`, `.ssh`, `.aws`, `.gnupg` e `.playwright-mcp`. Também são omitidos arquivos binários, arquivos acima de 1 MB, links, junções e caminhos fora do projeto. Todas as omissões aparecem no relatório, com nome e motivo.
- Arquivos sensíveis (`.env`, chaves, credenciais e `settings.local.json`) nunca são copiados. Deles só são lidos tamanho e data de modificação, sem conteúdo. Uma mudança neles aparece como divergência de metadados.
- Limites: 5 000 arquivos e 50 MB no total. Ao exceder, a revisão não inicia. Não há cópia parcial.
- Caminhos são validados: `..`, caminhos absolutos e destinos fora da cópia são recusados. Links e junções nunca são seguidos.
- A pasta temporária não pode ficar dentro do projeto. No Windows, a permissão herda a do perfil do usuário. Restringir mais bloquearia o próprio sandbox do Codex.
- A cópia é removida ao final, inclusive em falha, interrupção e aborto por segredo. O relatório registra se a remoção funcionou.
- `manifesto-copia.json` lista caminhos e SHA-256, sem conteúdo. A cópia é verificada antes e depois da revisão.
- A cópia não tem `.git`. Em projeto com repositório, o Codex não consegue rodar `git diff`. A referência continua no relatório.

## Segredos

- Antes da cópia, cada arquivo selecionado é lido e verificado com padrões: chave privada, chave de acesso AWS, token GitHub e Slack, `sk-`, JWT, atribuição de segredo em código e URL com credencial.
- Se algum padrão for encontrado, **a revisão não é iniciada** (código 8). O relatório lista o nome do arquivo e o tipo de padrão. Nunca lista o valor nem a linha.
- Não há lista de exceções nesta versão. Para um falso positivo, altere o arquivo ou mova o trecho, e rode de novo.
- A detecção é heurística. Segredos em formato não previsto passam sem aviso.

## Relatórios e sanitização

- Stdout, stderr, resposta do Codex, `relatorio.md`, `execucao.json` e manifestos passam por redação. Trechos com padrão viram `[REDIGIDO: <tipo>]`. O número de redações fica registrado.
- Depois da redação, o relatório é verificado de novo. Se a sanitização falhar, nenhum conteúdo do Codex é publicado. Fica só um relatório mínimo com status e a mensagem `falha na sanitização`. A resposta e os logs são apagados.
- O prompt completo não é gravado. O campo `comando` mostra apenas o tamanho do prompt.
- Limitação: um segredo cortado pelo limite de tamanho dos logs pode não ser detectado.

## Isolamento: o que é garantido e o que não é

Garantido por controle técnico do runner:
- A cópia contém só os arquivos selecionados (ver acima).
- Sandbox `read-only`, sem bypass.
- `--ignore-user-config`: a execução não carrega `~/.codex/config.toml`. A autenticação continua em `CODEX_HOME`. Flag documentada pela OpenAI.
- `--disable <nome>` por execução, equivalente a `features.<nome>=false`, para: `computer_use`, `browser_use`, `browser_use_external`, `browser_use_full_cdp_access`, `browser_annotation_api`, `in_app_browser` e `apps`. Os nomes foram confirmados por `codex features list`.

Não garantido:
- O sandbox read-only não comprova bloqueio de leitura de outras pastas do perfil no Windows. A documentação consultada não descreve isso. O Codex roda na mesma conta do usuário, e as ACLs de `.credentials.json` e `auth.json` concedem leitura ao grupo `CodexSandboxUsers`.
- Portanto, a cópia reduz a exposição, mas **não é isolamento completo**.
- Plugins: não há flag por plugin documentada. A exclusão depende de `--ignore-user-config`, que não carrega `config.toml`. O efeito em execução real não foi verificado.
- `notify` é chave de configuração do usuário. Sem `config.toml` carregado, não deveria ser executado. Não verificado em execução real.
- Não há bloqueio de rede explícito pelo runner.

Mitigações que dependem de instrução ao modelo (não técnicas): não ler `.env` e credenciais, não acessar outros diretórios, não executar testes.

Para isolamento real, seria preciso autorização adicional para: quebrar a herança da ACL de credenciais e remover o acesso do grupo `CodexSandboxUsers`, e usar uma conta ou pasta de sandbox dedicada.

## Estados da revisão e critérios de sucesso

O runner separa o estado do processo do estado da revisão. Código 0 do processo **não** significa revisão concluída.

- **Estado da execução do processo** (`estado_execucao`): `EXECUTION_SUCCESS` (o `codex exec` terminou com código 0), `EXECUTION_FAILED` ou `EXECUTION_TIMEOUT`.
- **Status da revisão** (`status_revisao`):
  - `REVIEW_COMPLETED`: revisão concluída. É o único estado que representa aprovação.
  - `REVIEW_INCOMPLETE`: o revisor não analisou todos os arquivos, ou não declarou evidência de inspeção.
  - `REVIEW_FAILED`: falha técnica, resposta fora do formato, ou evidência inválida (caminho que não existe na cópia).
  - `REVIEW_BLOCKED`: ferramenta de leitura rejeitada pelo ambiente, ou revisor declarou bloqueio.

Para `CONCLUÍDA` (código 0), todos estes critérios precisam ser verdadeiros:

1. O processo terminou com código 0.
2. A resposta é um objeto JSON válido que segue o schema enviado com `--output-schema`, sem campos extras e com todos os campos obrigatórios.
3. O status declarado é `COMPLETA`.
4. Todo arquivo da cópia foi declarado em `arquivos_examinados`, e todo caminho declarado existe na cópia.
5. Nenhuma rejeição de ferramenta foi registrada no stderr (linhas com `blocked by policy` ou falha em `codex_core::tools`). Esta regra vale para o modo snapshot. No modo inline-sanitized, a rejeição vai para as limitações e não impede `CONCLUÍDA` (ver seção própria).
6. Não há divergência de integridade.

Uma revisão válida sem achados é `CONCLUÍDA`, com a mensagem "Nenhum problema identificado". Um achado cuja evidência não aparece no arquivo indicado é mantido e marcado como **NÃO VERIFICADA**. Ele exige classificação com cautela, mas não invalida a revisão.

A saída estruturada é validada pelo runner. Texto livre não é aceito como revisão, mesmo com código 0.

**Limitação:** a declaração de leitura é conferida contra a cópia e contra o stderr. O runner não prova que o modelo leu o conteúdo de cada arquivo. A regra de rejeição é conservadora: qualquer rejeição de ferramenta impede `CONCLUÍDA`, mesmo com a lista de arquivos completa.

## Códigos de saída

O código de saída é a fonte primária do resultado. Código `0` só ocorre com `REVIEW_COMPLETED`, conforme a seção anterior, e sem divergência de integridade.

| Código | Nome | Status no relatório | Tratamento |
|---|---|---|---|
| 0 | SUCCESS | `CONCLUÍDA` (`status_revisao`: `REVIEW_COMPLETED`) | Revisão efetivamente concluída, com todos os critérios da seção "Estados da revisão". Siga para a classificação. |
| 1 | FAILED | `FALHOU: Codex encerrou com código N`, `FALHOU: erro inesperado no runner` ou `FALHOU: preparação da cópia de revisão` | Erro de execução. Informe a causa. Não apresente como aprovada. |
| 2 | CONFIGURATION_ERROR | `ERRO: ...` (stderr) | Nenhuma revisão foi executada. Corrija o caminho ou os argumentos. |
| 3 | CONFLICT | `NÃO EXECUTADA: conflito de execução` | Não inicie outra revisão. Informe o PID e o caminho do bloqueio e peça intervenção do usuário. |
| 4 | TIMEOUT | `INCOMPLETA: tempo limite excedido após N s` | Revisão incompleta. Informe e pergunte se deve repetir com timeout maior. |
| 5 | INCOMPLETE | `INCOMPLETA: Codex terminou sem gerar a resposta de revisão` | Revisão incompleta. Não apresente como aprovada. |
| 6 | INTEGRITY_ERROR | `NÃO ACEITA: divergências de integridade` | O projeto mudou durante a revisão. Não aceite o resultado. Liste as divergências de `relatorio.md` e pergunte como prosseguir. |
| 7 | INTERRUPTED | `INTERROMPIDA: interrompido pelo usuário` | Revisão incompleta, interrompida manualmente (Ctrl+C). Não apresente como aprovada. |
| 8 | SECRET_DETECTED | `NÃO EXECUTADA: possível segredo detectado; nenhuma revisão foi iniciada` | O Codex não foi iniciado. O relatório lista só o nome do arquivo e o tipo de padrão. Remova o trecho ou mova o arquivo para fora do projeto, e rode de novo. Não contorne. |
| 9 | BLOCKED | `BLOQUEADA: ...` (`status_revisao`: `REVIEW_BLOCKED`) | A revisão não foi realizada porque uma ferramenta de leitura foi rejeitada pelo ambiente, ou o revisor declarou bloqueio. Não apresente como aprovada. Informe a causa e só rode de novo com autorização. |

Regras:

- Só o código `0` (com `REVIEW_COMPLETED`) representa revisão aprovada para classificação.
- Código `9` é bloqueio: a revisão não aconteceu por causa do ambiente. Não trate como falha de código nem como sucesso.
- Divergência de integridade com falha do Codex mantém o código da falha (1, 4 ou 5), porque a falha é mais grave. As divergências continuam listadas no relatório.
- Código `4` é sempre timeout. Código `7` é sempre interrupção manual. Os dois não se confundem.

## Bloqueios e concorrência

- Há um bloqueio por projeto, em `%LOCALAPPDATA%\AgentReviews\locks`.
- **Bloqueio ativo** (PID em execução na mesma máquina): conflito, código 3. O runner não inicia a revisão, não encerra o processo indicado e não remove o bloqueio.
- **Bloqueio obsoleto** (origem verificada: schema, máquina e projeto conferem, e o PID registrado não está mais ativo): o runner o remove automaticamente antes de iniciar.
- **Bloqueio ilegível ou de origem desconhecida:** conflito, código 3. O runner não o remove. Peça intervenção humana.
- O runner só encerra o processo do Codex que ele mesmo iniciou, e os descendentes desse processo. Não encerra outros processos.
- Claude Code não remove bloqueios manualmente, não encerra processos desconhecidos e não contorna conflitos. Informe o usuário e aguarde.

## Timeout e interrupção

- Timeout: o runner encerra a árvore de processos do Codex que ele iniciou, grava o relatório com status `INCOMPLETA` e sai com código 4.
- Ctrl+C: o runner encerra o Codex que ele iniciou, grava o relatório com status `INTERROMPIDA` e sai com código 7.
- Em ambos os casos o bloqueio é liberado e a revisão não é aceita.

## Interpretação do relatório

- O runner imprime `Status:` e `Relatório: <caminho>\relatorio.md` ao final. Leia o `relatorio.md` inteiro antes de classificar.
- Leia o código de saída e a linha de status. Os dois precisam indicar sucesso.
- A resposta bruta do Codex fica em `resposta-codex.md`, na mesma pasta.
- Em conflito, o caminho do relatório aparece na mensagem de erro (stderr).
- Arquivos sensíveis, como `.env`, chaves e credenciais, são omitidos pelo nome. Essa proteção é apenas textual, não uma barreira técnica.

## Classificação dos achados

Não aceite a saída do Codex como verdade. Um relatório sem falhas de execução não garante ausência de bugs ou vulnerabilidades.

1. Para cada achado, abra o arquivo e a linha indicados e confirme no código.
2. Classifique como **Confirmado**, **Falso positivo** ou **Necessita investigação**, com justificativa curta.
3. Se o Codex falhou, retornou vazio ou não seguiu o formato, informe isso. Não invente achados.

## Limites de rodadas

No máximo duas rodadas de revisão independente por tarefa. Outras rodadas exigem autorização adicional do usuário.

## Limitações conhecidas

- O Microsoft Defender pode bloquear o Codex. O `codex doctor` indicou que as exclusões não foram verificadas.
- O projeto não está em um Dev Drive, o que pode tornar a leitura mais lenta. Não é impeditivo.
- Sem commits ou sem Git, a revisão não é de diff.
- O runner não entrega ao Codex resultados de testes. A menção a resultados de testes no prompt vale apenas para o que já estiver registrado no projeto.
- A proteção contra leitura de credenciais pelo Codex é textual, não técnica (ver Isolamento).
- A cópia de revisão não tem Git: nessas execuções o Codex não roda `git diff`.
- A detecção de segredos é heurística (ver Segredos).

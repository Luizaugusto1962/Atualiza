# atualiza

Sistema modular de atualização **SAV** — utilitário de linha de comando em Bash para gerenciar programas, arquivos, backups e bibliotecas do sistema **IsCOBOL / ISAM**.

Alvo: servidores legados (Ubuntu 10.04/12.04, OpenSSH 5.x) — **compatibilidade > elegância**. Sem `declare -g`, sem `wait -n`; `set -euo pipefail` em todos os módulos.

## Uso

```bash
./atualiza.sh                  # Executa o programa principal
./atualiza.sh --setup          # Configuração inicial do sistema
./atualiza.sh --setup --edit   # Editar configurações existentes
./atualiza.sh --cadastro       # Cadastro de usuários
./atualiza.sh --help           # Exibe a ajuda
```

`atualiza.sh` é o único entry point: ele **executa** (nunca faz `source`) o alvo escolhido. Exige terminal interativo e Bash 4.0+.

## Estrutura de Diretórios

```
atualiza/
├── atualiza.sh        # Ponto de entrada principal
├── binarios/          # 18 scripts: 15 módulos + 3 entry points
├── configuracoes/     # Configurações, senhas, listas
├── testes/            # 12 suítes + runner (não versionadas — ver abaixo)
├── AGENTS.md          # Regras para agentes de IA
├── ARCHITECTURE.md    # Mapa por fluxo e por módulo
└── cspell.json        # Configuração de spell checker
```

Os diretórios de runtime (`logs/`, `backups/`, `biblioteca/`, `programas/`, `enviar/`, `portalsav/`) são criados em execução e não aparecem na árvore — ver *Configuração*.

## Módulos

O sistema é composto por módulos independentes em `binarios/`, carregados via `source` por `principal.sh` em **escopo global e ordem fixa** (`MODULOS_CARREGAR`). A ordem importa: uma função só pode ser chamada por um módulo que carregue depois dela.

| # | Módulo | Responsabilidade |
|---|--------|-----------------|
| 1 | `constantes.sh` | Constantes, defaults e o parser seguro do `.config` |
| 2 | `utils.sh` | Formatação, log, validação de caminhos e diretórios |
| 3 | `config.sh` | Configurações, validações e variáveis globais |
| 4 | `auth.sh` | Autenticação de usuários (login/cadastro/senha) |
| 5 | `lembrete.sh` | Bloco de notas e lembretes internos |
| 6 | `vaievem.sh` | Transferência de arquivos via rsync/scp/ssh |
| 7 | `sistema.sh` | Informações do SO, versões e parâmetros |
| 8 | `baixar.sh` | Atualização do sistema (self-update) |
| 9 | `arquivos.sh` | Limpeza, recuperação e transferência de arquivos |
| 10 | `backup.sh` | Backup completo, incremental e restauração |
| 11 | `programas.sh` | Atualização e reversão de programas |
| 12 | `biblioteca.sh` | Gestão de bibliotecas do sistema |
| 13 | `help.sh` | Sistema de ajuda e manual interativo |
| 14 | `variaveis.sh` | Consulta tabular de variáveis/constantes |
| 15 | `menus.sh` | Sistema de menus interativos |

Os outros três arquivos de `binarios/` são entry points, não módulos carregados:

| Arquivo | Chamado por |
|---------|-------------|
| `principal.sh` | `./atualiza.sh` (sem argumento) — bootstrap e `_main` |
| `setup.sh` | `./atualiza.sh --setup [--edit]` |
| `cadastro.sh` | `./atualiza.sh --cadastro` |

### Ordem de carga

```
constantes → utils → config → auth → lembrete → vaievem → sistema → baixar
→ arquivos → backup → programas → biblioteca → help → variaveis → menus
```

`utils.sh` é o segundo de propósito: `_configurar_diretorios` (`config.sh`) e `auth.sh` (que roda no próprio `source`) chamam `_garantir_diretorio`, que vive em `utils.sh`. Devolver `utils.sh` para depois de `config.sh` só quebra em runtime — rode o harness de carga (`testes/test_principal.sh`) antes de mexer na ordem.

## Segurança

- Senhas armazenadas como **SHA-256 com salt** (nunca em texto plano), formato `algoritmo$salt$hash` — o algoritmo vem do próprio registro (`HASH_ALGORITHM`, default `sha256sum`) e passa por allowlist (`sha256sum`, `sha512sum`, `sha1sum`, `md5sum`, `b2sum`)
- Arquivo `.senhas` com permissão `0600`
- Rate limiting: bloqueio de 5 minutos após 3 tentativas falhas (`MAX_LOGIN_ATTEMPTS`, `C_BLOQUEIO_LOGIN`)
- Parser único do `.config` com **lista de chaves bloqueadas** (`PATH`, `IFS`, `CDPATH`, `GLOBIGNORE`, `ENV`, `TMPDIR`/`TMP`/`TEMP`, `HOME`, `SHELL`, `BASH_ENV`, `BASHOPTS`, `SHELLOPTS`, `BASH_*`, `LD_*`, `LC_*`, `LANG`, `LANGUAGE`, `PS1`–`PS4`, `HISTFILE`, `HISTSIZE`, `MAIL`/`MAILPATH`, `TZ`, `SHELL_SCRIPT` e toda chave iniciada por `_`) — sem ela, uma linha `PATH=/tmp/evil` sequestrava o interpretador
- Validação de entradas de pacote antes de extrair: rejeita `../`, caminho absoluto e `C:\`
- `_garantir_diretorio` é a porta única de criação/validação de diretório; o modo `recriar` recusa qualquer diretório compartilhado
- `CFG_PORTALSAV` é diretório compartilhado — nunca `rm -rf` no topo dele
- Proteção contra path traversal em operações de arquivo
- `umask 077` e `set -euo pipefail` em todos os scripts principais

## Configuração

O diretório `configuracoes/` armazena:

- `.config` — configurações da empresa (gerado pelo `--setup`); **não versionado**
- `.senhas` — hashes de senha dos usuários; versionado, `0600`
- `.versao` — versão atual do sistema; **não versionado**
- `lembrete` — notas internas
- `limpetmp` — lista de arquivos temporários para limpeza
- `indexar` / `variosarquivos` — listas de arquivos
- `manual.txt` — manual do sistema

`.config` e `.versao` são arquivos de runtime: rodar `--setup` localmente os cria como untracked. **Não commite.**

Além de `configuracoes/`, o sistema usa estes diretórios de runtime — criados pelo `--setup` ou pelo programa, **não versionados** (o git só os enxergaria se passarem a conter arquivos que não casem com o `.gitignore`):

| Variável | Caminho padrão | Uso |
|---|---|---|
| `DEFAULT_LOGS_DIR` | `logs/` | log diário do sistema |
| `DEFAULT_BACKUP_DIR` | `backups/anterior/` | backup dos scripts antes de sobrescrita |
| `DEFAULT_BASEBACKUP_DIR` | `backups/base/` | backups gerados pela rotina de backup |
| `DEFAULT_BIBLIOTECA_ATUAL_DIR` | `biblioteca/atual/` | versão corrente da biblioteca |
| `DEFAULT_BIBLIOTECA_DIR` | `biblioteca/anterior/` | versões anteriores, usadas na reversão |
| `DEFAULT_PROGS_ATUAL_DIR` | `programas/atual/` | programas compilados vigentes |
| `DEFAULT_PROGS_DIR` | `programas/anterior/` | backups de programas, usados na reversão |
| `DEFAULT_ENVIA_DIR` | `enviar/` | arquivos avulsos aguardando envio |
| `CFG_PORTALSAV` | `portalsav/atualiza/` | recepção compartilhada (§6 do `ARCHITECTURE.md`) — nunca `rm -rf` no topo |

Registro de variável nova = tocar três lugares: o default em `constantes.sh`, o writer em `setup.sh` e a exibição em `variaveis.sh`.

## Testes

Suítes isoladas por módulo, sem TTY e sem rede. Cada uma faz `source` do módulo sob teste com stubs e conta as verificações:

```bash
bash testes/run_all.sh          # todas as suítes + resumo (556 checks)
bash testes/test_sistema.sh     # sistema.sh    — parser do .versao e IP interno
bash testes/test_auth.sh        # auth.sh       — rate limit, hash, .senhas
bash testes/test_utils.sh       # utils.sh      — caminhos, diretorios, pacotes, ssh
bash testes/test_programas.sh   # programas.sh  — portao de pacote, integridade, cleanup
bash testes/test_biblioteca.sh  # biblioteca.sh — extracao na raiz, flag offline
bash testes/test_backup.sh      # backup.sh     — pre-requisitos, espaco, lista do ZIP
bash testes/test_baixar.sh      # baixar.sh     — limpeza da recepcao, staging, download
bash testes/test_constantes.sh  # constantes.sh — parser seguro do .config
bash testes/test_config.sh      # config.sh     — scanner do .config, registro de variaveis
bash testes/test_arquivos.sh    # arquivos.sh   — padrao de limpeza, link duro, base
bash testes/test_vaievem.sh     # vaievem.sh    — destino/origem ssh, quoting, staging
bash testes/test_principal.sh   # principal.sh  — ordem de carga dos modulos, fluxo do _main
```

O `run_all.sh` aceita `-v` (saída completa), `-o` (só as suítes que falharam) e `-k <filtro>` (só as suítes cujo nome casa com o filtro). Ele não usa `set -e` de propósito: o objetivo é rodar todas as suítes mesmo quando uma falha, para o relatório mostrar o estado completo.

### Resultados dos Testes

| Suíte | Checks | Descrição |
|-------|--------|-----------|
| test_sistema.sh | 16 | Parser do `.versao`, extração do IP interno |
| test_auth.sh | 63 | Rate limiting, formato de hash, gravação de `.senhas` |
| test_utils.sh | 80 | Validação de caminhos, `_garantir_diretorio`, entradas de pacote, SSH |
| test_programas.sh | 47 | Portão de pacote inseguro, integridade de backup, cleanup, flag `Offline`, duplicata na selecao |
| test_biblioteca.sh | 43 | Extração na raiz, portão de pacote inseguro, flag `Offline` |
| test_backup.sh | 56 | Pré-requisitos do backup, espaço em disco, lista do ZIP, flag `Offline` |
| test_baixar.sh | 37 | Limpeza da recepção, staging, validação de URL |
| test_constantes.sh | 38 | Parser do `.config`, chaves bloqueadas por segurança |
| test_config.sh | 45 | Scanner do `.config`, registro e limpeza de variáveis |
| test_arquivos.sh | 42 | Padrão de limpeza, detecção de link duro, base de trabalho |
| test_vaievem.sh | 40 | Destino/origem SSH, quoting POSIX de argumento, staging |
| test_principal.sh | 49 | Ordem de carga dos 15 módulos (cadeia) e fluxo do `_main` |
| **Total** | **556** | |

Não há suíte para `setup.sh`, `cadastro.sh`, `help.sh`, `lembrete.sh`, `menus.sh` e `variaveis.sh`: `setup.sh` e `cadastro.sh` são entry points de configuração (sem harness próprio), os outros quatro são de apresentação, sem lógica de decisão isolável.

### As suítes não estão versionadas

`testes/` está no `.gitignore`, então as 12 suítes existem **só localmente, untracked**. `git add` normal não as pega; versionar uma exige `git add -f`. Confira com `git check-ignore -v testes/<arquivo>`.

### Ambiente para rodar

As suítes exigem `python3` (para fabricar os ZIPs maliciosos — a CLI `zip` recusa entrada `../`), além de `zip` e `unzip`. No Windows, rode pelo **WSL**:

```bash
wsl bash -lc 'cd /mnt/d/Projetos/Atualiza && bash testes/run_all.sh'
```

O Git Bash serve para `bash -n` e `git`, mas não tem `zip`.

## Validação e Qualidade

- **Sintaxe**: `bash -n binarios/<modulo>.sh`
- **Lint**: `shellcheck -S warning binarios/<modulo>.sh`
  - No Windows, `shellcheck` roda nativo (winget); não há `shellcheck` no WSL.
  - Há 2 avisos SC2154 conhecidos em `setup.sh` (`acessossh`/`chavessh`, atribuídas indiretamente — falsos positivos).
- **Suítes**: `bash testes/run_all.sh` — obrigatório antes de concluir uma mudança.

Não há `trunk`, `bats` nem CI neste repositório. `package.json` declara `husky` + `lint-staged` + `prettier`, mas não há `.husky/` instalado e o repo **não invoca** essas ferramentas — não rode `npm install`/`lint-staged` esperando efeito. Formatação de shell é manual: indentação de 4 espaços.

## Armadilhas de `set -e`

- **Dar `source` num módulo liga strict mode no shell do agente.** Um teste mal escrito aborta antes de assertar, e o abort é silencioso.
- Todo comando cujo retorno possa ser ≠ 0 precisa estar protegido: `cmd || rc=$?`, `if ! cmd; then`, ou dentro de `if`.
- `shopt -p <opt>` retorna **1 com a opção desligada**: capture com `|| true`.
- Statement avulso que pode ser falso aborta o shell: `(( x > y )) && ...` fora de `if`/`while`. Use `if` ou `|| true`.

## Convenções de código

- **pt-BR sem acentos** em código, comentários e mensagens ao usuário.
- Funções e variáveis em pt-br; funções com prefixo `_`. Globais em `UPPER_SNAKE_CASE`.
- Nunca hardcodar o que já existe em `constantes.sh`.
- **Sem `declare -g`** (Bash ≥ 4.2) e **sem `wait -n`** (≥ 4.3). `declare -A` pode (4.0+).
- `source` de módulo tem que ser em **escopo global** — dentro de função, `declare -a/-A` fica local e se perde.
- Função que faz `cd` tem que salvar `local _cwd` e restaurar em **todos** os retornos, inclusive os de erro.
- Toda mudança de módulo mexe no header `# Versao: DD/MM/AAAA[-NN]`.
- **Referência entre módulos por NOME, nunca por número de linha**: cite `arquivo.sh:_funcao`.

## Documentação

- `AGENTS.md` — regras de desenvolvimento e armadilhas verificadas. **Fonte mais recente; em caso de conflito, prevalece.**
- `ARCHITECTURE.md` — mapa por fluxo e por módulo, com as medições de comportamento do `unzip`/`tar`.
- `CLAUDE.md` — índice GitNexus (stale; não use o grafo para fluxo de execução).

## Estado do repositório

- Só 44 arquivos são rastreados; alguns são entulho já commitado (`A.dat`, `OK1.dat`, `fix_backup.ps1`, `fix_backup.py`, `fix_rename.ps1`).
- `.gitignore` não afeta arquivo já rastreado.
- `opencode.json` (ignorado por `*.json`, não rastreado) tem uma **API key em texto puro** — nunca copie essa chave para outro lugar.
- `.vscode/sftp.json` é rastreado e carrega `host`, `username` e `remotePath` do servidor de deploy.

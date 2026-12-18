# ARCHITECTURE — Sistema SAV `Atualiza`

> Fonte: leitura direta dos módulos em `binarios/` + `atualiza.sh`/`principal.sh`.
> As seções §5 e §6 (comportamento de extração e recepção compartilhada) vêm de
> **medição com os binários do alvo** (Info-ZIP `zip` 3.0 / `unzip` 6.00), não de leitura de código.
>
> **Nota de proveniência (honestidade do graph):**
> O índice GitNexus deste repo está **stale**: `clusters` e `processes` retornam **vazios**
> (`modules: []`, `processes: []` — 0 execution flows) e `query()` não rankeia (FTS degradado
> no Windows). Não há top-5 processos no graph para traçar via `process/{name}`.
> O relatório `graphify-out/GRAPH_REPORT.md` que esta seção usava como apoio **não existe mais**
> no repositório. Os fluxos abaixo foram reconstruídos por leitura direta do código e
> reconferidos contra o fonte em 18/12/2026.
> Para o grafo voltar a servir, rode `node .gitnexus/run.cjs analyze --index-only` da raiz —
> enquanto isso, **este arquivo e `binarios/` são a referência**.

## 1. Visão geral

Utilitário CLI em **Bash puro (4.0+, sem frameworks)** para gerenciar o ciclo de vida de
programas **IsCOBOL/ISAM** em servidores legados (Ubuntu 10.04/12.04, OpenSSH 5.x).
Compatibilidade > elegância (`sem declare -g`, `sem wait -n`, `umask 077`,
`set -euo pipefail` em todos os módulos).

Três entry points, um binário lógico:

```
./atualiza.sh                    → executa binarios/principal.sh  (operação normal)
./atualiza.sh --setup [--edit]   → executa binarios/setup.sh     (configuração inicial)
./atualiza.sh --cadastro         → executa binarios/cadastro.sh  (usuários standalone)
```

`atualiza.sh` **executa** (nunca `source`) o alvo via bloco `case`; apaga
`instalador.sh` se existir; exige TTY ou pipe; exige Bash ≥ 4.

`principal.sh` é o verdadeiro bootstrap: cria dirs, faz `source` dos 15 módulos
**em escopo global e ordem fixa**, depois roda `_main`.

## 2. Áreas funcionais

| # | Área | Módulo(s) | Responsabilidade |
|---|------|-----------|------------------|
| 0 | Entry / Bootstrap | `atualiza.sh`, `principal.sh` | `case` de args, `SCRIPT_DIR/LIBS_DIR`, criação inline dos 3 diretórios de bootstrap (anterior aos módulos), `MODULOS_CARREGAR`, `_main`, `_inicializar_sistema`, traps `EXIT/INT/TERM/HUP` |
| 1 | Fundação | `constantes.sh`, `utils.sh`, `config.sh` | Defaults (`DEFAULT_*`, `DESTINO_*`, `SAVISC/REBUILD`, `C_JUTIL_*`, bloco `ARQUIVO_ZIP_ATU`/`ATU_*`), `_carregar_config_seguro`, `REGISTRO_VARIAVEIS`, `_encerrar_programa/_resetando/_limpeza_emergencia`, `_msg/_ok/_aviso/_erro/_log`, cores `tput`, `_check_instalado`, `_ssh_aceitar_novo`, `_executar_expurgador_diario`, **helpers compartilhados `_offline_valido`/`_offline_erro`, `_validar_backup_entradas_seguras` e `_garantir_diretorio` (§5)** |
| 2 | Segurança / Identidade | `auth.sh`, `cadastro.sh`, `setup.sh` | `_login` (3 tentativas + rate limiting em `.tentativas_login`, hash `algoritmo$salt$hash` com salt, `.senhas` 0600), `_hash_senha`/`_hash_senha_simples` + allowlist de algoritmo, `_alterar_senha [usuario]`, `_cadastrar_usuario`, `_validar_config_file` antes de carregar `.config`, `_validar_ssh`, `_ssh_contexto` |
| 3 | Transporte | `vaievem.sh` (+ `utils.sh` SSH) | `_validar_destino_ssh` (toda op. arquivo passa por `_validar_caminho_seguro`/`_garantir_diretorio` em `utils.sh`), `_montar_cmd_ssh/scp`, `_receber_scp`, `_enviar_rsync(_lote)`, `_baixar_programas_vaievem`, `_baixar_biblioteca_sincroniza`, `_enviar_arquivo_multi`; `_ssh_aceitar_novo` em vez de `StrictHostKeyChecking` inline; fallback senha/sem chave |
| 4 | Domínio IsCOBOL | `programas.sh`, `biblioteca.sh` | Programas: online/offline/pacote, `_solicitar_programas_atualizacao` (limite 6), `_validar_pre_requisitos_atualizacao` (**portão de pacote**, §5), `_backup_programa_antigo`, `_processar_atualizacao_programas` (**restrição AGENTS.md — com exceção registrada**, ver abaixo), `_processar_reversao_programas`; Biblioteca: `_salvar_atualizacao_biblioteca` (**portão único** dos 3 fluxos, §5), `_executar_atualizacao_biblioteca` → `trans_pc/` |
| 5 | Operações de arquivo | `arquivos.sh`, `backup.sh`, `baixar.sh`, `sistema.sh` | `arquivos.sh`: expurgo, jutil/rebuild em lote (ondas de N jobs + `wait $pid`, `C_JUTIL_PARALELO=1` default), `_listar_logs`; `backup.sh`: completo/incremental/multi-padrão, `_enviar_backup_{servidor,rede,avulso}`; `baixar.sh`: self-update online/offline (`GITHUB_UPDATE_URL`), `_limpar_recepcao_atualizacao` (§6), `_voltar_sh_anterior`; `sistema.sh`: versões Linux/IsCOBOL, `_carregar_versao_seguro` (whitelist + `^[0-9]+$`), `_manutencao_setup` |
| 6 | Interação | `menus.sh`, `help.sh`, `lembrete.sh`, `variaveis.sh` | `_principal` (menu raiz: 1 Atualizar Programa(s), 2 Atualizar Biblioteca, 3 Rotinas de Backup, 4 Gerenciar Arquivos, 5 Ferramentas, 9 Sistema de Ajuda, 0 Sair) + 19 submenus `_menu_*`, ajuda `M/H/Q`, `manual.txt` paginado, lembrete/notas de entrada, `_consultar_variaveis` tabular |

Ordem de carga (`principal.sh:MODULOS_CARREGAR`) — dependência só para frente:
`constantes → utils → config → auth → lembrete → vaievem → sistema → baixar →
arquivos → backup → programas → biblioteca → help → variaveis → menus`.

> **Consequência prática:** helper usado por dois módulos mora no de **menor índice**
> de carga. `_validar_backup_entradas_seguras` morava em `backup.sh` e foi movida para
> `utils.sh` quando `programas.sh` (índice 11, depois de `backup.sh` no 10) passou a
> precisar dela. Mover preservou o nome, então nenhum call site mudou
> (`backup.sh` usa o alias `_validar_zip_entradas_seguras`).
>
> `utils.sh` é o **segundo** módulo, não o terceiro: `config.sh:_configurar_diretorios` e
> `auth.sh` (que roda no próprio `source`) dependem de `_garantir_diretorio`, que vive em
> `utils.sh`. Ver §7.

Diretórios runtime (`constantes.sh`): `configuracoes/ (.config/.senhas/.versao)`,
`logs/`, `backups/{anterior,base}`, `biblioteca/{atual,anterior}`,
`programas/{atual,anterior}`, `enviar/`, `portalsav/atualiza/` (`CFG_PORTALSAV` — recepção
compartilhada, §6), destinos remotos `/u/varejo/man/`,
`/u/varejo/trans_pc/`, toolchain `${RAIZ}/savisc/iscobol/bin/` (`jutil`, `iscclient`).

## 3. Fluxos de execução principais

Como o graph não registra processos, os fluxos são os caminhos reais no código.

### F1 — Boot → Login → Menu (caminho feliz)
`atualiza.sh[""]` → `principal.sh` → dirs+`source` 15 módulos → `_main`
→ `_inicializar_sistema` (`_inicializar_sistema_variaveis` → `_carregar_configuracoes`
→ `_check_instalado` → `_configurar_ambiente` → `_executar_expurgador_diario`)
→ `_login` → `_mostrar_boas_vindas` → `_validar_ssh`
→ `_mostrar_aviso`/`_mostrar_notas_iniciais`
→ `_principal` (loop) → `_finalizar_sistema`.

### F2 — Setup / Cadastro (standalone, sem menu)
`--setup` → `setup.sh` (`_carregar_constantes_setup`, `_configure_ssh_access`,
`_edit_setup`, escreve `.config` validado); `--cadastro` → `cadastro.sh` → `_cadastrar_usuario`.

### F3 — Atualizar Programa(s) (menus 1)
`_principal[1]` → `_solicitar_programas_atualizacao` (≤6) →
`_atualizar_programa_{online|offline|pacote}` (cada um decide rede vs. local por
`CFG_OFFLINE`, §4) → download via `vaievem.sh` ou conferência em `CFG_PORTALSAV` →
`_processar_atualizacao_{programas|pacotes}`:
`_validar_pre_requisitos_atualizacao` (**inclui §5**) → cria `${CFG_PORTALSAV}/${ATU_DIR_TEMP}`
→ move os pacotes para lá → `_backup_programa_antigo` → `unzip -o` **dentro** do temporário
→ jutil `REBUILD` → publica em `DESTINO_SERVER` → `_processar_reversao_programas` se falhar.

### F4 — Biblioteca / Backup / Arquivos (menus 2–4)
Biblioteca → `_definir_variaveis_biblioteca` → download (`_baixar_biblioteca_sincroniza`)
ou conferência em `CFG_PORTALSAV` → **`_salvar_atualizacao_biblioteca`** (subshell; verifica
presença **e** §5 dos pacotes) → `_processar_atualizacao_biblioteca` (tar de backup) →
`_executar_atualizacao_biblioteca` (grava `VERSAOANT`, move `*.zip`→`*.bkp`) →
`unzip -o -d "${principal_local}"` → `trans_pc/`.
Backup → `menus.sh:_menu_tipo_backup` define o modo (`completo` | `incremental`) →
`_executar_backup` → `_executar_backup_arquivo` (em background) → `_coletar_arquivos_backup` →
`_compactar_backup`; ou `_executar_backup_multiplos_padroes` para vários padrões.
Envio → `_enviar_backup_{servidor,rede,avulso}` (`enviabackup`, `portalsav/`).
Restauração → `_restaurar_backup` → `_restaurar_backup_completo` ou
`_restaurar_arquivo_especifico` — ambos passam pelo portão de entradas do ZIP (§5).
Reversão de biblioteca → `_reverter_biblioteca` →
`_selecionar_backup_biblioteca_reversao` (lista numerada dos backups de
`biblioteca/anterior/`, ordenada por versão — o usuário escolhe o backup, não
digita a versão) → `_reverter_biblioteca_completa` ou
`_reverter_programa_especifico_biblioteca` (extrai em `/`, §5).
Arquivos → expurgo/`limpetmp`/`variosarquivos`/`indexar` → `_executar_jutil` em lote → `_listar_logs`.

### F5 — Self-update + Ferramentas (menu 5, `baixar.sh`/`sistema.sh`)
`baixar.sh:_executar_update` decide o caminho pela flag `Offline`: `_atualizar_online`
(zip do GitHub → `<zip>.part` → promoção atômica → `_atualizando`)
vs `_atualizar_offline` (pacote local em `${CFG_PORTALSAV}/${ATU_DIR_TEMP}`).
`_atualizando`: `_coletar_backups` → localiza o ZIP → **portão de entradas (§5)** →
`unzip -t` → extrai com `-j` em `$ATU_DIR_STAGING` → valida `bash -n` de tudo → instala →
`_limpar_recepcao_atualizacao` (§6).
Rollback por `_voltar_sh_anterior`. Ferramentas: `_mostrar_versao_{iscobol,linux}`,
`_mostrar_parametros` (lê `.versao`), `_manutencao_setup`.

## 4. `CFG_OFFLINE` — um valor, sete portões de decisão

`CFG_OFFLINE` vem de `Offline` no `.config` (`constantes.sh`), valor `s`/`n`. A validação é
`_offline_valido` (`utils.sh`), que aceita só `^[sn]$`. Sem ela, cada módulo testava por
conta própria e errava de um jeito — as falhas concretas, já corrigidas:

| Call site | Antes (valor vazio/`S`/lixo) | Agora |
|---|---|---|
| `baixar.sh:_executar_update` | erro explícito (`case`) | `_erro` + `rc=1` |
| `biblioteca.sh:_atualizar_transpc` | pulava o aviso **e a checagem de espaço**, caía em `_baixar_biblioteca_sincroniza` → **rede** | aborta com mensagem |
| `biblioteca.sh:_atualizar_biblioteca_offline` | `if` sem `else` → função caía no fim e **retornava 0 sem fazer nada** | aborta com mensagem |
| `programas.sh:_atualizar_programa_pacote` | teste `-n && == "s"` falhava → `_baixar_pacotes_vaievem` → **rede** num menu usado por estar off-line | aborta com mensagem |
| `backup.sh:_enviar_backup_avulso` | `case` próprio; valor inválido caía no `else` com aviso genérico | `_offline_valido` → aborta (bugfix de 17/12/2026) |
| `backup.sh:_enviar_backup_servidor` | ramo offline testava `== "s" \|\| == "S"` — aceitava maiúsculo | `_offline_valido` **antes** de decidir; `s` move o backup para `CFG_PORTALSAV` em vez de enviar ao servidor (bugfix de 18/12/2026) |
| `programas.sh:_atualizar_programa_online` | `== "s"` cru: com valor inválido **não** abortava e seguia para o **fluxo online** | `_offline_valido` → aborta (bugfix de 18/12/2026) |

**Estado atual: nenhum portão de decisão testa a flag cru.** Os sete chamam
`_offline_valido` primeiro e só depois comparam com `"s"`. Um valor fora de `s`/`n` aborta
com mensagem em todos eles — inclusive `S` maiúsculo, que antes era aceito por um dos
ramos e rejeitado pelos outros.

O único grupo que ainda lê a flag sem o helper é **informativo** (não decide fluxo):
`sistema.sh` usa `"${CFG_OFFLINE:-n}"` para exibir "Servidor OFF", marcar a internet como
"não verificada" e pular a checagem de IP externo.

## 5. Portões de validação de pacote — comportamento medido do extrator

`_validar_backup_entradas_seguras` (`utils.sh`) lista os membros (`unzip -Z1` / `tar -tzf`)
e rejeita `../`, caminho absoluto e `C:\`. **Por que é necessário depende do destino da
extração** — e aqui a diferença é medida, não presumida (Info-ZIP `zip` 3.0, `unzip` 6.00,
GNU `tar`):

| Invocação | Entrada `/etc/x` no ZIP | Entrada `../../x` | Escapa? |
|---|---|---|---|
| `unzip -o f.zip` (cwd = temporário) | vira `etc/x` **dentro** do cwd | `skipped "../" path component(s)` | **não** |
| `unzip -o f.zip -d /` | `stripped absolute path spec` e escreve em `/etc/x` | idem | **SIM** |
| `tar -xzf f.tar.gz` (cwd) | `Removing leading '/'` → relativo ao cwd | `Member name contains '..'` | **não** |
| `tar -xzf f.tar.gz -C /` | `Removing leading '/'` → recria o caminho sob `/` | idem | **SIM** |

O ponto: **o "strip" do `unzip` somado a `-d /` equivale a escrever no caminho absoluto.**
Por isso `biblioteca.sh` (que extrai com `-d "${principal_local}"`, e `principal_local` é `/`
em produção porque `RAIZ` termina em `/sav`) era um hole live; `programas.sh` (que extrai com
`unzip -o` dentro de `${CFG_PORTALSAV}/${ATU_DIR_TEMP}`) **não** era — o guard lá é defesa
em profundidade, útil porque `DEFAULT_UNZIP` é configurável pelo `.config`.

Portões hoje:

| Portão | Cobre | Estado |
|---|---|---|
| `biblioteca.sh:_salvar_atualizacao_biblioteca` | os 3 fluxos de update de biblioteca | adicionado em `ea2fe57` |
| `biblioteca.sh:_reverter_biblioteca_completa` / `:_reverter_programa_especifico_biblioteca` | reversão, extrai em `/` | pré-existente |
| `programas.sh:_validar_pre_requisitos_atualizacao` | update de programas e de pacotes | adicionado em `029be9b` |
| `backup.sh:_restaurar_backup_completo` / `:_restaurar_arquivo_especifico` | restauração de backup (via o alias `_validar_zip_entradas_seguras`) | pré-existente (`92c61a2`) |
| `baixar.sh:_expandir_backups_zip` / `:_atualizando` | self-update: pacote baixado e pacote de instalação | adicionado em `1d105e8` |

> `_validar_backup_entradas_seguras` é **uma** função só, em `utils.sh`; todo portão
> acima é um call site dela (ou do alias `_validar_zip_entradas_seguras`).

> **Restricao e excecao.** `AGENTS.md` proibe alterar fluxo/saida/arquivos de
> `_processar_atualizacao_programas`. O guard de `programas.sh` foi adicionado **com
> autorizacao explicita** e com escopo delimitado: para ZIP legitimo o validador e
> silencioso e fluxo, saida e arquivos sao identicos; o comportamento so muda para ZIP com
> `../`/absoluto, que passavam a escrever fora do temporario.
>
> Excecao ampliada em 05/11/2026 (otimizacao de performance): `programas.sh:_mover_arquivos_extraidos`
> faz 1 `mv` por extensao com todo o lote e `programas.sh:_backup_programa_antigo` faz 1 `zip`
> para `.class`+`.TEL` (antes 1 `mv`/`zip` por arquivo/extensao). Para caminho feliz o
> resultado em disco e identico; muda apenas o volume de processos externos. A saida por
> arquivo, o log por arquivo e as datas via `programas.sh:_obter_datas_arquivos` sao
> preservadas, entao fluxo e saida observavel nao mudam.

## 6. `CFG_PORTALSAV` — recepção compartilhada

`CFG_PORTALSAV` (default `${RAIZ}/portalsav/atualiza`) **não é área de rascunho de uma
operação**. Quatro módulos depositam lá, em tempos diferentes:

| Quem escreve | O quê | Momento |
|---|---|---|
| `backup.sh:_mover_backup_offline` | backup `<empresa>_<tipo>_<base>_<data>.zip` | fica aguardando envio manual |
| `vaievem.sh` / `biblioteca.sh` | ZIP de biblioteca (`*_<VERSAO>.zip`) | entre o download e o processamento |
| `programas.sh:_processar_reversao_programas` | `<programa>.zip` de reversão | durante a reversão |
| `baixar.sh` | `atualiza.zip` (ou `<zip>.part`) | durante o self-update |

Consequência: **nada pode fazer `rm -rf`/`find -exec rm` no topo desse diretório.** Era
exatamente o que `_limpar_recepcao_atualizacao` fazia no passo 4 (`find -mindepth 1
-maxdepth 1 -exec rm -rf {} +`) — apagava backup offline pendente, ZIP de biblioteca e ZIP
de reversão junto com o resíduo, e ainda imprimia "Diretorio limpo com sucesso". Isso foi
corrigido em `721c108`.

Agora a limpeza remove **só artefatos nominais**, e o que sobrar vai para o log:
1. `<ARQUIVO_ZIP_ATU>` na raiz (self-update online) e dentro de `${ATU_DIR_TEMP}` (offline);
2. `${ATU_DIR_STAGING}` e `${ATU_DIR_TEMP}` inteiros, com guarda contra `$dir == $CFG_PORTALSAV`;
3. `<ARQUIVO_ZIP_ATU><ATU_SUFFIXO_PARCIAL>` — o `.part` de download interrompido (o passo 4
   antigo era o que pegava esse resíduo);
4. **`find` apenas para *listar* o que sobrou** → `_log "AVISO: itens preservados..."`.

Os nomes derivados (`ATU_DIR_TEMP`, `ATU_DIR_STAGING`, `ARQUIVO_ZIP_ATU`,
`ATU_SUFFIXO_PARCIAL`) são validados como `^[A-Za-z0-9._-]+$` **antes** de qualquer remoção:
com `ATU_DIR_STAGING` vazio, `"${CFG_PORTALSAV}/${ATU_DIR_STAGING}"` resolveria para a
própria recepção e o `rm -rf` apagaria tudo.

`programas.sh` tira o nome do temporário da mesma constante (`${ATU_DIR_TEMP}`), não de um
literal repetido — se a constante mudar, os dois lados continuam alinhados.

Essa regra do `rm -rf` não depende mais de disciplina do chamador: `_diretorio_protegido`
(`utils.sh`) mantém a lista dos diretórios compartilhados e o modo `recriar` de
`_garantir_diretorio` **recusa** qualquer um deles, barra final incluída.

## 7. `utils.sh:_garantir_diretorio` — porta única de diretório

Toda criação e validação de diretório do sistema passa por uma função só. Antes havia seis
implementações quase idênticas, cada uma com um bug diferente; agora há uma:

| Antes | Onde | Virou |
|---|---|---|
| `_criar_diretorio_seguro` | `principal.sh` | `_garantir_diretorio` |
| `_validar_diretorio_backups` | `programas.sh` | idem |
| `_validar_diretorio_operacao` | `baixar.sh` | idem |
| `_validar_diretorio_backup` | `arquivos.sh` | idem |
| `_validar_diretorio_trabalho` | `arquivos.sh` | idem |
| `_validar_diretorio_expurgavel` | `arquivos.sh` | idem |
| `mkdir -p` inline | `auth.sh`, `backup.sh` | idem |

`_validar_caminho_seguro` saiu de `vaievem.sh` e foi para `utils.sh` porque
`_garantir_diretorio` precisa dela — `utils.sh` carrega antes, então a dependência continua
apontando para frente e os ~30 call sites antigos não mudaram.

**Modos** (`$2`, padrão `criar`):

| Modo | Faz |
|---|---|
| `verificar` | só valida o caminho; o diretório pode não existir (limpeza de recepção) |
| `validar` | deve existir e ser diretório legível |
| `validar_escrita` | idem + gravável |
| `criar` | `mkdir -p` se faltar; ajusta a permissão **só no diretório recém-criado** |
| `recriar` | `criar` purgando antes — staging/temporário, com guarda de `_diretorio_protegido` |

`$3` é o rótulo usado nas mensagens, `$4` = `silencioso` para quem usa a função como
predicado e já imprime a própria mensagem.

O que o `criar` passou a garantir, e a antiga função não (verificado contra `git show HEAD`):
recusa `../`, metacaracteres de shell e caminho vazio/raiz **antes** de criar; nunca converte
um arquivo em diretório apagando-o; e o `recriar` nunca apaga diretório compartilhado.

O que ele deliberadamente **não** faz é re-permissonar diretório pré-existente. Quem instalou
pode ter escolhido a permissão de propósito — ponto de montagem, volume compartilhado,
diretório de outro dono — e um `chmod 0755` silencioso sobrescreve essa decisão. (Uma versão
intermediária deste refactor fazia o chmod; foi revertida.)

Único ponto com criação de diretório ainda inline: o bootstrap de `principal.sh`, que roda
**antes** do `source` dos módulos e portanto antes de `utils.sh` existir.

`utils.sh` é o **segundo** módulo do `MODULOS_CARREGAR` (logo depois de `constantes.sh`) por
esse motivo: `config.sh:_configurar_diretorios` e `auth.sh` — que roda no próprio `source` —
dependem de `_garantir_diretorio`, e `config.sh` não define nada de que `utils.sh` precise.
Assim a cadeia inteira aponta para frente, sem inversão.

## 8. Diagrama de arquitetura

```mermaid
flowchart TB
    subgraph Entry["Entrada — atualiza.sh (exec, nunca source)"]
        A[atualiza.sh<br/>case: '' / --setup / --cadastro<br/>apaga instalador.sh, exige TTY, Bash>=4]
    end

    subgraph Standalone["Fluxos standalone"]
        S[setup.sh<br/>_carregar_constantes_setup<br/>_configure_ssh_access]
        C[cadastro.sh<br/>_cadastrar_usuario<br/>_alterar_senha]
    end

    subgraph Bootstrap["Bootstrap — principal.sh"]
        P1[mkdir + chmod inline<br/>LIBS_DIR + CFG_DIR + logs<br/>(pré-módulos)]
        P2[source 15 módulos<br/>escopo global, ordem fixa]
        P3[_main<br/>traps EXIT/INT/TERM/HUP<br/>_inicializar_sistema → _login<br/>→ _mostrar_boas_vindas → _validar_ssh → _principal]
    end

    subgraph Fundacao["Fundação"]
        K[constantes.sh<br/>DEFAULT_*, DESTINO_*, SAVISC/REBUILD<br/>C_JUTIL_*, ARQUIVO_ZIP_ATU/ATU_*, LOG_*]
        CFG[config.sh<br/>_carregar_configuracoes<br/>_validar_config_file<br/>_encerrar_programa]
        U[utils.sh<br/>_msg/_log, _check_instalado<br/>_ssh_aceitar_novo, _executar_expurgador_diario<br/>_offline_valido, _validar_backup_entradas_seguras<br/>_garantir_diretorio, _validar_caminho_seguro]
    end

    subgraph Seguranca["Segurança"]
        AUTH[auth.sh<br/>_login, SHA-256, rate limiting<br/>.senhas 0600]
    end

    subgraph Transporte["Transporte — vaievem.sh"]
        V[_validar_caminho_seguro<br/>_montar_cmd_ssh/scp<br/>_receber_scp, _enviar_rsync_lote<br/>_baixar_programas_vaievem]
    end

    subgraph Dominio["Domínio IsCOBOL"]
        PRG[programas.sh<br/>online/offline/pacote<br/>_validar_pre_requisitos_atualizacao<br/>backup + reversão]
        BIB[biblioteca.sh<br/>_salvar_atualizacao_biblioteca<br/>_atualizar_transpc → trans_pc/]
    end

    subgraph Ops["Operações"]
        ARQ[arquivos.sh<br/>expurgo + jutil lote]
        BKP[backup.sh<br/>completo/incremental]
        BX[baixar.sh<br/>self-update online/offline<br/>_limpar_recepcao_atualizacao]
        SIS[sistema.sh<br/>versões + params<br/>_carregar_versao_seguro]
    end

    subgraph UI["Interação"]
        M[menus.sh<br/>_principal + 19 submenus<br/>6 opções + Sair]
        H[help.sh + lembrete.sh + variaveis.sh<br/>manual, notas, consulta]
    end

    A -->|"''"| P1
    A -->|"--setup"| S
    A -->|"--cadastro"| C
    P1 --> P2 --> P3
    P2 -. source .-> K
    P2 -. source .-> CFG
    P2 -. source .-> U
    P3 --> AUTH --> M
    M --> PRG & BIB & BKP & ARQ & BX & H
    PRG <--> V
    BIB <--> V
    BKP <--> V
    BX <--> V
    PRG -->|publica| DEST1[(/u/varejo/man/)]
    BIB -->|publica| DEST2[(/u/varejo/trans_pc/)]
    K --> U --> CFG --> V
    U -.->|valida entradas| PRG
    U -.->|valida entradas| BIB
```

## 9. Cobertura de teste

Doze suítes, todas sem TTY, todas com `set -euo pipefail` — números conferidos em
18/12/2026 contra `bash testes/run_all.sh`:

| Suíte | Módulo | Checks |
|---|---|---|
| `testes/test_sistema.sh` | `sistema.sh` (source isolado) | 16 |
| `testes/test_auth.sh` | `auth.sh` (source isolado) | 63 |
| `testes/test_utils.sh` | `utils.sh` (source isolado) | 80 |
| `testes/test_programas.sh` | `programas.sh` (source isolado) | 30 |
| `testes/test_biblioteca.sh` | `biblioteca.sh` (source isolado) | 43 |
| `testes/test_backup.sh` | `backup.sh` (source isolado) | 56 |
| `testes/test_baixar.sh` | `baixar.sh` (source isolado) | 37 |
| `testes/test_constantes.sh` | `constantes.sh` (source isolado) | 38 |
| `testes/test_config.sh` | `config.sh` (source isolado) | 45 |
| `testes/test_arquivos.sh` | `arquivos.sh` (source isolado) | 42 |
| `testes/test_vaievem.sh` | `vaievem.sh` (source isolado) | 40 |
| `testes/test_principal.sh` | `principal.sh` (ordem de carga + fluxo) | 49 |
| **Total** | | **539** |

`testes/run_all.sh` é o runner: descobre as suítes por glob, roda todas em
sequência e imprime o resumo por suíte mais as falhas detalhadas (sai com 1 se
alguma falhar). Opções: `-v` (saída completa), `-o` (só as que falharam),
`-k <filtro>` (só as que casam com o filtro). Ele não usa `set -e` de propósito:
o objetivo é rodar todas as suítes mesmo quando uma falha, para o relatório
mostrar o estado completo em vez de parar no primeiro problema.

Não há suíte para `setup.sh`, `cadastro.sh`, `help.sh`, `lembrete.sh`, `menus.sh`
e `variaveis.sh`: `setup.sh` e `cadastro.sh` são entry points de configuração (sem harness
próprio), os outros quatro são de apresentação, sem lógica de decisão isolável — nem
`bats`/`trunk`. Mudança de segurança nesses módulos ainda
exige harness descartável **rodado também contra `git show HEAD:<arquivo>`** — é
isso que distingue regressão real de teste que passa nos dois códigos.
`test_sistema.sh` é o modelo para adicionar uma treze: `source` do módulo +
stubs + `falhas` contador.

`testes/test_principal.sh` é o **harness de carga** que a seção "Ordem de carga"
deste documento exige antes de mexer na ordem. Ele:

1. extrai a ordem do `MODULOS_CARREGAR` **do fonte** (nunca de uma cópia);
2. confere a cadeia **estática**: toda chamada em tempo de source (topo do
   módulo) precisa apontar para um módulo já carregado — as únicas três
   referências para trás são as de `constantes.sh` → `_encerrar_programa`, atrás
   do guard "sourced vs executed";
3. confere a cadeia **empírica**: carrega os 15 módulos na ordem extraída, num
   sandbox, e a cada passo confirma que todas as funções dos módulos já
   carregados existem;
4. exercita o fluxo do `_main` (caminho feliz + os três abortos).

Contra `fac4885^` — quando `utils.sh` ainda era o **terceiro** módulo — a suíte
acusa exatamente três checks: a posição de `utils.sh`, a de `config.sh` e a
ausência de `_garantir_diretorio` em `utils.sh`. É a prova de que mexer na
ordem sem rodar o harness quebra em runtime.

Todas as suítes seguem o modelo de `test_sistema.sh` e foram validadas como
guarda de regressão, rodando cada uma contra o código antigo
(`git show <rev>:<módulo>`) num repo-falso com `testes/` do tree atual:

| Revisão antiga | O que faltava | Checks de segurança que falham |
|---|---|---|
| `029be9b^` | portão de pacote inseguro em `programas.sh` | 8/46 |
| `fac4885^` | refactor para `_garantir_diretorio` e ordem de carga | 5/46 |
| `ea2fe57^` | barra de caminho absoluto antes do `unzip -d /` da biblioteca | 5/46 |
| `721c108^` | validação da flag `Offline` | 10/46 |
| `b9f0fef^` | concatenação do diretório temporário na validação | 1/46 |
| `6c08d82^` / `963ef1a^` | **lista de chaves bloqueadas do `.config`** | 17/46 |
| `ccf6434^` | default de `$_SSH_ACEITAR_NOVO` | 1/46 |

O caso `6c08d82^` é o mais eloqüente: contra o parser antigo, `test_constantes.sh`
acusa **23 checks** — o `.config` de então sobrescrevia `PATH`, `SHELL` e
`BASH_ENV` com o valor do atacante (sequestro do interpretador). O teste roda o
parser em sub-shell porque, contra aquela versão, a contaminação derrubava até
o `rm` da limpeza da própria suíte.

Contra `ccf6434^` a verificação `ssh: resultado cacheado reaproveitado` falha —
é ela que prende a leitura de `$_SSH_ACEITAR_NOVO` sem default em
`utils.sh:_ssh_aceitar_novo` (`config.sh` faz `unset -v _SSH_ACEITAR_NOVO` na
limpeza de estado, e `set -u` transformava a leitura em "unbound variable").

`testes/test_biblioteca.sh` não exercita o caminho feliz da extração:
`_reverter_biblioteca_completa` extrai em `/`, então o pacote malicioso do teste
usa a entrada absoluta `/tmp/atualiza_suite_sentinel.txt` — se a validação
regredisse, o arquivo apareceria no `/tmp` e o teste falharia. `testes/test_baixar.sh`
faz o mesmo pelo outro lado: garante que a limpeza da recepção **preserve** o
backup offline pendente, o ZIP de biblioteca e o ZIP de reversão.

Para `utils.sh:_garantir_diretorio` o harness anterior cobriu os 5 modos, as
recusas de caminho perigoso, o arquivo-onde-deveria-ser-diretório, a proteção de
diretório compartilhado e o modo `silencioso` (32 checks). Contra `HEAD` **três**
casos de segurança falham — recusa de `../`, recusa de metacaracteres de shell e
guarda contra `rm -rf` em diretório compartilhado — provando que a mudança não é
só refactor. A ordem de carga foi validada carregando os 15 módulos na ordem real
do `MODULOS_CARREGAR` num sandbox: com a ordem antiga (`config.sh` antes de
`utils.sh`) `_garantir_diretorio` não existe no ponto em que `config.sh` é
carregado.

## 10. Limites conhecidos do índice (para re-gerar com fidelidade total)

- Rodar `gitnexus analyze --pdg` (ou ao menos re-`analyze`) para tentar extrair
  `CALLS` Bash → `processes`/`clusters`; hoje só há `CONTAINS`.
- Reparar FTS no Windows (`analyze --repair-fts` + VC++ Redist/OpenSSL 3) para `query()` voltar a rankear.
- O `graphify-out/GRAPH_REPORT.md` (1 comunidade por módulo, hubs em `menus.sh`) **não existe
  mais no repositório** — a leitura de comunidades foi refeita por leitura direta do código e
  está nas §2 e §8 deste arquivo.
- `README.md` foi refeito em 07/12/2026 (`7f3a66d`) e hoje está alinhado ao código: 18 `.sh`
  em `binarios/` (15 no `MODULOS_CARREGAR` + 3 entry points), 12 suítes, 539 checks.
  Em 18/12/2026 (`c118691`) foi atualizado junto com este arquivo — contagem de checks,
  lista real de chaves bloqueadas, diretórios de runtime e `package.json`.
  Ainda assim, este arquivo e `binarios/` continuam sendo a referência — o `README` resume,
  não descreve fluxo.

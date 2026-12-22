# Estado das contribuições

Os números de bugs abaixo são os do ranking da investigação; não são os números atribuídos pelo GitHub aos PRs.

| Bug | Estado | PR / branch |
| --- | --- | --- |
| 1 — estado residual no hashing | Corrigido e com testes; PR aberto no fork | [PR #2](https://github.com/thiagogenez/IPED/pull/2), `fix/hash-state-after-read-error` |
| 2 — downloads Firefox omitidos | Corrigido e com testes; PR aberto no fork | [PR #1](https://github.com/thiagogenez/IPED/pull/1), `fix/firefox-download-annotation-ids` |
| 3 — seek() em stream limitado | Adiado; reprodução e causa preservadas | [Prova](repros/SeekBoundaryRepro.java), [resultado](evidence/SeekBoundaryRepro.txt) |
| 4 — busca UTF-8 entre blocos | Adiado; reprodução e causa preservadas | [Prova](repros/HexUtf8Repro.java), [resultado](evidence/HexUtf8Repro.txt) |
| 5 — minutos do offset de datas | Adiado; reprodução e causa preservadas | [Prova](repros/DateTimezoneRepro.java), [resultado](evidence/DateTimezoneRepro.txt) |

Os PRs #1 e #2 do fork têm `thiagogenez/IPED:master` como destino. Ainda não foram enviados a `sepinf-inc/IPED`, portanto não representam aceite nem avaliação pela comunidade oficial.

## Validação dos PRs

- Firefox: quatro testes com parser completo. Antes da correção, duas falhas `expected:<3> but was:<0>`; depois, zero falhas. Executado em Java 24.0.1 e novamente em Liberica JDK 11.0.28 Full.
- Hash: seis testes com HashTask/Item reais e digests JDK/Bouncy Castle. Os seis falham na versão original e passam com a correção, em Liberica JDK 11.0.28 Full.
- Maven 3.9.9; build dos módulos necessários via `-am`; `git diff --check` sem problemas. A suíte completa da aplicação e a interface gráfica não foram executadas.
- O teste do hash usou configuração temporária de mirrors para consultar Maven Central no lugar dos repositórios de voz. Versões das dependências e POMs não foram alterados.
- Nenhuma execução do GitHub Actions foi listada para a branch do Firefox na verificação após o push. A validação relatada é local; não foi habilitado nem modificado CI.

Logs: [Firefox antes](evidence/firefox-before.log), [Firefox depois](evidence/firefox-after.log), [Firefox Java 11](evidence/firefox-java11.log), [hash antes](evidence/hash-before.log), [hash depois](evidence/hash-after.log).

Descrições publicadas: [Firefox](prs/firefox.md) e [hash](prs/hash.md).

## Preparação para upstream

A [wiki do IPED](https://github.com/sepinf-inc/IPED/wiki/Contributing) orienta checar issues/trabalho existente, registrar uma issue e usar quatro espaços de indentação. Não existe um template de PR no checkout inspecionado. As descrições adotam título por componente, problema, reprodução, esperado/atual, correção e validação, aproveitando a estrutura de uma contribuição pequena e revisável.

Antes de enviar ao repositório oficial, registrar as duas issues com essas reproduções e relacionar os PRs. Considerar a sobreposição da correção de HashTask com o [PR oficial #2918](https://github.com/sepinf-inc/IPED/pull/2918). Nenhuma issue ou comentário foi publicado no repositório oficial durante esta etapa.

Este registro e as provas dos bugs adiados estão preservados na branch `investigation/forensic-bug-backlog` do fork. Eles não fazem parte dos diffs dos dois PRs de correção.

## Melhorias após revisão crítica

- PR #1: adicionados dois controles negativos de anotações alheias nos IDs 3/4. Seis testes passam; os dois novos detectam uma consulta deliberadamente incorreta que aceita também os IDs numéricos. SQL de produção preservada.
- PR #2: corrigida espera infinita caso execute lance Error antes de iniciar um update. Contagens de submissões falhas e ainda não tentadas são liberadas; tarefas aceitas terminam antes da limpeza e da propagação do Error. Os dois novos cenários fatais deram timeout antes do ajuste; todos os nove testes passam depois, incluindo rejeição normal e três algoritmos simultâneos.
- Maven 3.9.9 / Liberica JDK 11.0.28 Full. Nenhum esgotamento real de recursos, alteração do pool global ou teste de GUI. Logs desta rodada estão em evidence/iped-*-revision-*.log.

## Issue existente #2940 — cache de regex

**Aceita no upstream.** O [PR upstream #2971](https://github.com/sepinf-inc/IPED/pull/2971) foi aprovado e mergeado por wladimirleite em 22 de dezembro de 2026 (merge `8fbfde3`), fechando a [issue #2940](https://github.com/sepinf-inc/IPED/issues/2940). Commit original `cea9fc1`. O [PR #3 do fork](https://github.com/thiagogenez/IPED/pull/3) havia sido substituído pelo PR oficial. Publicação autorizada pelo usuário após a validação ampliada.

Antes do merge, o mantenedor adicionou dois commits à branch:

- `0ace5a7` — merge do master para resolver conflitos com o upgrade para Java 25. Do master ficaram a serialização Java no lugar de FST, o novo arquivo `regexAutomata-v2.cache` e a liberação dos autômatos após a união. Do PR ficaram as falhas de cache não fatais, a escrita em arquivo temporário com substituição atômica, a checagem de tamanhos e a publicação do cache apenas quando completo. O carregamento passou a tratar também `ClassNotFoundException`.
- `3e85138` — limpeza de arquivos `regexAutomata-*.tmp` com mais de 24 horas no próximo salvamento, cobrindo processos encerrados durante a escrita. Inclui um teste novo.

Segundo a revisão, a correção continua necessária após o upgrade: três dos dez testes originais falham no master com Java 25 (local de cache não gravável, `StackOverflowError` ao salvar e tamanho inválido causando `OutOfMemoryError`). Na branch final, os onze testes passam. Thiago agradeceu em [comentário no PR](https://github.com/sepinf-inc/IPED/pull/2971#issuecomment-7972234007).

Após o merge, o `master` do fork foi sincronizado com o upstream e a branch `fix/regex-cache-failure` foi removida, local e no fork. A branch `validation/regex-cache-windows` foi mantida, pois a descrição do PR aponta para ela.

Os números abaixo descrevem a validação original, em JDK 11, antes dos commits do mantenedor.

Antes: dez testes, seis erros. Depois: dez testes sem falhas ou erros; incluindo validadores próximos, 71 testes passaram em Maven/JDK 11. Cache corrompido é reconstruído; gravação temporária e substituição atômica preservam o cache anterior; falhas do cache não impedem matching. SOE controlado no limite de serialização; outros erros fatais continuam propagando.

Descrição: [regex-cache.md](prs/regex-cache.md). Logs: [antes](evidence/regex-cache-before.log), [depois](evidence/regex-cache-after.log), [validadores](evidence/regex-cache-validation.log). Nesta rodada inicial, GUI, Windows e configuração grande do autor não foram executados; a validação Windows posterior está registrada abaixo.

### Validação ampliada da #2940

Concluída: mesmos dois erros SevenZip no master/macOS; verify aprovado excluindo só essa classe (279 aprovados, 15 ignorados); dez testes Windows aprovados; quatro processamentos sintéticos Windows com resultado idêntico no índice. [Relatório e evidências](evidence/regex-cache-full-validation/README.md). [Execução Windows](https://github.com/thiagogenez/IPED/actions/runs/34719146467). Código do PR preservado, CI em branch separada.

## Investigação separada — SevenZip no macOS ARM64

O usuário decidiu tratar esta incompatibilidade separadamente da #2940. Os testes `SevenZipParserTest.testSevenZipRAR5Parsing` e `testSevenZipRAR5Embedded` falham também no master, com os mesmos erros de inicialização da biblioteca nativa. Evidências no [relatório de validação](evidence/regex-cache-full-validation/README.md).

Próximo passo: verificar a política de suporte a macOS ARM64, issues/PRs existentes e disponibilidade de binários SevenZip compatíveis; reproduzir de forma isolada antes de propor atualização de dependência ou outra correção. Ainda não há solução validada nem issue/PR aberto para este trabalho. Ignorar os testes não corrige a incompatibilidade.

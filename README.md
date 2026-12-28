# etl_cooperativas_brasileiras
Repositório de estudos em engenharia de dados: pipeline ETL em construção para dados de cooperativas de crédito do Banco Central do Brasil (BCB). Em desenvolvimento!.


## Fluxo de branches e versionamento

Este repositório adota um fluxo de integração em duas etapas, com uma branch de
estabilização (`main-test`) entre o desenvolvimento e a produção (`main`).

### Branches permanentes

| Branch      | Papel                                                                     |
| ----------- | ------------------------------------------------------------------------- |
| `main`      | Código estável e versionado. Só recebe código já validado em `main-test`. |
| `main-test` | Branch de integração e testes. Espelha `main` no início de cada ciclo.    |

> `main-test` nasce como cópia exata de `main` e serve de base para **todas** as
> branches de tarefa. Nenhuma tarefa deve ser derivada diretamente de `main`.

### Branches de tarefa (curta duração)

Toda alteração nasce de `main-test` e segue a nomenclatura:

```
<tipo>/<descricao-curta>
```

Tipos sugeridos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`.

Exemplos:

```
feat/ingestao-bcb-cooperativas
fix/corrige-parsing-csv
docs/atualiza-readme
```

### Versionamento (SemVer)

O repositório segue [SemVer](https://semver.org/lang/pt-BR/): `MAJOR.MINOR.PATCH`.

| Incremento | Quando aplicar                                                                          |
| ---------- | --------------------------------------------------------------------------------------- |
| **MAJOR**  | Mudanças incompatíveis na estrutura de dados, no schema de saída ou na API do pipeline. |
| **MINOR**  | Nova funcionalidade compatível (ex.: nova etapa de ETL, novo dataset).                  |
| **PATCH**  | Correções e melhorias compatíveis (bugfix, ajuste de documentação).                     |

A versão é definida no merge de `main-test` → `main` (ver fluxo abaixo).

### Fluxo de PR (Pull Request)

1. **Criar branch de tarefa** a partir de `main-test`:
   ```bash
   git switch main-test
   git pull
   git switch -c feat/minha-tarefa
   ```

2. **Desenvolver e commitar** seguindo a convenção de commits do projeto.

3. **Abrir PR da tarefa → `main-test`**
   - Título no formato `<tipo>: <descricao>`
   - Descrever a mudança e o impacto no pipeline
   - Aguardar revisão/aprovação

4. **Validar em `main-test`**
   - Executar o pipeline e os testes de ponta a ponta
   - Havendo problemas, abrir novo PR de fix contra `main-test`

5. **Abrir PR de release: `main-test` → `main`**
   - Informar o tipo de incremento (**MAJOR** / **MINOR** / **PATCH**)
   - Atualizar a versão no README/changelog junto com o merge
   - Após o merge, sincronizar `main-test` com `main` (ver abaixo)

### Diagrama do fluxo

```mermaid
gitGraph
   commit id: "v0.1.0"
   branch main-test
   checkout main-test
   branch feat/etapa-extract
   commit id: "extract"
   commit id: "testes"
   checkout main-test
   merge feat/etapa-extract
   branch fix/schema
   commit id: "fix"
   checkout main-test
   merge fix/schema
   checkout main
   merge main-test tag: "v0.2.0 (MINOR)"
   checkout main-test
   merge main
```

### Sincronização após release

Depois do merge `main-test` → `main`, a `main-test` precisa incorporar o commit de
versão gerado em `main`, para não divergir:

```bash
git switch main-test
git merge main
```

Isso mantém `main-test` como cópia atualizada de `main` + as tarefas em andamento.

### Boas práticas

- Nunca commitar diretamente em `main` ou `main-test`.
- Uma tarefa = uma branch = um PR.
- Manter branches de tarefa curtas e rebaseadas em `main-test` antes do merge.
- Atualizar a versão **apenas** no PR de release (`main-test` → `main`).
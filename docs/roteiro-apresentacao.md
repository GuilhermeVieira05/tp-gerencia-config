# Roteiro da apresentação (máximo 10 minutos)

Os tempos abaixo são **metas**, não medições: ainda não houve ensaio cronometrado. Eles são os mesmos que aparecem no canto de cada slide. As metas somam **9:20**, o que deixa cerca de 40 s de folga para troca de falante e para o cold start do Render.

Divisão definida pelo grupo, com três regras: cada slide tem **um apresentador só**, cada pessoa fala **uma vez, num bloco seguido**, e cada pessoa fala da parte que fez.

| Meta | Slides | Conteúdo | Quem fala |
|---|---|---|---|
| 0:00–0:40 | 1–2 | Abertura; projeto, stack, 12 arquivos, 36 funções, 194 testes | Marcos |
| 0:40–2:00 | 3 | Plano: ICs, SemVer, tags, baselines, rastreabilidade | Gabriela |
| 2:00–2:40 | 4 | Fluxo de mudança e CCB: **definido × praticado** (sem reviews até o #18; proteção ativa desde 23/11) | Rafael |
| 2:40–3:20 | 5 | Tecnologias e os 3 níveis de teste | Carlos |
| 3:20–4:50 | 6 | Pipeline: Commit → Aceitação → Lançamento; entrega × implantação contínua; artefato único | Guilherme |
| 4:50–8:00 | 7–8 | Demonstração (abaixo); release, rollback, backup e auditorias | Bernardo |
| 8:00–9:20 | 9–10 | Lições aprendidas; fechamento e perguntas | Mateus |

## O que cada um fala

- **Marcos (slides 1–2, 40 s):** apresenta o grupo e a API de tarefas (TypeScript, Node 20, Express; dados em memória porque o foco é GC). Fala dos requisitos: 12 arquivos (mín. 10), 36 funções (mín. 20) e 194 testes, contados pela AST com `scripts/contar-requisitos.js`. Arquitetura em duas camadas: domínio e HTTP.
- **Gabriela (slide 3, 1:20):** 18 ICs mais os itens derivados (imagem e Release). SemVer com a versão só no `package.json`, e a tag anotada `vX.Y.Z` como baseline. Conventional Commits e branches `autor/assunto`. Rastreabilidade: issue → branch → PR → commit → tag → imagem `:X.Y.Z` → Release → Render. Baselines `v0.1.0` a `v0.1.2` e `v1.0.0`.
- **Rafael (slide 4, 40 s):** fluxo de mudança e CCB (quórum 3, o autor não vota, 2 aprovações para contrato, pipeline, Dockerfile ou baseline). Admitir o desvio: sem review registrada até o PR #18, que teve a primeira review (dele), e proteção da `main` só desde 23/11.
- **Carlos (slide 5, 40 s):** o porquê de cada tecnologia (lockfile → build reproduzível, Actions junto do código, Docker multi-stage) e os 3 níveis de teste: unidade (117), integração (55) e aceitação (22).
- **Guilherme (slide 6, 1:30):** quando cada etapa roda (push e PR: Commit + Aceitação; tag: as três), `needs` bloqueando as seguintes, e o que cada etapa faz. A imagem é construída uma vez na Aceitação e o Lançamento confere o ID. A tag é a decisão humana (entrega contínua).
- **Bernardo (slides 7–8, 3:10):** a demonstração abaixo (cerca de 2:30) e, no slide 8, a imagem `X.Y.Z` imutável, o rollback pela imagem anterior do GHCR, o backup com recuperação testada e as 3 auditorias, corrigidas no PR #18.
- **Mateus (slides 9–10, 1:20):** as três lições (re-run do Lançamento → idempotência; imagem testada ≠ publicada → artefato único; plano × prática → auditoria). No fechamento, o resumo (CI/CD completo, 3 níveis de teste, deploy que confere a versão, release final `v1.0.0`) e a abertura para perguntas.

## Antes de começar (5 minutos antes)

- [ ] `curl https://tp-gerencia-config.onrender.com/health` para acordar o Render (cold start de até ~1 min).
- [ ] Abas abertas: [execução verde da tag `v1.0.0`](https://github.com/GuilhermeVieira05/tp-gerencia-config/actions/runs/45300947292) · [execução vermelha, PR #15](https://github.com/GuilhermeVieira05/tp-gerencia-config/actions/runs/45093573497) · [Releases](https://github.com/GuilhermeVieira05/tp-gerencia-config/releases) · [Settings → Branches](https://github.com/GuilhermeVieira05/tp-gerencia-config/settings/branches) (só o dono) ou `docs/evidencias/protecao-main.png`.
- [ ] Docker Desktop aberto e `npm ci` feito, para o plano B.

## Demonstração (slide 7, Bernardo)

1. **Verde:** abrir a execução da tag `v1.0.0`; mostrar as três etapas verdes e, no log do Lançamento, os IDs "testada na Aceitação" e "carregada no Lançamento" iguais.
2. **Vermelha:** abrir o PR #15 (**um PR, não a `main`**): Commit ❌, Aceitação e Lançamento *skipped*.
3. **No ar:** `curl .../health` no Render. A resposta esperada é `{"status":"ok","version":"1.0.0"}` (conferida em 28/11); se vier outra versão, não prometa a versão em produção.
4. **Imagem:** `docker run` da imagem do GHCR, se houver rede.

**Plano B** (CI ou rede fora): execuções já concluídas nas abas acima e `./scripts/demo-local.sh`, que repete a Aceitação localmente (imagem, contêiner, `/health`, 22 cenários). Gravação em vídeo: **não existe ainda**; se o grupo gravar, guardar fora do zip.

## Perguntas que qualquer um deve saber responder

Banco completo no Anexo B da fonte da verdade (`TP1_..._FONTE_DA_VERDADE.md`). As mais prováveis, com a resposta real do projeto:

1. **A `main` é protegida?** Sim, desde 2026-11-23: PR com 1 aprovação e checks `Etapa de Commit` e `Etapa de Aceitacao`; o administrador pode contornar PR, aprovação e checks. Antes disso, não era.
2. **Quem revisou os PRs?** O Rafael revisou o #18 e o #20; os PRs #1 a #7 e #13 a #16 não têm review registrada.
3. **Um commit na `main` vai à produção?** Não. Roda Commit e Aceitação; só a tag `vX.Y.Z` dispara o Lançamento (entrega contínua).
4. **A imagem lançada é a testada?** Sim: construída uma vez na Aceitação, e o Lançamento compara o ID antes de publicar. O `tsc` do Commit só valida a compilação.
5. **Integração integra com quê?** Camadas reais (HTTP, serviço, repositório em memória); não há banco.
6. **O health-check prova a versão em produção?** A partir da `v1.0.0`: `/health` informa `version` e o `deploy.sh` só aceita o deploy quando ela confere. Nas releases `v0.1.0` a `v0.1.2` provava só que a aplicação estava no ar.

## Ensaio

- [ ] Ensaio 1 cronometrado: ____ min ____ s
- [ ] Ensaio 2 cronometrado (com troca de falantes): ____ min ____ s
- [ ] Todos responderam às perguntas acima sobre o projeto inteiro

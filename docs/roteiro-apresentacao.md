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

## Falas

É um texto de apoio, para cada um falar do seu jeito, sem decorar. O tamanho já cabe no tempo de cada um, numa fala em ritmo normal.

### Marcos · slides 1–2 (40 s)
> Boa noite. A gente é o grupo do Guilherme, Marcos, Carlos, Mateus, Bernardo, Gabriela e Rafael. O sistema que escolhemos é uma API de tarefas: dá pra criar tarefa, filtrar, mudar o status e ver um resumo. O projeto é nosso, não é cópia de nenhum repositório público. É TypeScript com Node 20 e Express, e os dados ficam em memória, porque o objetivo era a gerência de configuração, não o sistema. O enunciado pedia 10 arquivos e 20 funções. Temos 12 arquivos e 36 funções, contados por um script que lê o código pelo compilador, e 194 testes no total.

### Gabriela · slide 3 (1:20)
> O plano começa pela identificação. Listamos 18 itens de configuração: código, testes, Dockerfile, o workflow do pipeline e a documentação. Além deles, tem os itens que o pipeline gera, que são a imagem Docker e a Release.
>
> Para versionar, usamos SemVer, e a versão fica num lugar só, no `package.json`. Cada versão liberada vira uma tag anotada, `v` mais o número, e essa tag é a nossa baseline. Tivemos quatro: da `v0.1.0` até a `v0.1.2`, e a final, `v1.0.0`.
>
> Nos nomes, os commits seguem o Conventional Commits, com `feat`, `fix` e `docs`, e as branches são nome da pessoa, barra, o assunto.
>
> Com isso dá pra rastrear uma mudança do começo ao fim: a issue vira branch, a branch vira PR, o PR entra na `main`, a tag gera a imagem com o mesmo número, e dentro da imagem fica o SHA do commit. Olhando o que está rodando no Render, a gente chega no commit que gerou aquilo.

### Rafael · slide 4 (40 s)
> Esse é o fluxo que o plano define para uma mudança: abre issue, o CCB faz a triagem, a pessoa cria a branch e abre o PR, o pipeline tem que passar e alguém que não é o autor revisa. O CCB precisa de três pessoas e o autor não vota. Se a mudança mexe no pipeline, no Dockerfile ou numa baseline, precisa de duas aprovações.
>
> Mas na prática não foi assim desde o início. Do PR 1 ao 16, ninguém revisou. Quem segurava era o pipeline. A primeira review foi a minha, no PR 18, e a proteção da `main` só foi ligada no dia 23. O plano registra as duas coisas: o que foi definido e o que aconteceu.

### Carlos · slide 5 (40 s)
> As escolhas de tecnologia. Git e GitHub, porque ali ficam o histórico, os PRs e as releases. O build usa `npm ci`, que instala exatamente o que está no lockfile, então o build sai igual em qualquer máquina. Os testes são em Jest, em três níveis: 117 de unidade, 55 de integração usando o supertest, sem subir servidor, e 22 de aceitação. O pipeline está no GitHub Actions, junto com o código. O empacotamento é Docker em dois estágios: a imagem final leva só o necessário para rodar e não roda como root. Ela vai pro registro do GitHub e o Render roda essa imagem.

### Guilherme · slide 6 (1:30)
> O pipeline tem três etapas. Todo push e todo PR rodam as duas primeiras. A terceira só roda quando criamos uma tag. E uma etapa só começa se a anterior passou.
>
> A primeira é a de Commit: instala as dependências, compila e roda os testes de unidade e de integração. Se um teste quebra, para aqui.
>
> A segunda é a de Aceitação. Ela constrói a imagem Docker, sobe um contêiner e testa a API de fora, mandando requisição HTTP como um usuário faria. Assim ela pega problema que só aparece na imagem, como um arquivo que ficou de fora do Docker ou uma porta errada.
>
> A terceira é o Lançamento. Ela pega a mesma imagem que foi testada e confere o ID antes. Depois publica no registro do GitHub, cria a Release e faz o deploy no Render. Por último, chama o `/health` e confere se a versão que está no ar é a nova.
>
> A gente escolheu entrega contínua, não implantação contínua: merge na `main` não vai pra produção sozinho. Quem decide é a pessoa que cria a tag. E os segredos do deploy ficam no GitHub, não no código.

### Bernardo · slides 7–8 (3:10)
**Demonstração** (vai falando enquanto mostra a tela):
> [Aba da execução da `v1.0.0`] Essa é a execução da tag `v1.0.0`, que é a nossa versão final. As três etapas passaram. [Abre a Aceitação] Aqui estão os 22 testes de aceitação rodando contra o contêiner.
>
> [Abre o Lançamento e procura os IDs] Aqui o Lançamento mostra o ID da imagem testada e o da imagem que ele vai publicar. São iguais, então o que foi pra produção é exatamente o que foi testado.
>
> [Aba do PR 15] Esse PR a gente fez de propósito pra quebrar um teste. A etapa de Commit falhou, e a Aceitação e o Lançamento nem rodaram. E isso aconteceu num PR: a `main` continuou verde.
>
> [Terminal] Agora o sistema no ar. [`curl .../health`] Ele responde ok e a versão 1.0.0, a mesma da tag.
>
> [Se tiver rede] E essa é a mesma imagem baixada do registro e rodando aqui na máquina.

**Release, backup e auditoria:**
> Cada release gera uma imagem com o número da versão, e essa imagem não muda mais. Se der problema, o rollback é mandar o Render subir a imagem anterior. O backup é o próprio GitHub, mais o clone de cada um e uma cópia espelho antes de cada tag. A gente testou: restauramos a `v0.1.1` a partir da cópia, compilou e os 171 testes passaram.
>
> Também fizemos três auditorias comparando o plano com o que estava no repositório. Elas acharam coisa real: a Aceitação ainda não estava na `main`, a imagem era construída três vezes, a `main` não tinha proteção e o `/health` não mostrava a versão. Tudo isso foi corrigido no PR 18.

### Mateus · slides 9–10 (1:20)
**Lições aprendidas:**
> Quatro coisas que a gente faria diferente. Um: rodar de novo o pipeline da `v0.1.0` quebrava, porque a Release já existia. Corrigimos, mas devíamos ter testado antes da primeira tag. Dois: a imagem era construída três vezes, então a de produção não era a testada. Hoje é uma vez só. Três: o plano dizia que a `main` era protegida, e não era, e foi a auditoria que pegou. Quatro, essa eu vivi: meu teste de aceitação dependia das rotas do Carlos, que ainda não existiam. Resolvemos fixando a tabela de rotas como contrato, e devíamos ter combinado isso antes de dividir o trabalho.

**Fechamento:**
> No fim, temos um pipeline que compila, testa em três níveis, empacota e faz o deploy, e só libera quando a versão no ar confere com a tag. O plano descreve o que existe de verdade, e passou por auditoria. A versão final é a `v1.0.0`, e o link do repositório e do sistema estão no slide. É isso, obrigado. Alguma pergunta?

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

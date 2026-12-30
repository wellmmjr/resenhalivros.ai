# resenhalivros.ai — TCC FIAP MBA

Repositório único do TCC: specs, arquitetura, código e documentação ficam aqui.

## O produto em uma frase

Responder, para leitores brasileiros frequentes (7+ livros/ano), **"esse livro específico que encontrei é pra mim?"** — com um match score e uma explicação comparativa nomeada ao histórico real de leitura ("é como X, não como Y, porque Z").

### Diferenciais (sustentados no Entregável 1)
1. Avaliação pontual de **título arbitrário trazido pelo usuário**: os concorrentes só avaliam o que eles mesmos recomendam.
2. **Explicação comparativa nomeada** a livros do histórico do usuário.
3. **PT-BR first**: nenhum dos 8 concorrentes analisados atende o Brasil.

### Princípios de produto já registrados
- O match **pende para o lado otimista**: o público tem aversão a falso negativo ("na dúvida, eu não prossigo").
- **Estilo de escrita/prosa** pesa tanto quanto o tema. **Momento/mood** também aparece como fator.
- **Sem spoiler**, sempre.
- Dois subpúblicos com a mesma dor: quem não usa ferramenta de tracking (38% da amostra) e quem usa Goodreads/Skoob/StoryGraph.
- Amostra da pesquisa é pequena (13 respostas): separar sempre o que é **evidência** do que é **hipótese**.

### Fontes de verdade
| Arquivo | Conteúdo |
|---|---|
| `.spec/proposta-de-valor-resenhalivros/spec.md` (= `01_entregavel.pdf`) | Entregável 1: problema, hipóteses, pesquisa, recorte |
| `Entregavel_Parcial_02_FIAP (1).pdf` | Guia do Entregável 2: persona, proposta de valor, VPC, BMC, jornada, diferenciais/canais |
| `Resultado de pesquisa/Pesquisa de hábitos de leitura (Responses).xlsx` | 13 respostas brutas da pesquisa |
| `AI/gemini-conversation.txt` | Ideias iniciais do motor de NLP (SBERT + estilometria, taxonomia hierárquica por nicho) |
| `.spec/determina-perfil-usuario/spec.md` | Primeira spec funcional (perfil de leitura) |

## O time

O **usuário é o time de produto**: faz os pedidos, responde às perguntas e aprova os marcos. A **sessão principal do Claude é o orquestrador**: conversa com o usuário, aciona os agentes e passa o trabalho de um para o outro.

| Agente | Papel | Produz |
|---|---|---|
| `po` | Lapida a solução, escreve specs e critérios de aceite, artefatos de produto do TCC | `.spec/<feature>/spec.md`, `docs/produto/` |
| `ux` | Fluxos, telas, estados, microcopy, design system | `.spec/<feature>/ux.md`, `docs/ux/` |
| `arquiteto` | Arquitetura de ponta a ponta, ADRs, contratos | `docs/arquitetura/`, `docs/contratos/`, `.spec/<feature>/design.md` |
| `tech-lead` | Quebra em tarefas, distribui entre os devs, revisa as entregas | `.spec/<feature>/tasks.md`, `.spec/<feature>/revisao.md` |
| `dev-backend-java` | Microsserviços Spring Boot, BFFs Camel, gateway, eventos, bancos, docker compose | `Apps/backend-microsservices/`, `Apps/databases/` |
| `dev-frontend-angular` | Shell + micro-frontends Angular | `Apps/frontend/` |
| `dev-ios` | App iOS nativo (Swift/SwiftUI) | `Apps/ios/` |
| `dev-android` | App Android nativo (Kotlin/Compose) | `Apps/android/` |
| `engenheiro-ia` | Motor de análise literária, perfil de leitura, match e explicação | `AI/`, serviço de match, `.claude/skills/livro-individual-*` |
| `especialista-literatura` | Regras de negócio literárias do motor: taxonomia; o que define cada nicho, gênero, subgênero, forma de narração, desenvolvimento da história, estilo e mood; **limiares de fronteira** (quando um romance passa a ser drama); livros de referência e gravidade das confusões para o leitor. Julga divergências e **aprova** cada discriminador. Revisão literária e anti-spoiler. Não define métricas técnicas | `AI/literatura/`, anotações e pareceres em `AI/avaliacao/` |
| `qa` | Estratégia e plano de testes, automação, validação dos critérios de aceite | `.spec/<feature>/qa.md`, `docs/qa/`, suítes de teste |

**Limite importante:** um subagente não aciona outro. O `tech-lead` *planeja e distribui* em `tasks.md`; quem dispara cada dev é o orquestrador, seguindo esse plano. Toda passagem de bastão entre agentes acontece **por arquivos** (`.spec/`, `docs/`). Cada agente começa sem o contexto da conversa, então o pedido ao agente precisa citar os arquivos e os IDs de tarefa.

## Fluxo de uma feature (spec-driven)

```
pedido do time de produto
  → po: spec.md ................................................ ✋ aprovação
  → ux: ux.md  ∥  arquiteto: design.md (+ ADRs/contratos) ...... ✋ aprovação
  → tech-lead: tasks.md (ondas de tarefas por agente)
  → devs / engenheiro-ia: uma onda por vez, em paralelo dentro da onda
  → qa: qa.md + testes  →  tech-lead: revisão
  → ajustes (novas tarefas) até aprovar → resumo ao time de produto
```

Regras do orquestrador:
- Não pular os marcos ✋: spec e design só seguem com o "ok" do usuário.
- Ao acionar um agente, passar: slug da feature, arquivos de entrada, ID da tarefa (para devs) e o que se espera de volta.
- Tarefas da mesma onda rodam em paralelo. A próxima onda só começa quando a anterior termina.
- Só o orquestrador atualiza o status em `tasks.md` (evita escrita concorrente dos devs).
- Perguntas que um agente devolver vão para o usuário. A resposta volta para o **mesmo** agente (SendMessage), que mantém o contexto.
- **Trilha rápida:** bug ou ajuste pequeno, sem impacto de produto nem de arquitetura → direto ao `tech-lead` (ou ao dev, se trivial) e depois `qa`.
- **Especialista de literatura como apoio de domínio:** acionar quando a spec depender de "como o leitor percebe um livro", quando o UX precisar de vocabulário ou de livros de exemplo, antes do `engenheiro-ia` implementar qualquer discriminador (as regras literárias vêm primeiro; as métricas técnicas são do engenheiro), no julgamento das divergências e na aprovação de cada discriminador (nenhum entra no match sem o aprovado dele) e na avaliação das explicações geradas, junto com o `qa`.

## Diretrizes de arquitetura (ponto de partida; o arquiteto formaliza em ADRs)

Objetivo: **sofisticado, mas não complexo**. Mostrar na banca uma arquitetura moderna e bem justificada, sem peças que não paguem o próprio custo.

- **Backend:** Java (LTS) + Spring Boot. Microsserviços por bounded context, banco por serviço (PostgreSQL).
- **Entrada:** API Gateway (Spring Cloud Gateway) → **BFFs com Apache Camel** (um para web, um para mobile) → microsserviços. O BFF orquestra, agrega e adapta; não tem regra de negócio.
- **Orientação a eventos:** os serviços se comunicam por eventos de domínio através de um broker. Chamada síncrona entre serviços é exceção justificada.
- **Front-end:** Angular com **micro-frontends** (shell + remotes).
- **Mobile:** iOS nativo (Swift/SwiftUI) e Android nativo (Kotlin/Jetpack Compose), ambos via BFF mobile.
- **IA:** o motor de match é o coração do produto e merece um ADR próprio.

Orçamento de complexidade (só muda com ADR aprovado pelo time de produto):
- MVP com no máximo ~4 microsserviços de domínio, 1 gateway, 2 BFFs, 1 broker, shell + 2–3 micro-frontends.
- Tudo sobe localmente com um `docker compose up`. Kubernetes não é requisito.
- Cada peça precisa de uma justificativa que caiba em um parágrafo de ADR.

## Estrutura do repositório

A base de código já existe em `Apps/` (uma pasta por tecnologia) e o trabalho de IA fica em `AI/`. O arquiteto detalha os nomes internos (serviços, MFEs) na visão geral da arquitetura.

```
.spec/<feature>/               spec.md, ux.md, design.md, tasks.md, qa.md, revisao.md
docs/produto/                  persona, proposta de valor, VPC, BMC, jornada, backlog
docs/ux/                       design system, tokens, protótipos
docs/arquitetura/              visao-geral.md, adr/NNNN-titulo.md
docs/contratos/                openapi/*.yaml, asyncapi/*.yaml
docs/qa/                       estratégia de testes

Apps/backend-microsservices/   um subdiretório por componente Spring Boot:
                               gateway, bff-web e bff-mobile (Camel), microsserviços de domínio
Apps/databases/                bancos: containers, extensões (ex.: pgvector), scripts de init e seeds
                               (migrations de schema ficam no serviço dono do banco, via Flyway)
Apps/frontend/                 workspace Angular (shell + MFEs + libs compartilhadas)
Apps/ios/                      app iOS
Apps/android/                  app Android
Apps/docker-compose.yml        sobe o ambiente inteiro localmente

AI/                            pesquisa e engenharia de IA: experimentos, prompts, datasets
                               de avaliação (golden set), pipeline offline de ingestão/vetorização,
                               documentação do modelo. O código que serve o match em runtime é um
                               microsserviço em Apps/backend-microsservices/ como os demais.
AI/literatura/                 taxonomia, regras literárias dos discriminadores (discriminadores/<slug>.md) e
                               vocabulário do leitor (dono: especialista-literatura)
```

## Convenções
- Documentação, specs, textos de interface e mensagens de commit em **PT-BR**. Identificadores de código em inglês.
- Commits no padrão Conventional Commits (`feat(match): ...`), e só quando o usuário pedir.
- Contract-first: contratos em `docs/contratos/` antes da implementação. Mudar um contrato exige avisar o `tech-lead`.
- Nenhum segredo no repositório: variáveis de ambiente + `.env.example`.
- Dados de leitura do usuário são dados pessoais (LGPD). Texto integral de obras protegidas por direito autoral não é armazenado.

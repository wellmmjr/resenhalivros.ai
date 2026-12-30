# resenhalivros.ai — Consolidado do Notion

> Transcrição integral do espaço Notion do projeto **resenhalivros.ai** (TCC FIAP).
> Workspace: *Bianca Shiromoto's Notion* (acesso como convidado).
> Data da extração: 29/12/2026.

**Estrutura do espaço:**

- `resenhalivros.ai` (página raiz)
  - 1. Pesquisa & validação de problema *(seção na própria página raiz)*
  - 2. Proposta de valor & business model *(seção + subpágina)*
    - 🔎 Evidência: teste de uso do Bookwise
  - 2º entregável *(subpágina)*

---

# Página: resenhalivros.ai

**Links externos**

- 📝 [Formulário para pesquisa de hábitos de leitura](https://docs.google.com/forms/d/1v0TdGHOkETwBWQhr4rvFeA3ZAZPd1BTiVkMhmCMHMmI/edit)
- 🐙 [Repo com POC](https://github.com/wellmmjr/resenhalivros.ai)

**Anexos na raiz**

- `01_entregavel.pdf` — 298.9 KiB
- `resenhalivros_codificacao_v2_1.xlsx` — 17.5 KiB

---

## 1. Pesquisa & validação de problema

**Anexo:** `Entregavel_Parcial_01_FIAP.pdf` — 75.5 KiB

> O problema investigado é real, relevante e merece ser resolvido?

### ⚠️ Atualização e correção de contagem na Seção 2, item 1

### ⚠️ Atualização sobre concorrentes (25 a 30/10/2026)

Um teste de uso do Bookwise mostrou que ele avalia um título trazido pelo usuário e, com histórico cadastrado, cita livros lidos pelo nome (segundo a pessoa do grupo, a função surgiu em fevereiro de 2026, só para o plano Plus, e depois foi liberada ao público geral; sem fonte pública verificada. A análise do item 4, feita pelo site do Bookwise, não identificou essa função). Por isso, as frentes 1 (avaliação pontual de título arbitrário) e 2 (explicação comparativa nomeada) do diferencial descrito no item 4 deixam de valer para o Bookwise. A frente 3 (mercado PT-BR) não está validada: a interface e a explicação do Bookwise estão só em inglês, mas não sabemos se o público aceitaria ler em inglês (hipótese A, Seção 2, item 7). O site do Readwell descreve Match Score personalizado para cada livro; não foi confirmado, porque o app estava indisponível para teste. O texto original da Seção 1 foi mantido como entregue. Evidência e detalhes: Seção 2, item 7, e subpágina "Evidência: teste de uso do Bookwise".

### 1. Contexto e dor: qual situação está sendo investigada e por que chamou a atenção?

Leitores frequentes não têm uma forma confiável de avaliar se aquele título combina com o próprio gosto antes de investir tempo nele.

Além disso, as ferramentas de tracking de leitura hoje disponíveis (Goodreads, StoryGraph, Skoob) resolvem bem o registro de leitura e a recomendação genérica a partir de um perfil ("me dê livros parecidos com o que já li"), mas não respondem à pergunta pontual "esse livro específico que encontrei é pra mim?". Assim, a decisão acaba dependendo de sinopse, nota média agregada (que mistura públicos muito diferentes) ou resenha de terceiros sem relação com o gosto de quem está decidindo.

Consequência hipotética: decisões de leitura tomadas com informação frágil, levando a abandono de livros no meio, arrependimento de tempo investido, ou o oposto (deixar de lado livros que a pessoa teria gostado por falta de sinal de confiança na hora da escolha).

→ Ver item 6: a pesquisa primária ajustou parte desse enquadramento (o achado central não foi desconfiança nas ferramentas existentes, e sim ausência delas para boa parte da amostra).

### 2. Hipóteses: o que vocês acreditavam antes de iniciar a investigação?

- Leitores decidem se vão ler um livro específico principalmente por sinopse/nota agregada, e não por combinação com o próprio histórico de gosto.
- As ferramentas atuais (Goodreads, StoryGraph, Skoob) são usadas para registro, mas não são a fonte de confiança na hora de decidir sobre um título específico. → ajustada no item 6: achado real foi ausência de ferramenta para 38% da amostra, não desconfiança de quem usa.
- Abandonar livros gera um sentimento negativo e pode levar o leitor a demorar mais ou resistir a começar uma nova leitura.

### 3. Público-alvo: quem sofre a dor ou é afetado por ela? Qual o recorte escolhido?

Leitores frequentes no Brasil (7+ livros por ano) que, ao encontrar um título fora desse radar, precisam decidir se vale a pena investir tempo nele sem um sinal confiável ligado ao próprio gosto. Inclui tanto quem já usa alguma ferramenta de tracking de leitura (Goodreads, StoryGraph, Skoob) quanto quem não usa nenhuma — ambos enfrentam a mesma lacuna na hora da decisão pontual, só que por caminhos diferentes (excesso de dado genérico vs. ausência total de sinal).

### 4. Evidências secundárias: o que desk research, dados e referências mostram sobre o problema?

| Categoria | Exemplos | O que fazem |
| --- | --- | --- |
| Recomendador a partir de 1 livro | bookrecommendation.ai, Readow | Digita 1 título, recebe parecidos |
| Import de histórico + IA | BookSuggestr, MyNextRead | Sincronizam histórico (Goodreads/Kindle/Apple Books/Audible), geram recomendações com explicação de "por que você vai gostar", mas sempre sobre sugestões geradas pelo sistema, nunca avaliação de título trazido pelo usuário. MyNextRead ainda em beta fechado (invite-only), sem tração pública. Nenhum dos dois com match score numérico ou comparação nomeada ao histórico. |
| Perfil com scoring | Bookwise | Match score com explicação ("Know Before You Read"/"veja o quanto um livro combina com seu gosto, e por quê"), chat de IA sem spoiler, recomendações a partir do que acabou de ler. Não fica claro se o match score funciona para título arbitrário buscado pelo usuário ou só para recomendações que o próprio app gera; nenhuma evidência de comparação nomeada a livros específicos do histórico. Sem localização PT-BR. |
| Filtro por mood + social | The StoryGraph | Recomendações por mood/pace/gênero geradas pelo próprio sistema (não avalia título arbitrário do usuário); forte componente social (clubes do livro, buddy reads, match de leitores via ML). 5M+ usuários cadastrados (jan/2026), sem localização PT-BR. |
| Chat conversacional | Librarian.AI | Recomendação via chat, sem scoring explicado |
| Perfil com scoring + match score | Readwell | "Read Match Score" personalizado, mas aplicado só a recomendações geradas pelo próprio app |

Foram analisados 8 concorrentes (Readwell, Bookwise, The StoryGraph, BookSuggestr, MyNextRead, bookrecommendation.ai, Readow, Librarian.AI). Padrão consistente em todos: operam no modelo "usuário declara gosto → sistema gera recomendações", nunca o inverso ("usuário traz um título específico encontrado por conta própria → sistema avalia"), que é o caso de uso central deste projeto. Bookwise e Readwell chegam mais perto conceitualmente porque ambos comunicam match score com explicação ("Know Before You Read" e "Read Match Score", respectivamente), mas essa explicação é sempre aplicada às sugestões que o próprio app gera a partir do perfil, nunca a um achado externo do usuário, e nenhum dos dois evidencia comparação nomeada a livros específicos do histórico real. O diferencial permanece de pé em três frentes:

1. Avaliação pontual de título arbitrário trazido pelo usuário, não só de recomendações geradas pelo sistema;
2. Explicação comparativa nomeada ao histórico real de leitura ("é como X, não como Y, porque Z");
3. Mercado PT-BR seguindo desatendido (nenhum dos 8 concorrentes tem localização em português nem presença identificada no Brasil).

### 5. Evidências primárias: quem foi ouvido, como a investigação foi feita e quais padrões apareceram?

**Método:** formulário Google Forms com perguntas abertas e fechadas, distribuído via rede de contatos. 13 respostas coletadas (19-25/08/2026). Duas perguntas (sentimento de abandono e nota de acerto da ferramenta) e o campo de faixa etária foram adicionados no meio da coleta, por isso só as últimas 8 respostas os contêm.

**Perfil da amostra:** majoritariamente leitores frequentes e concentrada na faixa 25-34 anos.

**Padrões identificados:**

- **H1 fortemente confirmada:** as 13 pessoas decidem por sinopse, resenha/review de terceiros ou indicação. Nenhuma menciona o próprio histórico de leitura como critério. Achado adicional relevante: várias descrevem algum tipo de "teste rápido" informal antes de comprometer-se (ler contracapa/orelhas/primeiras páginas "sem compromisso", ouvir 5 minutos de audiobook, ler o primeiro capítulo, perguntar pra uma IA por feedback sem spoiler) — um paliativo manual para a ausência de um sinal de compatibilidade confiável. Uma respondente já recorre ao ChatGPT nesse processo — sinal de que o comportamento que o produto propõe automatizar já começa a surgir de forma improvisada.
- **H2 precisou de ajuste:** o achado mais forte não foi "desconfiança na ferramenta", e sim ausência dela — 5 de 13 pessoas (38%) não usam nenhuma ferramenta de tracking/recomendação. Entre quem usa, a confiança variou muito (notas de 2 a 8), sem padrão uniforme de desconfiança.
- **H3 confirmada** (com correção de uma leitura preliminar precoce feita com apenas 5 respostas, que sugeria ausência de arrependimento): com a pergunta fechada dedicada (7 respostas), 4 marcaram "Incômodo", 2 "Frustração", 1 "Neutro" — 6 de 7 sentem algum peso negativo após abandonar um livro, reforçando a hipótese.

**Achados novos, fora das hipóteses originais:**

1. Qualidade da prosa/estilo de escrita aparece repetidamente como critério de abandono ("escrita forçada", "simples demais", "estilo de escrita") — eixo não coberto pelo sistema de tags temáticas atual;
2. Comportamento de evitar o risco na dúvida ("na dúvida, eu não prossigo"; "medo de não gostar e ter que abandonar") — evidência direta de aversão à perda/falso negativo, alinhado ao princípio já registrado de que o modelo de match deve pender para o lado otimista;
3. TikTok e ChatGPT surgiram como canais de descoberta/decisão emergentes, não mapeados nas hipóteses iniciais;
4. Fator "momento/mood" (não só fit temático) aparece em mais de uma resposta como razão de abandono ou hesitação — pode valer como eixo adicional a considerar no produto.

### 6. Síntese e recorte: o que foi validado, refutado e ajustado? Qual problema seguirá para a próxima etapa?

**Validado:** a dor central — decisão frágil sobre um título específico, apoiada em sinopse/resenha de terceiros em vez de sinal ligado ao gosto real do leitor — está solidamente confirmada. O comportamento de "teste rápido" manual (ler primeiras páginas, ouvir amostra) mostra que as pessoas já sentem essa lacuna e criam soluções paliativas para ela, reforçando que é uma dor ativa, não hipotética.

**Ajustado:** H2 mudou de ângulo — o público-alvo parece dividir-se em dois subgrupos com a mesma dor, por caminhos diferentes: (a) quem não usa nenhuma ferramenta (38% da amostra) e decide praticamente no escuro; (b) quem usa alguma ferramenta, mas essa ferramenta não resolve a decisão pontual sobre um título trazido de fora (ela serve para registro/estatística, não para essa pergunta específica). Isso refina o recorte de público-alvo já registrado no item 3, sem contradizê-lo.

**Refutado/corrigido:** a leitura preliminar de que "abandono não gera arrependimento" (registrada no checklist com apenas 5 respostas) não se sustentou com a amostra maior e a pergunta dedicada — a maioria sente incômodo, sustentando H3.

**Recorte que segue para a próxima etapa:** leitores frequentes no Brasil (7+ livros/ano) que decidem sobre títulos específicos encontrados fora do próprio radar de recomendação habitual apoiados em sinopse/resenha de terceiros, sem sinal ligado ao próprio histórico de gosto — com atenção especial a dois subpúblicos de tamanho semelhante (uso vs. não uso de ferramenta de tracking), já que a solução pode precisar atender aos dois de formas diferentes.

**Limitações da evidência:** amostra pequena (13 respostas) e de conveniência, com leve viés de idade (concentração em 25-34 anos) — suficiente para indicar padrão qualitativo consistente, não para representatividade estatística.

### Checklist

- [x] Conseguimos explicar o problema em poucas frases, sem precisar apresentar a solução?
- [x] Está claro quem é o público afetado e qual recorte estamos investigando?
- [x] Registramos nossas hipóteses iniciais?
- [x] Temos dados secundários confiáveis que contextualizam o problema?
- [x] Falamos diretamente com pessoas relacionadas ao problema?
- [x] Conseguimos mostrar o que aprendemos com a pesquisa e as entrevistas?
- [x] Alguma hipótese foi ajustada ou refutada? — H2 ajustada (ausência de ferramenta, não desconfiança); H3 confirmada corrigindo leitura preliminar precoce feita com apenas 5 respostas
- [x] Chegamos a um recorte claro do problema que orientará a próxima etapa?

---

## 2. Proposta de valor & business model

**Anexo:** `Entregavel_Parcial_02_FIAP (1).pdf` — 75.7 KiB

**Subpáginas desta seção:**

- [2. Proposta de valor & business model](https://app.notion.com/p/bshiromoto/2-Proposta-de-valor-business-model-409495d21e7c80d78a8cf51b4b2d6e0a)
  - [🔎 Evidência: teste de uso do Bookwise](https://app.notion.com/p/bshiromoto/Evid-ncia-teste-de-uso-do-Bookwise-404495d21e7c81958f44f89bb6382826)

---

## 2º entregável

- [2º entregável](https://app.notion.com/p/bshiromoto/2-entreg-vel-409495d21e7c80fdb6ced46567279954)

---

# Página: 🔎 Evidência: teste de uso do Bookwise

Observação de uso feita por uma pessoa do grupo em 25 e 28/10/2026 (conta com plano Plus) e em 30/10/2026 (conta gratuita nova), com a interface em inglês. Não é pesquisa de mercado: serve para ajustar hipóteses, não para concluir.

## Resultados

| Teste | Resultado do app | Expectativa da pessoa do grupo |
| --- | --- | --- |
| Título trazido pelo usuário, sem livros lidos cadastrados | 55%, com explicação por gêneros declarados e aviso de que o encaixe é "especulativo" | não registrada |
| Mesmo título, com 4 reviews cadastradas | 87%, com explicação citando livros lidos pelo nome e seção "Similar to books you've read" | não registrada |
| Livro de um gênero que a pessoa do grupo não lê (romance contemporâneo) | 32%, com explicação de divergência de estilo e de gênero | a pessoa do grupo considerou o valor alto |
| Livro de fantasia épica que a pessoa do grupo abandonou (mesmo gênero de séries que ela ama, com 5 livros da série cadastrados, todos com 4,5 ou 5 estrelas) | 62% em todos os refreshes | no máximo 40% (registrada antes do resultado) |
| Livro em português que a pessoa do grupo nunca leu (O Alienista, de Machado de Assis), com o histórico cadastrado | 83%, com explicação em inglês que cita pelo nome *Vidas secas* e *Capitães da Areia* (ambos com nota 5) e *Estação Carandiru*, e aponta como pontos de atenção a prosa irônica e digressiva, mais lenta que a fantasia e os thrillers do histórico, e o formato de novela curta | não registrada; a pessoa do grupo não leu o livro, então não há como julgar o número |

## O que o teste mostra

- O app avalia um título trazido pelo usuário.
- Com histórico, a explicação cita livros lidos pelo nome, o que se aproxima de "é como X, não como Y".
- O app aponta divergências (de estilo, de gênero, de moral dos personagens) e avisa quando falta histórico.
- Nos dois casos em que a pessoa do grupo tinha uma expectativa clara, o número ficou acima dela, embora o texto descrevesse a divergência.
- O formulário de review tem campos estruturados: nota, ritmo, foco em enredo ou personagem, até 5 de 14 tags de clima e texto livre. Não encontramos campo para o motivo de gostar, estilo de escrita, temas específicos ou abandono. Não percorremos todas as telas.
- A interface está só em inglês.
- A busca por "machado de assis" retorna obras em português (por exemplo, *Dom Casmurro*, *Memórias póstumas de Brás Cubas* e *O Alienista*), então o catálogo inclui títulos em português (captura de tela enviada em 28/10/2026).
- O match funciona para um título em português: para *O Alienista*, o app deu 83% e citou livros brasileiros lidos pelo nome. A explicação veio em inglês e, segundo a pessoa do grupo, o app não permite mudar o idioma dela.
- A explicação considera estilo de escrita, ritmo, formato e clima, e interesses temáticos do histórico (psicologia, true crime, história), por inferência a partir do que o leitor cadastrou. Não há campo estruturado para estilo de escrita (n=1).
- O teste de 25 a 28/10 foi em conta com plano Plus, sem limite de avaliações. Nele, o Refresh regenera a avaliação (o 62% se repetiu em todas as tentativas, ou seja, o resultado foi estável) e as reviews de outras pessoas são visíveis.
- Teste de 30/10 (conta gratuita nova, sem livros cadastrados): as 3 primeiras avaliações funcionaram e a 4ª falhou com erro de servidor, sem mensagem de limite. É coerente com a central de ajuda do Bookwise (3 insights personalizados no total para membros gratuitos novos); a causa é inferida (n=1).

## O que o teste não mostra

- Se o percentual é calibrado. Só a pessoa do grupo julgou, e com n=1.
- Cobertura do catálogo em português além dessa busca e se o 83% de *O Alienista* está certo (o livro não foi lido).
- O comportamento em casos mais sutis e com mais usuários.
- Como o plano gratuito avalia com histórico cadastrado: a citação nomeada e a personalização foram vistas só na conta Plus.

## Preço do Bookwise

*(visto em 25/10/2026; limites do plano gratuito conferidos na central de ajuda em 30/10/2026)*

| Plano | Valor | O que inclui |
| --- | --- | --- |
| Gratuito | US$ 0 | Conta nova: 3 avaliações personalizadas e 3 mensagens do AI Companion (agente de IA para conversar sobre o livro) no total, sem renovação (central de ajuda; teste de 30/10, n=1). Sem algumas estatísticas visuais |
| Plus mensal | US$ 4,99/mês | AI Book Companion, avaliações personalizadas (match) e recomendações por IA ilimitados, estatísticas avançadas e "Year in Review", estantes e clubes ilimitados, notas, citações e exportação em CSV, mais tudo do plano gratuito |
| Plus anual | US$ 39,99/ano (US$ 3,33/mês, 33% de desconto) | Mesmo conteúdo |

Valores em dólar, sem conversão. São preço de referência de um concorrente, não disposição a pagar de leitores brasileiros (hipótese 7).

## Readwell (site, 25/10/2026)

O site descreve três passos: informar a estante ou alguns livros favoritos, receber um Match Score personalizado para "cada livro" e ver resumos curtos gerados por IA. Os exemplos mostram percentuais (93% e 88%) e uma explicação por interesses (psicologia, persuasão, comportamento humano), não por livros lidos pelo nome.

Não foi possível testar: o app estava indisponível em 25/10/2026 e em 28/10/2026. Não sabemos se o Match Score aceita um título trazido pelo usuário ou só os que o app mostra. É leitura de uma página de marketing, com menos peso do que o teste de uso do Bookwise.

---

## ⚠️ Páginas ainda não transcritas

As duas páginas abaixo fazem parte do espaço, mas o conteúdo delas ainda não foi lido:

- [2. Proposta de valor & business model](https://app.notion.com/p/bshiromoto/2-Proposta-de-valor-business-model-409495d21e7c80d78a8cf51b4b2d6e0a)
- [2º entregável](https://app.notion.com/p/bshiromoto/2-entreg-vel-409495d21e7c80fdb6ced46567279954)

# Proposta de valoor do Projeto conforme elaborado para o TCC


## Descritivo 

---

### 1. Pesquisa & validação de problema

> O problema investigado é real, relevante e merece ser resolvido?
> 

<aside>
📝

**Formulário para pesquisa de hábitos de leitura**
Planilha com resultado em ˜resenhalivros/Resultado de pesquisa/Pesquisa de hábitos de leitura (Responses).xlsx

</aside>

1. **Contexto e dor**: **qual situação está sendo investigada e por que chamou a atenção?**
    
    Leitores frequentes não têm uma forma confiável de avaliar se aquele título combina com o próprio gosto antes de investir tempo nele.
    
    Além disso, as ferramentas de tracking de leitura hoje disponíveis (Goodreads, StoryGraph, Skoob) resolvem bem o *registro* de leitura e a recomendação *genérica a partir de um perfil* ("me dê livros parecidos com o que já li"), mas não respondem à pergunta pontual **"esse livro específico que encontrei é pra mim?”**.Assim, a decisão acaba dependendo de sinopse, nota média agregada (que mistura públicos muito diferentes) ou resenha de terceiros sem relação com o gosto de quem está decidindo.
    
    **Consequência hipotética**: decisões de leitura tomadas com informação frágil, levando a  abandono de livros no meio, arrependimento de tempo investido, ou o oposto (deixar de lado livros que a pessoa teria gostado por falta de sinal de confiança na hora da escolha).
    
    *→ Ver item 6: a pesquisa primária ajustou parte desse enquadramento (o achado central não foi desconfiança nas ferramentas existentes, e sim ausência delas para boa parte da amostra).*
    
2. **Hipóteses: o que vocês acreditavam antes de iniciar a investigação?**
    1. Leitores decidem se vão ler um livro específico principalmente por sinopse/nota agregada, e não por combinação com o próprio histórico de gosto.
    2. As ferramentas atuais (Goodreads, StoryGraph, Skoob) são usadas para registro, mas não são a fonte de confiança na hora de decidir sobre um título específico. *→ ajustada no item 6: achado real foi ausência de ferramenta para 38% da amostra, não desconfiança de quem usa.*
    3. Abandonar livros gera um sentimento negativo e pode levar o leitor a demorar mais ou resistir a começar uma nova leitura.
3. **Público-alvo: quem sofre a dor ou é afetado por ela? Qual o recorte escolhido?**
    
    Leitores frequentes no Brasil (7+ livros por ano) que, ao encontrar um título fora desse radar, precisam decidir se vale a pena investir tempo nele sem um sinal confiável ligado ao próprio gosto. Inclui tanto quem já usa alguma ferramenta de tracking de leitura (Goodreads, StoryGraph, Skoob) quanto quem não usa nenhuma — ambos enfrentam a mesma lacuna na hora da decisão pontual, só que por caminhos diferentes (excesso de dado genérico vs. ausência total de sinal).
    
4. **Evidências secundárias: O que desk research, dados e referências mostram sobre o problema?**
    
    
    | Categoria | Exemplos | O que fazem |
    | --- | --- | --- |
    | Recomendador a partir de 1 livro | bookrecommendation.ai, Readow | Digita 1 título, recebe parecidos |
    | Import de histórico + IA | BookSuggestr, MyNextRead | Sincronizam histórico (Goodreads/Kindle/Apple Books/Audible), geram recomendações com explicação de "por que você vai gostar", mas sempre sobre sugestões geradas pelo sistema, nunca avaliação de título trazido pelo usuário. MyNextRead ainda em beta fechado (invite-only), sem tração pública. Nenhum dos dois com match score numérico ou comparação nomeada ao histórico. |
    | Perfil com scoring | Bookwise | Match score com explicação ("Know Before You Read"/"veja o quanto um livro combina com seu gosto, e por quê"), chat de IA sem spoiler, recomendações a partir do que acabou de ler. Não fica claro se o match score funciona para título arbitrário buscado pelo usuário ou só para recomendações que o próprio app gera; nenhuma evidência de comparação nomeada a livros específicos do histórico. Sem localização PT-BR. |
    | Filtro por mood + social | The StoryGraph | Recomendações por mood/pace/gênero geradas pelo próprio sistema (não avalia título arbitrário do usuário); forte componente social (clubes do livro, buddy reads, match de leitores via ML). 5M+ usuários cadastrados (jan/2026), sem localização PT-BR. |
    | Chat conversacional | Librarian.AI | Recomendação via chat, sem scoring explicado |
    | Perfil com scoring + match score | Readwell | "Read Match Score" personalizado, mas aplicado só a recomendações geradas pelo próprio app |
    
    Foram analisados 8 concorrentes (Readwell, Bookwise, The StoryGraph, BookSuggestr, MyNextRead, bookrecommendation.ai, Readow, Librarian.AI). Padrão consistente em todos: operam no modelo "usuário declara gosto → sistema gera recomendações", nunca o inverso ("usuário traz um título específico encontrado por conta própria → sistema avalia"), que é o caso de uso central deste projeto. Bookwise e Readwell chegam mais perto conceitualmente porque ambos comunicam match score com explicação ("Know Before You Read" e "Read Match Score", respectivamente), mas essa explicação é sempre aplicada às sugestões que o próprio app gera a partir do perfil, nunca a um achado externo do usuário, e nenhum dos dois evidencia comparação nomeada a livros específicos do histórico real. O diferencial permanece de pé em três frentes: **1. Avaliação pontual de título arbitrário trazido pelo usuário**, não só de recomendações geradas pelo sistema; **2. Explicação comparativa nomeada ao histórico real de leitura** ("é como X, não como Y, porque Z"); **3. Mercado PT-BR seguindo desatendido** (nenhum dos 8 concorrentes tem localização em português nem presença identificada no Brasil).
    
5. **Evidências primárias: quem foi ouvido, como a investigação foi feita e quais padrões apareceram?**
    
    **Método:** formulário Google Forms com perguntas abertas e fechadas, distribuído via rede de contatos. 13 respostas coletadas (19-25/08/2026). Duas perguntas (sentimento de abandono e nota de acerto da ferramenta) e o campo de faixa etária foram adicionados no meio da coleta, por isso só as últimas 8 respostas os contêm.
    
    **Perfil da amostra:** majoritariamente leitores frequentes e concentrada na faixa 25-34 anos.
    
    **Padrões identificados:**
    
    - **H1 fortemente confirmada:** as 13 pessoas decidem por sinopse, resenha/review de terceiros ou indicação. Nenhuma menciona o próprio histórico de leitura como critério. Achado adicional relevante: várias descrevem algum tipo de "teste rápido" informal antes de comprometer-se (ler contracapa/orelhas/primeiras páginas "sem compromisso", ouvir 5 minutos de audiobook, ler o primeiro capítulo, perguntar pra uma IA por feedback sem spoiler) — um paliativo manual para a ausência de um sinal de compatibilidade confiável. Uma respondente já recorre ao ChatGPT nesse processo — sinal de que o comportamento que o produto propõe automatizar já começa a surgir de forma improvisada.
    - **H2 precisou de ajuste:** o achado mais forte não foi "desconfiança na ferramenta", e sim **ausência dela** — 5 de 13 pessoas (38%) não usam nenhuma ferramenta de tracking/recomendação. Entre quem usa, a confiança variou muito (notas de 2 a 8), sem padrão uniforme de desconfiança.
    - **H3 confirmada** (com correção de uma leitura preliminar precoce feita com apenas 5 respostas, que sugeria ausência de arrependimento): com a pergunta fechada dedicada (7 respostas), 4 marcaram "Incômodo", 2 "Frustração", 1 "Neutro" — 6 de 7 sentem algum peso negativo após abandonar um livro, reforçando a hipótese.
    - **Achados novos, fora das hipóteses originais:** (1) qualidade da prosa/estilo de escrita aparece repetidamente como critério de abandono ("escrita forçada", "simples demais", "estilo de escrita") — eixo não coberto pelo sistema de tags temáticas atual; (2) comportamento de evitar o risco na dúvida ("na dúvida, eu não prossigo"; "medo de não gostar e ter que abandonar") — evidência direta de aversão à perda/falso negativo, alinhado ao princípio já registrado de que o modelo de match deve pender para o lado otimista; (3) TikTok e ChatGPT surgiram como canais de descoberta/decisão emergentes, não mapeados nas hipóteses iniciais; (4) fator "momento/mood" (não só fit temático) aparece em mais de uma resposta como razão de abandono ou hesitação — pode valer como eixo adicional a considerar no produto.
6. **Síntese e recorte: o que foi validado, refutado e ajustado? qual problema seguirá para a próxima etapa?**
    
    **Validado:** a dor central — decisão frágil sobre um título específico, apoiada em sinopse/resenha de terceiros em vez de sinal ligado ao gosto real do leitor — está solidamente confirmada. O comportamento de "teste rápido" manual (ler primeiras páginas, ouvir amostra) mostra que as pessoas já sentem essa lacuna e criam soluções paliativas para ela, reforçando que é uma dor ativa, não hipotética.
    
    **Ajustado:** H2 mudou de ângulo — o público-alvo parece dividir-se em dois subgrupos com a mesma dor, por caminhos diferentes: (a) quem não usa nenhuma ferramenta (38% da amostra) e decide praticamente no escuro; (b) quem usa alguma ferramenta, mas essa ferramenta não resolve a decisão pontual sobre um título trazido de fora (ela serve para registro/estatística, não para essa pergunta específica). Isso refina o recorte de público-alvo já registrado no item 3, sem contradizê-lo.
    
    **Refutado/corrigido:** a leitura preliminar de que "abandono não gera arrependimento" (registrada no checklist com apenas 5 respostas) não se sustentou com a amostra maior e a pergunta dedicada — a maioria sente incômodo, sustentando H3.
    
    **Recorte que segue para a próxima etapa:** leitores frequentes no Brasil (7+ livros/ano) que decidem sobre títulos específicos encontrados fora do próprio radar de recomendação habitual apoiados em sinopse/resenha de terceiros, sem sinal ligado ao próprio histórico de gosto — com atenção especial a dois subpúblicos de tamanho semelhante (uso vs. não uso de ferramenta de tracking), já que a solução pode precisar atender aos dois de formas diferentes.
    
    **Limitações da evidência:** amostra pequena (13 respostas) e de conveniência, com leve viés de idade (concentração em 25-34 anos) — suficiente para indicar padrão qualitativo consistente, não para representatividade estatística.
    

---

- **Checklist**
    - [x]  Conseguimos explicar o problema em poucas frases, sem precisar apresentar a solução?
    - [x]  Está claro quem é o público afetado e qual recorte estamos investigando?
    - [x]  Registramos nossas hipóteses iniciais?
    - [x]  Temos dados secundários confiáveis que contextualizam o problema?
    - [x]  Falamos diretamente com pessoas relacionadas ao problema?
    - [x]  Conseguimos mostrar o que aprendemos com a pesquisa e as entrevistas?
    - [x]  Alguma hipótese foi ajustada ou refutada? H2 ajustada (ausência de ferramenta, não desconfiança); H3 confirmada corrigindo leitura preliminar precoce feita com apenas 5 respostas
    - [x]  Chegamos a um recorte claro do problema que orientará a próxima etapa?

---
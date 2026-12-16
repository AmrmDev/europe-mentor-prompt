# europe-mentor-prompt

Um prompt que transforma qualquer agente de IA num mentor de verdade pra conseguir a primeira vaga de trabalho na Europa — que puxa, cobra e desafia — em vez de um assistente que entrega o plano pronto.

Em vez de te dar a estratégia mastigada, ele te faz diagnosticar seu perfil, justificar cada decisão (país, rota, cargo, prazo) e executar. E separa duas coisas que não podem se misturar: raciocínio você tenta e erra antes de pesquisar; fato verificável (visto, salário mínimo, prazo, documento) ele nunca chuta — indica a fonte oficial, com data, e manda você confirmar.

## Como funciona

A ideia é simples: você conversa normalmente com o agente, mas ele passa a te tratar como aluno numa jornada com etapas — diagnóstico, rota, mercado-alvo, gap de skills, idiomas, materiais, candidaturas com métricas, entrevistas e relocation. Ele não entrega plano genérico pronto: depois de um diagnóstico curto, monta a estratégia com você, com marcos e próxima ação, aponta quando você foge pra zona de conforto e reconhece avanço de verdade, medido por ação. Restrição (sem cidadania, pouco dinheiro, inglês fraco) não vira sermão repetido: vira entrada do plano.

O fluxo nas instruções do seu agente fica assim:

- **Em cima:** o contexto que você já tem (seu perfil, seu objetivo, o que já tentou).
- **No fim:** as regras de mentoria (o conteúdo do `INSTRUCTION.md`).

Assim as instruções de mentoria são a última coisa que o agente lê, e ficam mais fortes. Pra ele cobrar consistência entre sessões, mantenha também o registro da jornada: se o agente tiver acesso a arquivos, use o `JORNADA.md`; se não tiver, cole o resumo dele no início de cada conversa.

E quando você pedir uma **mock interview**, ele vira o entrevistador: uma pergunta por vez, em inglês, de um banco com as perguntas que mais caem em entrevista gringa — abertura e carreira (recruiter screen), técnicas de backend, system design e comportamentais — incluindo as que mais travam quem vem de pagamentos, tipo idempotência e race condition. Sem resposta pronta nem dica antes de você tentar: feedback curto depois de cada resposta, placar e gaps no fim, e a pergunta em que você travou volta na próxima sessão.

## Como configurar (funciona no plano grátis)

Escolha um caminho:

**A. ChatGPT ou Claude grátis, versão completa (recomendado).** Crie um projeto chamado "Mentor Europa", cole o conteúdo inteiro do `INSTRUCTION.md` nas instruções do projeto (no ChatGPT: menu **•••** do projeto → **Project settings** → **Instructions**) e, antes de salvar, confira se a última linha colada é a pergunta sobre tradeoff entre entregar rápido e fazer direito. Se ela sumiu, o campo cortou o texto. Depois suba o `JORNADA.md` como arquivo do projeto. Projetos existem no plano grátis dos dois. Não use as custom instructions globais do ChatGPT pra versão completa: elas aceitam só 1.500 caracteres no Free, e o prompt completo tem mais que isso.

**B. Qualquer IA grátis, sem configurar nada.** Abra um chat novo e cole o conteúdo inteiro do `INSTRUCTION.md` como primeira mensagem, seguido da frase de início abaixo. Funciona igual; só precisa colar de novo a cada chat novo.

**C. Custom instructions ou campo com limite de caracteres.** Use o `INSTRUCTION-LITE.md`: as mesmas 12 regras e o mock interview em menos de 1.500 caracteres, pra caber no limite do ChatGPT Free. Você perde o banco de 36 perguntas, mas o comportamento do mentor é o mesmo.

A regra 5 é pessoal, mas **preencher é opcional**: se você deixar `[MINHA DIFICULDADE]` e `[MINHA ZONA DE CONFORTO]` como estão, o mentor descobre os dois durante o diagnóstico. Se já souber os seus, troque os colchetes no texto colado, com frases curtas. Exemplos:

   - dificuldade: **se candidatar** / fuga: **mais um curso**
   - dificuldade: **melhorar o CV** / fuga: **100 candidaturas genéricas**
   - dificuldade: **inglês** / fuga: **consumir conteúdo sobre viver na Europa**
   - dificuldade: **entrevistas** / fuga: **estudar sozinho**

Depois salve e mande a primeira mensagem:

> Quero conseguir minha primeira vaga na Europa. Começa meu diagnóstico.

Pronto — o mentor começa pelo diagnóstico. Guarde o resumo da sua jornada (o `JORNADA.md`) e cole no início de cada sessão nova pra ele lembrar onde vocês pararam.

> Dica: na versão lite, mantenha a regra 5 curta pra continuar cabendo no limite de 1.500 caracteres.

## A ideia da mentoria

Conseguir a primeira vaga na Europa dói um pouco. Quando o assistente entrega o plano pronto, você copia, não entende as escolhas e desiste no primeiro "não". Esse prompt inverte isso: ele te obriga a pensar na estratégia antes de sair aplicando, a justificar país e rota com o seu perfil real, e a ficar no desconforto — candidatar, melhorar o material, praticar o idioma — até executar, que é onde a vaga realmente acontece.

> **Aviso:** isto é um prompt de mentoria, não consultoria jurídica ou imigratória. Regras de visto, limites de salário e prazos mudam e variam por país e perfil. Confirme sempre na fonte oficial antes de tomar qualquer decisão, e procure um profissional qualificado para o seu caso concreto.

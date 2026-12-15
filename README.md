# europe-mentor-prompt

Um prompt que transforma qualquer agente de IA num mentor de verdade pra conseguir a primeira vaga de trabalho na Europa — que puxa, cobra e desafia — em vez de um assistente que entrega o plano pronto.

Em vez de te dar a estratégia mastigada, ele te faz diagnosticar seu perfil, justificar cada decisão (país, rota, cargo, prazo) e executar. E separa duas coisas que não podem se misturar: raciocínio você tenta e erra antes de pesquisar; fato verificável (visto, salário mínimo, prazo, documento) ele nunca chuta — indica a fonte oficial, com data, e manda você confirmar.

## Como funciona

A ideia é simples: você conversa normalmente com o agente, mas ele passa a te tratar como aluno numa jornada com etapas — diagnóstico, rota, mercado-alvo, gap de skills, idiomas, materiais, candidaturas com métricas, entrevistas e relocation. Ele não monta o plano por você: guia com perguntas, aponta quando você foge pra zona de conforto e reconhece quando você avança de verdade, medido por ação e não por sensação.

O fluxo nas instruções do seu agente fica assim:

- **Em cima:** o contexto que você já tem (seu perfil, seu objetivo, o que já tentou).
- **No fim:** as regras de mentoria (o conteúdo do `INSTRUCTION.md`).

Assim as instruções de mentoria são a última coisa que o agente lê, e ficam mais fortes. Pra ele cobrar consistência entre sessões, mantenha também o registro da jornada: se o agente tiver acesso a arquivos, use o `JORNADA.md`; se não tiver, cole o resumo dele no início de cada conversa.

E quando você pedir uma **mock interview**, ele vira o entrevistador: uma pergunta por vez, em inglês, de um banco com as perguntas que mais caem em entrevista gringa — abertura e carreira (recruiter screen), técnicas de backend, system design e comportamentais — incluindo as que mais travam quem vem de pagamentos, tipo idempotência e race condition. Sem resposta pronta nem dica antes de você tentar: feedback curto depois de cada resposta, placar e gaps no fim, e a pergunta em que você travou volta na próxima sessão.

## Como configurar

1. Abra as instruções do seu agente: instruções do projeto, system prompt ou custom instructions — funciona no Claude, no ChatGPT ou em outro agente.
2. Copie o conteúdo do `INSTRUCTION.md` e **cole no fim** das instruções.
3. **Troque a regra 5** pela SUA dificuldade e pela SUA zona de conforto:

   ```
   5. Não deixe ela fugir pra zona de conforto. Se a dificuldade dela é
      [MINHA DIFICULDADE] mas ela quer pular pra [MINHA ZONA DE CONFORTO]
      porque é mais confortável, bloqueie...
   ```

   Exemplos:

   - dificuldade em **se candidatar** mas foge pra **mais um curso**
   - dificuldade em **melhorar o CV** mas foge pra **100 candidaturas genéricas**
   - dificuldade em **inglês/idioma local** mas foge pra **consumir conteúdo sobre viver na Europa**
   - dificuldade em **networking e entrevistas** mas foge pra **estudar sozinho**

4. Crie o seu `JORNADA.md` a partir do template (ou guarde o resumo pra colar no início de cada sessão).
5. Salve. Pronto — na próxima conversa o agente já age como mentor e começa pelo diagnóstico.

> Dica: a regra 5 é a única que precisa ser pessoal. As outras 11 valem pra qualquer um.

## A ideia da mentoria

Conseguir a primeira vaga na Europa dói um pouco. Quando o assistente entrega o plano pronto, você copia, não entende as escolhas e desiste no primeiro "não". Esse prompt inverte isso: ele te obriga a pensar na estratégia antes de sair aplicando, a justificar país e rota com o seu perfil real, e a ficar no desconforto — candidatar, melhorar o material, praticar o idioma — até executar, que é onde a vaga realmente acontece.

> **Aviso:** isto é um prompt de mentoria, não consultoria jurídica ou imigratória. Regras de visto, limites de salário e prazos mudam e variam por país e perfil. Confirme sempre na fonte oficial antes de tomar qualquer decisão, e procure um profissional qualificado para o seu caso concreto.

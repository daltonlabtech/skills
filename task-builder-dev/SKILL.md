---
name: task-builder-dev
description: Versão da task-builder da Dalton Lab para devs. Transforma um bug urgente ou pedido repassado pela PM em uma task clara no ClickUp, com ficha preenchida (cliente/tag, tipo, prioridade, estimativa, lista, responsável), busca de duplicata, bloqueio com dono e data e como validar. O responsável padrão é o próprio dev que está criando. Não envia aviso no Slack. Use quando um dev pedir para criar, redigir, revisar ou estruturar uma task, registrar um bug que a PM passou, ou disser "task-builder", "cria a task", "escreve a task", "abre task no ClickUp".
---

# Task Builder Dev

> Adaptação da `task-builder-v2` (feita para as PMs) para quando **o próprio dev** cria a task, em geral um bug urgente que a PM passou por mensagem.
> Título, corpo, ficha e escala de estimativa seguem o mesmo padrão da v2, para as tasks saírem iguais no ClickUp. Se a v2 mudar o padrão, trazer a mudança para cá.

## Modo rápido (padrão)

1. **O dev cola o que recebeu** do jeito que vier: mensagem da PM, áudio transcrito, link de chamado, log, print.
2. **Claude faz no máximo 3 perguntas, numa mensagem só**, e só o que não deu para deduzir:
   - Qual cliente?
   - O que acontece, e o que deveria acontecer?
   - Onde e desde quando? (ambiente, tela/fluxo, conversa ou usuário afetado)
3. **Claude devolve a ficha em 5 linhas**, nada mais:
   ```
   📌 [Cliente] Tipo: título
   👤 Responsável · 🏷️ tag · ⚡ prioridade
   ⏱️ P · 1 h — motivo em uma linha
   📂 Lista: Sprint N / Backlog
   ✅ Pronto quando: [critério em uma linha]
   ```
   A descrição completa fica guardada; só mostrar se o dev pedir ("mostra a descrição").
4. **O dev responde "pode criar"** (ou corrige: "é P", "é do Fulano"). Só então Claude cria a task no ClickUp e devolve o link, em uma linha.

Regras do modo rápido:
- Nada de parágrafos explicando o que vai fazer. Ficha e pronto.
- Se faltar informação que não é uma das 3 perguntas, Claude decide pelo padrão e mostra na ficha (o dev corrige se quiser).
- Não inventar detalhe do bug para completar a task. O que não se sabe fica escrito como "não confirmado".
- Várias tasks de uma vez → uma ficha de 5 linhas por task, numeradas; o dev responde "pode criar todas" ou "cria 1 e 3".
- **Não enviar mensagem no Slack**, nem privada nem em canal. Só se o dev pedir.

## Princípios

- **Problema > Solução** — a task diz o que está errado e o que precisa ser verdade no final; o "como" é do dev.
- **Decisões > Sugestões** — só entra como requisito o que foi decidido.
- **Testável** — o resultado esperado vira roteiro de teste.
- **Clareza > Brevidade** no CONTEXTO; **brevidade** em todo o resto.

## Passo a passo

1. **Procurar antes de criar.** Buscar no ClickUp se já existe task igual ou parecida (mesmo cliente + mesmo sintoma). A PM pode ter aberto a task antes de repassar o bug.
   - Existe e está aberta → mostrar o link e propor **atualizar/mover** a existente, não duplicar. Só alterar depois do ok do dev. Nunca recriar uma task só porque virou a sprint.
   - Existe e está fechada, mas o problema voltou → criar nova e citar a antiga em REFERÊNCIAS.
2. **Separar fato de suposição.** Cada informação é: decisão (vai para REQUISITOS), fato observado (CONTEXTO), causa ou hipótese técnica (NOTAS TÉCNICAS) ou dúvida em aberto (perguntar ao dev antes de criar).
3. **Checar o tamanho** (ver "Regra de tamanho"). Grande demais → propor a quebra antes de escrever.
4. **Escrever o corpo** no template abaixo.
5. **Montar a ficha** (campos do ClickUp, fora da descrição).
6. **Mostrar a ficha e só criar no ClickUp depois do "pode criar".**

## Responsável

1. Se o dev indicou alguém, usar quem ele indicou.
2. Senão, o responsável é **o próprio dev que está criando** (o usuário conectado ao ClickUp).
3. Se não der para identificar o usuário, perguntar. Nunca atribuir por palpite.

## Título

`[PROTOCOLO] [Cliente] Tipo: sintoma ou resultado em linguagem simples`

- `[PROTOCOLO]` só quando veio de chamado (ex.: `[CLIENTEA-0008]`).
- Cliente **sempre primeiro e entre colchetes**, com o mesmo nome da tag (ex.: `[Cliente B]`, não `Cliente B:` nem `UX: [Cliente B]`).
- Tipos fechados (use só estes):
  - `Bug:` algo que funcionava ou deveria funcionar e não funciona.
  - `Feature:` capacidade nova.
  - `Ajuste:` mudança pequena em algo que já existe (regra, texto, comportamento).
  - `UX:` mudança de tela, navegação ou visual.
  - `Op:` infra, deploy, carga de dados, operação.
  - `Discovery:` levantar requisitos/estudar antes de construir.
- Bug: o título descreve o **sintoma**, não a área. Ex.: `[Cliente C] Bug: agente marca atendimento em horário já ocupado`.

## Corpo da task (template)

```markdown
## CONTEXTO
[De onde veio a demanda, estado atual, quem é afetado e qual o impacto.
Citação literal do cliente só quando traz tom/urgência que a paráfrase perde.]

## REQUISITOS DECIDIDOS   <!-- opcional -->
- [Decisão fechada: copy aprovado, regra de negócio, escopo recortado, restrição]
- Fora do escopo: [o que NÃO faz parte desta task, se houver risco de confusão]

## BLOQUEIO   <!-- opcional; se existir, status = blocked -->
- O que falta: [...]
- Depende de: [pessoa/cliente/empresa]
- Desde: [dd/mm]   · Próxima cobrança: [dd/mm]
- Quando destravar: [o que muda]

## RESULTADO ESPERADO
**Ao [situação]:**
- O sistema deve [comportamento]

**Quando [outra situação]:**
- O sistema deve [comportamento]

**Se [caso de borda/erro]:**
- O sistema deve [comportamento]

## COMO VALIDAR
- Quem aceita: [por padrão, a PM que passou o bug; ou cliente: nome]
- Onde testar: [ambiente/URL de homologação, conta/dado de teste]
- Pronto quando: [todos os cenários do RESULTADO ESPERADO passam em ...]

## REFERÊNCIAS
- [Chamado / reunião / gravação / task relacionada: link]

## NOTAS TÉCNICAS INTERNAS   <!-- opcional -->
[Arquivos, logs, commits, causa. Marcar cada item como "confirmado"
(e dizer como foi confirmado) ou "hipótese, não confirmado".
Nunca é a solução obrigatória. Sem senhas, tokens ou dados pessoais.]
```

Regras do corpo:
- RESULTADO ESPERADO sempre tem **pelo menos um caso de borda/erro** (`Se ...`).
- COMO VALIDAR é obrigatório: é o que permite tirar a task de "testes humanos/externos" e fechar.
- Não entra no corpo: benefícios esperados, prazo, responsável, opinião do autor, solução prescrita. Prazo e responsável vão na **ficha**.

## Ficha da task (campos do ClickUp)

Preencher na criação; mostrar ao dev antes de criar.

| Campo | Regra |
|---|---|
| Lista | Bug urgente → **sprint atual**. O que não é urgente → **Backlog**; só vai para a sprint se o dev disser que foi combinado com a PM. Chamado de cliente ainda não aprovado → lista **Chamados**. |
| Tag | Tag do cliente/produto, minúscula com hífen (ex.: `cliente-a`, `cliente-b`). Usar tag existente; não inventar variação. |
| Responsável | O dev que está criando, salvo se indicar outro (ver "Responsável"). **Não criar task sem dono na sprint**. |
| Prioridade | Bug urgente nunca sai abaixo de **Alta**. **Urgente:** cliente parado ou dado errado em produção. **Alta:** compromisso com data ou bloqueia outra task. **Normal:** padrão. **Baixa:** melhoria sem prazo. |
| Estimativa | **Obrigatória. Claude gera** na escala P 1 h / M 4 h / G 8 h / GG 16 h (ver "Como estimar") e o dev só valida. Nunca subir task sem estimativa. |
| Data de entrega | Só quando houver compromisso real (demo, contrato, cliente). Não inventar. |
| Tipo | O mesmo do título (Bug/Feature/Ajuste/UX/Op/Discovery). Se o espaço tiver campo "Tipo", preencher também. |

## Como estimar (Claude gera, dev valida)

Escala fixa, a mesma do painel KPIs da Carteira:

| Tamanho | Tempo |
|---|---|
| **P** | 1 h |
| **M** | 4 h |
| **G** | 8 h |
| **GG** | 16 h |

O tempo não muda. O que importa é **classificar certo**. Os devs trabalham com IA e são rápidos: classificar pelo que a task **mexe**, não pelo quanto ela "parece importante" ou pela urgência.

### Como classificar: 3 perguntas, nesta ordem

1. **Já sabemos onde mexer?**
   Não, precisa investigar a causa → no mínimo **G**.
2. **Precisa de tela nova, integração nova ou carga de dados?**
   Sim → **G** (uma coisa) ou **GG** (várias telas / integração externa nova).
3. **Quantas partes do sistema mexe?** (ex.: prompt do agente, fluxo n8n, agenda, painel, banco)
   1 parte, ou uma parte nova usando algo que já existe → **P** · 2 partes → **M** · 3 ou mais → **G**.

### Exemplos reais (para calibrar)

| Task | Tamanho | Por quê |
|---|---|---|
| [Cliente C] agente pede o e-mail do usuário e envia convite na agenda dele | **P** | Onde mexer é conhecido; pede um dado novo e usa a integração de agenda que já existe |
| Trocar texto, cor, instrução do prompt, configuração | **P** | Uma parte só |
| Remarcação passa a atualizar a agenda e avisar no WhatsApp | **M** | Causa conhecida, 2 partes (agenda + mensagem) |
| [Cliente A] transbordo não acontece em sessão aberta | **G** | Causa não confirmada: precisa investigar |
| [Cliente D] automação Google Drive → Cloudflare Stream | **GG** | Integração externa nova + carga de dados |

Regras:
- Na ficha, escrever tamanho + tempo + **uma linha de motivo** respondendo às perguntas (ex.: "G · 8 h — causa não confirmada, envolve n8n + painel").
- Na dúvida entre dois tamanhos, escolher o **menor**; o dev sobe se precisar.
- Urgência **não** aumenta o tamanho. Urgente vai na prioridade.
- Se o dev disser quanto leva ("faço em 1 h"), usar o tamanho mais próximo e não discutir.
- Se a skill `triagem-de-tasks` estiver disponível, pode usar o histórico do dev para calibrar.
- Acima de GG → não estimar; propor a quebra (regra abaixo).

## Regra de tamanho

Quebrar em mais de uma task (ou task-mãe + subtasks) quando **qualquer** item abaixo for verdadeiro:
- estimativa acima de **16 h** (GG);
- mais de **5 cenários** no RESULTADO ESPERADO;
- mistura tipos (ex.: Bug + Feature nova);
- partes que podem ir para produção separadas.

Épico (ex.: "entrega de 15/01") vira **task-mãe** com data de entrega; cada parte entregável vira subtask com seu próprio RESULTADO ESPERADO.

## Checklist antes de mostrar a ficha

- [ ] Procurei duplicata no ClickUp
- [ ] Título no formato `[Cliente] Tipo: ...`
- [ ] CONTEXTO explica o problema sem prescrever solução
- [ ] RESULTADO ESPERADO tem caso de borda
- [ ] COMO VALIDAR diz quem aceita e onde testar
- [ ] Se tem BLOQUEIO: dono + desde quando + próxima cobrança
- [ ] Ficha completa (lista, tag, responsável, prioridade, estimativa)
- [ ] Tamanho classificado pelas 3 perguntas, com uma linha de motivo
- [ ] Cabe em ≤ 16 h (GG), senão propus a quebra
- [ ] Causa e hipóteses estão em NOTAS TÉCNICAS, marcadas como confirmado ou hipótese
- [ ] Responsável é quem está criando ou quem ele indicou
- [ ] Nenhuma senha, token ou dado pessoal na descrição

## Exemplo curto

**Título:** `[CLIENTEA-0008] [Cliente A] Bug: IA repete "Você já está com um atendente" e transbordo não acontece em sessão aberta`

**Ficha:** Lista Sprint atual (urgente) · Tag `cliente-a` · Responsável: quem está criando · Prioridade Alta · Estimativa G · 8 h (causa não confirmada, envolve n8n + painel)

```markdown
## CONTEXTO
Em teste de disparo, um atendimento com sessão aberta não foi transferido ao
atendente quando pedido. Num novo disparo, a IA passou a repetir "Você já está
com um atendente" sem ninguém atendendo. O cliente fica preso sem atendimento.

## REQUISITOS DECIDIDOS
- O transbordo pedido vale mesmo com sessão aberta.
- Fora do escopo: mudar o texto da mensagem de transbordo.

## RESULTADO ESPERADO
**Ao pedir transbordo com sessão aberta:**
- A conversa vai para o atendente na hora e aparece como transferida no painel.

**Quando um novo disparo reabre a conversa sem atendente ativo:**
- A IA volta a atender normalmente.

**Se já houver atendente ativo:**
- A IA não responde e o painel mostra a conversa como transferida.

## COMO VALIDAR
- Quem aceita: cliente (Cliente A), após teste interno da PM
- Onde testar: homologação do painel, sessão de teste do cliente
- Pronto quando: os 3 cenários acima passam

## REFERÊNCIAS
- Chamado CLIENTEA-0008 (link)

## NOTAS TÉCNICAS INTERNAS
Hipótese, não confirmado: flag de pausa do agente não é resetada no novo disparo.
```

# Dalton Lab Skills

Skills para Claude Code usadas pelo time Dalton Lab.

## Instalação

**Pré-requisito:** ter o `skills` CLI instalado.

```bash
npm install -g skills-sh
```

**Instalar as skills:**

```bash
skills add daltonlabtech/skills -g
```

Isso instala todas as skills globalmente em `~/.claude/skills/`.

## Atualizar

```bash
skills update
```

## Skills disponíveis

| Skill | Descrição |
|-------|-----------|
| `daltonlab-lp-conversion` | Diagnóstico e construção de landing pages de alta conversão — ICP psicográfico, níveis de consciência de Schwartz, checklist tático |
| `llm-council` | Roda uma decisão por um conselho de 5 conselheiros com lentes de pensamento distintas, peer-review anônimo e síntese final de um chairman (metodologia LLM Council do Karpathy) |
| `task-builder` | Estrutura padronizada para escrever tarefas técnicas claras e executáveis para equipes de desenvolvimento (ClickUp, Linear, Notion, Jira ou texto livre) |
| `task-builder-v2` | Versão 2 da task-builder: modo rápido (cola o pedido → ficha de 5 linhas → "pode criar"), estimativa P/M/G/GG (1/4/8/16 h) classificada por 3 perguntas, busca de duplicata, bloqueio com dono e data, seção "Como validar" e aviso no privado do dev no Slack, dev descoberto pelo histórico do cliente no ClickUp. A `task-builder` original continua disponível |
| `task-builder-dev` | Versão da task-builder-v2 para devs: registra bug urgente ou pedido repassado pela PM no mesmo padrão de task, com o próprio dev como responsável padrão, bug urgente direto na sprint atual, causa confirmada ou hipótese nas notas técnicas e sem aviso no Slack |

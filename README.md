# skill-security-auditor

Uma skill prática para agentes de IA (**Claude Code, Codex, Antigravity** e outros compatíveis com `SKILL.md`) que audita **código e instruções** de qualquer skill, MCP, CLI ou API **antes de instalar**.

A regra é simples: **código limpo não garante instrução segura.** Muitas vezes o pacote não lê `.env` nem `.ssh`, mas o `SKILL.md` pede para instalar globalmente, ler teu e-mail da memória, fazer auto-update silencioso ou subir arquivos para links públicos que não expiram.

---

## O que ela verifica

- **Código e dependências:** leitura de `.env`, `.ssh`, tokens, scripts `postinstall`, versões sem trava (`latest`), chamadas de rede inesperadas.
- **Instruções em texto (`SKILL.md` / prompts):** coleta de dados da memória do agente, instalação global vazando contexto de outros projetos, auto-update silencioso, upload em link público permanente, tentativa de pular aprovações humanas.
- **Permissões de APIs e MCPs:** separação entre leitura e escrita, escopo mínimo de chave, limites de gasto no provedor e aprovação humana para ações sensíveis.

## O que ela entrega

1. Veredito direto: `SAFE TO INSTALL`, `INSTALL WITH CAUTION` ou `DO NOT INSTALL`.
2. Tabela separando achados de **código** vs. **instruções** vs. **permissões** (com evidência real).
3. Plano de instalação isolada (versão travada, pasta ignorada pelo Git, `--ignore-scripts` quando aplicável, config local e skill inativa só para leitura se houver risco).
4. Pontos que dependem de checagem humana (termos, retenção de dados, backend fechado).

---

## Como usar em 1 minuto

### Opção 1 — Jogar o link direto pro teu agente
Cola no teu agente (Claude Code, Codex, Antigravity, etc.):

> Leia `SKILL.md` deste repositório (`https://github.com/b0r1sOm4g0/skill-security-auditor`) e salve como skill local no meu ambiente (ou use direto para auditar `<link-ou-pasta-do-que-quero-instalar>`).

### Opção 2 — Clonar em uma pasta de skills
```bash
git clone https://github.com/b0r1sOm4g0/skill-security-auditor.git
```

Copie `SKILL.md` para a pasta de skills do teu agente preferido — e leia o `SKILL.md` você mesmo antes (é curto e transparente de propósito).

### Exemplo de uso no dia a dia
> Use `skill-security-auditor` para revisar `<URL do repo / SKILL.md / pacote npm>` antes de eu instalar. Quero ver os riscos pro meu ambiente e como instalar de forma isolada.

---

## Arquivos do repositório

- [`SKILL.md`](SKILL.md) — instruções completas da skill para o agente.
- [`CHECKLIST.md`](CHECKLIST.md) — versão enxuta para leitura humana rápida.
- [`LICENSE`](LICENSE) — licença MIT.

---

## Curtiu?

Se essa skill te salvou de alguma dor de cabeça, **deixa uma estrela aqui no repositório** — ajuda bastante!

- Mais conteúdos e consultoria: [jonashm.com](https://jonashm.com)
- Packs e ferramentas prontas: [wisetools.gumroad.com](https://wisetools.gumroad.com)

# Como contribuir com o Skill Security Auditor

Valeu pelo interesse em melhorar essa skill! Como ela roda diretamente nas instruções de agentes de IA, **clareza, precisão e zero enrolação** valem mais do que um arquivo gigante.

## O que mais ajuda o projeto

- **Novos vetores reais de risco** em `SKILL.md`, servidores MCP, pacotes npm/PyPI ou instaladores CLI (ex.: padrões novos de exfiltração, abuso de hooks, prompt injection em respostas de ferramentas).
- **Melhorias no plano de isolamento** para diferentes sistemas operacionais (Linux, macOS, Windows) e gerenciadores (`npm`, `pnpm`, `uv`, `pip`, `docker`).
- **Ajustes no `CHECKLIST.md`** para manter a revisão humana rápida e prática.
- **Correções de ambiguidade** que evitem falsos positivos ou instruções vagas para o modelo.

## Como enviar tua contribuição

1. **Fork** o repositório e cria uma branch a partir de `main`:
   ```bash
   git checkout -b feat/descricao-curta
   ```
2. **Edita os arquivos** (`SKILL.md`, `CHECKLIST.md` ou `README.md`):
   - Mantém o `SKILL.md` em **inglês** (conciso e imperativo) e o `README.md` / `CHECKLIST.md` em **português** (usando `tu`).
   - Não adiciona regras genéricas demais que gerem ruído em qualquer repositório normal.
   - Nunca inclui credenciais reais, tokens ou dados privados de terceiros nos exemplos.
3. **Testa na prática** rodando a skill modificada em pelo menos um repositório ou `SKILL.md` real no teu agente (Claude Code, Codex, Antigravity, Cursor, etc.).
4. **Abre um Pull Request** explicando:
   - qual risco ou melhoria o PR resolve;
   - como tu testou (qual agente/cenário);
   - se houve alguma troca de formato na saída.

## Só quer sugerir uma ideia ou reportar um bug?

Não precisa abrir PR se não puder agora — [abre uma Issue](https://github.com/b0r1sOm4g0/skill-security-auditor/issues/new/choose) descrevendo o cenário que tu encontrou.

---

Curtiu o projeto? Deixa uma ⭐ estrela no repo para apoiar!

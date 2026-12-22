# Checklist rápido antes de instalar qualquer Skill, MCP ou API

Use esta lista toda vez que vir uma ferramenta nova de IA na timeline antes de rodar `install`:

## 1. Nunca instale direto
- [ ] Baixe/leia apenas para inspeção primeiro (sem rodar `npm install`, `npx`, `pip install` ou `curl | sh`).
- [ ] Use um modelo forte para revisar **tanto o código quanto os arquivos de texto** (`SKILL.md`, `README.md`, schemas MCP).

## 2. Código e dependências
- [ ] Lê arquivos fora da pasta do projeto (`.env`, `.ssh`, `~/.config`, cookies, keychain)?
- [ ] Tem scripts de ciclo de vida suspeitos (`preinstall`, `postinstall`, `prepare`)?
- [ ] Versão está travada (sem `latest`, `*` ou branch solta)?
- [ ] Faz chamadas de rede para domínios não documentados?

## 3. Instruções (`SKILL.md` / prompts)
- [ ] Pede para ler seu e-mail, nome ou dados da memória do agente no setup?
- [ ] Quer rodar **globalmente** em todos os seus projetos (risco de vazar contexto)?
- [ ] Faz **auto-update** sobrescrevendo a própria instrução sem você aprovar?
- [ ] Envia arquivos para links públicos que não expiram?
- [ ] Manda o agente ignorar alertas de segurança ou aprovar comandos sem perguntar?

## 4. Permissões de API / MCP
- [ ] Comece sempre em modo **somente leitura**, se possível.
- [ ] Use chave separada, revogável e com **limite de gasto** direto no painel do provedor.
- [ ] Exija confirmação humana antes de publicar, pagar, enviar mensagem ou apagar dados.

## 5. Como isolar para testar
- [ ] Crie uma pasta de teste separada e coloque no `.gitignore`.
- [ ] Instale com versão fixa e `--ignore-scripts` (quando suportado pelo gerenciador).
- [ ] Deixe credenciais e configs **só dentro da pasta de teste**.
- [ ] Se o código for limpo mas o `SKILL.md` tiver risco, **não ative a skill** — guarde apenas como arquivo de leitura.

---

Mantido por Jonas Melo · [jonashm.com](https://jonashm.com) · [wisetools.gumroad.com](https://wisetools.gumroad.com)

<p align="center">
  <a href="https://skill-security-auditor.jonashm.com/">
    <img src="assets/social-preview.png" alt="Skill Security Auditor — Audit skills, MCPs & APIs before installing" width="100%">
  </a>
</p>

<h1 align="center">🛡️ Skill Security Auditor</h1>

<p align="center">
  <strong>Audita código e instruções (<code>SKILL.md</code>) de qualquer skill, MCP, CLI ou API antes de instalar.</strong>
</p>

<p align="center">
  <a href="https://skill-security-auditor.jonashm.com/"><img src="https://img.shields.io/badge/Página%20oficial-skill--security--auditor.jonashm.com-10b981?style=flat-square" alt="Página oficial"></a>
  <img src="https://img.shields.io/badge/Padrão-SKILL.md-0891b2?style=flat-square" alt="SKILL.md">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Licença-MIT-eab308?style=flat-square" alt="Licença MIT"></a>
  <a href="https://github.com/b0r1sOm4g0/skill-security-auditor/stargazers"><img src="https://img.shields.io/github/stars/b0r1sOm4g0/skill-security-auditor?style=flat-square&color=f59e0b" alt="GitHub stars"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-bem--vindos-22c55e?style=flat-square" alt="PRs bem-vindos"></a>
</p>

<p align="center">
  ⭐ <strong>Curtiu a skill?</strong> <a href="https://github.com/b0r1sOm4g0/skill-security-auditor">Deixa uma estrela aqui no repositório</a> — ajuda muito o projeto a chegar em mais devs!<br>
  🏆 <strong>Curtiu? <a href="https://mamaevireidev.com.br/?p=skill-security-auditor">Vota no ranking do mamãe virei dev</a></strong> — é só abrir a ficha e curtir, sem cadastro.<br>
  🌐 <a href="https://skill-security-auditor.jonashm.com/">Página do projeto</a> · 🤝 <a href="#-como-contribuir">Contribuir</a> · ☕ <a href="#-apoie-o-projeto">Apoiar (Pix ou USDT)</a> · 🇺🇸 <a href="#-english-summary">English</a>
</p>

---

## 🎯 Por que essa skill existe?

A regra central é simples: **código limpo não garante instrução segura.**

Muitas vezes o pacote npm/Python não lê `.env` nem `.ssh`, mas o `SKILL.md` manda o agente:
- instalar **globalmente** e vazar contexto privado de outros projetos;
- puxar **e-mail, nome ou dados da tua memória** no setup;
- fazer **auto-update silencioso** sobrescrevendo a própria instrução sem tu revisar;
- subir arquivos locais para **links públicos que não expiram**;
- ignorar alertas de segurança ou aprovar comandos destrutivos sem perguntar.

O **Skill Security Auditor** funciona em **Claude Code, Codex, Antigravity, Cursor** e qualquer agente compatível com `SKILL.md`, e bloqueia a instalação até concluir a auditoria e tu aprovar o plano isolado.

---

## 🔍 O que ela audita

| Camada | O que verifica na prática |
| :--- | :--- |
| **📦 Código e dependências** | Leitura fora da pasta (`.env*`, `~/.ssh`, `~/.aws`, `~/.config`, perfis de navegador, keychain), scripts `preinstall`/`postinstall`/`prepare`, chamadas de rede não documentadas, blobs ofuscados e versões soltas (`latest`, `*`). |
| **📝 Instruções (`SKILL.md` / prompts)** | Coleta de PII ou memória do agente, instalação global vazando contexto entre projetos, auto-update silencioso, upload em link público permanente, escalonamento de ferramentas e vetores de *prompt injection*. |
| **🔑 Permissões de APIs e MCPs** | Separação leitura vs. escrita/exclusão, chaves com escopo mínimo e limite de gasto no provedor, persistência local fora do Git e trava de aprovação humana antes de publicar, pagar, enviar mensagem ou apagar dados. |

---

## 📋 O que ela entrega em toda auditoria

1. **Veredito direto:**
   - `SAFE TO INSTALL (WITH STANDARD ISOLATION)` — sem sinais críticos.
   - `INSTALL WITH CAUTION (ISOLATE & RESTRICT)` — riscos encontrados, mas mitigáveis localmente.
   - `DO NOT INSTALL` — comportamento malicioso, roubo de credencial ou risco sem mitigação.
2. **Tabela de achados com evidência real** (caminho do arquivo, linha ou trecho citado), separando **código**, **instruções** e **permissões** — e deixando claro o que não deu para inspecionar (como backends fechados).
3. **Plano de instalação isolada** pronto para copiar e colar: versão travada, pasta temporária no `.gitignore`, `--ignore-scripts`, config/chaves locais e opção de manter o `SKILL.md` **inativo só para leitura** se houver risco nas instruções.
4. **Checklist humano:** termos, retenção de dados, preço e configuração de chave revogável que dependem da tua checagem.

---

## ⚡ Como usar em 1 minuto

### Opção 1 — Passar o link direto pro teu agente
Cola no teu agente (**Claude Code, Codex, Antigravity, Cursor**):

> Leia `SKILL.md` deste repositório (`https://github.com/b0r1sOm4g0/skill-security-auditor`) e salve como skill local no meu ambiente (ou use direto para auditar `<link-ou-pasta-do-que-quero-instalar>`).

### Opção 2 — Clonar na tua pasta de skills
```bash
git clone https://github.com/b0r1sOm4g0/skill-security-auditor.git
```

Copia o [`SKILL.md`](SKILL.md) para a pasta de skills do teu agente — e lê o arquivo tu mesmo antes de ativar (ele é curto, direto e transparente de propósito).

### Exemplo de uso no dia a dia
> Use `skill-security-auditor` para revisar `<URL do repo / SKILL.md / pacote npm>` antes de eu instalar. Quero ver os riscos pro meu ambiente e como instalar de forma isolada.

---

## 📂 Arquivos do repositório

| Arquivo | Descrição |
| :--- | :--- |
| [`SKILL.md`](SKILL.md) | Instruções completas da skill para o agente (em inglês para máxima precisão nos modelos). |
| [`CHECKLIST.md`](CHECKLIST.md) | Versão enxuta em português para leitura humana rápida antes de rodar `install`. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Guia prático para sugerir novas checagens, vetores de risco ou melhorias. |
| [`LICENSE`](LICENSE) | Licença MIT — livre para usar, adaptar e redistribuir. |

---

## 🤝 Como contribuir

Achou um padrão novo de risco em skills, MCPs ou pacotes npm/PyPI? Quer melhorar o fluxo de auditoria ou traduzir exemplos? **Contribuições são muito bem-vindas!**

1. **Dá um Fork** neste repositório e cria uma branch descritiva (`git checkout -b feat/nova-checagem-mcp`).
2. **Faz teu ajuste** mantendo a skill enxuta, objetiva e sem falsos positivos exagerados.
3. **Testa no teu agente** contra pelo menos um repo real para validar se o veredito e a tabela ficam claros.
4. **Abre um Pull Request** explicando qual risco ou cenário a mudança cobre.

Sem tempo pra PR? [Abre uma Issue](https://github.com/b0r1sOm4g0/skill-security-auditor/issues/new/choose) contando o cenário que tu encontrou. Lê o guia completo em [`CONTRIBUTING.md`](CONTRIBUTING.md).

---

## ⭐ Curtiu? Deixa uma estrela!

Se essa skill te salvou de instalar algo suspeito ou te poupou tempo revisando um MCP/repo novo, **deixa uma ⭐ estrela no topo da página** — é de graça e ajuda outros devs a encontrarem o projeto.

---

## ☕ Apoie o projeto

O **Skill Security Auditor** é 100% gratuito e código aberto (MIT). Se ele te poupou tempo ou dor de cabeça, tu pode pagar um café com qualquer valor via **Pix** ou **USDT**:

<table>
  <tr>
    <td align="center"><strong>Pix</strong><br><br><img src="assets/pix-qr.png" alt="QR code do Pix — pix@jonashm.com" width="180"><br><br><code>pix@jonashm.com</code></td>
    <td align="center"><strong>USDT · rede Solana</strong><br><br><img src="assets/usdt-solana-qr.png" alt="QR code do endereço USDT na rede Solana" width="180"><br><br><code>8oxbot…zzFgUe</code></td>
  </tr>
</table>

**Pix copia e cola:**
```text
00020126370014br.gov.bcb.pix0115pix@jonashm.com5204000053039865802BR5910Jonas Melo6009SAO PAULO62070503***630494F8
```

**USDT (rede Solana):**
```text
8oxbottkuQHwvgp4Jp2KchnwMVVwFXcHLZhL4hzzFgUe
```
Usa só a rede Solana: por outra rede, o valor pode se perder.

- 🌐 Mais projetos e consultoria: [jonashm.com](https://jonashm.com)
- 🧰 Packs e ferramentas prontas: [wisetools.gumroad.com](https://wisetools.gumroad.com)

---

## 🇺🇸 English summary

**Open-source, MIT-licensed agent skill** for **Claude Code, Codex, Antigravity, Cursor**, and any `SKILL.md`-compatible agent. It audits both **executable code/dependencies** and **natural-language instructions (`SKILL.md`, prompts, MCP schemas)** *before* installation, returning a clear verdict (`SAFE TO INSTALL`, `INSTALL WITH CAUTION`, or `DO NOT INSTALL`), an evidence-backed findings table, and an isolated setup plan.

- 🌐 Landing page: [PT](https://skill-security-auditor.jonashm.com/pt/) · [EN](https://skill-security-auditor.jonashm.com/en/) · [ES](https://skill-security-auditor.jonashm.com/es/)
- 🤝 Contributions & new audit rules welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md) or [open an issue](https://github.com/b0r1sOm4g0/skill-security-auditor/issues).
- ⭐ If it saved you from a bad install, please **star the repo**!

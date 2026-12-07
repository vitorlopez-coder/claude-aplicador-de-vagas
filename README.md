# Claude Aplicador de Vagas

Um assistente que usa o **Claude** para se candidatar a vagas por você. Você envia seu currículo e portfólio, responde um mini formulário (tipo de vaga, CLT/PJ, pretensão salarial, cidade...) e o Claude passa a procurar vagas e preencher as candidaturas, respondendo as perguntas dos sites com os **seus** dados.

Funciona com LinkedIn, Gupy, Catho, Indeed, InfoJobs, Vagas.com, Glassdoor, Jooble, BNE, Empregos.com e qualquer outro site de vagas aberto no navegador (lista completa em `skills/aplicar-vagas/sites/indice.md`). Também busca **concursos públicos** compatíveis com o seu perfil.

> Feito a partir de uma experiência real: dezenas de candidaturas feitas com o Claude no navegador, com as regras e armadilhas que apareceram no caminho.

---

## O que ele faz

1. **Configura o seu perfil** (uma vez): lê seu currículo e portfólio, faz o formulário e guarda tudo em `perfil/`.
2. **Procura vagas** que combinam com você e descarta as que não combinam (área errada, salário abaixo do mínimo, cidade impossível, exige formação que você não tem).
3. **Preenche e envia as candidaturas**, respondendo as perguntas do site com as respostas do seu perfil.
4. **Entra no site da empresa quando a vaga pede.** Se a vaga leva a um portal próprio, o Claude vai até lá e preenche etapa por etapa (você digita só a senha e os códigos).
5. **Completa o seu cadastro nos sites.** Se um site pedir currículo ou informações manuais, você entra na conta e o Claude confere o que falta no perfil do site e preenche sozinho com os seus dados.
6. **Só pergunta o que realmente trava.** Perguntas novas que ele não sabe responder vêm todas juntas, e a resposta fica salva para as próximas vagas.
7. **Registra tudo** em `registro/candidaturas.md`: o que foi enviado, o que ficou pendente e o que foi descartado (e por quê).
8. **Busca concursos públicos** abertos para a sua área, com salário, taxa, prazo e como se inscrever.

## O que ele NÃO faz

- **Não digita sua senha.** Você faz o login nos sites; o Claude continua depois.
- **Não resolve CAPTCHA.**
- **Não inventa experiência, formação ou ferramentas.** Se a vaga pede algo que você não tem, ele responde com honestidade ou pula a vaga.
- **Não manda mensagens ou e-mails por você** sem você pedir.

---

## Requisitos

- Uma conta no Claude e **uma destas opções**:
  - **App Claude Desktop (aba Code)**, que já traz um navegador embutido. É o caminho mais simples.
  - **Claude Code** no terminal com a extensão **Claude in Chrome**.
- Contas já criadas nos sites de vagas onde você quer se candidatar.
- Currículo em PDF ou DOCX e, se tiver, o link do portfólio (Behance, site, Drive, GitHub...).

---

## Instalação

### Opção A: clonar e abrir a pasta (mais fácil)

```bash
git clone https://github.com/vitorlopez-coder/claude-aplicador-de-vagas.git
```

Abra a pasta `claude-aplicador-de-vagas` no Claude (Desktop ou `claude` no terminal) e escreva:

```
Quero configurar meu perfil para me candidatar a vagas.
```

O arquivo `CLAUDE.md` da pasta faz o Claude iniciar o formulário sozinho.

### Opção B: instalar como plugin

No Claude Code:

```
/plugin marketplace add vitorlopez-coder/claude-aplicador-de-vagas
/plugin install aplicador-de-vagas@claude-aplicador-de-vagas
```

Depois use: `configurar perfil`, `aplicar vagas` ou `buscar concursos`.


---

## Como usar

### 1. Primeira vez: configurar o perfil

Diga "configurar meu perfil". O Claude vai:

1. Pedir que você coloque o **currículo** (e, se tiver, portfólio e certificados) na pasta `perfil/entrada/` ou cole o link.
2. Ler os arquivos e **preencher o que conseguir sozinho**.
3. Fazer um mini formulário de **no máximo 10 perguntas**, só sobre o que o currículo não diz (idiomas, formação e ferramentas ele já leu, então não pergunta):
   - Que cargos procura? Que áreas evitar?
   - CLT, PJ, estágio, freelance, temporário?
   - Remoto, híbrido ou presencial? Em que cidades?
   - Pretensão salarial (CLT e PJ) e o mínimo que aceita
   - Quando pode começar?
   - Quais sites usa? Envia direto ou pede OK? Quantas por rodada?
   - Perguntas raras (PCD, diversidade, viagens) só aparecem se algum site pedir, e a resposta fica salva.
4. Mostrar o perfil pronto para você **conferir e corrigir**.

Tudo é salvo em `perfil/perfil.md` e `perfil/respostas.md` (**fora do Git**, só no seu computador).

### 2. Aplicar para vagas

Diga "aplicar vagas" (ou "aplicar no LinkedIn", "aplicar na Gupy"...). O Claude abre o navegador, pede para você fazer login se for preciso, procura, filtra, preenche e envia, e no fim entrega um relatório.

### 3. Concursos públicos

Diga "buscar concursos". Ele varre os portais de concursos e lista o que é compatível com a sua formação e a sua área.

---

## Estrutura

```
claude-aplicador-de-vagas/
├── CLAUDE.md                  instruções que o Claude lê ao abrir a pasta
├── .claude-plugin/            instalação como plugin
├── skills/
│   ├── configurar-perfil/     formulário e leitura do currículo
│   ├── aplicar-vagas/         regras gerais + guia de cada site (sites/)
│   └── buscar-concursos/      busca de concursos públicos
├── perfil/                    SEUS dados (ignorados pelo Git)
│   ├── perfil.exemplo.md      modelo
│   └── entrada/               coloque aqui currículo e portfólio
└── registro/                  histórico de candidaturas (ignorado pelo Git)
```

## Privacidade

- O `.gitignore` impede que `perfil/` e `registro/` sejam publicados. **Antes de fazer `git push`, confira com `git status` que nenhum dado pessoal está na lista.**
- Os dados ficam no seu computador e são enviados ao Claude como em qualquer conversa.

## Avisos importantes

- **Termos de uso dos sites.** Alguns sites (LinkedIn, por exemplo) restringem automação. Use com moderação, em ritmo humano, e por sua conta e risco. Prefira poucas candidaturas bem escolhidas a centenas aleatórias.
- **Revise o que for importante.** O Claude pode errar um campo. O relatório final lista tudo que foi enviado para você conferir.
- Os guias de **LinkedIn e Gupy** vêm de uso real. Os dos **demais sites** (Catho, Indeed, InfoJobs, Vagas.com, Glassdoor, Jooble, BNE, Empregos.com) são menos testados: ajude a melhorar!

## Contribuindo

Achou um site novo, uma armadilha ou uma pergunta que o Claude errou? Abra um *pull request* adicionando ou corrigindo o arquivo do site em `skills/aplicar-vagas/sites/`. Nunca inclua dados pessoais.

## Licença

MIT.

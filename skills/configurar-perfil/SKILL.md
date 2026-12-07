---
name: configurar-perfil
description: Primeira configuração (ou atualização) do perfil de quem quer se candidatar a vagas. Lê currículo e portfólio, faz um mini formulário (tipo de vaga, CLT/PJ, modalidade, pretensão salarial, idiomas, sites) e salva em perfil/perfil.md e perfil/respostas.md. Use quando a pessoa disser "configurar perfil", "começar", "atualizar meu currículo/pretensão" ou quando perfil/perfil.md não existir.
---

# Configurar perfil

> **Onde ficam os arquivos:** os dados da pessoa (`perfil/`, `registro/`) ficam na **pasta de trabalho atual**. Os arquivos de apoio desta skill (modelos, guias de sites em `skills/.../sites/`) ficam na pasta do **plugin/repositório** (`${CLAUDE_PLUGIN_ROOT}` quando instalado como plugin). Se um caminho como `skills/...` ou `perfil/perfil.exemplo.md` não existir na pasta atual, procure-o na pasta do plugin.

Objetivo: deixar tudo pronto para que as candidaturas sejam feitas **sem perguntar de novo**. Fale em português simples.

## Ordem obrigatória

1. **Primeira mensagem: só peça o currículo** (e o portfólio, se houver). **Nenhuma pergunta de formulário ainda.**
2. **Leia** o currículo e o portfólio por inteiro.
3. **Só então** pergunte o que faltou (pretensão salarial, CLT ou PJ, modalidade etc.), pulando qualquer pergunta que o currículo já responda (ex.: se ele traz "pretensão R$ 3.000" ou "objetivo: vaga PJ", não pergunte isso).
4. Comece a pergunta mostrando o que você entendeu: "Li seu currículo. Você é X, com experiência em Y e Z. Faltam só estas coisas:"

## Passo 1: coletar os arquivos

Peça, de uma vez só:

1. **Currículo** (PDF ou DOCX). A pessoa pode colocar em `perfil/entrada/` ou informar o caminho.
2. **Portfólio**: link (Behance, site, Drive, GitHub, Notion...) e/ou arquivos. Opcional.
3. **Extras** opcionais: certificados, carta de apresentação, perfil do LinkedIn (URL).

Leia tudo o que puder: PDF com a ferramenta de leitura de arquivos; links no navegador. Se o portfólio estiver atrás de login, peça só o link e use o que já está no currículo.

## Passo 2: extrair o que for possível

Preencha sozinho (sem perguntar) a partir dos documentos:
nome, e-mail, telefone, cidade/UF, links, formação (curso, instituição, situação, datas), experiências (empresa, cargo, período, o que fez), habilidades e ferramentas, idiomas, certificados.

**Regra de ouro:** use apenas o que está escrito. Dúvida de data, cargo ou ferramenta vira pergunta, nunca suposição.

## Passo 3: mini formulário (só o que o currículo NÃO diz)

**Regra:** nunca pergunte o que já está no currículo, no portfólio ou no LinkedIn: idiomas e níveis, formação, experiências, ferramentas, CNH, equipamento, cidade, contatos. Se o dado estiver lá, use-o em silêncio. Pergunte só o que **só a pessoa sabe**: o que ela quer daqui para frente. Se o currículo já traz objetivo, pretensão, tipo de contrato ou preferência de modalidade, **pule** essa pergunta.

Antes de perguntar, **proponha respostas a partir do currículo** para a pessoa só confirmar. Exemplo: "Pelo seu currículo, você é designer e editor de vídeo. Procura vagas de: designer gráfico, editor de vídeo, social media. Está certo?"

Faça em **um único bloco**, com opções para responder rápido ("1a, 2b..."). Se houver ferramenta de perguntas com opções, use-a. Máximo de 10 perguntas:

1. **Cargos que procura** (sugira os do currículo; a pessoa confirma ou corrige) e **nível** (estágio, júnior, pleno, sênior)
2. **O que NÃO quer** (áreas, cargos, tipos de empresa). Ex.: programação, telemarketing
3. **Contrato aceito** (marque vários): CLT, PJ, estágio, temporário, freelance, meio período
4. **Modalidade e lugar:** remoto, híbrido, presencial, e quais cidades/regiões aceita para híbrido ou presencial (sugira a cidade do currículo)
5. **Pretensão salarial:** CLT e PJ/freelance (valor mensal)
6. **Salário mínimo** abaixo do qual a vaga deve ser descartada
7. **Quando pode começar** e se está trabalhando agora (aviso prévio)
8. **Sites** onde quer se candidatar (LinkedIn, Gupy, Catho, Indeed, InfoJobs, Vagas.com, Glassdoor, Jooble, BNE, Empregos.com, Trampos.co, Emprega Brasil, outros). Sugira os que fazem sentido para a área
9. **Autonomia:** (e também: pode **criar contas** em sites de empresas usando seu e-mail, e marcar os consentimentos obrigatórios de privacidade? A senha sempre é você quem digita)
   Opções de envio: (a) enviar direto as candidaturas que combinam, (b) preencher e pedir OK antes de enviar, (c) só procurar e listar. E o **limite por rodada** (sugestão: 10 a 15)
10. **Concursos públicos?** Se sim, quais estados. (Opcional: empresas que quer evitar)

### Deduzir, não perguntar
- **Inglês/outro fuso/vaga em outro idioma:** se o currículo mostra inglês avançado, aceite vagas em inglês; senão, evite.
- **Formação em outra área:** use a regra do `aplicar-vagas` (vale "qualquer área"; descarte se exigir a área específica).
- **Mudar de cidade:** só se a pessoa disser; por padrão, não.

### Perguntar só quando um site pedir
Estas respostas só importam se o formulário de uma vaga perguntar. Nesse momento, pergunte uma vez e **salve em `perfil/respostas.md`**:
PCD, gênero, raça/cor e outras perguntas de diversidade (a pessoa pode escolher "prefiro não informar"), disponibilidade para viajar, sábados ou escala, valores da empresa e "por que quer trabalhar aqui?".

## Passo 4: textos prontos

Com base **só** no currículo e nas respostas, redija (e peça aprovação):

- **Apresentação curta** (3 a 5 linhas)
- **Por que me contratar** (4 a 6 linhas)
- **Experiência de destaque** (a mais relevante, 3 a 4 linhas)
- **Respostas-padrão** que os sites costumam perguntar: ferramentas e nível de domínio, "o que sabe sobre a empresa" (modelo), expectativas, ponto forte, ponto a melhorar, trabalho em equipe, prazos sob pressão, disponibilidade

Para cada texto, mostre à pessoa e peça "ok" ou ajustes. Use apenas fatos confirmados.

## Passo 5: salvar

Crie, a partir de `perfil/perfil.exemplo.md`:

- `perfil/perfil.md`: dados, preferências, regras de descarte, modo de trabalho.
- `perfil/respostas.md`: textos prontos e respostas já dadas (cresce a cada vaga).
- `registro/candidaturas.md`: vazio, com o cabeçalho do modelo.

Mostre um **resumo final** de poucas linhas e pergunte só: "Está tudo certo? Posso começar a procurar vagas?" Se a pessoa disser sim, siga `skills/aplicar-vagas/SKILL.md`.

## Atualizar

Se a pessoa corrigir algo no meio de uma conversa ("agora aceito PJ", "não quero mais X"), edite `perfil/perfil.md` na hora e confirme em uma linha.

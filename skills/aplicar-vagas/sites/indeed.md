# Indeed (buscar e aplicar)

> Parte testada na prática (busca e leitura das vagas); o envio depende do login da pessoa. Se algo mudar na tela, siga o que aparece e **melhore este arquivo** com um pull request (sem dados pessoais).

## 1. Login (feito pela pessoa)
- Use `br.indeed.com`. A busca e a leitura das vagas **funcionam sem login**, mas **candidatar-se exige login**.
- Antes de enviar, peça **uma vez** para a pessoa entrar na conta no navegador (e-mail, Google etc.). Você **nunca** digita senha nem código. Depois que ela avisar, siga sem pedir confirmação a cada vaga.
- Se aparecer verificação anti-robô (Cloudflare/CAPTCHA), peça para a pessoa resolver.

## 2. Procurar
- Monte a busca por URL, um cargo por vez, com a cidade ou "remoto":
  - `https://br.indeed.com/jobs?q=<cargo>&l=<cidade>&fromage=7` (`fromage` = últimos N dias; use 1, 3 ou 7).
  - Remoto: `l=Remoto` ou `&sc=0kf%3Aattr(DSQF7)%3B`. Modalidade e salário também podem ser filtrados na própria página.
- Faça uma busca para **cada cargo** do perfil (ex.: "designer gráfico", "editor de vídeo", "social media", "assistente de marketing"), com e sem "júnior".
- Os cartões da lista trazem título, empresa, local, salário (quando há) e a etiqueta **"Candidatura fácil"**. Anote o `jk` do link de cada vaga.

## 3. Ler e triar
- Abra cada candidata em `https://br.indeed.com/viewjob?jk=<id>`. A descrição é carregada por JavaScript: **leia no navegador**, não pelo HTML bruto.
- Descarte se: exige graduação/experiência/ferramenta que o perfil não tem, é estágio ou sênior (se a pessoa é júnior), fica fora da região/modalidade, paga abaixo do mínimo, ou o anúncio é de área excluída.
- Vagas **sem salário** não são motivo para descartar: a pretensão é respondida na candidatura.
- Anote o que descartou e o motivo (vai para o relatório).

## 4. Aplicar
- **"Candidatura fácil" / "Candidatar-se com o Indeed"**: abre um fluxo interno em etapas (contato → currículo → perguntas da empresa → revisar → enviar). Em cada etapa:
  - contato: use os dados do perfil; mantenha o currículo já salvo no Indeed (ou envie o arquivo da pessoa);
  - perguntas: responda com `perfil/perfil.md` e `perfil/respostas.md`. **Nunca invente** anos de experiência, ferramentas ou diplomas; se a resposta honesta for "não", responda "não" (ou pule a vaga se for requisito eliminatório);
  - pretensão: use o valor do perfil e respeite CLT/PJ;
  - desmarque opções de compartilhar o perfil publicamente ou receber e-mails de terceiros, se aparecerem.
- **Vagas que levam ao site da empresa** ("Candidatar-se no site da empresa"): siga `../SKILL.md`, passo 0.7 (entrar no site próprio e preencher). Se exigir cadastro longo, deixe como pendente.
- Se o Indeed mostrar "Você já se candidatou", pule.

## 5. Confirmar e registrar
- O envio só conta com a **tela de confirmação** ("Sua candidatura foi enviada"). Se travar, volte e tente de novo uma vez; se continuar, marque como pendente.
- Confira em `https://br.indeed.com/myjobs` (aba "Candidaturas").
- Registre cada vaga (empresa, cargo, link, enviada/pendente/descartada e motivo) em `registro/candidaturas.md`.

## Armadilhas
- A página `viewjob` às vezes abre como painel lateral na lista: se o botão não responde, abra a vaga em página própria.
- O Indeed pode pedir para refazer o login no meio do fluxo: avise a pessoa e continue depois.
- Alguns anúncios são duplicados (mesma vaga, vários `jk`): candidate-se uma vez só.

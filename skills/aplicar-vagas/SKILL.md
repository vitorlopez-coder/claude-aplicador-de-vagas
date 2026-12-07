---
name: aplicar-vagas
description: Procura vagas compatíveis com o perfil da pessoa e preenche/envia as candidaturas no navegador (LinkedIn, Gupy, Catho, Indeed, InfoJobs, Vagas.com e outros), respondendo as perguntas dos sites com perfil/perfil.md e perfil/respostas.md. Use quando a pessoa pedir para aplicar, se candidatar, procurar vagas ou continuar candidaturas.
---

# Aplicar vagas

> **Onde ficam os arquivos:** os dados da pessoa (`perfil/`, `registro/`) ficam na **pasta de trabalho atual**. Os arquivos de apoio desta skill (modelos, guias de sites em `skills/.../sites/`) ficam na pasta do **plugin/repositório** (`${CLAUDE_PLUGIN_ROOT}` quando instalado como plugin). Se um caminho como `skills/...` ou `perfil/perfil.exemplo.md` não existir na pasta atual, procure-o na pasta do plugin.

Pré-requisito: `perfil/perfil.md` existe. Se não, rode `skills/configurar-perfil/SKILL.md` primeiro.

## 0. Antes de começar

1. Leia `perfil/perfil.md`, `perfil/respostas.md` e o fim de `registro/candidaturas.md` (para **não repetir** vagas já tratadas).
2. Confirme o **modo de autonomia** do perfil (enviar direto / pedir OK / só listar). Se a pessoa já escolheu "enviar direto", **não pergunte de novo a cada vaga**: pergunte uma única vez no começo da sessão, "posso enviar as que combinarem, até N candidaturas?", e depois siga.
3. Escolha o navegador: use o navegador embutido do app (ferramentas `mcp__Claude_Browser__*`) ou, se não houver, o Claude in Chrome. Leia a skill do navegador, se existir, antes do primeiro passo.
4. Abra o site pedido e **veja se já está logado**. Se aparecer tela de login, peça à pessoa para entrar e avise quando terminar. **Nunca digite senha, código ou dado de cartão.**
5. Veja `sites/indice.md` (lista de todos os sites e a ordem sugerida) e leia o guia do site em `skills/aplicar-vagas/sites/` (linkedin, gupy, catho, indeed, infojobs, vagas-com, glassdoor, jooble, bne, empregos-com). Site sem guia: use `sites/outros-sites.md`. **Candidate-se em todos os sites da lista**, não só no LinkedIn e na Gupy. Quando o site tem candidatura própria (Indeed, Glassdoor, Catho, BNE...), aplique ali mesmo; quando a vaga só redireciona (comum no Jooble), aplique no site de destino.

## 0.5. Completar o cadastro do site (quando o site pedir informações manuais)

Muitos sites (Gupy, Catho, InfoJobs, Vagas.com, BNE...) só deixam candidatar com o **currículo/perfil do próprio site preenchido**. Quando o site pedir isso, ou quando o perfil do site estiver incompleto:

1. **Peça à pessoa para entrar na conta** do site (login, senha e verificação são dela). Se ela ainda não tem conta, peça permissão para criar; a senha e os códigos continuam sendo dela.
2. **Quando ela avisar que logou**, abra a área de perfil/currículo do site e **faça um diagnóstico**: o que está vazio, desatualizado ou com erro (dados pessoais, formação, experiências, habilidades, idiomas, links, pretensão, preferências de vaga).
3. **Compare com `perfil/perfil.md`** e preencha sozinho tudo o que o perfil já responde: experiências com datas e descrição, formação, habilidades, idiomas, links, pretensão e disponibilidade. Corrija erros de escrita e datas conforme o currículo.
4. **Não invente.** Campo sem resposta no perfil vira pergunta (agrupe todas e pergunte uma vez), e a resposta vai para `perfil/respostas.md`.
5. **Cuidado com o que já existe:** não apague nem sobrescreva informação que a pessoa colocou no site sem necessidade; só complete ou corrija o que está claramente errado. Se for trocar algo importante, avise.
6. **Campos que o site não aceita** (ex.: só LinkedIn no campo de link): coloque a informação onde couber (por exemplo, na descrição de uma experiência) e avise.
7. **Dados sensíveis** (documentos, CPF, RG, dados bancários, fotos): preencha só se a pessoa já os informou no perfil e o site realmente os exigir para a candidatura. Dados bancários e senhas nunca.
8. Ao terminar, **mostre um resumo curto do que foi preenchido ou corrigido** e registre em `registro/candidaturas.md` (ex.: "Catho: currículo completado em AAAA-MM-DD"). Só então comece a candidatar.

Repita esse passo sempre que o site pedir um dado novo, e quando a pessoa atualizar o perfil.

## 0.7. Vaga que manda para o site próprio da empresa

Quando a vaga (no LinkedIn, Indeed, Jooble etc.) leva a um **site específico para se candidatar** (portal de carreiras da empresa, Greenhouse, Lever, Workable, Kenoby, Pandapé, Google Forms...), **entre nesse site e preencha lá**, sem deixar como pendente só por isso:

1. Abra o link e veja o que o site exige: formulário direto, **cadastro/conta**, upload de currículo, perguntas, testes.
2. **Conta nova:** se o perfil diz que a pessoa autoriza criar contas em sites de empresas (pergunta do formulário), crie usando o **e-mail do perfil**. A **senha é sempre da pessoa**: peça que ela digite a senha e os códigos de verificação, e depois continue. Se não houver autorização, peça uma vez e anote.
3. **Já tem conta** (o site avisa que o e-mail existe): peça à pessoa para entrar e continue.
4. **Vá preenchendo etapa por etapa**, com `perfil/perfil.md` e `perfil/respostas.md`: dados pessoais, currículo (upload do arquivo de `perfil/entrada/`), experiências, formação, idiomas, links, pretensão, disponibilidade, perguntas da vaga. Se o site tem leitura automática do currículo, **confira e corrija** o que ele preencheu errado.
5. **Termos e consentimentos:** marque apenas o que é **obrigatório** para enviar (ex.: política de privacidade/LGPD) se a pessoa autorizou isso no perfil. Desmarque newsletters, alertas e compartilhamento com terceiros. Se não houver autorização, pergunte uma vez.
6. **Testes, vídeo, tarefa prática, entrevista gravada, CAPTCHA:** pare nessa etapa, deixe tudo salvo e marque como pendente com o link e o que falta.
7. Antes de enviar, confira o resumo do site. Envie conforme o modo de autonomia e **confirme** a tela de sucesso (ou o e-mail de confirmação, se a pessoa liberar a leitura).
8. **Registre** no `registro/candidaturas.md`: site, vaga, se foi criada conta (para a pessoa saber onde tem cadastro) e o status.

Se o site for desconfiável (pede pagamento, dados bancários, senha de e-mail, domínio estranho, só WhatsApp), **não preencha nada** e avise a pessoa.

## 1. Procurar

- Use os cargos do perfil como busca, mais variações em português (ex.: "designer gráfico", "social media", "editor de vídeo").
- Aplique filtros do site: modalidade, localização, data de publicação (últimos 3 a 7 dias), candidatura simplificada quando existir.
- Priorize vagas **em português e no Brasil**, a menos que o perfil aceite outras.

## 2. Triar antes de abrir o formulário

Leia a descrição inteira. **Descarte** (e registre o motivo) quando:

- o cargo ou a área está em "NÃO quero";
- o salário informado está abaixo do mínimo do perfil;
- o local não cabe (presencial/híbrido fora das cidades aceitas);
- exige **formação, registro ou certificação** que a pessoa não tem (OAB, CREA, CRM, "graduação em Publicidade", etc.). Se disser "ensino superior em qualquer área" e a pessoa tem superior, vale;
- exige senioridade muito acima, ou é estágio sem a pessoa aceitar estágio;
- a empresa está na lista de evitar, ou já foi candidatada (veja o registro);
- o anúncio é suspeito: pede pagamento, depósito, "taxa de inscrição", dados bancários, ou contato só por WhatsApp pessoal. **Descarte e avise a pessoa.**

## 3. Preencher

- Currículo: use o arquivo de `perfil/entrada/` quando o site pedir upload; se o site já tem currículo salvo, use-o.
- Dados pessoais: do perfil.
- Pretensão salarial: CLT ou PJ conforme o contrato da vaga. Se o site pedir faixa, escolha a faixa que contém o valor.
- **Desmarque** "seguir a empresa" e "receber e-mails/alertas" (a menos que a pessoa queira).
- Perguntas de múltipla escolha (sim/não, nível de inglês, disponibilidade, mora perto): responda pelo perfil. Em caso de "mora perto?", responda a verdade com o contexto ("Moro em X; tenho interesse na vaga presencial").
- Perguntas abertas: use `perfil/respostas.md` e adapte ao cargo. Respostas curtas, concretas, sem exagero, **sem inventar**.
- Perguntas de diversidade/PCD/saúde: use o que está no perfil; sem dado, "prefiro não informar".
- Não marque nível de domínio de uma ferramenta acima do que consta no perfil.

### Pergunta nova que você não sabe responder
1. Se for opcional e não pesar na vaga, pule.
2. Se for obrigatória: **guarde** a vaga como pendente, continue as outras e, no fim, **faça todas as perguntas de uma vez** à pessoa.
3. Quando ela responder, **grave em `perfil/respostas.md`** e aplique em todas as vagas.

### Etapas que exigem a pessoa
Teste prático, vídeo gravado, formulário externo, e-mail para o recrutador, CAPTCHA, verificação por SMS/e-mail, mensagem à empresa. Marque como pendente com o link e siga adiante.

## 4. Enviar

- No modo "enviar direto": envie, e **confirme** na tela que apareceu a mensagem de sucesso (ex.: "Candidatura enviada"). Se o site não mostrar confirmação, procure a vaga na lista de candidaturas do site antes de marcar como enviada.
- No modo "pedir OK": mostre um resumo (vaga + respostas-chave) e espere.
- Não candidate duas vezes à mesma vaga. Respeite o limite da rodada.
- Ritmo humano: sem disparar dezenas de candidaturas em segundos. Se o site mostrar aviso de limite, bloqueio ou verificação, **pare** e avise.

## 5. Registrar e reportar

Atualize `registro/candidaturas.md` (modelo: `registro/modelo-candidaturas.md`) com Enviadas, Pendentes e Descartadas (com motivo e link). Respostas novas vão para `perfil/respostas.md`.

Relatório final (curto, em português):
- ✅ enviadas (cargo, empresa)
- ⏳ pendentes e **o que a pessoa precisa fazer**
- ❌ descartadas e por quê (uma linha cada)
- perguntas novas respondidas que foram salvas

## Regras de ouro

1. Nunca invente. Nunca exagere.
2. Nunca digite senha nem resolva CAPTCHA.
3. Pergunte só o que trava, e tudo junto.
4. Registre tudo.
5. Se o site mudou e o guia está errado, siga o que vê na tela e anote a correção em `sites/<site>.md` (sem dados pessoais).

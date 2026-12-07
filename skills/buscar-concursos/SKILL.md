---
name: buscar-concursos
description: Procura concursos públicos abertos compatíveis com a formação e a área da pessoa (estado, cargo, nível, salário, prazo, taxa, banca e como se inscrever) e gera uma lista em registro/concursos.md. Use quando a pessoa pedir concursos, "concurso público" ou "prefeitura/estado/órgão".
---

# Buscar concursos públicos

> **Onde ficam os arquivos:** os dados da pessoa (`perfil/`, `registro/`) ficam na **pasta de trabalho atual**. Os arquivos de apoio desta skill (modelos, guias de sites em `skills/.../sites/`) ficam na pasta do **plugin/repositório** (`${CLAUDE_PLUGIN_ROOT}` quando instalado como plugin). Se um caminho como `skills/...` ou `perfil/perfil.exemplo.md` não existir na pasta atual, procure-o na pasta do plugin.

Não existe "candidatura automática" em concurso: a pessoa **se inscreve, paga a taxa e faz a prova**. O seu trabalho é **achar, filtrar e explicar** para ela decidir.

## 1. Entenda o alvo
Do `perfil/perfil.md`: estados/cidades preferidos, cargos/áreas, **nível de escolaridade** (médio, técnico, superior) e **a área da formação**. Pergunte só o que faltar (ex.: "aceita concursos em outros estados?").

## 2. Fontes (navegador)
- **PCI Concursos** (`pciconcursos.com.br`): listas por região (`/concursos/sudeste/`, `/concursos/nacional/`, `/concursos/<uf>/`). Cada cartão traz órgão, UF, vagas, salário, cargos, nível e prazo; o link leva à página da notícia com cargos, salários, datas, taxa e banca.
- **JC Concursos** (`jcconcursos.com.br/concursos/inscricoes-abertas/<uf>`): inscrições abertas por estado.
- Edital oficial: no site da **banca** (FGV, FCC, VUNESP, Cebraspe, IBFC, Instituto Ação, Consulplan...) ou da prefeitura/órgão.
- Se um site não abrir ou estiver fora do ar, tente o outro. A busca na web serve de apoio, mas confira o prazo no edital: informação de terceiros pode estar desatualizada.

Dica técnica: para varrer muitas páginas, rode JavaScript na própria aba do site (o `fetch` só funciona na mesma origem) e procure palavras-chave nos textos (cargos, "nível superior", "qualquer área").

## 3. Filtre
Mantenha apenas:
- inscrições **abertas hoje** (prazo ainda não encerrado);
- cargo na área da pessoa (ou **aberto a qualquer formação superior**, se ela tem superior);
- escolaridade compatível. **Leia o requisito:** "Analista de Comunicação" geralmente exige Comunicação/Jornalismo/Publicidade; "nível superior em qualquer área" serve para qualquer graduação;
- áreas que a pessoa **não** quer ficam de fora.

Se não houver nada na região, **amplie por etapas**: UFs vizinhas, nacional, cargos parecidos, nível técnico/médio na mesma área, e diga claramente que na região não há.

## 4. Entregue
Salve em `registro/concursos.md` e resuma no chat. Para cada concurso:

- Órgão, cidade/UF, banca
- Cargo, vagas, escolaridade exigida (e a formação aceita)
- **Salário**, jornada se houver
- **Inscrição:** início e fim, **taxa**, onde se inscrever (link)
- Data/local da prova, tipos de prova
- Observação: "serve para o seu perfil?" (sim / provavelmente / só com outra formação)

Ordene por **prazo mais próximo** e destaque os que vencem em menos de 7 dias. Aponte erros comuns: taxa, isenção de taxa (CadÚnico, doador de sangue, estudante), documentos exigidos, e a necessidade de **ler o edital completo**.

## 5. Acompanhar
Ofereça repetir a busca periodicamente e **avise** quando abrir algo novo na região.

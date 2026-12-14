# Indicadores financeiros · Fundação Porta Aberta (site)

**App no ar: https://projindicadores.github.io/indicadores-fpa/**

Este repositório só publica o app. O código do app fica no repositório original,
[rafaelcarnauskas/IndicadoresFinanceiros-FPA](https://github.com/rafaelcarnauskas/IndicadoresFinanceiros-FPA).
Mudanças no app devem ser feitas lá, e chegam ao site sozinhas em até uma hora.

Vai administrar o site ou o app? Leia o [guia do admin](GUIA_ADMIN.md).

## Como funciona

- O site usa o [Stlite](https://github.com/whitphx/stlite), que roda o Streamlit **dentro do navegador**.
  Os relatórios enviados são processados no próprio computador de quem usa o app: não vão para nenhum servidor.
- Na primeira abertura, o navegador baixa o Python e as bibliotecas, o que leva de 15 a 60 segundos.
  Nas próximas vezes, o carregamento é mais rápido.
- A automação em [.github/workflows/publicar.yml](.github/workflows/publicar.yml):
  - roda de hora em hora, a cada push na `main` deste repositório e pelo botão **Run workflow** na aba **Actions**;
  - pega a versão mais recente do app no repositório original e a publica no GitHub Pages;
  - na execução de hora em hora, só publica se algo mudou.
- O arquivo [versao.txt](https://projindicadores.github.io/indicadores-fpa/versao.txt) mostra qual versão está no ar.

## Qual branch do app é publicada

A variável `BRANCHES_APP`, no início da automação, lista as branches do repositório original em ordem de preferência.
O site usa a primeira que existir:

1. `identidade-visual-fpa`: a versão nova, com a identidade visual da FPA, enquanto ela não entra na `main`.
2. `main`.

Quando o pull request da identidade visual for aceito e a branch for apagada, o site passa a seguir a `main` sozinho.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | Página que carrega o Stlite e o app. A versão do Stlite fica fixada aqui. |
| `.github/workflows/publicar.yml` | Automação que monta e publica o site. |

O app usa as dependências do `requirements.txt` do repositório original, exceto o Streamlit, que já vem no Stlite.

## Limitações

- Não tem senha: os Secrets do Streamlit não existem no navegador. O app não guarda dados, então quem abre o link
  só vê a tela de envio de arquivos.
- O site roda a versão do Streamlit que vem no Stlite, que pode ser um pouco mais antiga que a do Streamlit Cloud.

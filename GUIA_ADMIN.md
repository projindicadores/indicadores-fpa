# Guia do admin

Para quem assume o site e o app de indicadores.

Este guia não repete o que já está documentado em outros lugares:

- [README deste repositório](README.md): como o site funciona e qual branch do app é publicada.
- [README do app](https://github.com/rafaelcarnauskas/IndicadoresFinanceiros-FPA/blob/main/README.md), seção "Para quem mantém o app": rodar no computador, linha de comando, constantes de cada aditivo e publicação no Streamlit Cloud. Até o pull request da identidade visual entrar, essa seção só existe na [branch `identidade-visual-fpa`](https://github.com/rafaelcarnauskas/IndicadoresFinanceiros-FPA/blob/identidade-visual-fpa/README.md).

## Acessos

| O quê | Quem pode mexer |
|---|---|
| Código do app ([rafaelcarnauskas/IndicadoresFinanceiros-FPA](https://github.com/rafaelcarnauskas/IndicadoresFinanceiros-FPA)) | O dono do repositório e quem ele adicionar como colaborador |
| Este repositório, o Pages e o Actions | Só quem estiver logado na conta **projindicadores** |
| [projindicadores/IndicadoresFinanceiros-FPA](https://github.com/projindicadores/IndicadoresFinanceiros-FPA) (privado) | Conta projindicadores. É só uma cópia de segurança da `main` do app: o site não depende dele, e ele pode ser arquivado ou apagado sem afetar nada. |

O repositório do app precisa continuar **público**. A automação baixa o app sem senha. Se o app mudar de
repositório, troque `REPO_APP` em [publicar.yml](.github/workflows/publicar.yml).

## Mudar o app sem quebrar o site

Tudo o que entra na branch publicada vai ao ar em até uma hora, sem revisão. Por isso:

1. Faça a mudança numa branch separada do repositório do app.
2. Teste com `streamlit run` e também no Stlite (próxima seção). O app roda no navegador (Pyodide), o que tem limites
   que não aparecem no `streamlit run`:
   - **Bibliotecas novas** só funcionam se forem Python puro ou se estiverem na
     [lista do Pyodide](https://pyodide.org/en/stable/usage/packages-in-pyodide.html). Adicione-as ao
     `requirements.txt` do app: o site lê esse arquivo.
   - Não funcionam: `time.sleep` (não espera), threads e `subprocess`. O app também não enxerga o disco do computador
     (só os arquivos enviados pelo upload e os do site) nem acessa a internet como no `streamlit run`.
   - `st.secrets` não existe no site. O app já trata isso e abre sem senha.
3. Só depois junte a mudança na branch publicada.

## Testar o site no computador

Com os dois repositórios clonados lado a lado (o app em `IndicadoresFinanceiros-FPA/`, este em `indicadores-fpa/`):

```bash
cd indicadores-fpa
mkdir -p _site/app
cp index.html _site/
cp ../IndicadoresFinanceiros-FPA/{app_indicadores.py,logo_fpa.png,requirements.txt} _site/app/
cp ../IndicadoresFinanceiros-FPA/.streamlit/config.toml _site/app/config.toml
python -m http.server 8600 -d _site
```

Abra http://localhost:8600. Abrir o `index.html` direto, sem o servidor, não funciona. A pasta `_site/` fica fora do
Git.

Confira com os arquivos de teste:
- os números da tela;
- se a planilha e os slides baixados saem iguais aos do `python app_indicadores.py`.

## Voltar a uma versão anterior

Se uma mudança quebrou o site e ainda não dá para corrigir:

1. No repositório do app, crie uma branch apontando para o último commit bom:
   `git push origin <commit-bom>:refs/heads/site-estavel`.
2. Neste repositório, coloque essa branch na frente em `BRANCHES_APP`: `"site-estavel main"`. Faça o commit na `main`.
   O push já publica.
3. Quando o problema estiver corrigido, volte o `BRANCHES_APP` ao que era e apague a branch `site-estavel`.

## Depois que o pull request da identidade visual entrar

Troque `BRANCHES_APP` para `"main"`. Se a branch `identidade-visual-fpa` não for apagada depois de juntar o PR,
o site continua preso nela e deixa de receber as mudanças novas da `main`.

## Atualizar o Stlite

A versão fica fixada em dois endereços do `index.html` (o `.css` e o `.js`), e os dois precisam ter o mesmo número.
Ao trocar, teste no computador antes do push.

Por que atualizar: versões novas trazem um Streamlit mais recente. Isso só é necessário se o app passar a usar um
recurso do Streamlit que a versão atual não tem. Se nada mudar no app, pode deixar como está.

## Manutenção a cada 2 meses

O GitHub **desliga as automações agendadas de repositórios públicos depois de 60 dias sem atividade, como commits,**. Como ninguém faz
commit aqui no dia a dia, isso vai acontecer. Antes de desligar, o GitHub manda um e-mail para a conta projindicadores.

Quando a automação estiver desligada, o site continua no ar, mas para de receber as mudanças do app. Para religar:

1. Abra **Actions → Publicar o site**.
2. Clique em **Enable workflow**.
3. Clique em **Run workflow**.

Qualquer commit neste repositório também reinicia a contagem.

## Quando algo dá errado

| Sintoma | Causa provável e o que fazer |
|---|---|
| O site não mostra a mudança feita no app | Espere até 1 hora mais 10 minutos: o GitHub guarda as páginas em cache por 10 minutos. Confira o `versao.txt`. Se não mudou, veja se a última execução em **Actions** falhou ou se a automação foi desligada (seção anterior). |
| A execução falhou em "Escolher a versão do app" | Nenhuma branch de `BRANCHES_APP` existe, ou o repositório do app ficou privado ou mudou de nome. |
| A execução falhou em "Publicar no GitHub Pages" | Veja se **Settings → Pages → Source** está em "GitHub Actions". O GitHub só aceita publicar a partir da `main`: execuções disparadas de outra branch falham nesse passo. |
| A página fica carregando sem fim | Abra o console do navegador (F12). Erro de pacote: uma biblioteca do `requirements.txt` não existe para o Pyodide. Erro de rede: o jsDelivr ou o PyPI, de onde o navegador baixa o Python e as bibliotecas, pode estar fora do ar. |
| Erros "Download Button fetch error" no console | São inofensivos: os botões de download funcionam assim mesmo. |
| O app mostra um erro em vermelho | É erro do código do app. Reproduza com `streamlit run` e com o teste no computador. |

## Se a FPA pedir senha

O site não tem como ter senha: tudo roda no navegador. A alternativa é o Streamlit Cloud (veja o README do app).
Nele há senha, mas os relatórios passam a ser processados nos servidores do Streamlit, e não mais no computador de
quem usa.

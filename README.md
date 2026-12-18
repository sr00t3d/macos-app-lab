# macos-app-lab

Bancada gratuita para testar instaladores macOS de aplicativos em runner
Apple Silicon do GitHub Actions, para reviews publicados em
[perciocastelo.com.br](https://perciocastelo.com.br).

## Como funciona

O workflow **Test macOS app** é manual (`workflow_dispatch`) e recebe:

- `installer_url`: URL direta do `.dmg` oficial do app
- `app_name`: nome do app, usado nos nomes dos prints e logs

Ele baixa o instalador, confere tamanho e SHA-256, monta o `.dmg`, copia o
`.app` para `/Applications`, verifica assinatura e notarização
(`codesign`/`spctl`), abre o app, captura a tela em etapas e sobe prints e
logs como artefato da execução.

Runner padrão `macos-latest` em repositório público: custo zero. Nada de
runner maior/pago.

## Limites honestos

- Ambiente de CI, sem conta Apple e sem login em nenhum provedor.
- A captura mostra a primeira abertura/onboarding até onde der sem login.
- Desempenho medido aqui não promete desempenho no Mac do leitor.

Os aplicativos testados pertencem aos respectivos autores; este repositório
não distribui nenhum deles, só baixa o instalador oficial durante o teste.
Código do workflow sob licença MIT.

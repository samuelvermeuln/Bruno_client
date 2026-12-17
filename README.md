# Bruno_client

Este repositório contém o workspace Bruno e suas collections:

- `Cielo`
- `Dukar`
- `GodriveAPI`
- `Sample API Collection` (collection existente no repositório remoto)

## Abrir no Bruno

Clone o repositório e, no Bruno, escolha **Open workspace** e selecione a pasta raiz do clone, onde está `workspace.yml`.

## Ambientes locais

Copie `environments/Local.yml.example` para `environments/Local.yml` e preencha os valores necessários para o seu ambiente. As requests usam variáveis como `{{token}}`, `{{email}}` e `{{renavam}}`. O arquivo `Local.yml` e outros arquivos de ambiente `.yml`/`.yaml` são ignorados pelo Git para evitar publicar credenciais. Use credenciais e dados de teste próprios; não grave tokens ou dados pessoais diretamente nas requests.

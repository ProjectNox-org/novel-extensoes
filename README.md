<p align="center">
  <img src="https://raw.githubusercontent.com/ProjectNox-org/.github/main/assets/brand/nox-emblem.webp" alt="Emblema oficial do Project Nox" width="96" />
</p>

<h1 align="center">Project Nox · Extensões de Novels</h1>

<p align="center">
  Catálogo oficial de extensões de novels para <strong>LNReader e aplicativos compatíveis</strong>.
</p>

<p align="center">
  <img alt="Total de plugins disponíveis" src="https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/total.svg" />
  <br />
  <strong>Distribuição oficial 100% gratuita</strong> · Não pague por instalações ou atualizações oferecidas como serviço oficial do projeto.
</p>

## Como instalar no LNReader

1. Abra o aplicativo **LNReader** no seu dispositivo Android.
2. Acesse **Configurações** → **Repositórios** *(ou **Repositories** → **Extensions**)*.
3. Toque no botão **Adicionar** (`+`) e cole a URL oficial abaixo:

```text
https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.min.json
```

Se preferir o catálogo não minificado para inspeção ou depuração:

```text
https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.json
```

4. Salve o repositório, atualize a aba **Navegar** → **Extensões** e instale apenas as fontes desejadas.

> **Observação:** Os plugins do LNReader são módulos JavaScript leves e ícones estáticos — não há APKs neste catálogo. Todas as URLs de scripts e ícones presentes no manifesto são servidas diretamente a partir da branch `repo` deste repositório.

## Origem do código e atualizações automáticas

Este repositório contém **exclusivamente os artefatos compilados de distribuição** (`.dist/`, `.js/`, `public/static/` e `total.svg`). Todo o código-fonte em TypeScript, histórico Git, sincronização automática com o upstream [`LNReader/lnreader-plugins`](https://github.com/LNReader/lnreader-plugins) e correções do Project Nox residem em:

- [**`ProjectNox-org/novel-fonte-extensoes`**](https://github.com/ProjectNox-org/novel-fonte-extensoes)

Sempre que alterações são integradas ou sincronizadas no repositório-fonte, o pipeline automatizado compila os plugins e atualiza esta branch `repo`.

## Outros ecossistemas oficiais do Project Nox

- **Mangás (Mihon / TachiyomiSY / Komikku):** [`ProjectNox-org/manga-extensoes`](https://github.com/ProjectNox-org/manga-extensoes)
- **Animes (Aniyomi / Anikku):** [`ProjectNox-org/anime-extensoes`](https://github.com/ProjectNox-org/anime-extensoes)
- **Organização Project Nox:** [`github.com/ProjectNox-org`](https://github.com/ProjectNox-org)

## Créditos e licença

- Base original de plugins e especificações do ecossistema por **Rajarshee Chatterjee** e contribuidores do [**LNReader**](https://github.com/LNReader/lnreader-plugins) sob a **Licença MIT** ([`LICENSE`](LICENSE)).
- Empacotamento automatizado, sincronização e manutenção pela equipe do **Project Nox** ([`NOTICE`](NOTICE)).
- O Project Nox não é afiliado a nenhum site ou provedor de conteúdo listado pelas extensões.

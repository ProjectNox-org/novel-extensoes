<p align="center">
  <img src="https://raw.githubusercontent.com/ProjectNox-org/.github/main/assets/brand/nox-emblem.webp" alt="Emblema oficial do Project Nox" width="96" />
</p>

<h1 align="center">Project Nox · Extensões de Novels</h1>

<p align="center">
  Catálogo oficial de plugins de novels para <strong>LNReader e aplicativos compatíveis</strong>.
</p>

<p align="center">
  <strong>Distribuição oficial 100% gratuita</strong> · Não pague por instalações ou atualizações oferecidas como serviço oficial do projeto.
</p>

<p align="center">
  <img alt="Plugins disponíveis no catálogo" src="https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/total.svg" />
</p>

## Como instalar

Para adicionar o catálogo ao **LNReader**, utilize a instalação manual copiando o endereço do repositório:

1. Abra o **LNReader** no seu dispositivo Android.
2. Acesse **Configurações** → **Repositórios** *(em inglês: **Settings** → **Repos**; dependendo da versão do aplicativo, também pode estar acessível pela aba **Plugins** → **Adicionar repositório**)*.
3. Toque em **Adicionar repositório** (ou `+`) e cole o endereço oficial abaixo:

```text
https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.min.json
```

4. Confirme, atualize a lista de fontes e toque em **Instalar** apenas nos plugins que você deseja utilizar. Eles passarão a aparecer na aba **Navegar** (*Browse*).

<details>
<summary>Alternativa: endereço do manifesto não minificado (<code>plugins.json</code>)</summary>

Caso queira inspecionar ou utilizar a versão não minificada do mesmo catálogo em clientes compatíveis, cole a URL abaixo:

```text
https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.json
```

</details>

<details>
<summary>Por que não há botão de instalação em um toque neste README?</summary>

Embora o aplicativo LNReader suporte links externos no esquema `lnreader://`, o GitHub bloqueia links personalizados fora de `http/https` dentro de arquivos README, e a seção de atalhos do portal oficial do Project Nox atualmente cobre apenas Mihon e Aniyomi. Portanto, o método principal e recomendado é copiar e colar a URL do catálogo acima diretamente nas configurações do LNReader.

</details>

## O que são os plugins?

- **O catálogo é apenas a lista de fontes:** adicionar o repositório permite ao LNReader consultar os plugins disponíveis, sem instalar nenhuma fonte automaticamente.
- **Você escolhe o que instalar:** depois de adicionar o repositório, escolha individualmente apenas as fontes de leitura que deseja baixar.
- **Módulos JavaScript, não APKs:** os plugins do LNReader são scripts JavaScript leves combinados a ícones estáticos — não existem arquivos `.apk` neste catálogo.
- **Projeto independente e conteúdo externo:** os plugins conectam o LNReader a sites externos compatíveis. O **LNReader** é um aplicativo independente e o **Project Nox** não hospeda nem distribui conteúdo literário de terceiros.

## Atualizações

- **Atualizar o catálogo:** atualize a lista de fontes dentro do LNReader (**Configurações → Repositórios** ou puxando para atualizar na tela de plugins) para carregar novos plugins adicionados e novas versões publicadas.
- **Instalar um novo plugin:** na listagem de fontes disponíveis do aplicativo, toque em **Instalar** ao lado do plugin desejado.
- **Atualizar um plugin já instalado:** os plugins são atualizados de forma independente pela própria interface do aplicativo sempre que houver versão mais recente disponível no catálogo.
- **Disponibilidade das fontes:** as atualizações acompanham os ciclos automáticos de sincronização e publicação, mas o funcionamento contínuo de cada fonte depende também da disponibilidade e estrutura dos sites externos originais.

## Suporte

Encontrou um plugin de novel que parou de funcionar, capítulos que não carregam ou quer solicitar uma nova fonte?

- **Central de Pedidos ([`project-nox-requests`](https://github.com/ProjectNox-org/project-nox-requests)):** canal oficial do Project Nox para solicitar novas extensões e relatar problemas *(integração dos formulários para novels em andamento)*.
- **Tracker ([Project Nox Tracker](https://projectnox-org.github.io/project-nox-tracker/)):** painel oficial para consultar e acompanhar o andamento das solicitações e correções *(integração do ecossistema de novels em andamento)*.

## Informações técnicas

- **Desenvolvimento e código-fonte:** todo o código em **TypeScript**, templates multi-fonte e scripts de build residem exclusivamente em [**`ProjectNox-org/novel-fonte-extensoes`**](https://github.com/ProjectNox-org/novel-fonte-extensoes). Este repositório (`novel-extensoes`) mantém apenas os artefatos finais de distribuição.
- **Estrutura publicada na branch `repo`:** manifestos [`.dist/plugins.min.json`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.min.json) e [`.dist/plugins.json`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.json), scripts JavaScript compilados em `.js/`, ícones em `public/static/`, contador em `total.svg` e metadados em `repo.json`.
- **Sincronização e entrega contínua:** atualizações compatíveis de [`LNReader/lnreader-plugins`](https://github.com/LNReader/lnreader-plugins) são sincronizadas automaticamente para `novel-fonte-extensoes` preservando ajustes do Project Nox, compiladas em TypeScript para JavaScript e publicadas nesta branch `repo` pelo fluxo automatizado do repositório.

## Projetos relacionados

- [**Project Nox · Código-fonte das Extensões de Novels**](https://github.com/ProjectNox-org/novel-fonte-extensoes) — Código em TypeScript, sincronização upstream e automação de compilação.
- [**Project Nox · Extensões de Mangá**](https://github.com/ProjectNox-org/manga-extensoes) — Catálogo oficial de extensões de mangá para Mihon e aplicativos compatíveis.
- [**Project Nox · Extensões de Anime**](https://github.com/ProjectNox-org/anime-extensoes) — Catálogo oficial de extensões de anime para Aniyomi, Anikku e aplicativos compatíveis.
- [**Central Oficial do Project Nox**](https://projectnox-org.github.io/) — Portal oficial com informações, orientações e links da organização.
- [**Organização Project Nox**](https://github.com/ProjectNox-org) — Todos os repositórios oficiais do Project Nox no GitHub.

## Créditos

- **Rajarshee Chatterjee** e **LNReader Contributors** ([`LNReader/lnreader-plugins`](https://github.com/LNReader/lnreader-plugins)): autoria original do ecossistema, especificações de plugins e base upstream.
- **Project Nox Contributors & Awerkori**: automação de sincronização, validação, compilação contínua e manutenção do catálogo oficial em português.
- O **Project Nox** não reivindica autoria exclusiva sobre plugins herdados do projeto upstream LNReader.

## Licenciamento

- **Licença MIT (`MIT License`):** os plugins compilados distribuídos nesta branch (`repo`) e seu código-fonte correspondente em [`ProjectNox-org/novel-fonte-extensoes`](https://github.com/ProjectNox-org/novel-fonte-extensoes) permanecem sob os termos da **Licença MIT**, disponível integralmente em [`LICENSE`](LICENSE).
- **Preservação de atribuições:** todos os avisos de copyright originais de **Rajarshee Chatterjee**, dos contribuidores do **LNReader** e das contribuições do **Project Nox** estão preservados nos arquivos [`LICENSE`](LICENSE) e [`NOTICE`](NOTICE).
- **Isenção e marcas:** o software é distribuído gratuitamente *"no estado em que se encontra"*, sem garantias e sem vínculo institucional com os sites externos acessados pelos plugins.

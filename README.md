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

<p align="center">
  <a href="https://livepix.gg/projectnox" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/%E2%99%A1%20Apoiar%20o%20Project%20Nox%20via%20LivePix-6D28D9?style=for-the-badge" alt="♡ Apoiar o Project Nox via LivePix">
  </a>
  <br>
  <sub>Apoie o ecossistema Project Nox: sua contribuição mantém tudo gratuito, ativo e sem anúncios — custeando infraestrutura (VPS, Discloud, domínios e serviços) e apoiando a equipe, colaboradores e o pessoal da scan.</sub>
</p>

## Como instalar

### Instalação manual (copiar e colar)

1. Abra o **LNReader** (ou cliente compatível) no seu dispositivo Android.
2. Acesse **Configurações** → **Repositórios** *(em inglês: **Settings** → **Repos**; dependendo da versão do aplicativo, também pode aparecer na aba **Plugins** → **Adicionar repositório**)*.
3. Toque em **Adicionar repositório** (ou `+`) e cole o endereço **Protobuf** abaixo (formato principal do Project Nox, com esquema próprio `projectnox.novels.catalog.v1` compactado em gzip — **não é compatível** com os esquemas Protobuf de **Mihon** ou **Aniyomi**):

```text
https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/index.pb
```

4. Confirme, atualize a lista de fontes e toque em **Instalar** apenas nos plugins que você deseja utilizar. Eles passarão a aparecer na aba **Navegar** (*Browse*).

> **Aviso para usuários do LNReader oficial:** o aplicativo **LNReader** oficial ainda não oferece suporte ao formato Protobuf (`projectnox.novels.catalog.v1`) e **atualmente exige a URL JSON** (`.dist/plugins.min.json`). Se você utiliza o LNReader oficial ou outro cliente sem suporte a `index.pb`, abra a seção abaixo e copie a URL JSON.

<details>
<summary>Seu aplicativo não aceita <code>index.pb</code>? Use a alternativa em JSON (<code>.dist/plugins.min.json</code>)</summary>

Para o **LNReader oficial** e aplicativos que exigem catálogo em JSON, copie e utilize o endereço minificado abaixo no campo **Adicionar repositório**:

```text
https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.min.json
```

Caso precise inspecionar ou utilizar o **manifesto JSON não minificado** ([`.dist/plugins.json`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.json)), também mantido em paridade neste catálogo, copie a URL abaixo:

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
- **Estrutura publicada na branch `repo`:** catálogo binário principal [`index.pb`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/index.pb) (Protobuf v1 `projectnox.novels.catalog.v1` em gzip), manifestos legados em paridade integral [`.dist/plugins.min.json`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.min.json) e [`.dist/plugins.json`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/.dist/plugins.json), scripts JavaScript compilados em `.js/`, ícones em `public/static/`, contador em `total.svg` e metadados em [`repo.json`](https://raw.githubusercontent.com/ProjectNox-org/novel-extensoes/repo/repo.json).
- **Sincronização e entrega contínua:** atualizações compatíveis de [`LNReader/lnreader-plugins`](https://github.com/LNReader/lnreader-plugins) são sincronizadas automaticamente para `novel-fonte-extensoes` preservando ajustes do Project Nox, compiladas em TypeScript para JavaScript e publicadas nesta branch `repo` simultaneamente em Protobuf (`index.pb`) e JSON com validação estrita de paridade.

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

- **Código-fonte correspondente (AGPLv3, Seção 6):** o código-fonte TypeScript completo, templates multi-fonte e scripts de build dos plugins compilados aqui distribuídos estão disponíveis em [`ProjectNox-org/novel-fonte-extensoes`](https://github.com/ProjectNox-org/novel-fonte-extensoes).
- **Contribuições do Project Nox e trabalho combinado (`AGPL-3.0-only`):** as contribuições originais do Project Nox (automação de publicação, documentação e eventuais modificações/plugins próprios) e a distribuição do catálogo combinado como conjunto seguem a **GNU Affero General Public License v3.0 only** ([`LICENSE`](LICENSE)).
- **Componentes herdados não modificados (`MIT` e `ISC`):** os plugins compilados herdados diretamente de [`LNReader/lnreader-plugins`](https://github.com/LNReader/lnreader-plugins) mantêm seus copyrights originais e a **Licença MIT** ([`LICENSES/MIT.txt`](LICENSES/MIT.txt)), incluindo o aviso **ISC** de **Wouter Rutgers** em `relibrary.js` preservado em [`LICENSES/ISC.txt`](LICENSES/ISC.txt) e [`NOTICE`](NOTICE) devido à minificação JavaScript. A declaração conjuntiva `(AGPL-3.0-only AND MIT AND ISC)` em `NOTICE` reflete o escopo por componente: a compatibilidade MIT/ISC → AGPLv3 não retira permissões MIT/ISC originais dos autores do LNReader nem transfere titularidade ao Project Nox.
- **Rede, marca e isenção (AGPLv3 Seções 13 e 7(e)):** operadores de versões modificadas acessíveis por rede devem disponibilizar o Código-Fonte Correspondente; os nomes *"Project Nox"*, *"Awerkori"* e *"LNReader"* identificam seus respectivos mantenedores sem sugerir endosso oficial. O catálogo é distribuído gratuitamente *"no estado em que se encontra"*, sem garantias e sem hospedar conteúdo de terceiros.

Consulte [`LICENSE`](LICENSE), [`LICENSES/MIT.txt`](LICENSES/MIT.txt), [`LICENSES/ISC.txt`](LICENSES/ISC.txt) e [`NOTICE`](NOTICE) para os textos completos.

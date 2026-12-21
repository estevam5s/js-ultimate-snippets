<p align="center">
  <img src="images/hyper-js.png" alt="Logo Ultimate Snippets" width="128">
</p>

<h1 align="center">Ultimate Snippets</h1>

<p align="center">Atalhos curtos para JavaScript, TypeScript, Node.js e RxJS.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-0.0.3-0078D4"></a>
  <a href="https://github.com/estevam5s/js-ultimate-snippets/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/js-ultimate-snippets/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.40.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.js-ultimate-snippets">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.js-ultimate-snippets">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/js-ultimate-snippets/issues">Problemas</a>
</p>

Prefixos de duas ou três letras para o que você digita o dia inteiro: declarações, desestruturação, funções, promessas, módulos, testes e operadores do RxJS. Funciona também em JSX e TSX.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Atalhos](#atalhos)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **ultimate snippets for JavaScript, TypeScript, and NodeJS** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.js-ultimate-snippets
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/js-ultimate-snippets/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.js-ultimate-snippets) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra um arquivo em JavaScript, JavaScript React, TypeScript ou TypeScript React.
2. Digite um prefixo da lista, por exemplo `la`.
3. Aperte `Tab` ou `Enter` para inserir e `Tab` de novo para pular entre os campos.

## Atalhos

São **185 atalhos**. Abaixo, os primeiros de cada grupo; a lista inteira está em [docs/ATALHOS.md](docs/ATALHOS.md).

### Javascript

87 atalhos em JavaScript, JavaScript React.

| Prefixo | O que insere |
|---|---|
| `va` | Hyper: var assignment |
| `la` | Hyper: let assignment (ES2015) |
| `ca` | Hyper: const assignment (ES2015) |
| `vad` | Hyper: var destructuring assignment (ES2015) |
| `lad` | Hyper: let destructuring assignment (ES2015) |
| `cad` | Hyper: const destructuring assignment (ES2015) |
| `if` | Hyper: if statement |
| `el` | Hyper: else statement |

### Typescript

98 atalhos em TypeScript, TypeScript React.

| Prefixo | O que insere |
|---|---|
| `va` | Hyper: var assignment |
| `la` | Hyper: let assignment (ES2015) |
| `ca` | Hyper: const assignment (ES2015) |
| `vad` | Hyper: var destructuring assignment (ES2015) |
| `lad` | Hyper: let destructuring assignment (ES2015) |
| `cad` | Hyper: const destructuring assignment (ES2015) |
| `if` | Hyper: if statement |
| `el` | Hyper: else statement |

### Exemplo

`clg` vira:

```js
console.group();

console.groupEnd();
```

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/js-ultimate-snippets.git
cd js-ultimate-snippets
npm install
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension js-ultimate-snippets-0.0.3.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão, compila e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v0.0.3 && git push origin v0.0.3`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/js-ultimate-snippets/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). Os atalhos partem do projeto Hyper JavaScript Snippets, de t7yang (MIT). O aviso original está no arquivo de licença.

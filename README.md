# architecture-patterns

Repositório com exemplos práticos de padrões de arquitetura de software, princípios de design e boas práticas para o desenvolvimento de aplicações modernas.

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)

> Projeto de estudo para comparar padrões de arquitetura na prática: cada padrão vive em uma pasta própria, com sua própria implementação em Node.js + TypeScript. O objetivo é estudar as diferenças entre as abordagens, aplicar princípios SOLID e ter exemplos organizados para consulta — não é uma aplicação pronta para produção.

## O que o projeto faz

- Implementa o mesmo tipo de aplicação de exemplo em quatro arquiteturas diferentes, para comparar as abordagens lado a lado:
  - **Clean Architecture** — separação em camadas com regras de negócio isoladas de infraestrutura.
  - **DDD** (Domain-Driven Design) — modelagem orientada ao domínio.
  - **MVC** (Model-View-Controller) — separação entre modelo, visão e controle.
  - **MVVM** (Model-View-ViewModel) — separação com ViewModel mediando modelo e visão.
- Cada implementação é independente: tem seu próprio `package.json`, `tsconfig.json` e pasta `src/`.
- A pasta `Clean Architecture` traz ainda um arquivo `estrutura.md` com a documentação da sua organização interna.

## Tecnologias

- **Linguagem:** TypeScript 5.6
- **Runtime:** Node.js, com `ts-node` para executar o código TypeScript diretamente
- **Framework:** Express 5
- **Desenvolvimento:** Nodemon (recarrega o servidor a cada mudança)

> As tecnologias acima foram confirmadas nos arquivos `package.json` de cada uma das quatro pastas — todos trazem as mesmas dependências: `express`, `typescript`, `ts-node` e `nodemon`.

## Pré-requisitos

- [Node.js](https://nodejs.org/) (recomendado: versão LTS)
- [npm](https://www.npmjs.com/) (vem com o Node.js)

## Como rodar

Cada arquitetura é um projeto independente. Para rodar uma delas, entre na pasta correspondente e use os scripts definidos no `package.json` dela:

```bash
git clone https://github.com/Benevanio/architecture-patterns.git
cd architecture-patterns
```

### Exemplo — MVC

```bash
cd MVC
npm install
npm run dev
```

Os scripts disponíveis em cada pasta são:

| Comando | Ação |
|---|---|
| `npm run dev` | Roda com Nodemon (recarrega a cada mudança) |
| `npm start` | Roda com `ts-node` |

A entrada de cada projeto é `app.ts` — exceto na pasta `Clean Architecture`, cuja entrada é `main.ts`.

> ⚠️ **Não confirmado nos arquivos lidos:** a porta em que cada exemplo sobe (nenhum dos arquivos lidos define uma porta) e quais rotas cada exemplo expõe. Confira o arquivo de entrada (`app.ts` ou `main.ts`) da pasta antes de rodar.

## Estrutura

```text
architecture-patterns/
├── Clean Architecture/   # Implementação em Clean Architecture (main.ts, estrutura.md, src/)
├── DDD/                  # Implementação em DDD (app.ts, src/)
├── MVC/                  # Implementação em MVC (app.ts, src/)
├── MVVM/                 # Implementação em MVVM (app.ts, src/)
├── LICENSE
└── README.md
```

Cada pasta de arquitetura contém:

```text
<Arquitetura>/
├── package.json          # Dependências e scripts daquela implementação
├── tsconfig.json         # Configuração do TypeScript
└── src/                  # Código-fonte da implementação
```

## Objetivos de estudo

- Estudar diferentes padrões de arquitetura.
- Comparar abordagens de desenvolvimento.
- Aplicar princípios SOLID.
- Implementar boas práticas de engenharia de software.
- Disponibilizar exemplos práticos para consulta e aprendizado.

## Como contribuir

1. Faça um fork do repositório.
2. Crie uma branch para a sua mudança (`git checkout -b minha-mudanca`).
3. Faça commit das alterações (`git commit -m "Descreva a mudança"`).
4. Envie para o seu fork (`git push origin minha-mudanca`) e abra um Pull Request.

Sugestões bem-vindas: adicionar novas arquiteturas, documentar as rotas e a porta de cada exemplo, e corrigir o campo `name` dos arquivos `package.json` (hoje todos trazem `"name": "mvc"`, mesmo nas pastas de DDD, MVVM e Clean Architecture).

## Licença

[MIT](https://choosealicense.com/licenses/mit/) — veja o arquivo [`LICENSE`](LICENSE).

## Autor

- [Benevanio Santos](https://github.com/Benevanio) — [LinkedIn](https://www.linkedin.com/in/bene-tesla/) · [Portfólio](https://bene-teslav1.vercel.app/) · [Instagram](https://www.instagram.com/bene_tesla/)

## Referências

- [TypeScript](https://www.typescriptlang.org/docs/)
- [Node.js](https://nodejs.org/en/)
- [Express](https://expressjs.com/)

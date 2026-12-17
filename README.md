# Verzel Cypress

Automação **Cypress** em JavaScript, com **Page Object**, dos 11 casos de teste de carrinho e checkout da Verzel Store.

## Pré-requisitos

- Node.js 18 ou superior
- npm
- Git

## Como clonar

```bash
git clone https://github.com/pablofrm/Verzel-Cypress.git
cd Verzel-Cypress
```

## Como instalar o Cypress

Instale as dependências do projeto e o executável do Cypress:

```bash
npm install
npx cypress install
```

## Como executar

Executar todos os testes em modo headless:

```bash
npm test
```

Abrir a interface do Cypress:

```bash
npm run cypress:open
```

A suíte gera relatório HTML em `cypress/reports`, vídeo da execução e prints do resultado de cada cenário.

## Lógica da automação

A automação usa Page Object para separar seletores e ações dos cenários de teste:

```text
cypress/
├── e2e/
│   └── verzel-store.cy.js
├── fixtures/
│   └── products.json
└── support/
    ├── e2e.js
    └── pages/
        ├── ProductsPage.js
        ├── CartPage.js
        └── CartApi.js
```

- `ProductsPage.js`: visita a loja, localiza produtos, adiciona itens ao carrinho e abre o carrinho.
- `CartPage.js`: aplica/remove cupom, confere mensagens e valida subtotal, desconto, frete e total.
- `CartApi.js`: chama a API de cálculo do carrinho para os casos de backend.
- `products.json`: massa de produtos usada pelos cenários.
- `verzel-store.cy.js`: os 11 casos de teste, escritos de forma legível usando os Page Objects.

Casos cobertos:

| Caso | O que valida |
| --- | --- |
| CT-STR-01 | Bloqueio da 6ª unidade pela interface |
| CT-STR-02 | Bloqueio da 6ª unidade pela API |
| CT-FUN-01 | Frete e desconto abaixo do limite |
| CT-FUN-02 | Frete grátis no limite exato de R$ 200,00 |
| CT-FUN-03 | Remoção do cupom antes de aplicar outro |
| CT-DAT-01 | Sanitização de espaços e caixa do cupom |
| CT-DAT-02 | Cupom inválido sem alterar valores |
| CT-DAT-03 | Valores monetários com duas casas decimais |
| CT-PLA-01 | Mensagens legíveis em viewport mobile |
| CT-OPE-01 | Revogação do frete grátis ao cair abaixo do limite |
| CT-TIM-01 | Cupom expirado sem alterar valores |

A lógica principal é a mesma da automação Playwright: adicionar produtos, aplicar cupons, conferir valores e mensagens, validar API quando necessário e documentar bugs conhecidos com esperado versus atual.

## Autor

Pablo Fernando Ramos Martins — Analista de QA.

## Resultado esperado

11 cenários executados, com relatório HTML, vídeo e prints. Os bugs conhecidos estão documentados com esperado versus atual.

## Problemas comuns

Se o Cypress não encontrar o executável, rode `npx cypress install`. Se a instalação travar, limpe o cache da versão e instale novamente.

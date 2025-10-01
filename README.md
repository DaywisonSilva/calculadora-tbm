## 🧮 Calculadora de TMB (Taxa de Metabolismo Basal)

<div align="center">

Aplicação web simples para calcular a Taxa de Metabolismo Basal (TMB) e estimar o gasto calórico diário.

<br/>

[![License: ISC](https://img.shields.io/badge/License-ISC-blue.svg)](./package.json)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.x-38B2AC?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Hacktoberfest](https://img.shields.io/badge/Hacktoberfest-🌱-brightgreen)](https://hacktoberfest.com)

</div>

Inspirada no app/site da Unimed (`https://www.unimed.coop.br/portalunimed/aplicativos/tmb/`).

---

### 🧭 Índice

- **🎯 Objetivo**
- **⚙️ Como funciona**
- **📐 Fórmulas utilizadas**
- **🎉 Hacktoberfest**
- **🧰 Tecnologias**
- **🚀 Executando o projeto**
- **🔌 Opcional: Live Server++**
- **🗂️ Estrutura esperada**
- **🗺️ Roadmap (ideias)**
- **🤝 Contribuição**
- **👤 Autor / Perfil**
- **📄 Licença**
- **🔗 Referências**

### 🎯 Objetivo

Fornecer uma estimativa da energia mínima que o corpo necessita em repouso (TMB) e, opcionalmente, o gasto energético diário aproximado com base no nível de atividade física.

### ⚙️ Como funciona

- **📝 Entrada**: sexo, idade, peso, altura e nível de atividade (opcional).
- **🧮 Cálculo**: utiliza uma fórmula de TMB reconhecida (ex.: Mifflin-St Jeor) e multiplica por um fator de atividade para estimar o gasto diário.
- **📤 Saída**: TMB em kcal/dia e, se selecionado, gasto calórico diário estimado.

### 📐 Fórmulas utilizadas

Por padrão, a Mifflin-St Jeor é amplamente utilizada por sua boa acurácia em populações gerais:

```text
Homens:    TMB = (10 × peso[kg]) + (6,25 × altura[cm]) − (5 × idade[anos]) + 5
Mulheres:  TMB = (10 × peso[kg]) + (6,25 × altura[cm]) − (5 × idade[anos]) − 161
```

🔢 Fatores de atividade (para gasto calórico diário estimado):

- Sedentário: 1,2
- Levemente ativo: 1,375
- Moderadamente ativo: 1,55
- Muito ativo: 1,725
- Extremamente ativo: 1,9

> ⚠️ Aviso: os resultados são estimativas e não substituem orientação profissional.

### 🎉 Participe do Hacktoberfest

- Este projeto dá boas-vindas a contribuições durante o Hacktoberfest! Se quiser praticar, abrir issues ou enviar PRs, sinta-se convidado(a) a participar. 🌱✨
- Saiba mais: `https://hacktoberfest.com`

### 🧰 Tecnologias

- HTML, CSS (Tailwind CSS) e JavaScript
- Tailwind via `@tailwindcss/cli`

### 🚀 Executando o projeto

1. Instale dependências:

```bash
npm install
```

2. Inicie o servidor de desenvolvimento (Tailwind em watch + live-reload):

```bash
npm start
```

- Isso serve a pasta `./src` em `http://localhost:5500` e recompila o `output.css` automaticamente a cada alteração no `input.css`.

### 🔌 Opcional: Live Server++ no VS Code

- O comando `npm start` já sobe um servidor com live-reload. Se preferir, você também pode usar a extensão Live Server++ no VS Code.
- Link: `https://github.com/ritwickdey/vscode-live-server-plus-plus`
- Observação: segundo o autor, a extensão funciona melhor em projetos com HTML/CSS e JavaScript mínimo.

### 🗂️ Estrutura esperada (sugestão)

```text
.
├─ package.json
├─ README.md
└─ src/
   ├─ index.html       # página principal
   ├─ input.css        # CSS fonte do Tailwind
   └─ output.css       # CSS gerado pelo Tailwind (build)
```

### 🗺️ Roadmap (ideias)

- Validação de campos e mensagens de erro mais claras
- Seleção de fórmulas alternativas (ex.: Harris-Benedict)
- Histórico de cálculos no navegador (localStorage)
- UI responsiva com componentes reutilizáveis

### 🤝 Contribuição

Sinta-se à vontade para abrir issues e PRs com melhorias, correções e novas funcionalidades.

### 👤 Autor / Perfil

- GitHub: [`@DaywisonSilva`](https://github.com/DaywisonSilva)

### 📄 Licença

ISC (ver `package.json`).

### 🔗 Referências

- Unimed – Calculadora TMB: `https://www.unimed.coop.br/portalunimed/aplicativos/tmb/`
- Mifflin MD, St Jeor ST et al. A new predictive equation for resting energy expenditure in healthy individuals. 1990.
- Hacktoberfest: `https://hacktoberfest.com`
- Live Server++ (sugestão de extensão): `https://github.com/ritwickdey/vscode-live-server-plus-plus`

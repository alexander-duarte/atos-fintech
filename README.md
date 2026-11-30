**Ver a tela online:** https://alexander-duarte.github.io/atos-fintech/

# ATOS – Painel "Sobra Segura"

Tela do **ATOS (Assistente Transformador de Objetivos e Sonhos)**, fintech de educação financeira do meu projeto na FIAP, recriada em **HTML, CSS e Tailwind CSS** a partir do protótipo desktop da Fase 2.

![Tela do Painel no desktop](img/capturas/desktop.png)

## Como abrir

Abra o arquivo **`index.html`** no navegador (duplo clique).

Não precisa de internet, servidor nem instalação: o CSS do Tailwind já vem gerado em `css/tailwind.css` e a fonte Inter está na pasta `fonts/`.

## O que a tela mostra

A tela é o **Painel** do usuário, ligado à história US-01 (IA comportamental, leitura financeira e supérfluos):

- **renda, gastos e Sobra Segura do mês**, com dados importados via Open Finance;
- **gastos por categoria** (Moradia, Alimentação, Apoio Familiar, Transporte e Supérfluos);
- **alerta de reflexão**, que avisa quando os gastos supérfluos passam de 20% da renda;
- **últimas transações**, com a categoria de cada uma;
- **perfil de risco** do usuário no menu (Conservador).

Os valores exibidos são fictícios.

## Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| HTML5 | Estrutura semântica: `header`, `nav`, `main`, `section`, `table` |
| Tailwind CSS v4 | Layout, cores, tipografia e responsividade (classes no `index.html`) |
| CSS próprio | `css/style.css`: fonte local, menu rolável no celular, animação das barras, acessibilidade e impressão |
| JavaScript | Não usado |

O HTML não tem CSS dentro dele: todo o estilo está nos arquivos da pasta `css/`.

## Responsividade

| Tela | Como fica |
|---|---|
| Celular (até 639 px) | Menu no topo, rolando para o lado; cards em uma coluna; na tabela, a data e a categoria aparecem embaixo da descrição |
| Tablet (640 a 1023 px) | Cards em duas colunas, com a Sobra Segura em destaque na linha inteira; a partir de 768 px a tabela mostra todas as colunas |
| Desktop (1024 px ou mais) | Menu lateral fixo, como no protótipo; a partir de 1280 px, três cards por linha e os gastos por categoria ao lado do alerta |

<img src="img/capturas/mobile.png" alt="Tela do Painel no celular" width="320">

## Estrutura do projeto

```text
atos-fintech/
├── index.html          a tela (HTML com as classes do Tailwind)
├── css/
│   ├── tailwind.css    CSS gerado pelo Tailwind (não editar à mão)
│   └── style.css       estilos próprios do projeto
├── src/
│   └── input.css       configuração do Tailwind (cores e fonte do ATOS)
├── fonts/              fonte Inter em arquivos locais e a licença dela
├── img/
│   ├── logo-atos.svg
│   ├── favicon.svg
│   └── capturas/       imagens deste README
├── package.json        comando para gerar o CSS do Tailwind
└── README.md
```

## Identidade visual

| Uso | Cor |
|---|---|
| Menu e fundos escuros | `#0B1F44` (marinho) |
| Botões, links e item ativo | `#2F6BFF` (azul) |
| Sobra Segura (situação positiva) | `#12B76A` e `#067647` (verde) |
| Atenção (gastos supérfluos) | `#F79009` e `#93370D` (laranja) |
| Texto principal | `#101828` |
| Fundo da página | `#F4F6FB` |

Fonte **Inter**, cards com cantos de 16 px e borda `#E4E7EC`. As cores estão definidas no `src/input.css` e são as únicas disponíveis no projeto: as cores padrão do Tailwind foram removidas para manter a identidade do ATOS.

## Gerar o CSS do Tailwind de novo (opcional)

Só é preciso se as classes do `index.html` ou as cores do `src/input.css` mudarem. Com o Node.js instalado, na pasta do projeto:

```bash
npm install
npm run build:css
```

## Créditos

- Ícones: [Lucide](https://lucide.dev) (licença ISC)
- Fonte: [Inter](https://rsms.me/inter/) (SIL Open Font License 1.1, texto em `fonts/OFL.txt`)

Projeto acadêmico de Alexander Duarte da Silva Fontes – Análise e Desenvolvimento de Sistemas, FIAP.

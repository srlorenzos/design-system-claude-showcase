# Vértice UI — design system das aplicações internas, como skill do Claude

> **Projeto de demonstração.** Vitrine de um design system que criei para as aplicações internas de uma empresa e empacotei como **skill do Claude**. A marca (**Vértice Partners**) e os dados das imagens são **fictícios**. O código real não é público.

| Tema claro | Tema escuro |
| --- | --- |
| ![Componentes no tema claro](imagens/ds-claro.png) | ![Componentes no tema escuro](imagens/ds-escuro.png) |

## O problema

Cada aplicação interna nascia com um visual diferente, e cada nova tela exigia redesenhar menu, tabelas, formulários e regras de segurança do zero. Com IA ajudando a programar, o problema crescia: cada pedido gerava um estilo novo.

## A solução

Um **design system completo** (identidade visual, componentes, padrões de experiência e de segurança) empacotado como **skill do Claude**. Com ela instalada, basta pedir *"cria um painel de acompanhamento de clientes no nosso padrão"* e o Claude entrega a tela já com a identidade da empresa, acessível e segura.

**O que o padrão cobre:**

- **Identidade:** menu lateral, barra superior, tipografia, paleta e **tema claro e escuro**.
- **Componentes:** KPIs com tendência, tabelas, quadro kanban com arrastar e soltar, painel lateral de detalhe, modais de confirmação, formulários guiados, campos com busca, dicas e listas que expandem no lugar.
- **Experiência:** padrão de página (cabeçalho, sincronização, indicadores, filtros, conteúdo), estados de carregamento, mensagens claras e layout que funciona no celular.
- **Segurança por padrão:** login corporativo, permissões por setor conferidas no servidor, política de conteúdo (CSP), proteção contra CSRF, limite de requisições, erros sem vazar detalhes, validação de uploads e log de auditoria.
- **Qualidade automática:** verificação de cada página em navegador sem interface, procurando erros, violações de segurança e quebras de layout, com prints em claro, escuro, desktop e celular.

## Onde foi usado

O mesmo padrão sustenta várias aplicações internas, entre elas o [Hub de Consultoria](https://github.com/srlorenzos/hub-consultoria-showcase):

| Dashboard | Quadro de projetos |
| --- | --- |
| ![Dashboard construído com o padrão](imagens/hub-dash.png) | ![Kanban construído com o padrão](imagens/hub-projetos.png) |

## Resultados

- Novas telas internas saem **consistentes desde o primeiro pedido**, sem retrabalho de visual.
- Segurança deixa de depender de lembrar cada detalhe: ela já vem no padrão.
- Aplicações diferentes passam a parecer um único produto para quem usa.

## Tecnologias

Claude (skills) · HTML · CSS (design tokens) · JavaScript · Node.js · Microsoft Entra ID · Azure App Service

---

Feito por **Eduardo Lorenzo** · [LinkedIn](https://linkedin.com/in/srlorenzos) · [Instagram](https://www.instagram.com/srlorenzos/) · [GitHub](https://github.com/srlorenzos)

# 🏝️ Hollides - Analisador de Férias

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
[![Static Site](https://img.shields.io/badge/Site-Estático-brightgreen)](https://pt.wikipedia.org/wiki/S%C3%ADtio_web_est%C3%A1tico)

**Hollides** é um dashboard leve e 100% estático, construído com **Vanilla JavaScript**, HTML e CSS. Sua finalidade é ler um arquivo `database.json` local e calcular automaticamente o status de férias de servidores ou funcionários, com base em suas datas de admissão e históricos de ausência.

Ele é projetado para ser uma ferramenta de "arraste e solte" (drag-and-drop) para qualquer servidor web, ou mesmo para rodar localmente, sem necessidade de build, pacotes NPM ou backend.



---

## 📜 Tabela de Conteúdos

* [Sobre o Projeto](#-sobre-o-projeto)
* [Principais Funcionalidades](#✨-principais-funcionalidades)
* [Tecnologias Utilizadas](#-tecnologias-utilizadas)
* [Começando](#-começando)
* [Estrutura do `database.json`](#🔥-estrutura-do-databasejson)
* [Como Fazer o Deploy](#-como-fazer-o-deploy)

---

## 📖 Sobre o Projeto

Este projeto nasceu da necessidade de ter uma visão clara e rápida sobre a situação de férias de uma equipe. Softwares de RH tradicionais podem ser complexos, então o **Hollides** oferece uma solução simples: ele consome um único arquivo JSON (`database.json`) e aplica a lógica de cálculo de férias (períodos aquisitivos, vencimentos, saldo proporcional) diretamente no navegador.

O `script.js` contém toda a lógica de negócio, incluindo:
* Cálculo de tempo de casa.
* Cálculo de dias de férias proporcionais com base nos meses trabalhados.
* Análise de histórico para determinar o saldo atual, férias vencidas (`vencido`) e férias a vencer (`aVencer`).
* Identificação de períodos concessivos próximos do fim.
* Agregação de ausências (atestados, faltas, etc.).

## ✨ Principais Funcionalidades

* **Cálculo de Saldo de Férias:** Analisa o período aquisitivo e concessivo para exibir dias **Vencidos**, **A Vencer** e **Proporcionais**.
* **Análise de Ausências:** Agrega e exibe o total de dias de atestado, faltas justificadas, etc.
* **Dashboard com Estatísticas:** Mostra o total de servidores na base e quantos deles possuem férias vencidas.
* **Filtro/Busca Dinâmica:** Permite pesquisar servidores por nome em tempo real.
* **Tema Escuro (Dark Mode):** Suporte nativo a modo escuro, com base na preferência do sistema operacional (`prefers-color-scheme`).
* **Zero Dependências:** Não requer `npm install`. Utiliza apenas JavaScript puro, HTML, CSS e a biblioteca de ícones [Lucide](https://lucide.dev/) (já inclusa).
* **100% Estático:** Roda em qualquer servidor web simples, sem necessidade de Node.js, PHP ou banco de dados dinâmico.

## 🛠️ Tecnologias Utilizadas

* **HTML5**
* **CSS3** (com Variáveis CSS e Media Queries para responsividade e dark mode)
* **JavaScript (ES6+)** (Vanilla JS, usando `fetch` e `async/await` para carregar os dados)
* **Lucide Icons** (carregado via script)

---

## 🏃 Começando

Como este projeto não usa um bundler (como Vite ou Create React App), você **não pode** simplesmente abrir o `index.html` direto do sistema de arquivos (ex: `file:///...`), pois o navegador bloqueará a requisição `fetch` para o `database.json` por razões de segurança (CORS).

Você precisa servi-lo a partir de um servidor web local. A forma mais fácil é usando `live-server`.

1.  Clone o repositório:
    ```bash
    git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
    cd SEU-REPOSITORIO
    ```

2.  Instale o `live-server` (se ainda não o tiver):
    ```bash
    npm install -g live-server
    ```

3.  Inicie o servidor na pasta do projeto:
    ```bash
    live-server
    ```

4.  O servidor irá abrir automaticamente o projeto no seu navegador (ex: `http://127.0.0.1:8080`).

## 🔥 Estrutura do `database.json`

Este é o arquivo mais importante. Você deve editar o `database.json` para adicionar, remover ou atualizar os dados dos seus servidores. A aplicação irá automaticamente ler e processar qualquer entrada neste arquivo.

Cada servidor deve seguir a estrutura abaixo:

```json
[
  {
    "id": 1,
    "nome": "Ana Silva",
    "cargo": "Professor(a)",
    "data_admissao": "2018-03-15",
    "historico_ferias": [
      {
        "periodo_aquisitivo": "2018-2019",
        "data_inicio": "2019-03-20",
        "dias_gozados": 30
      },
      {
        "periodo_aquisitivo": "2019-2020",
        "data_inicio": "2020-04-01",
        "dias_gozados": 15
      },
      {
        "periodo_aquisitivo": "2019-2020",
        "data_inicio": "2020-09-10",
        "dias_gozados": 15
      }
    ],
    "historico_ausencias": [
      {
        "tipo": "Atestado Médico",
        "data_inicio": "2023-05-10",
        "dias": 3
      },
      {
        "tipo": "Falta Justificada",
        "data_inicio": "2023-11-01",
        "dias": 1
      }
    ]
  },
  {
    "id": 2,
    "nome": "Bruno Costa",
    "cargo": "Agente Administrativo",
    "data_admissao": "2022-07-01",
    "historico_ferias": [],
    "historico_ausencias": []
  }
]
# Hollides

# 📊 Simulador Fundeb Pará

Aplicação em Java que estima quanto cada município do Pará recebe do **Fundeb** (Fundo de Manutenção e Desenvolvimento da Educação Básica), a partir de dados públicos do **IBGE** e do **FNDE**.

## 🎯 Objetivo

O Fundeb é a principal fonte de financiamento da educação básica no Brasil, mas os valores por município não são fáceis de visualizar e comparar. Este projeto consolida os dados públicos e calcula uma estimativa do repasse de cada município paraense, considerando o valor por aluno e os pesos de cada categoria de matrícula. Assim fica mais fácil comparar e analisar os municípios.

## ✨ Funcionalidades

- 📋 Exibição de todos os municípios e seus dados
- 🔎 Busca de município por nome
- 🏆 Ranking dos 3 municípios com maior receita prevista do Fundeb
- 💰 Soma da receita prevista de todos os municípios
- 📈 Indicador médio por aluno e média da receita por município
- 🧮 Cálculo do Fundeb estadual ponderado
- 💻 Menu interativo no terminal

## 🛠️ Tecnologias

- **Java 21**
- **Maven** (`pom.xml`) para build e dependências
- **Apache Commons CSV** para leitura dos dados
- **JUnit 5** para testes unitários

## 📂 Dados

Bases **públicas**:
- **IBGE**: dados dos municípios
- **FNDE**: valores e parâmetros do Fundeb

Os dados passaram por **limpeza e tratamento** (padronização, remoção de inconsistências e consolidação) antes de serem usados no cálculo.

## 📁 Estrutura do projeto

~~~
├── src/
│   ├── App.java               # Menu e ponto de entrada
│   ├── LeitorCSV.java         # Leitura, tratamento e busca dos dados
│   ├── CalculoFundeb.java     # Cálculos do Fundeb
│   ├── Municipio.java         # Modelo de município
│   ├── Matricula.java         # Modelo de matrícula
│   ├── ModalidadeEnsino.java  # Modalidades e pesos
│   ├── Indicador.java         # Indicadores
│   └── Relatorio.java         # Exibição dos relatórios
├── test/                      # Testes com JUnit
├── csv/                       # Base de dados tratada
└── pom.xml
~~~

## ▶️ Como executar

**Pré-requisitos:** Java 21+ e Maven

~~~bash
git clone https://github.com/GustavoCarvalho200/JAVA_PROJETO_SEDUC_novo.git
cd JAVA_PROJETO_SEDUC_novo
mvn compile exec:java -Dexec.mainClass="App"
~~~

Ou execute a classe `App` direto pela IDE. Por padrão, o programa lê `csv/versao_que_vamos_usar_completo.csv`. Também dá pra passar outro caminho como argumento.

Para rodar os testes:

~~~bash
mvn test
~~~

## 👥 Equipe

| Integrante | Contribuições |
|---|---|
| **Kaio Ryan da Silva Paiva** | Idealização do projeto, construção dos métodos, leitor CSV e limpeza/tratamento dos dados |
| **Arthur Picanço** | Esqueleto do código, modelagem do sistema de classes e estruturação do projeto |
| **Gustavo Carvalho** | Testes unitários com JUnit, versionamento com Git e limpeza do código |
| **Daniel Orlando** | Leitor CSV, integração com os métodos e documentação/comentários do código |

## 🎓 Contexto

Projeto desenvolvido para a disciplina de **Programação Orientada a Objetos**, ministrada pelo **Prof. Isaac Elgrably**, no curso de Ciência da Computação do **CESUPA** (Centro Universitário do Estado do Pará), em 2026.

## 🤖 Uso de Inteligência Artificial

Ferramentas de IA generativa (**Claude** e **Gemini**) foram usadas como apoio no desenvolvimento: para tirar dúvidas, revisar código e sugerir soluções. A modelagem, a implementação, os testes e a validação dos resultados foram feitos e revisados pela equipe.

> ⚠️ Os valores são **estimativas** baseadas em dados públicos e não substituem os repasses oficiais divulgados pelo FNDE.

# Testes de Usabilidade — Grupo 06

**Projeto:** Sistema de Resposta a Incêndios Florestais  
**Data de realização:** 06/04/2026  
**Local:** Inteli — Instituto de Tecnologia e Liderança

---

## 1. Introdução

Este documento registra os testes de usabilidade realizados pelo Grupo 06 sobre o sistema de resposta a incêndios florestais desenvolvido para a Suzano. Os testes foram conduzidos com foco na **tela inicial** da aplicação, que é o ponto de entrada do sistema e concentra a seleção de perfil (operacional ou executivo) e as ações principais de navegação.

Os testes foram realizados de forma presencial no Inteli, sem exigência de público-alvo especializado. O objetivo foi avaliar se usuários sem experiência prévia no sistema conseguem compreender a interface e executar tarefas básicas de navegação de forma autônoma. Cada sessão foi facilitada individualmente por um integrante do grupo, seguindo o roteiro de perguntas previamente elaborado.

---

## 2. Roteiro de Testes

### 2.1 Tela Analisada

**Tela Inicial (`/`)**

![Tela Inicial](./assets/prototipo/f1_w01_tela_início.png)

A tela inicial é o ponto de entrada da aplicação. Ela exibe o logotipo da NoFeeling centralizado, um cabeçalho com o logo da Suzano e um seletor de perfil (Usuário / Executivo) no canto superior direito. Dependendo do perfil escolhido, são exibidos um ou dois botões de ação: "Ocorrências" e/ou "Criar ocorrência".

### 2.2 Tipo de Teste

**Tipo:** Tarefa

O teste avalia se o usuário consegue identificar o seletor de perfil, compreender a diferença entre os modos disponíveis e navegar corretamente para o fluxo desejado a partir da tela inicial.

### 2.3 Objetivo do Teste

Verificar se os usuários compreendem a função do seletor de perfil (Usuário / Executivo) e conseguem, de forma autônoma, escolher o perfil correto e iniciar o fluxo desejado diretamente da tela inicial.

### 2.4 Ação ou Entendimento Esperado

O usuário deve ser capaz de identificar e acionar o seletor de perfil para alternar entre os modos operacional e executivo, e em seguida clicar no botão de ação correspondente ("Criar ocorrência" ou "Ocorrências") sem assistência do facilitador.

### 2.5 Conjunto de Perguntas (Lógica de Funil)

1. **(Aberta — Exploração geral)** Olhando para essa tela, o que você entende que é possível fazer aqui?

2. **(Semi-aberta — Reconhecimento de elementos)** Você notou algum elemento interativo além dos botões centrais? O que você acha que ele faz?

3. **(Tarefa dirigida — Perfil operacional)** Imagine que você é um operador de campo e precisa registrar uma nova ocorrência de incêndio. O que você faria a partir dessa tela?

4. **(Tarefa dirigida — Perfil executivo)** Agora imagine que você é um gestor e quer apenas visualizar os registros existentes. O que você faria de diferente?

5. **(Fechada — Compreensão do ícone)** O que você acha que o ícone de coroa no canto superior representa? Você clicaria nele? Por quê?

### 2.6 Sequência de Etapas

| # | Etapa | Técnica | Objetivo |
|---|-------|---------|----------|
| 1 | Apresentar a tela inicial sem instruções | Observação livre | Identificar o que o usuário nota espontaneamente |
| 2 | Pergunta 1: exploração geral | Aberta | Avaliar compreensão geral da tela |
| 3 | Pergunta 2: elementos interativos | Semi-aberta | Verificar se o seletor de perfil é percebido |
| 4 | Pergunta 3: tarefa de criar ocorrência | Tarefa dirigida | Avaliar o fluxo do perfil Usuário |
| 5 | Pergunta 4: tarefa executiva | Tarefa dirigida | Avaliar a troca de perfil e fluxo Executivo |
| 6 | Pergunta 5: compreensão do ícone | Fechada | Verificar compreensão de iconografia |

---

## 3. Tabulação dos Testes

| Usuário | Perfil simulado | Identificou seletor de perfil? | Completou tarefa de criar ocorrência? | Completou tarefa executiva? | Compreendeu ícone de coroa? | Condutor do teste |
|---------|----------------|-------------------------------|--------------------------------------|-----------------------------|-----------------------------|-------------------|
| U1 | Operador | Sim / Não / Com dificuldade | Sim / Não | Sim / Não | Sim / Não | [Nome do aluno] |
| U2 | Operador | Sim / Não / Com dificuldade | Sim / Não | Sim / Não | Sim / Não | [Nome do aluno] |
| U3 | Executivo | Sim / Não / Com dificuldade | Sim / Não | Sim / Não | Sim / Não | [Nome do aluno] |
| U4 | Executivo | Sim / Não / Com dificuldade | Sim / Não | Sim / Não | Sim / Não | [Nome do aluno] |
| U5 | Misto | Sim / Não / Com dificuldade | Sim / Não | Sim / Não | Sim / Não | [Nome do aluno] |

> **Nota:** Preencher com os dados reais após a realização dos testes.

### Fotografias dos testes

> Inserir aqui as fotos de cada sessão de teste realizada.

---

## 4. Resultados dos Testes

> **Preencher após a realização dos testes.**

### Principais achados

- **Seletor de perfil:** [Descrever se os usuários perceberam o toggle e com que facilidade]
- **Iconografia:** [Descrever o nível de compreensão do ícone de coroa e do ícone de usuário]
- **Navegação para criar ocorrência:** [Descrever o desempenho médio na tarefa dirigida]
- **Troca de perfil:** [Descrever se os usuários conseguiram alternar entre modos sem ajuda]

### Padrões observados

- [Anotar comportamentos repetidos entre diferentes usuários]
- [Anotar pontos de dúvida ou hesitação recorrentes]
- [Anotar o que funcionou bem e não gerou fricção]

---

## 5. Apontamento de Melhorias

> **Preencher com base nos achados dos testes.**

| # | Problema observado | Sugestão de melhoria | Prioridade |
|---|-------------------|---------------------|------------|
| 1 | [Ex.: Usuários não perceberam o seletor de perfil espontaneamente] | [Ex.: Adicionar label "Perfil:" ao lado do toggle ou tooltip ao passar o mouse] | Alta |
| 2 | [Ex.: Ícone de coroa não foi associado ao perfil executivo] | [Ex.: Substituir por ícone mais representativo ou adicionar texto "Executivo"] | Média |
| 3 | [Ex.: Usuários esperavam uma descrição da tela antes dos botões] | [Ex.: Adicionar subtítulo contextual abaixo do logo] | Baixa |
| 4 | [Ex.: Dificuldade em distinguir as duas ações disponíveis no perfil usuário] | [Ex.: Diferenciar visualmente os botões por cor ou peso tipográfico] | Média |
| 5 | [Preencher após os testes] | [Preencher após os testes] | — |

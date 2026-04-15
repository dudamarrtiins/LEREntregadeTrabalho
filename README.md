
# Sistema de Gestão de Tarefas - Especificação de Requisistos

## 1. Introdução

### 1.1 Propósito
Este documento especifica os requisitos funcionais e não funcionais para os Sistemas de Gestão de Tarefas (SGT). Seguinto o padrão IEEE 29148.

### 1.2 Escopo

O SGT permitirá que usuários criem, organizem e acompanhe tarefas pessoais e profissionais com sistemas de prioridades e prazo.

### 1.3 Definição e Acrônimos 

- ***SGT***: Sistema de Gestão de Tarefas 
- **rf**: Requisitos funcionais
- **RNF**: Requisitos Não-Funcionais
- **Sprint**: Período de 2 Semanas de Desenvolvimento
  
  ## 2.0 Descrição Geral

  ### 2.1 Perspectiva do Produto

  O SGT será uma aplicação web responsiva com sincronização em nuvem 

  ### 2.2 Funções Principais 

  - Criação e edição de tarefas
- Organização por projetos e tags
- Sistema de notificação
- Relatório de produtividade

## 3. Requistos Específicos

### 3.1 Requisitos Funcionais

#### RF-001: Criação de Tarefas

**Descrição**: O Sistema deve permitirque o usuário criem tarefas com título, descrição, data de vencimento e prioridade. 
**Prioridade**: Alta
**Versão**: 1.0
**Data**: 2026-03-25
**Rastreabilidade**: Derivado de Necessidades do StakeHolder NS-001
**Critérios de Aceitação**: 

- [ ] Usuário pode criar, editar e excluir tarefa
- [ ] Formulário com campos obrigatórios (título) e opcionais
- [ ] Níveis de prioridade: Baixa, Média, Alta, Urgente
- [ ] Confirmação Visual após criação 
- [ ] Validade de dados da tarefa (não permitir datas vazias)
  
  ---

  #### RF-002: Organização por Projetos

**Descrição**: O sistema deve permitir agrupar tarefas em projetos personalizados
**Prioridade**: Média
**Versão**: 1.0
**Data** 2026-03-25
**Rastreabilidade**: Derivado de NS-002
**Critérios de Aceitação**:

- [ ] Usuário pode criar, renomear e excluir projetos
- [ ] Tarefas podem ser atribuidas a um ou mais projetos
- [ ] Visualização filtrada por projetos

---

#### RF-003: Marcação de Tarefas como Concluída

**Descrição**: O sistema deve permitir a marcação de tarefa como concluída
**Prioridade**: Média
**Versão**: 1.0
**Data** 2026-04-08
**Rastreabilidade**: Derivado de NS-001
**Critérios de Aceitação**:

- [ ] Usuário pode marcar tarefa como concluída
- [ ] Visualização filtrada por concluída

---

### 3.2 Requsitos Não-Funcionais

#### RNF-001: Desempenho

**Descrição**: O sistema deve carregar a lista de tarefas em menos de 1 segundo para até 100 tarefa.
**Categoria**: Desempenho 
**Prioridade**: Alta
**Versão**: 1.0
**Métrica**: Tempo de resposta < 1s para 95% das requisições

---

#### RNF-002: Segurança

**Descrição**: O sistema deve implementar autenticação Ouath 2.0 e cripitografia TLS 1.3
**Categoria**: Segurança
**Prioridade**: Crítica
**Versão**: 1.0
**Métrica**: Conformidade LGPD, GDPR

---

## 4. Controle de Verção

### Histórico de Versões 

|Versão|   data   | Autor  |  Modificação  |
|------|----------|--------|---------------|
|1.0   |2026-03-25|Maria E.|Versão Inicial |
|1.1   |2026-04-08|Maria E.|Adiconada a RF-003|

### Rastreabilidade

Gráfico de Restreabilidade

```mermaid

graph TD

    NS001['NS-001: Necessidade Stakeholder] --> RF001['RF-001: Criação Tarefas']
    RF001 --> TC001['TC-001: Teste Criação]

    NS002['NS-002: Organização'] --> RF002['RF-002: Projetos']
    RF002 --> TC002['TC-002: Teste Projetos']

     NS001['NS-001: Necessidade Stakeholder'] --> RF003['RF-003: Tarefa Concluída']
    RF003 --> TC003['TC-003: Teste de Tarefa']


```

=======
# Curso de Levantamento de Requisitos 60h (80 Aulas)

## Módulo 1 - Introdução a Levantamento de Requisitos e Metodologias Ágeis

## Módulo 2 - Levantamento de Requisitos (Continuação)

- O que é Levantamento de Requisitos
    - Transformar as necessidades do negócio em informações técnicas

- Requisitos Funcionais e Não Funcionais
    - RF - O que o sistema vai fazer
    - RNF - Como o sistema vai fazer

- Requistos, Regras, Restrições
    - Requistos: A Parte Técnica do sistema
    - Regras: As Necessidade dos Clientes
    - Restrições: Limitações impostas pela, linguagem, leis, normas, 

- Modelo de Documentação de Requisitos

|Campo|Conteúdo|Exemplo|
|----|------|------|
| ID | Código | RF-001 |
| Título | Valor | Tela de Login |
| Descrição | O Ator deve ser Capaz de | O Cliente conseguira fazer Login | 
| Prioridade | Valor da PRioridade | Alta |
| Regras Vinculadas | Outras Regras Relacionada | RN-001 - Banco de Dados |


 ### Técnicas de Levantamento de Requisitos 

  - Briefing: Coleta de Dados Iniciais 
    - Nome do Projeto 
    - Objetivos do Projeto 
    - Público Alvo 
    - Orçamento 
    - Prazos 
    - Elementos de Desingn (cores, fontes, estilos, logomarca, logotipo, slogan)
         - Manual de Identidade Visual 
    - Identidade do Cliente 
        - Valores, Missão,Visão

  - BrainStorm ou BrainStorming: Técnica de Sugestão de Ideias para a Solução de Problemas
    - Estruturadas: Reuniões pautadas , com ordem de fala e tempo pré- determinado 
    - Não Estruturadas: apenas os problemas são apresentados 
    - Mistas: misturam técnicas de reunioes estruturadas com não estruturadas, podem ter tempo de fala, mas sem ordem de fala
    - Ferramentas para BrainStorm:
        - Miro, Mentimeter, OneNote, Google Docs

 - Questionário:
    - Perguntas Direcionadas com Objetivo de Montar o Escopo do Projeto 
    - Nessa Etapa o Pojeto Passa a Ganhar Corpo e Documentação 
         - Exemplos de Perguntas:
            - Quem Será Acessado?
            - Quem Ira Acessar?
            - O Que Acontece Quando Clica Aqui?

        - Ferramentas para o Questionario:
            -   Git e Github (versionamento) - manter em versão 

- Entrevista 
     - Ato de Conversar com o Usuário do Sistema 
     - Identificação das Dores e Conhecimento do Usuário 
      - Fonte de Informação para Melhoria do Sistema 
      - Nessa Etapa já Existe um MVP (Mínimo Produto Viavel);

- Etnografia:
     - Técnica de Levantamento de Requisitos que Consiste em **Observar** a Cultura do Ambiente que Será Desenvolvido o Projeto. 
     - Muitas Vezes uma Equipe de Desenvolvimento Atua Dentro da Empresa Contratante 
- Workshop:
    - Levar o Produto e Serviço Proximo aos StakeHolders (Pessoas Interessadas)
    - Observar as Informações e FeedBacks desses StakeHolders a fim de Melhorar para os Próximos Lançamentos
    - Lançamentos de Produtos em Feiras, Eventos e Woskshop de Produtos 
    - Atigem um Público Específico (Pessoas mais Conectadas com os Produtos)
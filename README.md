# Gerenciador de Tarefas em Python

Projeto desenvolvido durante os estudos de Python com o objetivo de praticar conceitos fundamentais da linguagem, como funções, listas, dicionários, estruturas condicionais, laços de repetição e tratamento de exceções.

## 📋 Sobre o Projeto

Este é um gerenciador de tarefas executado no terminal que permite criar e organizar uma lista de tarefas de forma simples e intuitiva.

O usuário pode:

- Adicionar novas tarefas
- Visualizar todas as tarefas cadastradas
- Atualizar o nome de uma tarefa existente
- Marcar tarefas como concluídas
- Remover tarefas concluídas
- Encerrar a aplicação

## 🚀 Funcionalidades

### Adicionar tarefa

Permite cadastrar uma nova tarefa na lista.

### Visualizar tarefas

Exibe todas as tarefas cadastradas, indicando quais foram concluídas.

Exemplo:

```text
1. [ ] Estudar Python
2. [✓] Fazer exercícios
3. [ ] Revisar código
```

### Atualizar tarefa

Permite alterar o nome de uma tarefa existente através do seu índice.

### Completar tarefa

Marca uma tarefa como concluída.

### Deletar tarefas concluídas

Remove da lista todas as tarefas marcadas como concluídas.

## 🛠️ Tecnologias Utilizadas

- Python 3

## 📚 Conceitos Praticados

Durante o desenvolvimento deste projeto foram utilizados os seguintes conceitos:

- Funções
- Listas
- Dicionários
- Estruturas condicionais (`if`, `elif`, `else`)
- Estruturas de repetição (`while` e `for`)
- Manipulação de índices
- Tratamento de exceções (`try` e `except`)
- Organização de código em funções

## ▶️ Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
```

2. Acesse a pasta do projeto:

```bash
cd nome-do-repositorio
```

3. Execute o programa:

```bash
python gerenciador.py
```

## 📂 Estrutura dos Dados

Cada tarefa é armazenada como um dicionário:

```python
{
    "tarefa": "Estudar Python",
    "completada": False
}
```

Todas as tarefas são armazenadas dentro de uma lista.

## 📈 Próximas Melhorias

- Persistência de dados em arquivo JSON
- Salvar tarefas entre execuções
- Sistema de prioridades
- Filtro de tarefas concluídas e pendentes
- Interface gráfica
- Testes automatizados

## 👨‍💻 Autor

**Daniel Gonçalves Santana**

Estudante de Análise e Desenvolvimento de Sistemas com foco em Desenvolvimento Backend utilizando Python e Go.
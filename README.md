# Comandos Básicos de Git Bash e Git

Este é meu primeiro repositório de estudos utilizando Git Bash e Git.

Aqui reuni os principais comandos básicos que venho utilizando no dia a dia para praticar navegação no terminal e controle de versão.

O objetivo é consolidar minha base em ferramentas essenciais do fluxo de desenvolvimento.

## Comandos Git Bash (Básicos)

| Comando | Descrição |
|---------|-----------|
| `ls`       | Lista arquivos e pastas |
| `ls -a`    | Lista todos os arquivos (incluindo ocultos) |
| `pwd`      | Mostra o caminho da pasta atual |
| `mkdir`    | Cria uma nova pasta |
| `cat`      | Mostra o conteúdo de um arquivo |
| `clear`    | Limpa o terminal |
| `cd`       | Entra em uma pasta |
| `cd ..`    | Volta para a pasta anterior |

## Comandos Git (Básicos)

| Comando | Descrição |
|---------|-----------|
| `git init`          | Inicia um repositório Git |
| `git status`        | Mostra o estado atual do repositório |
| `git add .`         | Adiciona todos os arquivos para commit |
| `git commit -m ""`  | Cria um commit com mensagem |
| `git fetch`         | Busca atualizações do repositório remoto (sem alterar sua branch atual) |
| `git pull`          | Baixa e integra as atualizações do repositório remoto |
| `git push`          | Envia commits para o repositório remoto |
| `git clone`         | Clona um repositório remoto |
| `git log`           | Mostra o histórico de commits |
| `git diff`          | Mostra as mudanças antes do commit |

## Tipos de Commit (Conventional Commits)
<img src="https://github.com/user-attachments/assets/25948554-a2f7-4483-9afc-842986d84619" width="300" align="right">

| Tipo       | Descrição |
|------------|-----------|
| **feat:**     | Desenvolvimento de **nova funcionalidade** |
| **fix:**      | **Correção de bug** |
| **docs:**     | Mudanças na **documentação** |
| **style:**    | Ajustes de **formatação** (sem alterar lógica) |
| **refactor:** | **Refatoração** sem nova funcionalidade ou correção |
| **perf:**     | **Melhoria de performance** |
| **test:**     | Criação ou correção de **testes** |

## Git Arquivos Especiais

| Arquivo      | Descrição |
|-------------|-----------|
| **.gitignore** | Arquivo que diz ao Git **quais arquivos ou pastas não versionar** |
| **.gitkeep**   | Arquivo vazio usado para **manter pastas vazias** no repositório |

## Organização das Branches

<img src="https://github.com/user-attachments/assets/1be8ab82-4291-4c1a-b90d-b927d51ddf56" width="600" align="left">


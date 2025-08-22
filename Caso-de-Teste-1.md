_**Baseado na ISO-29119-3.**_

ID | 1
-- | --
Título | Cadastrode Livro
Prioridade | Alta
Rastreabilidade | JIRA-0001
Pré-Condições | Acessar a URL; Nome do livro, ISBN e data da compra;

Passos | Ação | Resultados Esperados
-- | -- | --
Passo 	1 | Acessar o site. | N/A
Passo 	2 | Informar os campos: nome do livro, ISBN e data da compra. | N/A
Passo 	3 | E clicar no botão “Adicionar Livro”. | Exibe o livro cadastrado na Lista.

Pós-Condições | Livro cadastrado na lista da Minha Biblioteca Particular
-- | --

***


### _**Escrita do Caso de Teste na Versão Gherkin**_

**Feature: Minha Biblioteca Particular**

'#Rastreabilidade: JIRA-0001


'#Prioridade: Alta

**Cenário 01: Cadastro de Livro.**

**Dado que** acesse o site da Minha Biblioteca Particular


**Quando** informar os campos obrigatórios

**E** ciclo no botão “Adicionar Livro”

**Então** o livro será incluído na lista de Livros Cadastrados

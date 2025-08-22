**1. Épico e Estimativa Geral de Esforço em Testes**

Como um cliente que ler muito e coleciona livros, quero um sistema que cadastre os livros comprados e/ou já existente e eu consiga marcá-los se já li.

**2. User Stories e Estimativa de Esforço em Testes**
* Testes de Funcionalidades: cobre o fluxo de cadastrar o livro, exibir os livros cadastrados em lista e marcá-los como “Já leu”;
* Teste Não-Funcionais: teste de performance;
* Testes automatizados: testes web em Cypress e de performance em K6.

Código | Descrição | Esforço
-- | -- | --
JIRA-0001 | Cadastro de Livro | Alto
JIRA-0002 | Alterar status de leitura do livro | Baixo

**3. Condições de Teste e Camadas**

**JIRA-0001: Cadastro de Livro**

ID | Condição | Resultado Esperado | Camada
-- | -- | -- | --
CT01 | Cadastro de Livro | Exibe o livro na lista | Web
CT02 | Cadastro de Livro Inválido | Livro não cadastrado | Web

**JIRA-0002: Alterar status de leitura do livro**

ID | Condição | Resultado Esperado | Camada
-- | -- | -- | --
CT01 | Alterar 	a opção para “Já leu” | Opção alterada com sucesso | Web


**4. Missões de Teste Exploratório**
* Explore a Funcionalidade de Cadastro de Livros.
Com a Heurística de Ataques de Tipos de Dados.
Para descobrir se a tela de cadastro lida bem com as validações de campos.

Tipo | Teste | Resultado Esperado
-- | -- | --
Performance | Exercitar o acesso à página com 50 user simultâneos. | Média de tempo de resposta seja menor que 5s.

**5. Testes Não-Funcionais**

Tipo | Teste | Resultado Esperado
-- | -- | --
Performance | Exercitar o acesso à página com 50 user simultâneos. | Média de tempo de resposta seja menor que 5s.

**6. Automação de Testes**

ID | Condição | Resultado Esperado | Camada
-- | -- | -- | --
1 | Cadastro de Livro | Exibir a lista de livros cadastrados | Web

**7. Mapeamento dos Dados de Teste**
Dado | Tipo | Responsável | Status
-- | -- | -- | --
Acessar URL do site | Site | Dev | To do
Para o cadastro | Nome do livro, ISBN e data da compra | QA | To do

**8. Defeitos Conhecidos**
ID | Defeito | Camada
-- | -- | --
1 | Site indisponível | Web
### _**Inspirado no artigo de John Bach sobre Session-Based Test Management (2001)**_


Data e Hora do Início | Nome do Testador | Módulo
-- | -- | --
18 de Agosto de 2025 as 17:35 | Leda Pires | Cadastro de Livro


**Test Charter:**

Explore a Funcionalidade de Cadastro de Livros.
Com a Heurística de Ataques de Tipos de Dados.
Para descobrir se a tela de cadastro lida bem com as validações de campos.

**Tamanho da Sessão:**

30 minutos

**Notas:**
* (I) Quando o nome do livro é grande, não tem quebra de linha, assim é gerado uma barra de rolagem na horizontal da tela, a qual fica estranho para os padrões web.
*  Na lista não informa os campos ISBN e nem a data de compra.

(*) Podem ser (I)nformações ou (R)iscos.

**Defeitos:**
1. O campo Nome do Livro na tela web, permite preencher com mais de 255 caracteres.
2. O sistema permite incluir um nome que já está em uso.
3. O sistema permite incluir livro com datas futuras

**Perguntas:**

1. Porque é necessário informar o ISBN e data da compra? Já que eles não aparecem na lista de Livros Cadastrados.

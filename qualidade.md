## 🎯 Suíte de Testes - Listagem de Contatos 
### CT001 Cenários de testes:

<details>
<summary><strong>CT001.1: Redirecionamento para a tela de Listagem de Contatos</strong></summary>
<strong>Prioridade</strong>: Alta  

<strong>Pré-condições</strong>: 
- Usuário autenticado com permissão de visualização a tela de Listagem de Contatos
- Aplicação do BMS acessível
 

```gherkin
    Dado que estou logada na plataforma do BMS
    E estou na página de Listagem de Contatos, cuja URL é "https://stage-bms.brandmonitor.com.br/contact/"
    Quando visualizo a tabela de contatos
    Então deve exibir no rodapé a paginação com a mensagem "Exibindo 1 até 15 de X linhas"
    E deve existir botões ou links para navegar entre as páginas
    Quando clico no botão para ir à próxima página
    Então os registros exibidos devem ser atualizados para a faixa "16 até 30 de X linhas"
    E ao retornar para a primeira página
    Então a tabela deve exibir novamente os contatos de "1 até 15"
```

**Resultado esperado**: 
- Redirecionamento para a URL exata: https://bms.brandmonitor.com.br/contact/.
- O título “Gerenciador de Contatos” está visível.
- Haver uma tabela na página.
- O botão “Novo Contato” está visível e habilitado.

**Casos limite**:
- Menu lateral não expandir (problema de renderização ou permissão).
- Opção “Contatos” não aparecer (falta de permissão ou bug de configuração).
- Redirecionamento levar a uma URL incorreta 
- Página demorar para carregar ou apresenta erro 404 / 500.
- Usuário autenticado mas sem permissão de acesso a Tela de Listagem de Contatos

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>

<details> <summary><strong>CT001.2: Estrutura da  página de Listagem de Contatos</strong></summary>

<strong>Prioridade</strong>: Alta  
<strong>Pré-condições</strong>: 
- Usuária autenticada com permissão de visualização da Listagem de Contatos
- Aplicação do BMS acessível
- Usuária já se encontra na página https://bms.brandmonitor.com.br/contact/

```gherkin
  Dado que estou logada na plataforma do BMS
  Quando acesso a página de Listagem de Contatos na URL "https://bms.brandmonitor.com.br/contact/"
  Então o título "Gerenciador de Contatos" deve estar visível
  E deve existir um campo de busca por nome, email ou domínio com placeholder "Pesquisar por Nome, Email ou Domínio"
  E deve existir um campo de busca por marca com placeholder "Pesquisar por Marca"
  E deve existir o filtro "Categoria" com as opções "Premium Principal", "Triados", "Respondeu", "Premium Outros" e "Todos"
  E deve existir o filtro "Tipo" com as opções "Agência", "Direto", "Escritório", "Outros" e "Todos"
  E deve existir o filtro "Tipo Marca" com as opções "Cliente", "Prospect", "Anunciante", "Churn" e "Todos"
  E deve existir o filtro "OptOut" com as opções "Sim", "Não" e "Todos"
  E deve existir o botão "Novo Contato"
  E deve existir a tabela de contatos com cabeçalhos "Domínio", "Marca", "Nome", "Email", "Categoria", "Tipo de Contato", "Tipo de Marca" e "OptOut"
  E deve existir as ações "Visualizar", "Editar" e "Deletar" para cada contato
  E deve existir a paginação contendo o texto "Exibindo" e os controles de navegação

```

**Resultado esperado**: 
- O título “Gerenciador de Contatos” é exibido corretamente.
- Os filtros principais (Categoria, Tipo, Tipo Marca e OptOut) estão visíveis e habilitados.
- A tabela exibe os cabeçalhos corretos das colunas: Domínio, Marca, Nome, Email, Categoria, Tipo de Contato, Tipo de Marca e OptOut.
- O botão “Novo Contato” está visível e habilitado.
- A paginação da listagem está visível e funcionando (exibe número de registros e botões de navegação).

**Casos limite**:
- Filtros não carregarem corretamente.
- Cabeçalhos da tabela não aparecerem.
- Botão “Novo Contato” desabilitado ou ausente.
- Paginação ausente ou quebrada.

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>


<details> <summary><strong>CT001.3: Paginação</strong></summary>

<strong>Prioridade</strong>: Média  
<strong>Pré-condições</strong>: 
- Usuário(a) autenticado(a) com permissão de visualização da Listagem de Contatos
- Aplicação do BMS acessível
- Usuário(a) já se encontra na página https://bms.brandmonitor.com.br/contact/
- A listagem deve conter mais registros do que o limite exibido por página (mais de 15 contatos).

```gherkin
Dado que estou logada na plataforma do BMS
E estou na página de Listagem de Contatos, cuja URL é "https://bms.brandmonitor.com.br/contact/"
Quando visualizo a tabela de contatos
Então deve exibir no rodapé a paginação com a mensagem "Exibindo 1 até 15 de X linhas"
E deve existir botões ou links para navegar entre as páginas
Quando clico no botão para ir à próxima página
Então os registros exibidos devem ser atualizados para a faixa "16 até 30 de X linhas"
E ao retornar para a primeira página, a tabela deve exibir novamente os contatos de "1 até 15"


```

**Resultado esperado**: 
- A mensagem de paginação é exibida corretamente, indicando a faixa de registros atual.
- Os botões ou links de navegação da paginação estão visíveis e habilitados.
- Clicar em Próxima Página atualiza corretamente os registros exibidos.
- Clicar em Primeira Página retorna corretamente aos primeiros registros.
- Não ocorrem erros de carregamento nem inconsistências na exibição.

**Casos limite**:
- Paginação não aparecer mesmo com mais registros do que o limite.
- Botões de navegação desabilitados ou inoperantes.
- Mensagem de faixa de registros exibida incorretamente.

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>


<details> 
<summary><strong>CT001.4: Filtros e pesquisa</strong></summary>

<strong>Prioridade</strong>: Alta  
<strong>Pré-condições</strong>:  
- Usuária autenticada com permissão de visualização da Listagem de Contatos  
- Aplicação do BMS acessível  
- Usuária na página https://bms.brandmonitor.com.br/contact/  
- Massa de dados com diferentes valores para: Categoria, Tipo, Tipo Marca e OptOut  

---

<details><summary><strong>Cenário 4.1 — Aplicar um único filtro (Categoria)</strong></summary>

```gherkin
  Dado que estou na página de Listagem de Contatos "https://bms.brandmonitor.com.br/contact/"
  E navego até a página 3 da listagem
  Quando seleciono o filtro "Categoria" com o valor "Premium Principal"
  Então a paginação deve ser reiniciada para a primeira página
  E a listagem deve exibir apenas contatos com Categoria "Premium Principal"


```
</details>

<details><summary><strong>Cenário 4.2 — Acúmulo (AND) entre filtros diferentes</strong></summary>

```gherkin

  Dado que estou na página de Listagem de Contatos "https://stage-bms.brandmonitor.com.br/contact/"
  Quando aplico o filtro "Categoria" = "Premium Outros"
  E aplico também o filtro "Tipo" = "Agência"
  E aplico também o filtro "Tipo de Marca" = "Cliente"
  E aplico também o filtro "OptOut" = "Não"
  Então a listagem deve exibir apenas contatos que atendam simultaneamente a todos os filtros aplicados
  E deve existir pelo menos um resultado na tabela
```

</details>

<details><summary><strong>Cenário 4.3 — Remover apenas um filtro mantendo os demais</strong></summary>

```gherkin

  Dado que estou na página de Listagem de Contatos "https://stage-bms.brandmonitor.com.br/contact/"
  E aplico os filtros "Tipo" = "Direto", "Tipo de Marca" = "Anunciante" e "OptOut" = "Sim"
  E aplico o filtro "Categoria" = "Triados"
  Quando altero apenas o filtro "Categoria" para "Todos"
  Então deve existir pelo menos um resultado na tabela
  E a listagem deve exibir múltiplos valores na coluna "Categoria"
  E os filtros "Tipo" = "Direto", "Tipo de Marca" = "Anunciante" e "OptOut" = "Sim" devem permanecer aplicados

```
</details>

<details><summary><strong>Cenário 4.4 — Limpar todos os filtros</strong></summary>

```gherkin

Dado que apliquei múltiplos filtros na listagem de contatos
Quando clico em "Limpar filtros"
Então nenhum filtro deve permanecer ativo
E a listagem deve retornar ao estado padrão (sem filtros)
E a paginação deve ser reiniciada para a primeira página

```
</details>

<details><summary><strong>Cenário 4.5 — Pesquisa com resultados</strong></summary>

```gherkin

Dado que estou na página de Listagem de Contatos
Quando pesquiso pelo termo "123marcas.com.br" no campo de busca
Então a listagem deve exibir apenas contatos cujo Domínio, Nome ou Email contenham "123marcas.com.br"
E a paginação deve ser reiniciada para a primeira página


```
</details>

<details><summary><strong>Cenário 4.6 — Pesquisa sem resultados</strong></summary>

```gherkin

Dado que estou na página de Listagem de Contatos
Quando pesquiso pelo termo "zzzinexistentezzz" no campo de busca
Então a listagem deve exibir a mensagem "Nenhum registro encontrado"
E não deve exibir registros na tabela
E a paginação deve ser reiniciada para a primeira página

```
</details>

Resultado esperado (geral do CT001.4):
- Filtros diferentes acumulam em AND; a listagem respeita simultaneamente Categoria, Tipo, Tipo Marca e OptOut.
- Remoção individual mantém os demais filtros ativos.
- Limpar filtros remove todos e restaura o estado padrão.
- Pesquisa atua sobre Domínio/Nome/Email e pode combinar com filtros.
- Paginação reiniciada para a página 1 sempre que filtros/pesquisa mudam.
- Mensagem de vazio exibida quando não há resultados.

Casos limite:
- Filtros aplicados e a página não volta para a página 1.
- Combinação AND retorna registros fora do critério.
- Remover um filtro limpa todos indevidamente.
- Pesquisa não tratar acentos/maiúsculas/minúsculas.
- Paginação mostra página “vazia” após filtrar.
- Mensagem de “Nenhum registro encontrado” ausente quando deveria.

</details>


<details> <summary><strong>CT001.5: Exibir cabeçalhos na ordem e com os títulos corretos</strong></summary>

<strong>Prioridade</strong>: Média 
<strong>Pré-condições</strong>: 
- Usuária autenticada com permissão de visualização da Listagem de Contatos
- Aplicação do BMS acessível
- Usuária já se encontra na página https://bms.brandmonitor.com.br/contact/

```gherkin
 Dado que estou na página de Listagem de Contatos "https://bms.brandmonitor.com.br/contact/"
 Quando a tabela de contatos for exibida
 Então os cabeçalhos devem estar visíveis e na seguinte ordem:
    | Domínio         |
    | Marca           |
    | Nome            |
    | Email           |
    | Categoria       |
    | Tipo de Contato |
    | Tipo de Marca   |
    | OptOut          |

```

**Resultado esperado**: 
- A tabela apresenta exatamente 8 cabeçalhos visíveis na ordem: Domínio, Marca, Nome, Email, Categoria, Tipo de Contato, Tipo de Marca, OptOut.

**Casos limite**:
- Ordem trocada de qualquer cabeçalho (ex.: “Nome” antes de “Marca”).
- Coluna faltando ou coluna extra não especificada.

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>


<details> <summary><strong>CT001.6: Redirecionamento para a página de Criação de Contatos</strong></summary>

<strong>Prioridade</strong>: Média 
<strong>Pré-condições</strong>: 
- Usuária autenticada com permissão de visualização da Listagem de Contatos
- Aplicação do BMS acessível
- Usuária já se encontra na página https://bms.brandmonitor.com.br/contact/

```gherkin
Dado que estou logada na plataforma do BMS
E estou na  página de Listagem de Contatos, cuja URL é "https://bms.brandmonitor.com.br/contact/"
Quando clico no botão "Novo Contato"
Então devo ser redirecionada para a página cujo a URL é: https://bms.brandmonitor.com.br/contact/new/
E o título "Dados de Contato" deve estar visível

```

**Resultado esperado**: 
- Navegação para a URL exata: https://bms.brandmonitor.com.br/contact/new/ 
- O título “Dados de Contato” está visível na página de criação.
- A página carrega sem erros (status 200; ausência de mensagens de erro/toasts inesperados).

**Casos limite**:
- Botão “Novo Contato” não visível ou desabilitado.
- Redirecionamento para URL incorreta ou abertura em modal em vez de página (comportamento divergente do esperado).

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>

<details> <summary><strong>CT001.7: Visualização/Edição de contato</strong></summary>

<strong>Prioridade</strong>: Média 
<strong>Pré-condições</strong>: 
- Usuária autenticada com permissão de visualização da Listagem de Contatos
- Aplicação do BMS acessível
- Usuária já se encontra na página https://bms.brandmonitor.com.br/contact/

```gherkin
Dado que estou logada na plataforma do BMS
E estou na  página de Listagem de Contatos, cuja URL é "https://bms.brandmonitor.com.br/contact/"
Quando clico no ícone de visualização de contato
Então devo ser redirecionada para a página cujo a URL é: https://bms.brandmonitor.com.br/contact/show/?id=
E o título "Dados de Contato" deve estar visível
```
**Resultado esperado**: 
- Navegação para a página de detalhes do contato com ID válido (ex.: /contact/show?id=123 ou /contact/show/?id=123).
- O título “Dados de Contato” está visível.

**Casos limite**:
- Ícone de visualização ausente/desabilitado (permissão/feature).
- Redirecionamento para URL incorreta (sem /contact/show ou sem id).

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>

<details><summary><strong>CT001.8 — Excluir registro da página</strong></summary>

```gherkin
Dado que estou na página N (>1) da listagem de contatos
E há apenas 1 registro visível nessa página
Quando excluo esse registro confirmando no modal
Então a listagem deve reacomodar a paginação para uma página válida (ex.: voltar para a página N-1)
E não deve exibir estado de página vazia indevido
```

**Resultado esperado**: 

- Modal de confirmação abre com mensagem clara e botões Cancelar/Excluir.
- Ao cancelar, nenhum dado é alterado.
- Ao confirmar, é apresentada mensagem de sucesso e o contato deixa de constar na listagem e em buscas.

**Casos limite**:
- Usuária sem permissão de exclusão 
- Ícone oculto ou desabilitado; 
- Erro de rede/servidor (5xx) ao confirma, exibir mensagem de erro e manter o contato na listagem.
- Soft delete vs hard delete: se for soft, verificar que o contato some da listagem padrão (ou fica marcado como Inativo) conforme regra do produto.

**Observações**: 
```
[Espaço para anotações durante execução]
```
</details>


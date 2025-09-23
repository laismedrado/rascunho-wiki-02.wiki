# 🎯 Listagem de Contatos - Cenários de Teste

Cenários de teste para a tela de Listagem de Contatos

---

### CT001.1: Carregamento dos elementos na página
**Prioridade**: Alta  
**Pré-condições**: 
- Usuário autenticado com permissão de visualização a tela de Listagem de Contatos
- Aplicação do BMS acessível
 

```gherkin
Dado que estou logada na plataforma do BMS
E pressiono o botão para expandir o "Menu Lateral"
E pressiono a opção de "Cadastros"
Quando seleciono a opção "Contatos"
Então sou redirecionada para a URL "https://bms.brandmonitor.com.br/contact/"
E a página deve carregar corretamente
```

**Resultado esperado**: 
- Navegação por menu funciona e leva à Listagem de Contatos.
- A URL corresponde a https://bms.brandmonitor.com.br/contact/ 
- Página renderizada sem erros críticos

**Casos limite**:
- Menu lateral não expande (problema de renderização ou permissão).
- Opção “Contatos” não aparece (falta de permissão ou bug de configuração).
- Redirecionamento leva a uma URL incorreta 
- Página demora a carregar ou apresenta erro 404 / 500.
- Usuário autenticado mas sem permissão de acesso 

**Observações**: 
```
[Espaço para anotações durante execução]
```

---

### CT001.2: Estrutura da  página
**Prioridade**: Alta  
**Pré-condições**: 
- Usuária autenticada com permissão de visualização da Listagem de Contatos
- Aplicação do BMS acessível
- Usuária já se encontra na página https://bms.brandmonitor.com.br/contact/

```gherkin
Dado que estou na página de Listagem de Contatos
Então a página exibe o título "Gerenciador de Contatos"
E a página contém um botão "Novo Contato" visível
E o botão "Novo Contato" está habilitado
E contém uma tabela 

```

**Resultado esperado**: 
- Título “Gerenciador de Contatos” visível e correto
- Botão “Novo Contato” visível e habilitado
- Tabela de  listagem de contatos visível 

**Casos limite**:
- Título divergente (ex.: “Gestor de Contatos”)
- Título ausente 
- Botão “Novo Contato” invisível, desabilitado ou sem ação configurada
- Tabela de listagem de contatos 
- Página carregada sem estilos (elementos presentes, porém ilegíveis)

**Observações**: 
```
[Espaço para anotações durante execução]
```

---

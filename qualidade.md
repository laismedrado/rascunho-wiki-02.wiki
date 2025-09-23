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

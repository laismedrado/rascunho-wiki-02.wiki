# 🎯 Listagem de Contatos - Cenários de Teste

Cenários de teste para a tela de Listagem de Contatos

---

### CT001.1: Carregamento dos elementos na página
**Prioridade**: Alta  
**Pré-condições**: 
- Usuário autenticado com permissão de visualização a tela de Listagem de Contatos
- Página de Listagem de Contatos funcionando
 

```gherkin
Dado que estou logada na plataforma do BMS
E pressiono o botão para expandir o "Menu Lateral"
E pressiono a opção de "Cadastros"
Quando seleciono a opção "Contatos"
Então sou redirecionada para a URL "https://bms.brandmonitor.com.br/contact/"
E a página deve carregar corretamente

E em "URL ocorrência(s)", preencho a url
E em "Arquivos e links anexados", preencho um link
Quando pressiono Inserir
E recebo a confirmação "200" de que foi gravado
Então a ameaça deve estar presente na tabela
```

**Resultado esperado**: 
- Modal de criação deve abrir corretamente
- Campos específicos para Site Falso devem aparecer
- API deve retornar status 200 de sucesso
- Ameaça deve aparecer na tabela imediatamente

**Casos limite**:
- URL inválida ou malformada
- Campos obrigatórios em branco
- Falha na API (status diferente de 200)

**Observações**: 
```
[Espaço para anotações durante execução]
```

---

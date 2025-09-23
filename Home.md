# 🎯 BMS - Cenários de Teste

Cenários de teste para a criação de contatos
---

## 🌐 Criação de contatos

### CT008.1: Inclusão de Ameaça - Site Falso
**Prioridade**: Alta  
**Pré-condições**: 
- Usuário autenticado com permissão para criar ameaças
- Acesso ao menu "Golpes Online" > "Gerenciar ameaças"
- Modal de "Incluir Ameaça" funcionando

**Dados de teste**: 
- URL de site falso válida
- Link para anexo

**Cenário: Site falso**
```gherkin
Dado que estou na plataforma Branddi
Quando realizo o login
E passo o mouse sobre "Golpes Online"
E pressiono sobre "Gerenciar ameaças"
Quando no gerenciador de ameaça
E pressiono sobre Incluir Ameaça
Quando o modal esta aberto
E em "Tipo de ameaça", seleciono "Site Falso"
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
# User Stories e Critérios de Aceite

> Modelo alinhado ao guia de [Gestão Ágil](../complementar/gestao-agil.md) para organização de cards no quadro Scrum/Kanban.

## Formato Padrão

```text
ID | Título curto

Como [tipo de usuário]
Quero [ação desejada]
Para [benefício esperado]
```

## Exemplo Preenchido

### `US-001 | Cadastro de Usuário`
- **Tipo:** Feature
- **Prioridade:** Alta (Must)
- **Responsável:** `<Integrante>`

**Descrição:**
Como visitante da plataforma,
Quero criar uma conta com e-mail e senha,
Para acessar as funcionalidades personalizadas do sistema.

**Critérios de Aceite:**
- [ ] Validar formato de e-mail antes do envio
- [ ] Exigir senha com política mínima de segurança
- [ ] Exibir mensagem clara em caso de erro ou sucesso
- [ ] Armazenar a senha com hash seguro no back-end

**Evidências de Teste (preencher na etapa Em Teste):**
| Cenário | Entrada | Resultado Esperado | Status |
|---|---|---|---|
| CT-01 | E-mail válido e senha forte | Conta criada e redirecionamento | Pendente |
| CT-02 | E-mail inválido | Mensagem de erro exibida | Pendente |

# Especificação de Requisitos

> Utilize este modelo para documentar os requisitos funcionais e não funcionais da aplicação web.

## 1. Requisitos Funcionais (RF)

| ID | Requisito | Descrição | Prioridade |
|---|---|---|---|
| RF-01 | `<Título curto>` | O sistema deve permitir que o usuário... | Alta |
| RF-02 | `<Título curto>` | O sistema deve validar e armazenar... | Alta |
| RF-03 | `<Título curto>` | O sistema deve exibir relatório/listagem... | Média |

## 2. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição | Critério de Verificação |
|---|---|---|---|
| RNF-01 | Usabilidade / Responsividade | A interface deve se adaptar a telas mobile e desktop. | Teste em viewports 360px e 1280px |
| RNF-02 | Segurança | Dados sensíveis não devem ser expostos no código-fonte. | Uso de HTTPS e variáveis `.env` |
| RNF-03 | Desempenho | As respostas das APIs principais devem ocorrer em tempo adequado. | Verificação na aba Network do navegador |
| RNF-04 | Acessibilidade | Imagens devem possuir atributo `alt` e contraste adequado. | Auditoria com Lighthouse / WAI |

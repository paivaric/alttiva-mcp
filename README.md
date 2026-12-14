# Alttiva Pinturas Prediais — servidor MCP

Servidor MCP público e somente leitura com as obras do portfólio e os artigos/guias de pintura predial da [Alttiva](https://alttiva.com.br) (São Paulo e Vale do Paraíba).

- **URL:** `https://alttiva-pinturas-prediais.base44.app/api/mcp`
- **Transporte:** Streamable HTTP
- **Autenticação:** nenhuma
- **Ferramentas:** `query_project` (obras) e `query_article` (artigos e guias)

Guia de conexão para Claude, ChatGPT, Cursor e outros clientes: https://alttiva.com.br/conectar-ia

## Exemplos de perguntas

- Quais obras a Alttiva fez em São José dos Campos?
- Que serviços foram feitos na obra da Avenida Paulista?
- O que devo conferir ao comparar orçamentos de pintura predial?

## Publicação

O arquivo `server.json` é publicado no [registro oficial de MCP](https://registry.modelcontextprotocol.io) pela automação em `.github/workflows/publish-mcp.yml` sempre que ele muda na branch `main`. Para lançar uma nova versão, aumente o campo `version`.

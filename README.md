# Metre para Claude

Conecta o Claude ao sistema Metre da sua loja.

## Recursos

- `vendas`: vendas e relatórios
- `produtos`: consulta e edição de produtos
- `financeiro-fiscal`: contas, NFC-e e NF-e
- `banco`: saldos, extratos, depósitos, saques e transferências
- `gestao-consultoria`: painel executivo, CMV, Prime Cost, DRE, diagnóstico e plano de ação
- `auditoria`: totais de cancelamentos, descontos e estornos, quebras de caixa e alterações de cadastro
- `conectar`: ajuda para conectar

## Configuração

Você precisa do **token de conexão** da loja, no formato `loja~token` (por exemplo `empresa1~abc123`). O endereço é único: `https://mcp.gestormetre.com/mcp`.

- **Aplicativo Claude:** adicione um conector personalizado com o endereço `https://mcp.gestormetre.com/mcp` e o cabeçalho `Authorization: Bearer loja~token`.
- **Claude Code:** informe o token de conexão na configuração do plugin.

O servidor precisa ser acessível pela internet com HTTPS.

## O que fica disponível

O token pertence a um agente criado no Metre, e cada agente tem acessos marcados (Financeiro, Cadastros, Gestor, Consultor, Auditor, Banco, Completo). Você só vê as ferramentas que o token libera. Se uma ferramenta não aparecer, não é falha do plugin: peça ao administrador para marcar o acesso no agente.

Mesmo com a ferramenta liberada, cada ação respeita as permissões do usuário que criou o agente.

## Para onde vão os dados

- O token de conexão é enviado só ao servidor MCP do Metre, `https://mcp.gestormetre.com/mcp`, que é da Metre Sistemas. Esse servidor o repassa ao sistema Metre da sua própria loja (`sua-loja.gestormetre.com`), também da Metre. Nenhum outro domínio recebe o token ou os dados.
- Os dados consultados vêm do sistema Metre da sua loja e ficam na conversa com o Claude.
- O plugin não instala pacotes nem outros plugins, não executa comandos e não altera nada no seu computador.
- Toda gravação no Metre (lançamentos, cadastros, alterações de preço, movimentos de banco) só é feita depois que você confirma na conversa.

## Privacidade e licença

Aviso de privacidade: https://metresistemas.com.br/termos/aviso-de-privacidade.html

Uso restrito a clientes do Metre. Ver `LICENSE`.

# Metre para Claude

Conecta o Claude ao sistema Metre da sua loja.

## Recursos

- `vendas`: vendas e relatórios
- `produtos`: consulta e edição de produtos
- `financeiro-fiscal`: contas, NFC-e e NF-e
- `banco`: saldos, extratos, depósitos, saques e transferências
- `gestao-consultoria`: painel executivo, CMV, Prime Cost, DRE, diagnóstico e plano de ação
- `auditoria`: cancelamentos, descontos, estornos, quebras de caixa e alterações de cadastro
- `conectar`: ajuda para conectar

## Configuração

Você precisa do endereço da loja (`https://sua-loja.gestormetre.com/mcp`) e do token.

- **Aplicativo Claude:** adicione um conector personalizado com o endereço e o cabeçalho `Authorization: Bearer SEU_TOKEN`.
- **Claude Code:** informe os dois valores na configuração do plugin.

O servidor precisa ser acessível pela internet com HTTPS.

## O que fica disponível

O token pertence a um agente criado no Metre, e cada agente tem acessos marcados (Financeiro, Cadastros, Gestor, Consultor, Auditor, Banco, Completo). Você só vê as ferramentas que o token libera. Se uma ferramenta não aparecer, não é falha do plugin: peça ao administrador para marcar o acesso no agente.

Mesmo com a ferramenta liberada, cada ação respeita as permissões do usuário que criou o agente.

## Privacidade e licença

Aviso de privacidade: https://metresistemas.com.br/termos/aviso-de-privacidade.html

Uso restrito a clientes do Metre. Ver `LICENSE`.

## Instalação pelo Claude Code

```
claude plugin marketplace add metre-dev/plugin-claude
claude plugin install metre@metre-sistemas
```

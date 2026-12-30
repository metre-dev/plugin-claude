---
name: conectar
description: "Orienta a conexão do Claude com o Metre. Usar quando o usuário disser \"conectar o Metre\", \"configurar o Metre\", \"Metre não conecta\", \"token inválido\" ou quando as ferramentas do Metre não estiverem disponíveis.\n"
---

# Conectar ao Metre

Cada loja tem endereço e token próprios.

Nunca pedir o token na conversa. Se o usuário enviá-lo, não repetir e recomendar gerar outro.

## No aplicativo Claude (web, desktop, celular)

Orientar o usuário a:

1. Abrir as configurações de conectores e adicionar um conector personalizado.
2. Informar o endereço `https://mcp.gestormetre.com/mcp`.
3. Adicionar o cabeçalho `Authorization` com o valor `Bearer`, um espaço e o token de conexão no formato `loja~token`.
4. Salvar e ativar o conector na conversa.

## No Claude Code

Orientar a preencher o token de conexão (`loja~token`) na configuração do plugin.

## Testar

Executar uma consulta simples, somente leitura, e informar qual loja respondeu, se disponível.

## Problemas

- 401 ou 403: token inválido, expirado ou sem permissão.
- 401 com "formato loja~token": faltou o prefixo da loja antes do til.
- 404: endereço incorreto; conferir `https://mcp.gestormetre.com/mcp`.
- Sem resposta: o endereço precisa ser HTTPS e acessível pela internet.
- Persistindo, encaminhar ao suporte do Metre.

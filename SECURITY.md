# Segurança

Achou uma falha? Não abra uma issue pública. Use **Security → Report a vulnerability** neste repositório (aviso privado) e responderemos assim que possível.

Antes de colocar no ar, confira:

- `JWT_SECRET` definido (o servidor não sobe em produção sem ele).
- Senha do primeiro acesso trocada.
- `META_APP_SECRET` definido, para recusar webhooks que não vieram da Meta.
- `N8N_TOKEN` longo e secreto, se usar automação.
- O arquivo `.env` e o banco `*.db` fora do Git.

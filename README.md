# CRM de Atendimento

**CRM em português para pequenos negócios que vendem pelo WhatsApp e pelo Instagram.**

Junta as conversas do WhatsApp e do Instagram Direct, os leads, os agendamentos e as vendas num painel só, com acesso por cargo (administrador, gestor, atendente, vendedor). Roda num servidor pequeno, usa SQLite e pode ser instalado como app no celular.

Feito pela [LS International](https://github.com/larysoares004-afk) a partir do sistema que usamos em produção com clientes nossos no Brasil.

*English: a Portuguese-language CRM for small businesses that sell over WhatsApp and Instagram. Node.js + SQLite, MIT licensed.*

![Painel do CRM](docs/painel.png)

## Por que existe

Pequenos negócios brasileiros atendem quase tudo pelo WhatsApp, mas os CRMs com integração oficial da Meta são caros, pagos em dólar ou feitos em inglês. Este projeto é uma alternativa aberta, que você hospeda e controla.

## O que tem

| Área | O que faz |
|---|---|
| Atendimentos | Caixa de entrada única para WhatsApp (API oficial da Meta ou conexão por QR Code) e Instagram Direct, com áudios, fotos, vídeos e documentos no chat |
| Leads | Funil com origem, situação, follow-up e formulário público para captar leads do site |
| Agendamentos e vendas | Agenda por unidade, vendas fechadas, faturamento do mês e metas |
| Equipe | Usuários por cargo e setor, chat interno, ranking e programa de indicações |
| Sugestão de resposta com IA | O Claude sugere uma resposta para o atendente com base na conversa (opcional) |
| Automação | Integração com N8N: o CRM avisa cada mensagem nova e a automação pode responder |
| App | PWA instalável no celular, com notificações push |

![Atendimentos pelo WhatsApp e Instagram](docs/atendimentos.png)

## Como rodar

Precisa de **Node.js 18 ou mais novo**.

```bash
git clone https://github.com/larysoares004-afk/crm-atendimento.git
cd crm-atendimento
cp .env.example .env
npm install
npm start
```

Abra http://localhost:8080. No primeiro uso o servidor cria o usuário `admin` e mostra a senha no terminal, ou usa a `ADMIN_PASSWORD` do `.env`. Troque a senha depois de entrar.

### Colocar no ar (Railway ou Docker)

O projeto já vem com `Dockerfile` e `railway.toml`.

1. Crie o serviço a partir deste repositório.
2. Monte um volume em `/data` (banco e arquivos ficam lá).
3. Defina pelo menos `JWT_SECRET` e `ADMIN_PASSWORD`. Todas as variáveis estão explicadas no [.env.example](.env.example).

### Conectar WhatsApp e Instagram

1. Crie um app no [Meta for Developers](https://developers.facebook.com/) com os produtos WhatsApp e Instagram.
2. Cadastre os webhooks:
   - WhatsApp: `https://SEU-DOMINIO/api/whatsapp/webhook`, com o token de `WPP_VERIFY_TOKEN`
   - Instagram: `https://SEU-DOMINIO/api/instagram/webhook`, com o token de `INSTAGRAM_VERIFY_TOKEN`
3. Defina `META_APP_SECRET` para o CRM recusar webhooks falsos.
4. No CRM, vá em **Conexões** e cole o token de acesso, o Phone Number ID e o Business ID.

### Sugestões com o Claude (opcional)

Defina `ANTHROPIC_API_KEY`, `EMPRESA_NOME` e `EMPRESA_DESCRICAO`. Na tela **Script de Vendas**, o atendente cola a mensagem do cliente e recebe uma sugestão de resposta. O CRM não envia nada sozinho.

## Tecnologia

Node.js, Express, SQLite (`node-sqlite3-wasm`, sem compilação nativa), JWT com cookie httpOnly, bcrypt, Helmet, limite de requisições e Web Push. O front é uma página única em HTML e JavaScript, sem build.

## Segurança

Veja [SECURITY.md](SECURITY.md). Para relatar uma falha, use o aviso privado do GitHub, não uma issue pública.

## Contribuir

Veja [CONTRIBUTING.md](CONTRIBUTING.md). Issues e pull requests são bem-vindos.

## Licença

[MIT](LICENSE)

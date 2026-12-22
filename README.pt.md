# Instagram

### Sua conta do Instagram no Claude, Cursor e agentes de IA: publicar, responder e medir

Conecte a sua conta do Instagram ao Claude, Cursor ou ao seu agente. Pela API oficial: publica foto, vídeo, carrossel, Reels e Stories, lê e responde comentários, conversa no direct e puxa insights de perfil e de mídia. Com o plano Avançado, a mesma conta também curte posts, segue e deixa de seguir, lista e assiste stories, e inicia uma conversa no direct. Conecta em 2 cliques (conta Business ou Criador) ou com usuário e senha, com suporte a 2FA.

- 📸 **Publica de verdade**: foto, vídeo, carrossel, Reels e Stories pela API oficial
- 💬 **Comentários e direct**: lê, responde, marca como visto e lista conversas
- 📈 **Insights de perfil e de mídia**: alcance, impressões, engajamento
- ❤️ **Engajamento na sua conta** (plano Avançado): curtir post, curtir comentário, seguir, deixar de seguir, listar e ver stories, iniciar uma conversa no direct
- 🔑 **Dois jeitos de conectar**: 2 cliques (Business/Criador) ou usuário e senha com 2FA
- 🧾 **Ações assíncronas com job id**: você acompanha o estado de cada ação (`get_job_status`, `list_jobs`)
- 🌐 **API REST espelhada** pro seu backend, além do MCP
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue

[English version](README.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Instagram` e **URL** `https://api.mcp.ai/p_instagram`.

### Cursor

[➕ Instalar Instagram no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=instagram&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9pbnN0YWdyYW0ifQ==)

### VS Code (Copilot Chat)

[➕ Instalar Instagram no VS Code](vscode:mcp/install?name=instagram&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_instagram%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_instagram
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Publique esta imagem no meu Instagram com a legenda "lançamento de hoje"
Quais comentários novos chegaram nos meus últimos 3 posts?
Responda esse comentário agradecendo
Qual foi o alcance dos meus Reels da última semana?
Curta este post: https://www.instagram.com/p/CxAbCdEfGhI/
Siga o perfil nasa pela minha conta
```

---

## 27 ferramentas disponíveis

| Tool | Descrição |
|---|---|
| `instagram_actions_list_accounts` | List the Instagram accounts connected to this install — id, username, label. |
| `instagram_actions_like` | Like one or more Instagram posts, addressed by post URL or shortcode (NOT the numeric media id the official API returns). |
| `instagram_actions_list_comments` | List the comments on a post, addressed by URL or shortcode. |
| `instagram_actions_like_comment` | Like one or more comments. Each comment_id MUST come from instagram_actions_list_comments. The id returned by the official instagram_get_ig_media_comments belongs to a different namespace and is rejected. Returns a jo… |
| `instagram_actions_follow` | Follow one or more Instagram users by @username. |
| `instagram_actions_unfollow` | Unfollow one or more Instagram users by @username. |
| `instagram_actions_list_stories` | List a specific user's currently available stories (read-only, does not mark as seen). |
| `instagram_actions_view_story` | Watch (mark as seen) the stories of one or more profiles. |
| `instagram_actions_send_message` | Send the FIRST direct message to someone who has never messaged this account (the official API cannot do this). |
| `instagram_actions_get_job_status` | Get the status/progress/result of a previously started action by its job_id. |
| `instagram_actions_list_jobs` | List recent action jobs for the connected account, optionally filtered by status. |
| `instagram_get_user_info` | Get Instagram Business Account info including profile details and statistics. |
| `instagram_get_ig_user_media` | List account media. REST response: read result.result.data and result.result.paging (not result.data). Null engagement fields mean unavailable, not zero; use media insights for saved, shares and views. |
| `instagram_get_ig_media` | Get a published Instagram Media object (photo, video, story, reel, or carousel). |
| `instagram_get_ig_media_comments` | Tool to retrieve comments on an Instagram media object. |
| `instagram_get_ig_media_insights` | Read insights of one media item of the connected account. |
| `instagram_get_user_insights` | Read account insights at result.result.data in REST. |
| `instagram_post_ig_user_media` | Tool to create a media container for Instagram posts. |
| `instagram_create_carousel_container` | Create a draft carousel post with multiple images/videos before publishing. |
| `instagram_post_ig_user_media_publish` | Tool to publish a media container to an Instagram Business account. |
| `instagram_post_ig_comment_replies` | Tool to create a reply to an Instagram comment. |
| `instagram_send_text_message` | Reply by DM to someone who messaged this account in the last 24 hours, in that same conversation (recipient_id from instagram_list_all_conversations / instagram_list_all_messages). |
| `instagram_send_image` | Reply with an image by DM to someone who messaged this account in the last 24 hours, in that same conversation. |
| `instagram_mark_seen` | Mark Instagram DM messages as read/seen for a specific user. |
| `instagram_get_conversation` | Get details about a specific Instagram DM conversation (participants, etc). |
| `instagram_list_all_conversations` | List all Instagram DM conversations for the authenticated user. |
| `instagram_list_all_messages` | List all messages from a specific Instagram DM conversation. |

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)


---

## Como funciona

```
1. Instala o MCP no seu cliente (Claude / Cursor / VS Code)
2. Conecta a SUA conta:
   • Básico  — 2 cliques, conta Business ou Criador (API oficial)
   • Avançado — usuário e senha, com 2FA
3. Leitura e publicação respondem na hora (API oficial)
4. As ações de engajamento entram numa fila e devolvem um job id
5. instagram_actions_get_job_status acompanha cada ação até o fim
```

**As ações de engajamento são assíncronas e uma de cada vez.** Cada ação leva de
~40 s a ~2 min e a fila é serial, então o MCP é feito pra operar a sua conta com
ritmo humano, não pra volume. Quem precisa de leitura/publicação em escala usa o
plano Básico, que é síncrono e grátis.

---

## Preços

Cobrança por conexão ativa. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**Qual a diferença entre o plano Básico e o Avançado?**
O Básico é grátis, conecta em 2 cliques e usa a API oficial do Instagram (publicar, comentários, direct, insights). O Avançado é uma assinatura por credencial conectada e acrescenta, na mesma conta, curtir, seguir, deixar de seguir, listar/ver stories e iniciar uma conversa no direct. Quem assina o Avançado tem também tudo do Básico.

**Preciso de conta Business ou Criador?**
Pro plano Básico sim, é o que a API oficial exige. O plano Avançado conecta com usuário e senha (suporta 2FA) e não tem esse requisito.

**Quantas ações por minuto?**
As ações de engajamento são enfileiradas e executadas uma de cada vez, ~40 s a 2 min cada. O MCP não vende volume nem disparo em massa. Leitura e publicação pela API oficial não passam por essa fila.

**Isso mexe em contas de outras pessoas?**
Não. Todas as ações acontecem na conta que você conectou, com a sua autorização, e cada uma devolve um job id auditável. Use dentro dos Termos de Uso do Instagram.

**Como curto um post?**
Passe a URL do post (https://www.instagram.com/p/… ou /reel/…) ou o shortcode. O id numérico que a API oficial devolve em `id` não serve pra curtir. Se você listou as mídias pelo lado oficial, use o campo `permalink`.

**Tem API REST além do MCP?**
Tem. O mesmo conjunto de ferramentas é espelhado em REST com Bearer token, com OpenAPI e skill markdown pra colar no seu agente. Veja docs/api-rest.md.

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills, tudo MIT.


---

## Suporte

- 📧 [instagram@mcp.ai](mailto:instagram@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/instagram-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_instagram` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.

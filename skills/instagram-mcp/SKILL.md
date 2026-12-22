---
name: instagram-mcp
description: Opera a conta de Instagram do usuário: publica foto, vídeo, carrossel, Reels e Stories, lê e responde comentários, conversa no direct e puxa insights de perfil e de mídia pela API oficial; e, no plano Avançado, curte posts e comentários, segue, deixa de seguir, lista e assiste stories e inicia conversa no direct. Use sempre que o usuário pedir para publicar no Instagram, responder comentário ou DM, medir alcance/engajamento, ou interagir com um post ou perfil. As ações de engajamento são assíncronas: guarde o job id e acompanhe com instagram_actions_get_job_status. Para curtir, passe a URL do post ou o shortcode, nunca o id numérico da API oficial. Servidor remoto em https://api.mcp.ai/p_instagram.
---

# Instagram — REST API skill

Você tem acesso à **Instagram** REST API na MCP.AI.

> Conecte a sua conta do Instagram ao Claude, Cursor ou ao seu agente. Pela API oficial: publica foto, vídeo, carrossel, Reels e Stories, lê e responde comentários, conversa no direct e puxa insights de perfil e de mídia. Com o plano Avançado, a mesma conta também curte posts, segue e deixa de seguir, lista e assiste stories, e inicia uma conversa no direct. Conecta em 2 cliques (conta Business ou Criador) ou com usuário e senha, com suporte a 2FA.

## Base URL

```
https://api.mcp.ai/api/instagram_actions
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/instagram_actions/actions/follow \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"targets":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/instagram_actions/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (27)

#### `instagram_actions_follow`

Follow one or more Instagram users by @username. _(POST /api/instagram_actions/actions/follow)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `targets` | string[] | Sim | Usernames (@handle) to follow (1–50). Numeric user ids do not work. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_get_job_status`

Get the status/progress/result of a previously started action by its job_id. _(POST /api/instagram_actions/actions/get/job/status)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `job_id` | string | Sim | The job_id returned by an action tool. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |
| `job_ids` | string[] | Não | Bulk mode: multiple values for job_id |

#### `instagram_actions_like`

Like one or more Instagram posts, addressed by post URL or shortcode (NOT the numeric media id the official API returns). _(POST /api/instagram_actions/actions/like)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `posts` | string[] | Sim | Posts to like (1–50): the post URL (https://www.instagram.com/p/… or /reel/…) or just its shortcode. A numeric media id is rejected — use the `permalink` field from instagram_get_ig_user_media. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_like_comment`

Like one or more comments. Each comment_id MUST come from instagram_actions_list_comments. The id returned by the official instagram_get_ig_media_comments belongs to a different namespace and is rejec _(POST /api/instagram_actions/actions/like/comment)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `comment_ids` | string[] | Sim | Comment ids to like (1–50), exactly as returned by instagram_actions_list_comments in `comment_id`. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_list_accounts`

List the Instagram accounts connected to this install — id, username, label. _(POST /api/instagram_actions/actions/list/accounts)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_list_comments`

List the comments on a post, addressed by URL or shortcode. _(POST /api/instagram_actions/actions/list/comments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `posts` | string[] | Sim | Posts to read comments from (1–50): the post URL (https://www.instagram.com/p/… or /reel/…) or just its shortcode. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_list_jobs`

List recent action jobs for the connected account, optionally filtered by status. _(POST /api/instagram_actions/actions/list/jobs)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `status` | string | Não | Optional status filter. (running, completed, failed, queued) |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_list_stories`

List a specific user's currently available stories (read-only, does not mark as seen). _(POST /api/instagram_actions/actions/list/stories)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `target` | string | Sim | @username whose stories to list. Numeric user ids do not work. |
| `wait` | boolean | Não | If true, wait for the result and return it inline (no job_id to poll). Waits up to ~3 min; if it takes longer, returns a job_id to poll instead. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_send_message`

Send the FIRST direct message to someone who has never messaged this account (the official API cannot do this). _(POST /api/instagram_actions/actions/send/message)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `target` | string | Sim | @username of the recipient. Numeric user ids do not work. |
| `text` | string | Sim | Message to send. Required unless dry_run is true. |
| `dry_run` | boolean | Não | Open the conversation WITHOUT sending, to check the profile can be reached. Nothing is delivered. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_unfollow`

Unfollow one or more Instagram users by @username. _(POST /api/instagram_actions/actions/unfollow)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `targets` | string[] | Sim | Usernames (@handle) to unfollow (1–50). Numeric user ids do not work. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_actions_view_story`

Watch (mark as seen) the stories of one or more profiles. _(POST /api/instagram_actions/actions/view/story)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `targets` | string[] | Não | @usernames whose stories to watch, 1–50 (numeric user ids do not work). Omit to watch the home tray. |
| `account` | string | Não | When multiple Instagram accounts are connected: the connection `key` (unambiguous), or @username, account id, or label. The SAME profile can be connected on both plans, so prefer the key. See instagram_actions_list_accounts. |

#### `instagram_create_carousel_container`

Create a draft carousel post with multiple images/videos before publishing. _(POST /api/instagram_actions/instagram/create/carousel/container)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `caption` | string | Não | Caption for the carousel post (maximum 2,200 characters) Maximum 30 hashtags. |
| `children` | string[] | Não | List of child creation_ids (image/video items). Total carousel items across all sources must be between 2 and 10. All child containers must be in FINISHED status before use; pending or failed items will block carousel creation. Order of IDs determines slide sequence. |
| `ig_user_id` | string | Não | Instagram Business Account ID Must be a Business or Creator account; personal accounts are rejected. |
| `location_id` | string | Não | Facebook Page ID of a location to tag on the carousel. The Page must have latitude/longitude data. |
| `share_to_feed` | boolean | Não | Whether the carousel should also appear in the main feed. |
| `child_image_urls` | string[] | Não | List of image URLs to include as carousel children. Images must meet Instagram's requirements: JPEG format, aspect ratio between 4:5 (0.8) and 1.91:1, width between 320-1440px (images below 320px are scaled up, larger images are downscaled), maximum file size 8MB. URLs must be publicly accessible by Instagram's servers. Total carousel items across all sources must be between 2 and 10. Must be direct HTTPS URLs (not HTML pages, redirects, or generic Google Drive share links); use a public direct-download link. |
| `child_video_urls` | string[] | Não | List of video URLs to include as carousel children. Videos must meet Instagram's requirements: MP4 or MOV format, aspect ratio between 4:5 (0.8) and 1.91:1, duration 3-60 seconds, maximum file size 4GB. URLs must be publicly accessible by Instagram's servers. Total carousel items across all sources must be between 2 and 10. Must be direct HTTPS URLs (not HTML pages, redirects, or generic Google Drive share links). |
| `child_image_files` | object[] | Não | List of local image files to include as carousel children. Images must meet Instagram's requirements: JPEG format, aspect ratio between 4:5 (0.8) and 1.91:1, width between 320-1440px (images below 320px are scaled up, larger images are downscaled), maximum file size 8MB. Total carousel items across all sources must be between 2 and 10. |
| `child_video_files` | object[] | Não | List of local video files to include as carousel children. Videos must meet Instagram's requirements: MP4 or MOV format, aspect ratio between 4:5 (0.8) and 1.91:1, duration 3-60 seconds, maximum file size 4GB. Total carousel items across all sources must be between 2 and 10. |
| `graph_api_version` | string | Não | Instagram Graph API version to use |

#### `instagram_get_conversation`

Get details about a specific Instagram DM conversation (participants, etc). _(POST /api/instagram_actions/instagram/get/conversation)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `conversation_id` | string | Sim | The unique identifier for the Instagram conversation thread.  The thread must already exist; first-contact DMs cannot be initiated via the API — a manual first message must be sent before a conversation_id is available.This is typically a base64-encoded string obtained from the list_conversations or list_all_conversations actions. Must not be empty or contain only whitespace. |
| `graph_api_version` | string | Não | The Graph API version to use (e.g., 'v21.0'). Defaults to 'v21.0'. |

#### `instagram_get_ig_media`

Get a published Instagram Media object (photo, video, story, reel, or carousel). _(POST /api/instagram_actions/instagram/get/ig/media)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `fields` | string | Não | Comma-separated list of fields to return. Supported: id, caption, comments_count, is_comment_enabled, like_count, media_type, media_url, media_product_type, legacy_instagram_media_id, owner, permalink, shortcode, thumbnail_url, timestamp, username, alt_text, is_ai_generated, is_shared_to_feed, media_audio_type, view_count, reposts_count, saved_count, shares_count, total_like_count, total_comments_count, total_views_count, children, comments. For nested fields use 'children{media_url,media_type}'. UNSUPPORTED (cause errors): tagged_users, user_tags, location, filter_name, latitude, longitude, text — use 'caption' not 'text'. For insights metrics use INSTAGRAM_GET_IG_MEDIA_INSIGHTS. Tagged-media retrieval is unavailable through this Instagram Login toolkit. A MediaBuilder error means the ID is an unpublished container — use INSTAGRAM_GET_POST_STATUS. |
| `ig_media_id` | string | Sim | The numeric ID of the Instagram media object from the Graph API (e.g., '17858625294504375'). IMPORTANT: This must be a numeric string, NOT an alphanumeric shortcode from instagram.com/p/<shortcode>/ URLs (e.g., 'DUTi4n4D9wg' is NOT valid). Obtain numeric IDs from INSTAGRAM_GET_IG_USER_MEDIA or similar endpoints. For unpublished container IDs, use INSTAGRAM_GET_POST_STATUS instead. |
| `graph_api_version` | string | Não | Instagram Graph API version to use |

#### `instagram_get_ig_media_comments`

Tool to retrieve comments on an Instagram media object. _(POST /api/instagram_actions/instagram/get/ig/media/comments)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `after` | string | Não | Cursor for forward pagination. Use the cursor value from previous response's paging.cursors.after field |
| `limit` | integer | Não | Number of comments to return per page (typically 50-100) |
| `before` | string | Não | Cursor for backward pagination. Use the cursor value from previous response's paging.cursors.before field |
| `fields` | string | Não | Comma-separated list of fields to retrieve for each comment. Available fields: id, text, username, timestamp, like_count, replies, from, hidden, media, parent_id, user |
| `ig_media_id` | string | Sim | The ID of the Instagram media object (post/photo/video/album) to retrieve comments from. Must be a Media ID, not a User ID. Media IDs can be obtained from endpoints like GET /ig-user-id/media. Media IDs typically look like '17858625294504375'. The media must belong to the connected Business/Creator account; media from other accounts will return empty data or an error. |
| `graph_api_version` | string | Não | Instagram Graph API version to use |

#### `instagram_get_ig_media_insights`

Read media insights. REST response: read result.result.data. Request metric=[views,reach,saved,shares] for views, reach, saves and shares; availability depends on the media type and metric. _(POST /api/instagram_actions/instagram/get/ig/media/insights)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `metric` | string[] | Sim | List of metrics to retrieve. Must be provided as an array of strings, e.g., ['reach', 'saved', 'likes']. COMMONLY SUPPORTED METRICS: views, reach, saved, likes, comments, shares, total_interactions, reposts. REELS-SPECIFIC METRICS: ig_reels_video_view_total_time, ig_reels_avg_watch_time, reels_skip_rate, facebook_views, crossposted_views. FEED-AND-STORY METRICS: profile_activity. STORIES-SPECIFIC METRICS: link_clicks, replies, navigation, follows, profile_visits. DEPRECATED METRICS (will be filtered out): 'impressions', 'plays', 'video_views', 'clips_replays_count', 'ig_reels_aggregated_all_plays_count' (use 'views' instead); 'taps_forward', 'taps_back', 'exits' (Story navigation metrics deprecated in API v18+, use 'navigation' instead). INVALID METRIC NAMES (will be rejected): 'clicks', 'engagement' are NOT valid metric names. |
| `period` | string | Não | The time period for metric aggregation. Instagram media insights automatically use 'lifetime'; other period values are not supported. |
| `breakdown` | string | Não | Optional breakdown dimension for supported metrics. Allowed values: 'action_type' (e.g. for profile_activity) and 'story_navigation_action_type' (for Story navigation). Only applicable to metrics that support breakdowns. (action_type, story_navigation_action_type) |
| `ig_media_id` | string | Sim | The ID of the Instagram media object (photo, video, reel, carousel album) for which to retrieve insights |
| `graph_api_version` | string | Não | Instagram Graph API version to use |

#### `instagram_get_ig_user_media`

List account media. REST response: read result.result.data and result.result.paging (not result.data). Null engagement fields mean unavailable, not zero; use media insights for saved, shares and views _(POST /api/instagram_actions/instagram/get/ig/user/media)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `after` | string | Não | Cursor for forward pagination - retrieve media after this cursor Value comes from paging.cursors.after in the response; stopping at the first page silently omits older posts. In the REST response the cursor is at result.result.paging.cursors.after, and media items are at result.result.data. |
| `limit` | integer | Não | Number of media items to return per page (default: 25, max: 100) |
| `since` | integer | Não | Unix timestamp - filter results to media created after this time. If both 'since' and 'until' are provided, 'since' must be less than 'until'. |
| `until` | integer | Não | Unix timestamp - filter results to media created before this time. If both 'since' and 'until' are provided, 'since' must be less than 'until'. |
| `before` | string | Não | Cursor for backward pagination - retrieve media before this cursor |
| `fields` | string | Não | Comma-separated list of fields to return. Available fields: id, caption, media_type, media_url, permalink, thumbnail_url, timestamp, username, comments_count, like_count, legacy_instagram_media_id, is_comment_enabled, owner, shortcode, media_product_type, alt_text, is_ai_generated, is_shared_to_feed, media_audio_type, view_count, reposts_count, saved_count, shares_count, total_like_count, total_comments_count, total_views_count, children{media_url,media_type,thumbnail_url} Reels appear as media_type=VIDEO and media_product_type=REELS; filter both fields to identify reels. media_url is a direct file URL; permalink is the user-facing share link. Optional fields like caption and like_count may be null or absent in the response. saved_count, shares_count and view_count may be null or absent in this media listing, even when media insights are available. Do not convert null or missing fields to zero. For those metrics call instagram_get_ig_media_insights with ig_media_id from the listed item and metric=[views,reach,saved,shares]. |
| `ig_user_id` | string | Não | Instagram Business or Creator Account ID. Use 'me' for the authenticated user, or provide the numeric IG User ID obtained from the Instagram Graph API (typically 17 digits, e.g., '17841405793187218'). Facebook Page IDs are not supported or automatically converted. |
| `graph_api_version` | string | Não | Instagram Graph API version to use (e.g., 'v21.0') |
| `auto_resolve_fb_page_id` | boolean | Não | Deprecated no-op retained for backwards compatibility. On Instagram Login the host follows the token (graph.instagram.com) and Facebook Page IDs are not resolved. Provide an Instagram Business or Creator Account ID directly (or 'me'). |

#### `instagram_get_user_info`

Get Instagram Business Account info including profile details and statistics. _(POST /api/instagram_actions/instagram/get/user/info)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ig_user_id` | string | Não | Instagram Business Account ID. IMPORTANT: You can only query Business/Creator accounts that you manage through Facebook Business Manager. Use "me" to query your own authenticated account. To query other accounts you manage, provide their numeric Business Account ID. Arbitrary public accounts cannot be queried. If not provided, defaults to "me". |
| `graph_api_version` | string | Não | The Facebook Graph API version to use for the request. |

#### `instagram_get_user_insights`

Read account insights at result.result.data in REST. _(POST /api/instagram_actions/instagram/get/user/insights)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `since` | integer | Não | Start of time range (inclusive) as a Unix timestamp (seconds). Also accepts date strings (YYYY-MM-DD or ISO 8601 format) which will be converted to timestamps. |
| `until` | integer | Não | End of time range (inclusive) as a Unix timestamp (seconds). Also accepts date strings (YYYY-MM-DD or ISO 8601 format) which will be converted to timestamps. |
| `metric` | string[] | Não | List or comma-separated metrics. Valid: reach, follower_count, online_followers, accounts_engaged, total_interactions, likes, comments, shares, saves, replies, follows_and_unfollows, profile_links_taps, views, profile_views, website_clicks, reposts, threads_likes, threads_replies, threads_followers, threads_views, threads_clicks, threads_reposts, quotes, content_views, and the demographics metrics engaged_audience_demographics, reached_audience_demographics, follower_demographics, and threads_follower_demographics. All demographics metrics require `timeframe`. All metrics in one call must share a period. Empty results are valid when data is unavailable (follower_count/online_followers require 100 followers; Threads metrics require a linked Threads profile). Rejected by Meta, do not request: impressions, email_contacts, phone_call_clicks, text_message_clicks, get_directions_clicks, audience_*. An empty result.result.data in REST means no insights are available for this request, not zero activity. Some metrics have a minimum audience requirement, but an empty response alone does not identify the cause; do not assume reach, views, profile_views or accounts_engaged are all blocked below 100 followers. Check metric/period/metric_type and since/until for the requested range. Media insights are a separate dataset and may still be available. (reach, follower_count, online_followers, accounts_engaged, total_interactions, likes, comments, shares, saves, replies, follows_and_unfollows, profile_links_taps, views, profile_views, website_clicks, engaged_audience_demographics, reached_audience_demographics, follower_demographics, reposts, threads_likes, threads_replies, threads_followers, threads_follower_demographics, threads_views, threads_clicks, threads_reposts, quotes, content_views) |
| `period` | string | Não | Valid period values for Instagram user insights aggregation.  Available periods: - day: Daily aggregation (time-series metrics) - lifetime: Lifetime aggregation (for audience/demographics metrics)  Note: 'week' and 'days_28' are no longer supported for IG user insights. (day, lifetime) |
| `breakdown` | string | Não | Breakdown to use when metric_type=total_value. Allowed values: contact_button_type, follow_type, media_product_type, age, city, country, gender. |
| `timeframe` | string | Não | Valid timeframe values for demographics-related Instagram user insights.  Required for engaged_audience_demographics, reached_audience_demographics, follower_demographics, and threads_follower_demographics metrics. Overrides since/until parameters when specified.  Note: As of 2025, Instagram deprecated the following timeframe values for demographics metrics: last_14_days, last_30_days, last_90_days, and prev_month. Only this_week and this_month are currently supported by the Instagram Graph API.  All demographics metrics use period=lifetime and require the timeframe parameter. (this_month, this_week) |
| `ig_user_id` | string | Não | Instagram Business Account ID - must be a numeric ID (e.g., '17841400008460056'). Content API IDs with 'ca_' prefix are not supported. Optional, defaults to current user. |
| `metric_type` | string | Não | Aggregation type for results. Allowed values: time_series, total_value. |
| `graph_api_version` | string | Não | The Facebook Graph API version to use for the request. |

#### `instagram_list_all_conversations`

List all Instagram DM conversations for the authenticated user. _(POST /api/instagram_actions/instagram/list/all/conversations)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `after` | string | Não | Cursor for pagination Obtain from `paging.cursors.after` in the response; absence of `paging.cursors.after` or `paging.next` signals end-of-results. |
| `limit` | integer | Não | Maximum number of conversations to return. |
| `user_id` | string | Não | Optional Instagram-scoped user ID (IGSID) to find the conversation with a specific person. |
| `platform` | string | Não | Platform to filter conversations. Required by the Instagram messaging API; set to 'instagram'. |
| `ig_user_id` | string | Não | Instagram Business Account ID (optional for /me/conversations) |
| `graph_api_version` | string | Não | The Facebook Graph API version to use for the request. |

#### `instagram_list_all_messages`

List all messages from a specific Instagram DM conversation. _(POST /api/instagram_actions/instagram/list/all/messages)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `after` | string | Não | Cursor for paginationPass paging.cursors.after from the previous response to fetch the next page. Stop when paging.cursors.after or paging.next is absent. |
| `limit` | integer | Não | Maximum number of messages to return. |
| `conversation_id` | string | Sim | Unique identifier for the Instagram conversation. Obtain this by calling the INSTAGRAM_LIST_ALL_CONVERSATIONS action, which returns conversation IDs in the format 'aWdfZAG06...' (base64-encoded string). |
| `graph_api_version` | string | Não | The Facebook Graph API version to use for the request. |

#### `instagram_mark_seen`

Mark Instagram DM messages as read/seen for a specific user. _(POST /api/instagram_actions/instagram/mark/seen)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ig_user_id` | string | Não | Instagram Business Account ID. Optional - when not provided, the /me/messages endpoint is used instead of /{ig_user_id}/messages. |
| `recipient_id` | string | Sim | Instagram-Scoped User ID (IGSID) of the recipient. This is a numeric string obtained from conversation participants (e.g., '17841479358498320'). The recipient must have an existing conversation with your Instagram Business/Creator account. In multi-participant threads, use the individual participant's IGSID, not a group or thread identifier. |
| `graph_api_version` | string | Não | Instagram Graph API version to use (e.g., 'v21.0'). |

#### `instagram_post_ig_comment_replies`

Tool to create a reply to an Instagram comment. _(POST /api/instagram_actions/instagram/post/ig/comment/replies)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `message` | string | Sim | The text content of the reply to be posted. Maximum length: 300 characters. Maximum 4 hashtags allowed. Maximum 1 URL allowed. Cannot consist entirely of capital letters. |
| `ig_comment_id` | string | Sim | The unique identifier of the Instagram comment to which you want to reply. This is the ID of the parent comment that will receive the reply. |
| `graph_api_version` | string | Não | Instagram Graph API version to use. Defaults to v21.0. |

#### `instagram_post_ig_user_media`

Tool to create a media container for Instagram posts. _(POST /api/instagram_actions/instagram/post/ig/user/media)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `caption` | string | Não | Caption text for the post. Use HTML URL encoding for hashtags (# becomes %23). |
| `alt_text` | string | Não | Custom accessibility alt text for a single image or an image carousel child. Maximum 1,000 characters. Not supported for videos, Reels, Stories, or carousel parent containers. |
| `children` | string[] | Não | For carousel posts - array of container IDs (2-10 items) from previously created media containers. |
| `cover_url` | string | Não | For Reels - MUST be a valid HTTP/HTTPS URL pointing to a custom cover image that Meta can fetch. Query parameters, including signed CDN or object-storage URLs, are supported as long as the complete URL remains accessible while the container is processed. If both cover_url and thumb_offset are provided, cover_url takes precedence. |
| `image_url` | string | Não | MUST be a valid HTTP/HTTPS URL pointing to a JPEG image file that Meta can fetch. Must start with 'http://' or 'https://' (e.g., 'https://example.com/image.jpg'). Query parameters, including signed CDN or object-storage URLs, are supported as long as the complete URL remains accessible to Meta while the container is processed. DO NOT pass image descriptions or text - only actual URLs are accepted. At least one of: image_url, image_file, video_url, video_file, or children must be provided. |
| `user_tags` | object[] | Não | Array of user tag objects for tagging public Instagram accounts. For images: x and y coordinates (0.0-1.0, from top-left) are REQUIRED. For Reels: only username is allowed; x/y coordinates CANNOT be used. |
| `video_url` | string | Não | MUST be a valid HTTP/HTTPS URL pointing to a video or Reel MP4 file that Meta can fetch. Must start with 'http://' or 'https://' (e.g., 'https://example.com/video.mp4'). Query parameters, including signed CDN or object-storage URLs, are supported as long as the complete URL remains accessible to Meta while the container is processed. DO NOT pass video descriptions or text - only actual URLs are accepted. At least one of: image_url, image_file, video_url, video_file, or children must be provided. When using video_url alone, media_type will be automatically set to 'REELS' if not specified. |
| `audio_name` | string | Não | For Reels - custom name for the audio track (default: 'Original Audio'). |
| `ig_user_id` | string | Não | The unique identifier of the Instagram Business account (IG User ID) to create media for. This must be an Instagram Business account. |
| `image_file` | object | Não | Image file to upload. The file will be uploaded to a temporary public URL for Instagram to fetch. At least one of: image_url, image_file, video_url, video_file, or children must be provided. |
| `media_type` | string | Não | Media type for the container. Valid values: 'REELS' (for video content), 'CAROUSEL' (for carousel posts with children), 'STORIES' (for story posts). When posting video content with video_url alone (no image_url), this will automatically default to 'REELS' if not specified. Note: 'VIDEO' is deprecated and no longer supported - use 'REELS' for all video content. (REELS, CAROUSEL, STORIES) |
| `video_file` | object | Não | Video file to upload. The file will be uploaded to a temporary public URL for Instagram to fetch. At least one of: image_url, image_file, video_url, video_file, or children must be provided. |
| `location_id` | string | Não | Facebook Page ID of a location to tag. The Page must have latitude/longitude data. |
| `thumb_offset` | integer | Não | For videos/Reels - millisecond offset for thumbnail frame (default: 0). |
| `share_to_feed` | boolean | Não | For Reels - whether to share to both Feed and Reels tabs. Only applicable when media_type is REELS. |
| `is_carousel_item` | boolean | Não | Indicates this container is part of a carousel. For carousels: create 2-10 individual containers, then create a parent carousel container with their IDs. |
| `graph_api_version` | string | Não | Instagram Graph API version to use. Defaults to v21.0. |
| `trial_params` | object | Não | Trial Reel: the reel is shown first to non-followers only, and graduates to followers later. REELS only: requires media_type='REELS' and video_url (video_file is not supported with trial_params). Requires an Instagram Business or Creator account that Instagram has made eligible for Trial Reels (follower minimum, about 200 at the time of writing); otherwise Instagram refuses it. Omit for a regular post. Graduating, listing or reading the trial status is not available in the API: it is done in the Instagram app. graduation_strategy: 'MANUAL' (graduate it yourself in the Instagram app) or 'SS_PERFORMANCE' (Instagram graduates it automatically if it performs well with non-followers). |

#### `instagram_post_ig_user_media_publish`

Tool to publish a media container to an Instagram Business account. _(POST /api/instagram_actions/instagram/post/ig/user/media/publish)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `ig_user_id` | string | Não | Instagram Business Account ID (numeric string) or 'me' for the authenticated user. This ID is returned by INSTAGRAM_GET_USER_INFO or similar actions. Do NOT pass bank account numbers, connection IDs, or other non-Instagram identifiers. |
| `creation_id` | string | Sim | Container ID returned by INSTAGRAM_CREATE_MEDIA_CONTAINER (numeric string). This is NOT the same as ig_user_id. Do NOT pass bank account numbers or other non-Instagram identifiers. |
| `max_wait_seconds` | integer | Não | Maximum time in seconds to wait for the container to reach FINISHED status before publishing. Images are typically ready instantly, but videos/reels commonly take 30-120 seconds to process. WARNING: Setting this to 0 skips all status checks and attempts immediate publish, which will fail with error 9007 if the container is still processing (common for videos). Only use 0 if you are certain the container is already in FINISHED status (rare - typically only after manually checking via INSTAGRAM_GET_POST_STATUS). For videos/reels, use at least 60 seconds (default) or higher (up to 300). |
| `graph_api_version` | string | Não | Instagram Graph API version to use. Defaults to v21.0. |
| `poll_interval_seconds` | number | Não | Interval in seconds between status checks while waiting for the container to be ready. Default is 3 seconds. |

#### `instagram_send_image`

Send an image via Instagram DM to a specific user. _(POST /api/instagram_actions/instagram/send/image)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `image_url` | string | Sim | Publicly accessible URL of the image to send. Must be a direct link to an image file (JPEG, PNG, or GIF) that is reachable over HTTPS. The URL must not require authentication to access. |
| `ig_user_id` | string | Não | Instagram Business Account ID. Must be a numeric ID string (e.g., '17841400123456789'), not a username. Optional when using /me/messages endpoint. |
| `recipient_id` | string | Sim | Recipient's IGSID (Instagram Scoped User ID). Must be a numeric ID string (e.g., '17841479358498320'), NOT a username. IGSIDs are obtained from conversations or webhook events when users message your business first. You can only send messages to users who have initiated a conversation with your business within the past 24 hours (or 7 days with HUMAN_AGENT tag). |
| `graph_api_version` | string | Não | Instagram Graph API version to use (e.g., 'v21.0'). |

#### `instagram_send_text_message`

Send a text message to an Instagram user via DM in an existing conversation. _(POST /api/instagram_actions/instagram/send/text/message)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `text` | string | Sim | Message text to send |
| `ig_user_id` | string | Não | Instagram Business Account ID (optional when using /me/messages) |
| `recipient_id` | string | Sim | Recipient PSID (Instagram-scoped ID) Must be a real PSID obtained from INSTAGRAM_LIST_ALL_CONVERSATIONS or INSTAGRAM_LIST_ALL_MESSAGES — usernames or fabricated IDs cause HTTP 400 (code 100). |
| `graph_api_version` | string | Não | Instagram Graph API version |
| `reply_to_message_id` | string | Não | Message ID (mid) to reply to. This creates a visual reply link to the original message in the conversation. The mid can be obtained from webhook events or previous API responses. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_instagram` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).

# Ferramentas

Instagram expõe 27 ferramentas.

### 1. `instagram_actions_list_accounts`
**Input**: `account` (opcional)

List the Instagram accounts connected to this install — id, username, label.

### 2. `instagram_actions_like`
**Input**: `posts`, `account` (opcional)

Like one or more Instagram posts, addressed by post URL or shortcode (NOT the numeric media id the official API returns).

### 3. `instagram_actions_list_comments`
**Input**: `posts`, `account` (opcional)

List the comments on a post, addressed by URL or shortcode.

### 4. `instagram_actions_like_comment`
**Input**: `comment_ids`, `account` (opcional)

Like one or more comments. Each comment_id MUST come from instagram_actions_list_comments. The id returned by the official instagram_get_ig_media_comments belongs to a different namespace and is rejected. Returns a jo…

### 5. `instagram_actions_follow`
**Input**: `targets`, `account` (opcional)

Follow one or more Instagram users by @username.

### 6. `instagram_actions_unfollow`
**Input**: `targets`, `account` (opcional)

Unfollow one or more Instagram users by @username.

### 7. `instagram_actions_list_stories`
**Input**: `target`, `wait` (opcional), `account` (opcional)

List a specific user's currently available stories (read-only, does not mark as seen).

### 8. `instagram_actions_view_story`
**Input**: `targets` (opcional), `account` (opcional)

Watch (mark as seen) the stories of one or more profiles.

### 9. `instagram_actions_send_message`
**Input**: `target`, `text`, `dry_run` (opcional), `account` (opcional)

Send the FIRST direct message to someone who has never messaged this account (the official API cannot do this).

### 10. `instagram_actions_get_job_status`
**Input**: `job_id`, `account` (opcional), `job_ids` (opcional)

Get the status/progress/result of a previously started action by its job_id.

### 11. `instagram_actions_list_jobs`
**Input**: `status` (opcional), `account` (opcional)

List recent action jobs for the connected account, optionally filtered by status.

### 12. `instagram_get_user_info`
**Input**: `ig_user_id` (opcional), `graph_api_version` (opcional), `account` (opcional), `ig_user_ids` (opcional)

Get Instagram Business Account info including profile details and statistics.

### 13. `instagram_get_ig_user_media`
**Input**: `after` (opcional), `limit` (opcional), `since` (opcional), `until` (opcional), `before` (opcional), `fields` (opcional), `ig_user_id` (opcional), `graph_api_version` (opcional), `auto_resolve_fb_page_id` (opcional), `account` (opcional), `ig_user_ids` (opcional), `auto_resolve_fb_page_ids` (opcional)

List account media. REST response: read result.result.data and result.result.paging (not result.data). Null engagement fields mean unavailable, not zero; use media insights for saved, shares and views.

### 14. `instagram_get_ig_media`
**Input**: `fields` (opcional), `ig_media_id`, `graph_api_version` (opcional), `account` (opcional), `ig_media_ids` (opcional)

Get a published Instagram Media object (photo, video, story, reel, or carousel).

### 15. `instagram_get_ig_media_comments`
**Input**: `after` (opcional), `limit` (opcional), `before` (opcional), `fields` (opcional), `ig_media_id`, `graph_api_version` (opcional), `account` (opcional), `ig_media_ids` (opcional)

Tool to retrieve comments on an Instagram media object.

### 16. `instagram_get_ig_media_insights`
**Input**: `metric`, `period` (opcional), `breakdown` (opcional), `ig_media_id`, `graph_api_version` (opcional), `account` (opcional), `ig_media_ids` (opcional)

Read insights of one media item of the connected account.

### 17. `instagram_get_user_insights`
**Input**: `since` (opcional), `until` (opcional), `metric` (opcional), `period` (opcional), `breakdown` (opcional), `timeframe` (opcional), `ig_user_id` (opcional), `metric_type` (opcional), `graph_api_version` (opcional), `account` (opcional), `ig_user_ids` (opcional)

Read account insights at result.result.data in REST.

### 18. `instagram_post_ig_user_media`
**Input**: `caption` (opcional), `alt_text` (opcional), `children` (opcional), `cover_url` (opcional), `image_url` (opcional), `user_tags` (opcional), `video_url` (opcional), `audio_name` (opcional), `ig_user_id` (opcional), `image_file` (opcional), `media_type` (opcional), `video_file` (opcional), `location_id` (opcional), `thumb_offset` (opcional), `share_to_feed` (opcional), `is_carousel_item` (opcional), `graph_api_version` (opcional), `trial_params` (opcional), `account` (opcional), `ig_user_ids` (opcional), `location_ids` (opcional)

Tool to create a media container for Instagram posts.

### 19. `instagram_create_carousel_container`
**Input**: `caption` (opcional), `children` (opcional), `ig_user_id` (opcional), `location_id` (opcional), `share_to_feed` (opcional), `child_image_urls` (opcional), `child_video_urls` (opcional), `child_image_files` (opcional), `child_video_files` (opcional), `graph_api_version` (opcional), `account` (opcional), `ig_user_ids` (opcional), `location_ids` (opcional)

Create a draft carousel post with multiple images/videos before publishing.

### 20. `instagram_post_ig_user_media_publish`
**Input**: `ig_user_id` (opcional), `creation_id`, `max_wait_seconds` (opcional), `graph_api_version` (opcional), `poll_interval_seconds` (opcional), `account` (opcional), `ig_user_ids` (opcional), `creation_ids` (opcional)

Tool to publish a media container to an Instagram Business account.

### 21. `instagram_post_ig_comment_replies`
**Input**: `message`, `ig_comment_id`, `graph_api_version` (opcional), `account` (opcional), `ig_comment_ids` (opcional)

Tool to create a reply to an Instagram comment.

### 22. `instagram_send_text_message`
**Input**: `text`, `ig_user_id` (opcional), `recipient_id`, `graph_api_version` (opcional), `reply_to_message_id` (opcional), `account` (opcional), `ig_user_ids` (opcional), `recipient_ids` (opcional), `reply_to_message_ids` (opcional)

Reply by DM to someone who messaged this account in the last 24 hours, in that same conversation (recipient_id from instagram_list_all_conversations / instagram_list_all_messages).

### 23. `instagram_send_image`
**Input**: `image_url`, `ig_user_id` (opcional), `recipient_id`, `graph_api_version` (opcional), `account` (opcional), `ig_user_ids` (opcional), `recipient_ids` (opcional)

Reply with an image by DM to someone who messaged this account in the last 24 hours, in that same conversation.

### 24. `instagram_mark_seen`
**Input**: `ig_user_id` (opcional), `recipient_id`, `graph_api_version` (opcional), `account` (opcional), `ig_user_ids` (opcional), `recipient_ids` (opcional)

Mark Instagram DM messages as read/seen for a specific user.

### 25. `instagram_get_conversation`
**Input**: `conversation_id`, `graph_api_version` (opcional), `account` (opcional), `conversation_ids` (opcional)

Get details about a specific Instagram DM conversation (participants, etc).

### 26. `instagram_list_all_conversations`
**Input**: `after` (opcional), `limit` (opcional), `user_id` (opcional), `platform` (opcional), `ig_user_id` (opcional), `graph_api_version` (opcional), `account` (opcional), `user_ids` (opcional), `ig_user_ids` (opcional)

List all Instagram DM conversations for the authenticated user.

### 27. `instagram_list_all_messages`
**Input**: `after` (opcional), `limit` (opcional), `conversation_id`, `graph_api_version` (opcional), `account` (opcional), `conversation_ids` (opcional)

List all messages from a specific Instagram DM conversation.

## Prompts de exemplo

```
Publique esta imagem no meu Instagram com a legenda "lançamento de hoje"
Quais comentários novos chegaram nos meus últimos 3 posts?
Responda esse comentário agradecendo
Qual foi o alcance dos meus Reels da última semana?
Curta este post: https://www.instagram.com/p/CxAbCdEfGhI/
Siga o perfil nasa pela minha conta
```

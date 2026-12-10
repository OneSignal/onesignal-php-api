# # UpdateInAppMessageInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** | Name shown in the dashboard. |
**display_duration** | **int** | Seconds the in-app message stays on screen. &#x60;0&#x60; keeps it until dismissed. |
**html** | **string** | The full HTML document to display. Stored as a new version on every update, so it is required even when unchanged. Limited to 20 distinct &#x60;data-onesignal-unique-label&#x60; values. |
**start_time** | **string** | When the in-app message becomes eligible to display, in ISO 8601 format. Send the stored value back to keep it. |
**end_time** | **string** | When the in-app message stops displaying, in ISO 8601 format. Must not be before &#x60;start_time&#x60;. The key is required. Send the stored value to keep it, or &#x60;null&#x60; for no end. |
**triggers** | [**\onesignal\client\model\InAppMessageTriggerSet[]**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. The key is required. Send the stored sets to keep them, or &#x60;[]&#x60; to show on app open. |
**redisplay_delay** | **int** | Seconds between showings to the same user. Send together with &#x60;redisplay_limit&#x60;. Omit both to keep the stored pair. Send both as &#x60;null&#x60; to show the in-app message once. | [optional]
**redisplay_limit** | **int** | Maximum re-showings per user. Send together with &#x60;redisplay_delay&#x60;. &#x60;2147483647&#x60; means unlimited. | [optional]
**included_segment_ids** | **string[]** | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. Omit to keep the stored list. Send &#x60;[]&#x60; to clear it. | [optional]
**excluded_segment_ids** | **string[]** | UUIDs of the Segments the in-app message is never shown to. Omit to keep the stored list. Send &#x60;[]&#x60; to clear it. | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-php-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-php-api)

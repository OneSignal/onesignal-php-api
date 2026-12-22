# # ExportSubscriptionsFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**field** | **string** | The Subscription property to filter on. device_type selects one platform, such as iOS push or email. channel selects one messaging channel: push, email, or SMS. subscription_status selects only subscribed or only unsubscribed Subscriptions. last_active selects Subscriptions last active before or after a timestamp. |
**relation** | **string** | The comparison operator. Use &#x3D; for every field except last_active, which takes lt (before) or gt (after). |
**value** | **string** | The value to compare against. A subscription type such as iOSPush for device_type. push, email, or sms for channel. subscribed or unsubscribed for subscription_status. A Unix timestamp in seconds for last_active, sent as a string such as 1794614400, not as an integer. |

[[Back to API list]](https://github.com/OneSignal/onesignal-php-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-php-api)

# V2RuleBotChallengeActionRobotChallengeVerifiedBots

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Search** | Pointer to **string** | Search crawlers: Googlebot, Bingbot, Applebot, DuckDuckBot, Yandex, Baidu | [optional] [default to "allow"]
**AiSearch** | Pointer to **string** | AI search and user fetchers: OAI-SearchBot, ChatGPT-User, PerplexityBot, Meta-ExternalFetcher | [optional] [default to "allow"]
**Preview** | Pointer to **string** | Link previews: Facebook, WhatsApp, LinkedIn, X, Telegram, BingPreview | [optional] [default to "allow"]
**Monitor** | Pointer to **string** | Uptime monitors: UptimeRobot, Pingdom | [optional] [default to "allow"]
**Other** | Pointer to **string** | Other verified bots: AdsBot-Google, Mediapartners-Google, GoogleOther, adidxbot | [optional] [default to "allow"]

## Methods

### NewV2RuleBotChallengeActionRobotChallengeVerifiedBots

`func NewV2RuleBotChallengeActionRobotChallengeVerifiedBots() *V2RuleBotChallengeActionRobotChallengeVerifiedBots`

NewV2RuleBotChallengeActionRobotChallengeVerifiedBots instantiates a new V2RuleBotChallengeActionRobotChallengeVerifiedBots object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewV2RuleBotChallengeActionRobotChallengeVerifiedBotsWithDefaults

`func NewV2RuleBotChallengeActionRobotChallengeVerifiedBotsWithDefaults() *V2RuleBotChallengeActionRobotChallengeVerifiedBots`

NewV2RuleBotChallengeActionRobotChallengeVerifiedBotsWithDefaults instantiates a new V2RuleBotChallengeActionRobotChallengeVerifiedBots object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSearch

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetSearch() string`

GetSearch returns the Search field if non-nil, zero value otherwise.

### GetSearchOk

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetSearchOk() (*string, bool)`

GetSearchOk returns a tuple with the Search field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSearch

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) SetSearch(v string)`

SetSearch sets Search field to given value.

### HasSearch

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) HasSearch() bool`

HasSearch returns a boolean if a field has been set.

### GetAiSearch

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetAiSearch() string`

GetAiSearch returns the AiSearch field if non-nil, zero value otherwise.

### GetAiSearchOk

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetAiSearchOk() (*string, bool)`

GetAiSearchOk returns a tuple with the AiSearch field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiSearch

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) SetAiSearch(v string)`

SetAiSearch sets AiSearch field to given value.

### HasAiSearch

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) HasAiSearch() bool`

HasAiSearch returns a boolean if a field has been set.

### GetPreview

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetPreview() string`

GetPreview returns the Preview field if non-nil, zero value otherwise.

### GetPreviewOk

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetPreviewOk() (*string, bool)`

GetPreviewOk returns a tuple with the Preview field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPreview

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) SetPreview(v string)`

SetPreview sets Preview field to given value.

### HasPreview

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) HasPreview() bool`

HasPreview returns a boolean if a field has been set.

### GetMonitor

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetMonitor() string`

GetMonitor returns the Monitor field if non-nil, zero value otherwise.

### GetMonitorOk

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetMonitorOk() (*string, bool)`

GetMonitorOk returns a tuple with the Monitor field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMonitor

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) SetMonitor(v string)`

SetMonitor sets Monitor field to given value.

### HasMonitor

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) HasMonitor() bool`

HasMonitor returns a boolean if a field has been set.

### GetOther

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetOther() string`

GetOther returns the Other field if non-nil, zero value otherwise.

### GetOtherOk

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) GetOtherOk() (*string, bool)`

GetOtherOk returns a tuple with the Other field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOther

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) SetOther(v string)`

SetOther sets Other field to given value.

### HasOther

`func (o *V2RuleBotChallengeActionRobotChallengeVerifiedBots) HasOther() bool`

HasOther returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



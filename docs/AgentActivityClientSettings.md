# AgentActivityClientSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BatchWaitSeconds** | **float64** | The minimum gap between two sends from one machine. Send at once when the last send was at least this long ago; otherwise wait until this long after the last send, and send what arrived meanwhile as one request. Between 0 and 300. | 
**MaxEventsPerRequest** | **int32** | The most events one request to &#x60;/agent-activity&#x60; may carry. | 
**MaxBytesPerRequest** | **int64** | The largest body, in bytes, &#x60;/agent-activity&#x60; accepts for a request with more than one event. A request with one event may be up to 1 MiB. | 
**MaxRequestsPerSecond** | **float64** | The rate of batched requests one client should stay under. Can be below 1. | 
**BurstRequests** | **int32** | How many batched requests a client may send at once before the rate applies. At least 1. | 
**CacheSeconds** | **int32** | How long these settings may be kept before asking again. | 
**Clients** | [**map[string]AgentActivityClientSetting**](AgentActivityClientSetting.md) | What the organization chose on the Setup tab for each client that runs the hook, keyed by client (claude_code, codex, cursor). A client that is not listed keeps the defaults. | 
**SessionIntent** | Pointer to **bool** | Whether the organization judges calls against what each session is for (intent-based access control). While it does, the kit sends each Claude Code session&#39;s start, with the git context of its folder, and its end. Absent means false. | [optional] 
**SessionCommands** | Pointer to **bool** | Whether the kit&#39;s session commands (request, wait, task, status) work. True only while the organization both judges calls against session intent and shows it; until then they answer as an unknown command. Absent means false. | [optional] 
**AiSightings** | Pointer to **bool** | Whether the organization stores AI tool sightings from the browser extension (&#x60;/agent-activity/ai-sightings&#x60;). Absent or false, the extension sends none. | [optional] 
**AiTools** | Pointer to [**[]AiToolHosts**](AiToolHosts.md) | The organization&#39;s catalog of AI tools (Opal&#39;s defaults with the organization&#39;s changes), sent while &#x60;ai_sightings&#x60; is true. The extension reports a page only when its host is one of these hosts or a subdomain of one. | [optional] 
**DevCapture** | Pointer to **bool** | True only when Opal runs in dev or locally, sent while &#x60;ai_sightings&#x60; is true. The extension then also sends what it captured about each page, for the team to judge what is worth keeping. | [optional] 
**AccountHashKey** | Pointer to **string** | The organization&#39;s key for hashing account addresses (base64, 32 bytes), sent while &#x60;ai_sightings&#x60; is true. The extension sends HMAC-SHA256 of an address under it as &#x60;account_hash&#x60;. | [optional] 

## Methods

### NewAgentActivityClientSettings

`func NewAgentActivityClientSettings(batchWaitSeconds float64, maxEventsPerRequest int32, maxBytesPerRequest int64, maxRequestsPerSecond float64, burstRequests int32, cacheSeconds int32, clients map[string]AgentActivityClientSetting, ) *AgentActivityClientSettings`

NewAgentActivityClientSettings instantiates a new AgentActivityClientSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAgentActivityClientSettingsWithDefaults

`func NewAgentActivityClientSettingsWithDefaults() *AgentActivityClientSettings`

NewAgentActivityClientSettingsWithDefaults instantiates a new AgentActivityClientSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBatchWaitSeconds

`func (o *AgentActivityClientSettings) GetBatchWaitSeconds() float64`

GetBatchWaitSeconds returns the BatchWaitSeconds field if non-nil, zero value otherwise.

### GetBatchWaitSecondsOk

`func (o *AgentActivityClientSettings) GetBatchWaitSecondsOk() (*float64, bool)`

GetBatchWaitSecondsOk returns a tuple with the BatchWaitSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBatchWaitSeconds

`func (o *AgentActivityClientSettings) SetBatchWaitSeconds(v float64)`

SetBatchWaitSeconds sets BatchWaitSeconds field to given value.


### GetMaxEventsPerRequest

`func (o *AgentActivityClientSettings) GetMaxEventsPerRequest() int32`

GetMaxEventsPerRequest returns the MaxEventsPerRequest field if non-nil, zero value otherwise.

### GetMaxEventsPerRequestOk

`func (o *AgentActivityClientSettings) GetMaxEventsPerRequestOk() (*int32, bool)`

GetMaxEventsPerRequestOk returns a tuple with the MaxEventsPerRequest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxEventsPerRequest

`func (o *AgentActivityClientSettings) SetMaxEventsPerRequest(v int32)`

SetMaxEventsPerRequest sets MaxEventsPerRequest field to given value.


### GetMaxBytesPerRequest

`func (o *AgentActivityClientSettings) GetMaxBytesPerRequest() int64`

GetMaxBytesPerRequest returns the MaxBytesPerRequest field if non-nil, zero value otherwise.

### GetMaxBytesPerRequestOk

`func (o *AgentActivityClientSettings) GetMaxBytesPerRequestOk() (*int64, bool)`

GetMaxBytesPerRequestOk returns a tuple with the MaxBytesPerRequest field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxBytesPerRequest

`func (o *AgentActivityClientSettings) SetMaxBytesPerRequest(v int64)`

SetMaxBytesPerRequest sets MaxBytesPerRequest field to given value.


### GetMaxRequestsPerSecond

`func (o *AgentActivityClientSettings) GetMaxRequestsPerSecond() float64`

GetMaxRequestsPerSecond returns the MaxRequestsPerSecond field if non-nil, zero value otherwise.

### GetMaxRequestsPerSecondOk

`func (o *AgentActivityClientSettings) GetMaxRequestsPerSecondOk() (*float64, bool)`

GetMaxRequestsPerSecondOk returns a tuple with the MaxRequestsPerSecond field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMaxRequestsPerSecond

`func (o *AgentActivityClientSettings) SetMaxRequestsPerSecond(v float64)`

SetMaxRequestsPerSecond sets MaxRequestsPerSecond field to given value.


### GetBurstRequests

`func (o *AgentActivityClientSettings) GetBurstRequests() int32`

GetBurstRequests returns the BurstRequests field if non-nil, zero value otherwise.

### GetBurstRequestsOk

`func (o *AgentActivityClientSettings) GetBurstRequestsOk() (*int32, bool)`

GetBurstRequestsOk returns a tuple with the BurstRequests field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBurstRequests

`func (o *AgentActivityClientSettings) SetBurstRequests(v int32)`

SetBurstRequests sets BurstRequests field to given value.


### GetCacheSeconds

`func (o *AgentActivityClientSettings) GetCacheSeconds() int32`

GetCacheSeconds returns the CacheSeconds field if non-nil, zero value otherwise.

### GetCacheSecondsOk

`func (o *AgentActivityClientSettings) GetCacheSecondsOk() (*int32, bool)`

GetCacheSecondsOk returns a tuple with the CacheSeconds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCacheSeconds

`func (o *AgentActivityClientSettings) SetCacheSeconds(v int32)`

SetCacheSeconds sets CacheSeconds field to given value.


### GetClients

`func (o *AgentActivityClientSettings) GetClients() map[string]AgentActivityClientSetting`

GetClients returns the Clients field if non-nil, zero value otherwise.

### GetClientsOk

`func (o *AgentActivityClientSettings) GetClientsOk() (*map[string]AgentActivityClientSetting, bool)`

GetClientsOk returns a tuple with the Clients field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClients

`func (o *AgentActivityClientSettings) SetClients(v map[string]AgentActivityClientSetting)`

SetClients sets Clients field to given value.


### GetSessionIntent

`func (o *AgentActivityClientSettings) GetSessionIntent() bool`

GetSessionIntent returns the SessionIntent field if non-nil, zero value otherwise.

### GetSessionIntentOk

`func (o *AgentActivityClientSettings) GetSessionIntentOk() (*bool, bool)`

GetSessionIntentOk returns a tuple with the SessionIntent field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionIntent

`func (o *AgentActivityClientSettings) SetSessionIntent(v bool)`

SetSessionIntent sets SessionIntent field to given value.

### HasSessionIntent

`func (o *AgentActivityClientSettings) HasSessionIntent() bool`

HasSessionIntent returns a boolean if a field has been set.

### GetSessionCommands

`func (o *AgentActivityClientSettings) GetSessionCommands() bool`

GetSessionCommands returns the SessionCommands field if non-nil, zero value otherwise.

### GetSessionCommandsOk

`func (o *AgentActivityClientSettings) GetSessionCommandsOk() (*bool, bool)`

GetSessionCommandsOk returns a tuple with the SessionCommands field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSessionCommands

`func (o *AgentActivityClientSettings) SetSessionCommands(v bool)`

SetSessionCommands sets SessionCommands field to given value.

### HasSessionCommands

`func (o *AgentActivityClientSettings) HasSessionCommands() bool`

HasSessionCommands returns a boolean if a field has been set.

### GetAiSightings

`func (o *AgentActivityClientSettings) GetAiSightings() bool`

GetAiSightings returns the AiSightings field if non-nil, zero value otherwise.

### GetAiSightingsOk

`func (o *AgentActivityClientSettings) GetAiSightingsOk() (*bool, bool)`

GetAiSightingsOk returns a tuple with the AiSightings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiSightings

`func (o *AgentActivityClientSettings) SetAiSightings(v bool)`

SetAiSightings sets AiSightings field to given value.

### HasAiSightings

`func (o *AgentActivityClientSettings) HasAiSightings() bool`

HasAiSightings returns a boolean if a field has been set.

### GetAiTools

`func (o *AgentActivityClientSettings) GetAiTools() []AiToolHosts`

GetAiTools returns the AiTools field if non-nil, zero value otherwise.

### GetAiToolsOk

`func (o *AgentActivityClientSettings) GetAiToolsOk() (*[]AiToolHosts, bool)`

GetAiToolsOk returns a tuple with the AiTools field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiTools

`func (o *AgentActivityClientSettings) SetAiTools(v []AiToolHosts)`

SetAiTools sets AiTools field to given value.

### HasAiTools

`func (o *AgentActivityClientSettings) HasAiTools() bool`

HasAiTools returns a boolean if a field has been set.

### GetDevCapture

`func (o *AgentActivityClientSettings) GetDevCapture() bool`

GetDevCapture returns the DevCapture field if non-nil, zero value otherwise.

### GetDevCaptureOk

`func (o *AgentActivityClientSettings) GetDevCaptureOk() (*bool, bool)`

GetDevCaptureOk returns a tuple with the DevCapture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevCapture

`func (o *AgentActivityClientSettings) SetDevCapture(v bool)`

SetDevCapture sets DevCapture field to given value.

### HasDevCapture

`func (o *AgentActivityClientSettings) HasDevCapture() bool`

HasDevCapture returns a boolean if a field has been set.

### GetAccountHashKey

`func (o *AgentActivityClientSettings) GetAccountHashKey() string`

GetAccountHashKey returns the AccountHashKey field if non-nil, zero value otherwise.

### GetAccountHashKeyOk

`func (o *AgentActivityClientSettings) GetAccountHashKeyOk() (*string, bool)`

GetAccountHashKeyOk returns a tuple with the AccountHashKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccountHashKey

`func (o *AgentActivityClientSettings) SetAccountHashKey(v string)`

SetAccountHashKey sets AccountHashKey field to given value.

### HasAccountHashKey

`func (o *AgentActivityClientSettings) HasAccountHashKey() bool`

HasAccountHashKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



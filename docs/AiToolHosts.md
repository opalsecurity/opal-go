# AiToolHosts

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Key** | **string** |  | 
**Hosts** | **[]string** |  | 
**Paths** | Pointer to **[]string** | Path prefixes the tool is limited to on its hosts, when it lives under a path of a host it shares (Microsoft 365 Copilot&#39;s &#x60;/chat&#x60;). Absent, the whole host is the tool. | [optional] 
**AgentPatterns** | Pointer to [**[]AiToolAgentPattern**](AiToolAgentPattern.md) |  | [optional] 

## Methods

### NewAiToolHosts

`func NewAiToolHosts(key string, hosts []string, ) *AiToolHosts`

NewAiToolHosts instantiates a new AiToolHosts object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolHostsWithDefaults

`func NewAiToolHostsWithDefaults() *AiToolHosts`

NewAiToolHostsWithDefaults instantiates a new AiToolHosts object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetKey

`func (o *AiToolHosts) GetKey() string`

GetKey returns the Key field if non-nil, zero value otherwise.

### GetKeyOk

`func (o *AiToolHosts) GetKeyOk() (*string, bool)`

GetKeyOk returns a tuple with the Key field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetKey

`func (o *AiToolHosts) SetKey(v string)`

SetKey sets Key field to given value.


### GetHosts

`func (o *AiToolHosts) GetHosts() []string`

GetHosts returns the Hosts field if non-nil, zero value otherwise.

### GetHostsOk

`func (o *AiToolHosts) GetHostsOk() (*[]string, bool)`

GetHostsOk returns a tuple with the Hosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHosts

`func (o *AiToolHosts) SetHosts(v []string)`

SetHosts sets Hosts field to given value.


### GetPaths

`func (o *AiToolHosts) GetPaths() []string`

GetPaths returns the Paths field if non-nil, zero value otherwise.

### GetPathsOk

`func (o *AiToolHosts) GetPathsOk() (*[]string, bool)`

GetPathsOk returns a tuple with the Paths field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaths

`func (o *AiToolHosts) SetPaths(v []string)`

SetPaths sets Paths field to given value.

### HasPaths

`func (o *AiToolHosts) HasPaths() bool`

HasPaths returns a boolean if a field has been set.

### GetAgentPatterns

`func (o *AiToolHosts) GetAgentPatterns() []AiToolAgentPattern`

GetAgentPatterns returns the AgentPatterns field if non-nil, zero value otherwise.

### GetAgentPatternsOk

`func (o *AiToolHosts) GetAgentPatternsOk() (*[]AiToolAgentPattern, bool)`

GetAgentPatternsOk returns a tuple with the AgentPatterns field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAgentPatterns

`func (o *AiToolHosts) SetAgentPatterns(v []AiToolAgentPattern)`

SetAgentPatterns sets AgentPatterns field to given value.

### HasAgentPatterns

`func (o *AiToolHosts) HasAgentPatterns() bool`

HasAgentPatterns returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



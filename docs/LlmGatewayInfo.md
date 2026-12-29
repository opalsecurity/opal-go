# LlmGatewayInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseUrl** | **string** | The gateway&#39;s Anthropic-compatible base URL (without &#x60;/v1/messages&#x60;). | 
**HeaderNames** | Pointer to **[]string** | Names of extra headers configured on the gateway. Header values are write-only and never returned. | [optional] 

## Methods

### NewLlmGatewayInfo

`func NewLlmGatewayInfo(baseUrl string, ) *LlmGatewayInfo`

NewLlmGatewayInfo instantiates a new LlmGatewayInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmGatewayInfoWithDefaults

`func NewLlmGatewayInfoWithDefaults() *LlmGatewayInfo`

NewLlmGatewayInfoWithDefaults instantiates a new LlmGatewayInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseUrl

`func (o *LlmGatewayInfo) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *LlmGatewayInfo) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *LlmGatewayInfo) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetHeaderNames

`func (o *LlmGatewayInfo) GetHeaderNames() []string`

GetHeaderNames returns the HeaderNames field if non-nil, zero value otherwise.

### GetHeaderNamesOk

`func (o *LlmGatewayInfo) GetHeaderNamesOk() (*[]string, bool)`

GetHeaderNamesOk returns a tuple with the HeaderNames field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaderNames

`func (o *LlmGatewayInfo) SetHeaderNames(v []string)`

SetHeaderNames sets HeaderNames field to given value.

### HasHeaderNames

`func (o *LlmGatewayInfo) HasHeaderNames() bool`

HasHeaderNames returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



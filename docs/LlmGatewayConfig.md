# LlmGatewayConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseUrl** | **string** | The gateway&#39;s Anthropic-compatible base URL (without &#x60;/v1/messages&#x60;). | 
**Headers** | Pointer to [**[]LlmGatewayHeader**](LlmGatewayHeader.md) | Optional extra headers sent on every gateway call. | [optional] 

## Methods

### NewLlmGatewayConfig

`func NewLlmGatewayConfig(baseUrl string, ) *LlmGatewayConfig`

NewLlmGatewayConfig instantiates a new LlmGatewayConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmGatewayConfigWithDefaults

`func NewLlmGatewayConfigWithDefaults() *LlmGatewayConfig`

NewLlmGatewayConfigWithDefaults instantiates a new LlmGatewayConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseUrl

`func (o *LlmGatewayConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *LlmGatewayConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *LlmGatewayConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.


### GetHeaders

`func (o *LlmGatewayConfig) GetHeaders() []LlmGatewayHeader`

GetHeaders returns the Headers field if non-nil, zero value otherwise.

### GetHeadersOk

`func (o *LlmGatewayConfig) GetHeadersOk() (*[]LlmGatewayHeader, bool)`

GetHeadersOk returns a tuple with the Headers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaders

`func (o *LlmGatewayConfig) SetHeaders(v []LlmGatewayHeader)`

SetHeaders sets Headers field to given value.

### HasHeaders

`func (o *LlmGatewayConfig) HasHeaders() bool`

HasHeaders returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



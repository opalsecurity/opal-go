# UpdateLlmGatewayConfig

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**BaseUrl** | Pointer to **string** | The gateway&#39;s Anthropic-compatible base URL. Omit to leave unchanged. | [optional] 
**Headers** | Pointer to [**[]LlmGatewayHeader**](LlmGatewayHeader.md) | Replace the full set of extra headers. Omit to leave unchanged. | [optional] 

## Methods

### NewUpdateLlmGatewayConfig

`func NewUpdateLlmGatewayConfig() *UpdateLlmGatewayConfig`

NewUpdateLlmGatewayConfig instantiates a new UpdateLlmGatewayConfig object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateLlmGatewayConfigWithDefaults

`func NewUpdateLlmGatewayConfigWithDefaults() *UpdateLlmGatewayConfig`

NewUpdateLlmGatewayConfigWithDefaults instantiates a new UpdateLlmGatewayConfig object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBaseUrl

`func (o *UpdateLlmGatewayConfig) GetBaseUrl() string`

GetBaseUrl returns the BaseUrl field if non-nil, zero value otherwise.

### GetBaseUrlOk

`func (o *UpdateLlmGatewayConfig) GetBaseUrlOk() (*string, bool)`

GetBaseUrlOk returns a tuple with the BaseUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBaseUrl

`func (o *UpdateLlmGatewayConfig) SetBaseUrl(v string)`

SetBaseUrl sets BaseUrl field to given value.

### HasBaseUrl

`func (o *UpdateLlmGatewayConfig) HasBaseUrl() bool`

HasBaseUrl returns a boolean if a field has been set.

### GetHeaders

`func (o *UpdateLlmGatewayConfig) GetHeaders() []LlmGatewayHeader`

GetHeaders returns the Headers field if non-nil, zero value otherwise.

### GetHeadersOk

`func (o *UpdateLlmGatewayConfig) GetHeadersOk() (*[]LlmGatewayHeader, bool)`

GetHeadersOk returns a tuple with the Headers field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHeaders

`func (o *UpdateLlmGatewayConfig) SetHeaders(v []LlmGatewayHeader)`

SetHeaders sets Headers field to given value.

### HasHeaders

`func (o *UpdateLlmGatewayConfig) HasHeaders() bool`

HasHeaders returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



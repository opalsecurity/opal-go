# UpdateLlmIntegrationInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApiKey** | Pointer to **string** | New API key. Write-only; never returned. Omit to leave unchanged. | [optional] 
**Gateway** | Pointer to [**UpdateLlmGatewayConfig**](UpdateLlmGatewayConfig.md) | Gateway fields to update when the integration type is &#x60;LLM_GATEWAY&#x60;. | [optional] 

## Methods

### NewUpdateLlmIntegrationInfo

`func NewUpdateLlmIntegrationInfo() *UpdateLlmIntegrationInfo`

NewUpdateLlmIntegrationInfo instantiates a new UpdateLlmIntegrationInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateLlmIntegrationInfoWithDefaults

`func NewUpdateLlmIntegrationInfoWithDefaults() *UpdateLlmIntegrationInfo`

NewUpdateLlmIntegrationInfoWithDefaults instantiates a new UpdateLlmIntegrationInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetApiKey

`func (o *UpdateLlmIntegrationInfo) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *UpdateLlmIntegrationInfo) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *UpdateLlmIntegrationInfo) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.

### HasApiKey

`func (o *UpdateLlmIntegrationInfo) HasApiKey() bool`

HasApiKey returns a boolean if a field has been set.

### GetGateway

`func (o *UpdateLlmIntegrationInfo) GetGateway() UpdateLlmGatewayConfig`

GetGateway returns the Gateway field if non-nil, zero value otherwise.

### GetGatewayOk

`func (o *UpdateLlmIntegrationInfo) GetGatewayOk() (*UpdateLlmGatewayConfig, bool)`

GetGatewayOk returns a tuple with the Gateway field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGateway

`func (o *UpdateLlmIntegrationInfo) SetGateway(v UpdateLlmGatewayConfig)`

SetGateway sets Gateway field to given value.

### HasGateway

`func (o *UpdateLlmIntegrationInfo) HasGateway() bool`

HasGateway returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



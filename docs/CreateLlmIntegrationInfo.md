# CreateLlmIntegrationInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | [**LlmIntegrationType**](LlmIntegrationType.md) |  | 
**ApiKey** | **string** | The provider API key. Write-only; never returned by the API. | 
**Gateway** | Pointer to [**LlmGatewayConfig**](LlmGatewayConfig.md) | Required when &#x60;type&#x60; is &#x60;LLM_GATEWAY&#x60;. Must be omitted for other types. | [optional] 

## Methods

### NewCreateLlmIntegrationInfo

`func NewCreateLlmIntegrationInfo(type_ LlmIntegrationType, apiKey string, ) *CreateLlmIntegrationInfo`

NewCreateLlmIntegrationInfo instantiates a new CreateLlmIntegrationInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCreateLlmIntegrationInfoWithDefaults

`func NewCreateLlmIntegrationInfoWithDefaults() *CreateLlmIntegrationInfo`

NewCreateLlmIntegrationInfoWithDefaults instantiates a new CreateLlmIntegrationInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CreateLlmIntegrationInfo) GetType() LlmIntegrationType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CreateLlmIntegrationInfo) GetTypeOk() (*LlmIntegrationType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CreateLlmIntegrationInfo) SetType(v LlmIntegrationType)`

SetType sets Type field to given value.


### GetApiKey

`func (o *CreateLlmIntegrationInfo) GetApiKey() string`

GetApiKey returns the ApiKey field if non-nil, zero value otherwise.

### GetApiKeyOk

`func (o *CreateLlmIntegrationInfo) GetApiKeyOk() (*string, bool)`

GetApiKeyOk returns a tuple with the ApiKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetApiKey

`func (o *CreateLlmIntegrationInfo) SetApiKey(v string)`

SetApiKey sets ApiKey field to given value.


### GetGateway

`func (o *CreateLlmIntegrationInfo) GetGateway() LlmGatewayConfig`

GetGateway returns the Gateway field if non-nil, zero value otherwise.

### GetGatewayOk

`func (o *CreateLlmIntegrationInfo) GetGatewayOk() (*LlmGatewayConfig, bool)`

GetGatewayOk returns a tuple with the Gateway field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGateway

`func (o *CreateLlmIntegrationInfo) SetGateway(v LlmGatewayConfig)`

SetGateway sets Gateway field to given value.

### HasGateway

`func (o *CreateLlmIntegrationInfo) HasGateway() bool`

HasGateway returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



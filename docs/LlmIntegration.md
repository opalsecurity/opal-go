# LlmIntegration

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**LlmIntegrationId** | **string** | The ID of the LLM integration. | 
**Type** | [**LlmIntegrationType**](LlmIntegrationType.md) |  | 
**Gateway** | Pointer to [**LlmGatewayInfo**](LlmGatewayInfo.md) | Present when &#x60;type&#x60; is &#x60;LLM_GATEWAY&#x60;. Includes non-secret gateway settings only. | [optional] 

## Methods

### NewLlmIntegration

`func NewLlmIntegration(llmIntegrationId string, type_ LlmIntegrationType, ) *LlmIntegration`

NewLlmIntegration instantiates a new LlmIntegration object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmIntegrationWithDefaults

`func NewLlmIntegrationWithDefaults() *LlmIntegration`

NewLlmIntegrationWithDefaults instantiates a new LlmIntegration object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetLlmIntegrationId

`func (o *LlmIntegration) GetLlmIntegrationId() string`

GetLlmIntegrationId returns the LlmIntegrationId field if non-nil, zero value otherwise.

### GetLlmIntegrationIdOk

`func (o *LlmIntegration) GetLlmIntegrationIdOk() (*string, bool)`

GetLlmIntegrationIdOk returns a tuple with the LlmIntegrationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLlmIntegrationId

`func (o *LlmIntegration) SetLlmIntegrationId(v string)`

SetLlmIntegrationId sets LlmIntegrationId field to given value.


### GetType

`func (o *LlmIntegration) GetType() LlmIntegrationType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *LlmIntegration) GetTypeOk() (*LlmIntegrationType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *LlmIntegration) SetType(v LlmIntegrationType)`

SetType sets Type field to given value.


### GetGateway

`func (o *LlmIntegration) GetGateway() LlmGatewayInfo`

GetGateway returns the Gateway field if non-nil, zero value otherwise.

### GetGatewayOk

`func (o *LlmIntegration) GetGatewayOk() (*LlmGatewayInfo, bool)`

GetGatewayOk returns a tuple with the Gateway field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetGateway

`func (o *LlmIntegration) SetGateway(v LlmGatewayInfo)`

SetGateway sets Gateway field to given value.

### HasGateway

`func (o *LlmIntegration) HasGateway() bool`

HasGateway returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



# LlmSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Provider** | [**LlmProvider**](LlmProvider.md) |  | 
**BedrockRegion** | Pointer to **string** | AWS region used when &#x60;provider&#x60; is &#x60;BEDROCK&#x60;. Omitted when not set. | [optional] 

## Methods

### NewLlmSettings

`func NewLlmSettings(provider LlmProvider, ) *LlmSettings`

NewLlmSettings instantiates a new LlmSettings object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmSettingsWithDefaults

`func NewLlmSettingsWithDefaults() *LlmSettings`

NewLlmSettingsWithDefaults instantiates a new LlmSettings object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetProvider

`func (o *LlmSettings) GetProvider() LlmProvider`

GetProvider returns the Provider field if non-nil, zero value otherwise.

### GetProviderOk

`func (o *LlmSettings) GetProviderOk() (*LlmProvider, bool)`

GetProviderOk returns a tuple with the Provider field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProvider

`func (o *LlmSettings) SetProvider(v LlmProvider)`

SetProvider sets Provider field to given value.


### GetBedrockRegion

`func (o *LlmSettings) GetBedrockRegion() string`

GetBedrockRegion returns the BedrockRegion field if non-nil, zero value otherwise.

### GetBedrockRegionOk

`func (o *LlmSettings) GetBedrockRegionOk() (*string, bool)`

GetBedrockRegionOk returns a tuple with the BedrockRegion field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBedrockRegion

`func (o *LlmSettings) SetBedrockRegion(v string)`

SetBedrockRegion sets BedrockRegion field to given value.

### HasBedrockRegion

`func (o *LlmSettings) HasBedrockRegion() bool`

HasBedrockRegion returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



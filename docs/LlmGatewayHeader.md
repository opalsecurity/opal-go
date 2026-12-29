# LlmGatewayHeader

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | The header name. | 
**Value** | **string** | The header value. Write-only; never returned by the API. | 

## Methods

### NewLlmGatewayHeader

`func NewLlmGatewayHeader(name string, value string, ) *LlmGatewayHeader`

NewLlmGatewayHeader instantiates a new LlmGatewayHeader object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewLlmGatewayHeaderWithDefaults

`func NewLlmGatewayHeaderWithDefaults() *LlmGatewayHeader`

NewLlmGatewayHeaderWithDefaults instantiates a new LlmGatewayHeader object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetName

`func (o *LlmGatewayHeader) GetName() string`

GetName returns the Name field if non-nil, zero value otherwise.

### GetNameOk

`func (o *LlmGatewayHeader) GetNameOk() (*string, bool)`

GetNameOk returns a tuple with the Name field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetName

`func (o *LlmGatewayHeader) SetName(v string)`

SetName sets Name field to given value.


### GetValue

`func (o *LlmGatewayHeader) GetValue() string`

GetValue returns the Value field if non-nil, zero value otherwise.

### GetValueOk

`func (o *LlmGatewayHeader) GetValueOk() (*string, bool)`

GetValueOk returns a tuple with the Value field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetValue

`func (o *LlmGatewayHeader) SetValue(v string)`

SetValue sets Value field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



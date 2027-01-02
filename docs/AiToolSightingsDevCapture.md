# AiToolSightingsDevCapture

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Hosts** | Pointer to [**[]AiToolDevHost**](AiToolDevHost.md) |  | [optional] 
**Raw** | Pointer to **[]map[string]interface{}** | Captured API calls, each with at least &#x60;id&#x60;, &#x60;tool&#x60;, &#x60;day&#x60; and &#x60;at&#x60;, stored as sent. A capture whose &#x60;id&#x60; Opal already has is not stored again. | [optional] 

## Methods

### NewAiToolSightingsDevCapture

`func NewAiToolSightingsDevCapture() *AiToolSightingsDevCapture`

NewAiToolSightingsDevCapture instantiates a new AiToolSightingsDevCapture object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolSightingsDevCaptureWithDefaults

`func NewAiToolSightingsDevCaptureWithDefaults() *AiToolSightingsDevCapture`

NewAiToolSightingsDevCaptureWithDefaults instantiates a new AiToolSightingsDevCapture object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHosts

`func (o *AiToolSightingsDevCapture) GetHosts() []AiToolDevHost`

GetHosts returns the Hosts field if non-nil, zero value otherwise.

### GetHostsOk

`func (o *AiToolSightingsDevCapture) GetHostsOk() (*[]AiToolDevHost, bool)`

GetHostsOk returns a tuple with the Hosts field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHosts

`func (o *AiToolSightingsDevCapture) SetHosts(v []AiToolDevHost)`

SetHosts sets Hosts field to given value.

### HasHosts

`func (o *AiToolSightingsDevCapture) HasHosts() bool`

HasHosts returns a boolean if a field has been set.

### GetRaw

`func (o *AiToolSightingsDevCapture) GetRaw() []map[string]interface{}`

GetRaw returns the Raw field if non-nil, zero value otherwise.

### GetRawOk

`func (o *AiToolSightingsDevCapture) GetRawOk() (*[]map[string]interface{}, bool)`

GetRawOk returns a tuple with the Raw field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRaw

`func (o *AiToolSightingsDevCapture) SetRaw(v []map[string]interface{})`

SetRaw sets Raw field to given value.

### HasRaw

`func (o *AiToolSightingsDevCapture) HasRaw() bool`

HasRaw returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



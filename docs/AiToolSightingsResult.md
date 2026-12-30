# AiToolSightingsResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Received** | **int32** | Sightings in the report. | 
**Recorded** | **int32** | Sightings stored. Lower than &#x60;received&#x60; when a sighting named a tool that is not in the catalog, a host that is not the tool&#39;s, or a day that could not be read, or when shadow AI detection is off. | 

## Methods

### NewAiToolSightingsResult

`func NewAiToolSightingsResult(received int32, recorded int32, ) *AiToolSightingsResult`

NewAiToolSightingsResult instantiates a new AiToolSightingsResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolSightingsResultWithDefaults

`func NewAiToolSightingsResultWithDefaults() *AiToolSightingsResult`

NewAiToolSightingsResultWithDefaults instantiates a new AiToolSightingsResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetReceived

`func (o *AiToolSightingsResult) GetReceived() int32`

GetReceived returns the Received field if non-nil, zero value otherwise.

### GetReceivedOk

`func (o *AiToolSightingsResult) GetReceivedOk() (*int32, bool)`

GetReceivedOk returns a tuple with the Received field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceived

`func (o *AiToolSightingsResult) SetReceived(v int32)`

SetReceived sets Received field to given value.


### GetRecorded

`func (o *AiToolSightingsResult) GetRecorded() int32`

GetRecorded returns the Recorded field if non-nil, zero value otherwise.

### GetRecordedOk

`func (o *AiToolSightingsResult) GetRecordedOk() (*int32, bool)`

GetRecordedOk returns a tuple with the Recorded field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRecorded

`func (o *AiToolSightingsResult) SetRecorded(v int32)`

SetRecorded sets Recorded field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



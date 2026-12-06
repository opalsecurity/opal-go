# AiToolSightingsReport

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Sightings** | [**[]AiToolSighting**](AiToolSighting.md) |  | 
**DevCapture** | Pointer to [**AiToolSightingsDevCapture**](AiToolSightingsDevCapture.md) |  | [optional] 

## Methods

### NewAiToolSightingsReport

`func NewAiToolSightingsReport(sightings []AiToolSighting, ) *AiToolSightingsReport`

NewAiToolSightingsReport instantiates a new AiToolSightingsReport object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolSightingsReportWithDefaults

`func NewAiToolSightingsReportWithDefaults() *AiToolSightingsReport`

NewAiToolSightingsReportWithDefaults instantiates a new AiToolSightingsReport object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSightings

`func (o *AiToolSightingsReport) GetSightings() []AiToolSighting`

GetSightings returns the Sightings field if non-nil, zero value otherwise.

### GetSightingsOk

`func (o *AiToolSightingsReport) GetSightingsOk() (*[]AiToolSighting, bool)`

GetSightingsOk returns a tuple with the Sightings field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSightings

`func (o *AiToolSightingsReport) SetSightings(v []AiToolSighting)`

SetSightings sets Sightings field to given value.


### GetDevCapture

`func (o *AiToolSightingsReport) GetDevCapture() AiToolSightingsDevCapture`

GetDevCapture returns the DevCapture field if non-nil, zero value otherwise.

### GetDevCaptureOk

`func (o *AiToolSightingsReport) GetDevCaptureOk() (*AiToolSightingsDevCapture, bool)`

GetDevCaptureOk returns a tuple with the DevCapture field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDevCapture

`func (o *AiToolSightingsReport) SetDevCapture(v AiToolSightingsDevCapture)`

SetDevCapture sets DevCapture field to given value.

### HasDevCapture

`func (o *AiToolSightingsReport) HasDevCapture() bool`

HasDevCapture returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



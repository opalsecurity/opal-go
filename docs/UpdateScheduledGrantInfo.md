# UpdateScheduledGrantInfo

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**StartAt** | **time.Time** | When access should begin. Must be in the future. | 
**DurationMinutes** | Pointer to **int32** | How long access lasts after &#x60;start_at&#x60;. Omit (or send &#x60;0&#x60;) for access that does not expire. | [optional] 

## Methods

### NewUpdateScheduledGrantInfo

`func NewUpdateScheduledGrantInfo(startAt time.Time, ) *UpdateScheduledGrantInfo`

NewUpdateScheduledGrantInfo instantiates a new UpdateScheduledGrantInfo object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewUpdateScheduledGrantInfoWithDefaults

`func NewUpdateScheduledGrantInfoWithDefaults() *UpdateScheduledGrantInfo`

NewUpdateScheduledGrantInfoWithDefaults instantiates a new UpdateScheduledGrantInfo object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetStartAt

`func (o *UpdateScheduledGrantInfo) GetStartAt() time.Time`

GetStartAt returns the StartAt field if non-nil, zero value otherwise.

### GetStartAtOk

`func (o *UpdateScheduledGrantInfo) GetStartAtOk() (*time.Time, bool)`

GetStartAtOk returns a tuple with the StartAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStartAt

`func (o *UpdateScheduledGrantInfo) SetStartAt(v time.Time)`

SetStartAt sets StartAt field to given value.


### GetDurationMinutes

`func (o *UpdateScheduledGrantInfo) GetDurationMinutes() int32`

GetDurationMinutes returns the DurationMinutes field if non-nil, zero value otherwise.

### GetDurationMinutesOk

`func (o *UpdateScheduledGrantInfo) GetDurationMinutesOk() (*int32, bool)`

GetDurationMinutesOk returns a tuple with the DurationMinutes field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDurationMinutes

`func (o *UpdateScheduledGrantInfo) SetDurationMinutes(v int32)`

SetDurationMinutes sets DurationMinutes field to given value.

### HasDurationMinutes

`func (o *UpdateScheduledGrantInfo) HasDurationMinutes() bool`

HasDurationMinutes returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



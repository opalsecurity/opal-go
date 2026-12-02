# AiToolDevHost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Host** | **string** |  | 
**Day** | **string** |  | 
**FirstSeen** | **time.Time** |  | 
**LastSeen** | **time.Time** |  | 
**Visits** | **int32** |  | 

## Methods

### NewAiToolDevHost

`func NewAiToolDevHost(host string, day string, firstSeen time.Time, lastSeen time.Time, visits int32, ) *AiToolDevHost`

NewAiToolDevHost instantiates a new AiToolDevHost object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAiToolDevHostWithDefaults

`func NewAiToolDevHostWithDefaults() *AiToolDevHost`

NewAiToolDevHostWithDefaults instantiates a new AiToolDevHost object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetHost

`func (o *AiToolDevHost) GetHost() string`

GetHost returns the Host field if non-nil, zero value otherwise.

### GetHostOk

`func (o *AiToolDevHost) GetHostOk() (*string, bool)`

GetHostOk returns a tuple with the Host field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHost

`func (o *AiToolDevHost) SetHost(v string)`

SetHost sets Host field to given value.


### GetDay

`func (o *AiToolDevHost) GetDay() string`

GetDay returns the Day field if non-nil, zero value otherwise.

### GetDayOk

`func (o *AiToolDevHost) GetDayOk() (*string, bool)`

GetDayOk returns a tuple with the Day field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDay

`func (o *AiToolDevHost) SetDay(v string)`

SetDay sets Day field to given value.


### GetFirstSeen

`func (o *AiToolDevHost) GetFirstSeen() time.Time`

GetFirstSeen returns the FirstSeen field if non-nil, zero value otherwise.

### GetFirstSeenOk

`func (o *AiToolDevHost) GetFirstSeenOk() (*time.Time, bool)`

GetFirstSeenOk returns a tuple with the FirstSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFirstSeen

`func (o *AiToolDevHost) SetFirstSeen(v time.Time)`

SetFirstSeen sets FirstSeen field to given value.


### GetLastSeen

`func (o *AiToolDevHost) GetLastSeen() time.Time`

GetLastSeen returns the LastSeen field if non-nil, zero value otherwise.

### GetLastSeenOk

`func (o *AiToolDevHost) GetLastSeenOk() (*time.Time, bool)`

GetLastSeenOk returns a tuple with the LastSeen field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetLastSeen

`func (o *AiToolDevHost) SetLastSeen(v time.Time)`

SetLastSeen sets LastSeen field to given value.


### GetVisits

`func (o *AiToolDevHost) GetVisits() int32`

GetVisits returns the Visits field if non-nil, zero value otherwise.

### GetVisitsOk

`func (o *AiToolDevHost) GetVisitsOk() (*int32, bool)`

GetVisitsOk returns a tuple with the Visits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetVisits

`func (o *AiToolDevHost) SetVisits(v int32)`

SetVisits sets Visits field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



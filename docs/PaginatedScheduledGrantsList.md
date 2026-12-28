# PaginatedScheduledGrantsList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Next** | Pointer to **string** | The cursor for the next page. Null when there are no more pages. | [optional] 
**Results** | [**[]ScheduledGrant**](ScheduledGrant.md) |  | 

## Methods

### NewPaginatedScheduledGrantsList

`func NewPaginatedScheduledGrantsList(results []ScheduledGrant, ) *PaginatedScheduledGrantsList`

NewPaginatedScheduledGrantsList instantiates a new PaginatedScheduledGrantsList object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewPaginatedScheduledGrantsListWithDefaults

`func NewPaginatedScheduledGrantsListWithDefaults() *PaginatedScheduledGrantsList`

NewPaginatedScheduledGrantsListWithDefaults instantiates a new PaginatedScheduledGrantsList object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetNext

`func (o *PaginatedScheduledGrantsList) GetNext() string`

GetNext returns the Next field if non-nil, zero value otherwise.

### GetNextOk

`func (o *PaginatedScheduledGrantsList) GetNextOk() (*string, bool)`

GetNextOk returns a tuple with the Next field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNext

`func (o *PaginatedScheduledGrantsList) SetNext(v string)`

SetNext sets Next field to given value.

### HasNext

`func (o *PaginatedScheduledGrantsList) HasNext() bool`

HasNext returns a boolean if a field has been set.

### GetResults

`func (o *PaginatedScheduledGrantsList) GetResults() []ScheduledGrant`

GetResults returns the Results field if non-nil, zero value otherwise.

### GetResultsOk

`func (o *PaginatedScheduledGrantsList) GetResultsOk() (*[]ScheduledGrant, bool)`

GetResultsOk returns a tuple with the Results field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResults

`func (o *PaginatedScheduledGrantsList) SetResults(v []ScheduledGrant)`

SetResults sets Results field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



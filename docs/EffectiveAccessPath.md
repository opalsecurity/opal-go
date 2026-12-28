# EffectiveAccessPath

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**IsDirect** | **bool** | True only for a single-hop plain grant: the one path a revoke push can remove. A revoke on access that also has a non-direct path leaves it in place and flags the item with &#x60;needs_remediation&#x60;.  | 
**Hops** | [**[]EffectiveAccessHop**](EffectiveAccessHop.md) |  | 

## Methods

### NewEffectiveAccessPath

`func NewEffectiveAccessPath(isDirect bool, hops []EffectiveAccessHop, ) *EffectiveAccessPath`

NewEffectiveAccessPath instantiates a new EffectiveAccessPath object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEffectiveAccessPathWithDefaults

`func NewEffectiveAccessPathWithDefaults() *EffectiveAccessPath`

NewEffectiveAccessPathWithDefaults instantiates a new EffectiveAccessPath object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetIsDirect

`func (o *EffectiveAccessPath) GetIsDirect() bool`

GetIsDirect returns the IsDirect field if non-nil, zero value otherwise.

### GetIsDirectOk

`func (o *EffectiveAccessPath) GetIsDirectOk() (*bool, bool)`

GetIsDirectOk returns a tuple with the IsDirect field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIsDirect

`func (o *EffectiveAccessPath) SetIsDirect(v bool)`

SetIsDirect sets IsDirect field to given value.


### GetHops

`func (o *EffectiveAccessPath) GetHops() []EffectiveAccessHop`

GetHops returns the Hops field if non-nil, zero value otherwise.

### GetHopsOk

`func (o *EffectiveAccessPath) GetHopsOk() (*[]EffectiveAccessHop, bool)`

GetHopsOk returns a tuple with the Hops field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetHops

`func (o *EffectiveAccessPath) SetHops(v []EffectiveAccessHop)`

SetHops sets Hops field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



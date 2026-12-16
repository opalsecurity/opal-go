# RevokeAllUserAccess200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | **bool** |  | 
**IdpSessions** | [**[]IdpSessionResult**](IdpSessionResult.md) |  | 

## Methods

### NewRevokeAllUserAccess200Response

`func NewRevokeAllUserAccess200Response(success bool, idpSessions []IdpSessionResult, ) *RevokeAllUserAccess200Response`

NewRevokeAllUserAccess200Response instantiates a new RevokeAllUserAccess200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRevokeAllUserAccess200ResponseWithDefaults

`func NewRevokeAllUserAccess200ResponseWithDefaults() *RevokeAllUserAccess200Response`

NewRevokeAllUserAccess200ResponseWithDefaults instantiates a new RevokeAllUserAccess200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *RevokeAllUserAccess200Response) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *RevokeAllUserAccess200Response) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *RevokeAllUserAccess200Response) SetSuccess(v bool)`

SetSuccess sets Success field to given value.


### GetIdpSessions

`func (o *RevokeAllUserAccess200Response) GetIdpSessions() []IdpSessionResult`

GetIdpSessions returns the IdpSessions field if non-nil, zero value otherwise.

### GetIdpSessionsOk

`func (o *RevokeAllUserAccess200Response) GetIdpSessionsOk() (*[]IdpSessionResult, bool)`

GetIdpSessionsOk returns a tuple with the IdpSessions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetIdpSessions

`func (o *RevokeAllUserAccess200Response) SetIdpSessions(v []IdpSessionResult)`

SetIdpSessions sets IdpSessions field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



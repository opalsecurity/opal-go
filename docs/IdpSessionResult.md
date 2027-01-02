# IdpSessionResult

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ConnectionId** | **string** | The ID of the identity provider connection. | 
**ConnectionType** | **string** | The type of the connection, e.g. OKTA_DIRECTORY or AZURE_AD. | 
**Status** | **string** | ENDED: the user&#39;s sessions were ended. PERMISSION_MISSING: Opal&#39;s integration lacks the permission to end sessions; &#x60;message&#x60; names it. USER_NOT_FOUND: the identity provider has no such user. FAILED: the call failed; see &#x60;retryable&#x60; and &#x60;message&#x60;.  | 
**Retryable** | **bool** | Whether repeating the call could succeed. | 
**Message** | Pointer to **string** | Why the sessions were not ended. Absent when status is ENDED. | [optional] 

## Methods

### NewIdpSessionResult

`func NewIdpSessionResult(connectionId string, connectionType string, status string, retryable bool, ) *IdpSessionResult`

NewIdpSessionResult instantiates a new IdpSessionResult object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewIdpSessionResultWithDefaults

`func NewIdpSessionResultWithDefaults() *IdpSessionResult`

NewIdpSessionResultWithDefaults instantiates a new IdpSessionResult object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetConnectionId

`func (o *IdpSessionResult) GetConnectionId() string`

GetConnectionId returns the ConnectionId field if non-nil, zero value otherwise.

### GetConnectionIdOk

`func (o *IdpSessionResult) GetConnectionIdOk() (*string, bool)`

GetConnectionIdOk returns a tuple with the ConnectionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionId

`func (o *IdpSessionResult) SetConnectionId(v string)`

SetConnectionId sets ConnectionId field to given value.


### GetConnectionType

`func (o *IdpSessionResult) GetConnectionType() string`

GetConnectionType returns the ConnectionType field if non-nil, zero value otherwise.

### GetConnectionTypeOk

`func (o *IdpSessionResult) GetConnectionTypeOk() (*string, bool)`

GetConnectionTypeOk returns a tuple with the ConnectionType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetConnectionType

`func (o *IdpSessionResult) SetConnectionType(v string)`

SetConnectionType sets ConnectionType field to given value.


### GetStatus

`func (o *IdpSessionResult) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *IdpSessionResult) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *IdpSessionResult) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetRetryable

`func (o *IdpSessionResult) GetRetryable() bool`

GetRetryable returns the Retryable field if non-nil, zero value otherwise.

### GetRetryableOk

`func (o *IdpSessionResult) GetRetryableOk() (*bool, bool)`

GetRetryableOk returns a tuple with the Retryable field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryable

`func (o *IdpSessionResult) SetRetryable(v bool)`

SetRetryable sets Retryable field to given value.


### GetMessage

`func (o *IdpSessionResult) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *IdpSessionResult) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *IdpSessionResult) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *IdpSessionResult) HasMessage() bool`

HasMessage returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



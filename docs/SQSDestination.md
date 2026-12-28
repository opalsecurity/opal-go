# SQSDestination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**QueueUrl** | **string** | The URL of the destination queue. FIFO queues aren&#39;t supported. | 
**AccessKeyId** | Pointer to **string** | The AWS access key ID used to send to the queue. Optional on self-hosted deployments, which otherwise use the deployment&#39;s own AWS identity. | [optional] 
**SecretAccessKey** | Pointer to **string** | The AWS secret access key used to send to the queue. Always masked in responses; send the masked value back to keep the stored secret. | [optional] 

## Methods

### NewSQSDestination

`func NewSQSDestination(queueUrl string, ) *SQSDestination`

NewSQSDestination instantiates a new SQSDestination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewSQSDestinationWithDefaults

`func NewSQSDestinationWithDefaults() *SQSDestination`

NewSQSDestinationWithDefaults instantiates a new SQSDestination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetQueueUrl

`func (o *SQSDestination) GetQueueUrl() string`

GetQueueUrl returns the QueueUrl field if non-nil, zero value otherwise.

### GetQueueUrlOk

`func (o *SQSDestination) GetQueueUrlOk() (*string, bool)`

GetQueueUrlOk returns a tuple with the QueueUrl field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetQueueUrl

`func (o *SQSDestination) SetQueueUrl(v string)`

SetQueueUrl sets QueueUrl field to given value.


### GetAccessKeyId

`func (o *SQSDestination) GetAccessKeyId() string`

GetAccessKeyId returns the AccessKeyId field if non-nil, zero value otherwise.

### GetAccessKeyIdOk

`func (o *SQSDestination) GetAccessKeyIdOk() (*string, bool)`

GetAccessKeyIdOk returns a tuple with the AccessKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessKeyId

`func (o *SQSDestination) SetAccessKeyId(v string)`

SetAccessKeyId sets AccessKeyId field to given value.

### HasAccessKeyId

`func (o *SQSDestination) HasAccessKeyId() bool`

HasAccessKeyId returns a boolean if a field has been set.

### GetSecretAccessKey

`func (o *SQSDestination) GetSecretAccessKey() string`

GetSecretAccessKey returns the SecretAccessKey field if non-nil, zero value otherwise.

### GetSecretAccessKeyOk

`func (o *SQSDestination) GetSecretAccessKeyOk() (*string, bool)`

GetSecretAccessKeyOk returns a tuple with the SecretAccessKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretAccessKey

`func (o *SQSDestination) SetSecretAccessKey(v string)`

SetSecretAccessKey sets SecretAccessKey field to given value.

### HasSecretAccessKey

`func (o *SQSDestination) HasSecretAccessKey() bool`

HasSecretAccessKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



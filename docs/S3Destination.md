# S3Destination

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Bucket** | **string** | The name of the destination bucket. | 
**Region** | **string** | The AWS region of the bucket. | 
**Prefix** | **string** | The key prefix for written objects, without leading or trailing slashes. | 
**AccessKeyId** | Pointer to **string** | The AWS access key ID used to write to the bucket. Optional on self-hosted deployments, which otherwise use the deployment&#39;s own AWS identity. | [optional] 
**SecretAccessKey** | Pointer to **string** | The AWS secret access key used to write to the bucket. Always masked in responses; send the masked value back to keep the stored secret. | [optional] 

## Methods

### NewS3Destination

`func NewS3Destination(bucket string, region string, prefix string, ) *S3Destination`

NewS3Destination instantiates a new S3Destination object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewS3DestinationWithDefaults

`func NewS3DestinationWithDefaults() *S3Destination`

NewS3DestinationWithDefaults instantiates a new S3Destination object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetBucket

`func (o *S3Destination) GetBucket() string`

GetBucket returns the Bucket field if non-nil, zero value otherwise.

### GetBucketOk

`func (o *S3Destination) GetBucketOk() (*string, bool)`

GetBucketOk returns a tuple with the Bucket field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetBucket

`func (o *S3Destination) SetBucket(v string)`

SetBucket sets Bucket field to given value.


### GetRegion

`func (o *S3Destination) GetRegion() string`

GetRegion returns the Region field if non-nil, zero value otherwise.

### GetRegionOk

`func (o *S3Destination) GetRegionOk() (*string, bool)`

GetRegionOk returns a tuple with the Region field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRegion

`func (o *S3Destination) SetRegion(v string)`

SetRegion sets Region field to given value.


### GetPrefix

`func (o *S3Destination) GetPrefix() string`

GetPrefix returns the Prefix field if non-nil, zero value otherwise.

### GetPrefixOk

`func (o *S3Destination) GetPrefixOk() (*string, bool)`

GetPrefixOk returns a tuple with the Prefix field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPrefix

`func (o *S3Destination) SetPrefix(v string)`

SetPrefix sets Prefix field to given value.


### GetAccessKeyId

`func (o *S3Destination) GetAccessKeyId() string`

GetAccessKeyId returns the AccessKeyId field if non-nil, zero value otherwise.

### GetAccessKeyIdOk

`func (o *S3Destination) GetAccessKeyIdOk() (*string, bool)`

GetAccessKeyIdOk returns a tuple with the AccessKeyId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAccessKeyId

`func (o *S3Destination) SetAccessKeyId(v string)`

SetAccessKeyId sets AccessKeyId field to given value.

### HasAccessKeyId

`func (o *S3Destination) HasAccessKeyId() bool`

HasAccessKeyId returns a boolean if a field has been set.

### GetSecretAccessKey

`func (o *S3Destination) GetSecretAccessKey() string`

GetSecretAccessKey returns the SecretAccessKey field if non-nil, zero value otherwise.

### GetSecretAccessKeyOk

`func (o *S3Destination) GetSecretAccessKeyOk() (*string, bool)`

GetSecretAccessKeyOk returns a tuple with the SecretAccessKey field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSecretAccessKey

`func (o *S3Destination) SetSecretAccessKey(v string)`

SetSecretAccessKey sets SecretAccessKey field to given value.

### HasSecretAccessKey

`func (o *S3Destination) HasSecretAccessKey() bool`

HasSecretAccessKey returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)



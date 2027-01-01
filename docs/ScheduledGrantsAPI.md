# \ScheduledGrantsAPI

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CancelScheduledGrant**](ScheduledGrantsAPI.md#CancelScheduledGrant) | **Post** /scheduled-grants/{id}/cancel | Cancel scheduled grant
[**GetScheduledGrants**](ScheduledGrantsAPI.md#GetScheduledGrants) | **Get** /scheduled-grants | List scheduled grants
[**UpdateScheduledGrant**](ScheduledGrantsAPI.md#UpdateScheduledGrant) | **Put** /scheduled-grants/{id} | Update scheduled grant



## CancelScheduledGrant

> CancelScheduledGrant(ctx, id).Execute()

Cancel scheduled grant



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The ID of the scheduled grant to cancel.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.ScheduledGrantsAPI.CancelScheduledGrant(context.Background(), id).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ScheduledGrantsAPI.CancelScheduledGrant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The ID of the scheduled grant to cancel. | 

### Other Parameters

Other parameters are passed through a pointer to a apiCancelScheduledGrantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


### Return type

 (empty response body)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetScheduledGrants

> PaginatedScheduledGrantsList GetScheduledGrants(ctx).ResourceId(resourceId).GroupId(groupId).UserId(userId).Status(status).Method(method).Cursor(cursor).PageSize(pageSize).Execute()

List scheduled grants



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	resourceId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | List the grants for this resource. (optional)
	groupId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | List the grants for this group. (optional)
	userId := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | List the grants this user will receive. (optional)
	status := openapiclient.ScheduledGrantStatusEnum("PENDING") // ScheduledGrantStatusEnum | Only return grants with this status. Omit to return both. (optional)
	method := openapiclient.ScheduledGrantMethodEnum("REQUEST") // ScheduledGrantMethodEnum | Only return grants created this way. Omit to return both. (optional)
	cursor := "cD0yMDIxLTAxLTA2KzAzJTNBMjQlM0E1My40MzQzMjYlMkIwMCUzQTAw" // string | The pagination cursor value. (optional)
	pageSize := int32(50) // int32 | Number of results to return per page. Default is 50. (optional)

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ScheduledGrantsAPI.GetScheduledGrants(context.Background()).ResourceId(resourceId).GroupId(groupId).UserId(userId).Status(status).Method(method).Cursor(cursor).PageSize(pageSize).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ScheduledGrantsAPI.GetScheduledGrants``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetScheduledGrants`: PaginatedScheduledGrantsList
	fmt.Fprintf(os.Stdout, "Response from `ScheduledGrantsAPI.GetScheduledGrants`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiGetScheduledGrantsRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **resourceId** | **string** | List the grants for this resource. | 
 **groupId** | **string** | List the grants for this group. | 
 **userId** | **string** | List the grants this user will receive. | 
 **status** | [**ScheduledGrantStatusEnum**](ScheduledGrantStatusEnum.md) | Only return grants with this status. Omit to return both. | 
 **method** | [**ScheduledGrantMethodEnum**](ScheduledGrantMethodEnum.md) | Only return grants created this way. Omit to return both. | 
 **cursor** | **string** | The pagination cursor value. | 
 **pageSize** | **int32** | Number of results to return per page. Default is 50. | 

### Return type

[**PaginatedScheduledGrantsList**](PaginatedScheduledGrantsList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## UpdateScheduledGrant

> ScheduledGrant UpdateScheduledGrant(ctx, id).UpdateScheduledGrantInfo(updateScheduledGrantInfo).Execute()

Update scheduled grant



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
    "time"
	openapiclient "github.com/opalsecurity/opal-go"
)

func main() {
	id := "38400000-8cf0-11bd-b23e-10b96e4ef00d" // string | The ID of the scheduled grant to update.
	updateScheduledGrantInfo := *openapiclient.NewUpdateScheduledGrantInfo(time.Now()) // UpdateScheduledGrantInfo | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ScheduledGrantsAPI.UpdateScheduledGrant(context.Background(), id).UpdateScheduledGrantInfo(updateScheduledGrantInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ScheduledGrantsAPI.UpdateScheduledGrant``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `UpdateScheduledGrant`: ScheduledGrant
	fmt.Fprintf(os.Stdout, "Response from `ScheduledGrantsAPI.UpdateScheduledGrant`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**id** | **string** | The ID of the scheduled grant to update. | 

### Other Parameters

Other parameters are passed through a pointer to a apiUpdateScheduledGrantRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **updateScheduledGrantInfo** | [**UpdateScheduledGrantInfo**](UpdateScheduledGrantInfo.md) |  | 

### Return type

[**ScheduledGrant**](ScheduledGrant.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


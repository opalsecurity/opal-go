# \FavoritesAPI

All URIs are relative to *https://api.opal.dev/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**CreateFavorite**](FavoritesAPI.md#CreateFavorite) | **Post** /favorites | Add favorite
[**DeleteFavorite**](FavoritesAPI.md#DeleteFavorite) | **Delete** /favorites/{entity_id} | Remove favorite
[**GetFavorites**](FavoritesAPI.md#GetFavorites) | **Get** /favorites | Get favorites



## CreateFavorite

> Favorite CreateFavorite(ctx).CreateFavoriteInfo(createFavoriteInfo).Execute()

Add favorite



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
	createFavoriteInfo := *openapiclient.NewCreateFavoriteInfo("EntityId_example", openapiclient.FavoriteEntityTypeEnum("GROUP")) // CreateFavoriteInfo | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FavoritesAPI.CreateFavorite(context.Background()).CreateFavoriteInfo(createFavoriteInfo).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FavoritesAPI.CreateFavorite``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `CreateFavorite`: Favorite
	fmt.Fprintf(os.Stdout, "Response from `FavoritesAPI.CreateFavorite`: %v\n", resp)
}
```

### Path Parameters



### Other Parameters

Other parameters are passed through a pointer to a apiCreateFavoriteRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createFavoriteInfo** | [**CreateFavoriteInfo**](CreateFavoriteInfo.md) |  | 

### Return type

[**Favorite**](Favorite.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## DeleteFavorite

> DeleteFavorite(ctx, entityId).Execute()

Remove favorite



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
	entityId := "1b978423-db0a-4037-a4cf-f79c60cb67b3" // string | The ID of the favorited group, resource, or app.

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	r, err := apiClient.FavoritesAPI.DeleteFavorite(context.Background(), entityId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FavoritesAPI.DeleteFavorite``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**entityId** | **string** | The ID of the favorited group, resource, or app. | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteFavoriteRequest struct via the builder pattern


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


## GetFavorites

> FavoritesList GetFavorites(ctx).Execute()

Get favorites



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

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.FavoritesAPI.GetFavorites(context.Background()).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `FavoritesAPI.GetFavorites``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetFavorites`: FavoritesList
	fmt.Fprintf(os.Stdout, "Response from `FavoritesAPI.GetFavorites`: %v\n", resp)
}
```

### Path Parameters

This endpoint does not need any parameter.

### Other Parameters

Other parameters are passed through a pointer to a apiGetFavoritesRequest struct via the builder pattern


### Return type

[**FavoritesList**](FavoritesList.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


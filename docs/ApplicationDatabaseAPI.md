# \ApplicationDatabaseAPI

All URIs are relative to *https://dashboard.quantcdn.io*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DeleteApplicationDatabase**](ApplicationDatabaseAPI.md#DeleteApplicationDatabase) | **Delete** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Delete a database of an application
[**GetApplicationDatabase**](ApplicationDatabaseAPI.md#GetApplicationDatabase) | **Get** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Get one database of an application
[**GetApplicationDatabases**](ApplicationDatabaseAPI.md#GetApplicationDatabases) | **Get** /api/v3/organizations/{organisation}/applications/{application}/database | Get the databases of an application
[**PromoteApplicationDatabase**](ApplicationDatabaseAPI.md#PromoteApplicationDatabase) | **Post** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId}/promote | Make a database the database of an application
[**ProvisionApplicationDatabase**](ApplicationDatabaseAPI.md#ProvisionApplicationDatabase) | **Post** /api/v3/organizations/{organisation}/applications/{application}/database | Add a database to an application
[**ResizeApplicationDatabase**](ApplicationDatabaseAPI.md#ResizeApplicationDatabase) | **Patch** /api/v3/organizations/{organisation}/applications/{application}/database/{instanceId} | Resize a database of an application



## DeleteApplicationDatabase

> DeleteApplicationDatabaseResponse DeleteApplicationDatabase(ctx, organisation, application, instanceId).DeleteApplicationDatabaseRequest(deleteApplicationDatabaseRequest).Execute()

Delete a database of an application



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/quantcdn/quant-admin-go"
)

func main() {
	organisation := "organisation_example" // string | The organisation ID
	application := "application_example" // string | The application ID
	instanceId := "instanceId_example" // string | The database instance identifier
	deleteApplicationDatabaseRequest := *openapiclient.NewDeleteApplicationDatabaseRequest(false) // DeleteApplicationDatabaseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationDatabaseAPI.DeleteApplicationDatabase(context.Background(), organisation, application, instanceId).DeleteApplicationDatabaseRequest(deleteApplicationDatabaseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationDatabaseAPI.DeleteApplicationDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `DeleteApplicationDatabase`: DeleteApplicationDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `ApplicationDatabaseAPI.DeleteApplicationDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organisation** | **string** | The organisation ID | 
**application** | **string** | The application ID | 
**instanceId** | **string** | The database instance identifier | 

### Other Parameters

Other parameters are passed through a pointer to a apiDeleteApplicationDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **deleteApplicationDatabaseRequest** | [**DeleteApplicationDatabaseRequest**](DeleteApplicationDatabaseRequest.md) |  | 

### Return type

[**DeleteApplicationDatabaseResponse**](DeleteApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetApplicationDatabase

> ApplicationDatabaseInstance GetApplicationDatabase(ctx, organisation, application, instanceId).Execute()

Get one database of an application



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/quantcdn/quant-admin-go"
)

func main() {
	organisation := "organisation_example" // string | The organisation ID
	application := "application_example" // string | The application ID
	instanceId := "instanceId_example" // string | The database instance identifier, as returned by the list

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationDatabaseAPI.GetApplicationDatabase(context.Background(), organisation, application, instanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationDatabaseAPI.GetApplicationDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetApplicationDatabase`: ApplicationDatabaseInstance
	fmt.Fprintf(os.Stdout, "Response from `ApplicationDatabaseAPI.GetApplicationDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organisation** | **string** | The organisation ID | 
**application** | **string** | The application ID | 
**instanceId** | **string** | The database instance identifier, as returned by the list | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetApplicationDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**ApplicationDatabaseInstance**](ApplicationDatabaseInstance.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## GetApplicationDatabases

> ApplicationDatabases GetApplicationDatabases(ctx, organisation, application).Execute()

Get the databases of an application



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/quantcdn/quant-admin-go"
)

func main() {
	organisation := "organisation_example" // string | The organisation ID
	application := "application_example" // string | The application ID

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationDatabaseAPI.GetApplicationDatabases(context.Background(), organisation, application).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationDatabaseAPI.GetApplicationDatabases``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `GetApplicationDatabases`: ApplicationDatabases
	fmt.Fprintf(os.Stdout, "Response from `ApplicationDatabaseAPI.GetApplicationDatabases`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organisation** | **string** | The organisation ID | 
**application** | **string** | The application ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiGetApplicationDatabasesRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



### Return type

[**ApplicationDatabases**](ApplicationDatabases.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## PromoteApplicationDatabase

> PromoteApplicationDatabaseResponse PromoteApplicationDatabase(ctx, organisation, application, instanceId).Execute()

Make a database the database of an application



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/quantcdn/quant-admin-go"
)

func main() {
	organisation := "organisation_example" // string | The organisation ID
	application := "application_example" // string | The application ID
	instanceId := "instanceId_example" // string | The database instance identifier

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationDatabaseAPI.PromoteApplicationDatabase(context.Background(), organisation, application, instanceId).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationDatabaseAPI.PromoteApplicationDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `PromoteApplicationDatabase`: PromoteApplicationDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `ApplicationDatabaseAPI.PromoteApplicationDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organisation** | **string** | The organisation ID | 
**application** | **string** | The application ID | 
**instanceId** | **string** | The database instance identifier | 

### Other Parameters

Other parameters are passed through a pointer to a apiPromoteApplicationDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------




### Return type

[**PromoteApplicationDatabaseResponse**](PromoteApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ProvisionApplicationDatabase

> ProvisionApplicationDatabaseAccepted ProvisionApplicationDatabase(ctx, organisation, application).ProvisionApplicationDatabaseRequest(provisionApplicationDatabaseRequest).Execute()

Add a database to an application



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/quantcdn/quant-admin-go"
)

func main() {
	organisation := "organisation_example" // string | The organisation ID
	application := "application_example" // string | The application ID
	provisionApplicationDatabaseRequest := *openapiclient.NewProvisionApplicationDatabaseRequest("Engine_example") // ProvisionApplicationDatabaseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationDatabaseAPI.ProvisionApplicationDatabase(context.Background(), organisation, application).ProvisionApplicationDatabaseRequest(provisionApplicationDatabaseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationDatabaseAPI.ProvisionApplicationDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ProvisionApplicationDatabase`: ProvisionApplicationDatabaseAccepted
	fmt.Fprintf(os.Stdout, "Response from `ApplicationDatabaseAPI.ProvisionApplicationDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organisation** | **string** | The organisation ID | 
**application** | **string** | The application ID | 

### Other Parameters

Other parameters are passed through a pointer to a apiProvisionApplicationDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **provisionApplicationDatabaseRequest** | [**ProvisionApplicationDatabaseRequest**](ProvisionApplicationDatabaseRequest.md) |  | 

### Return type

[**ProvisionApplicationDatabaseAccepted**](ProvisionApplicationDatabaseAccepted.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


## ResizeApplicationDatabase

> ResizeApplicationDatabaseResponse ResizeApplicationDatabase(ctx, organisation, application, instanceId).ResizeApplicationDatabaseRequest(resizeApplicationDatabaseRequest).Execute()

Resize a database of an application



### Example

```go
package main

import (
	"context"
	"fmt"
	"os"
	openapiclient "github.com/quantcdn/quant-admin-go"
)

func main() {
	organisation := "organisation_example" // string | The organisation ID
	application := "application_example" // string | The application ID
	instanceId := "instanceId_example" // string | The database instance identifier
	resizeApplicationDatabaseRequest := *openapiclient.NewResizeApplicationDatabaseRequest() // ResizeApplicationDatabaseRequest | 

	configuration := openapiclient.NewConfiguration()
	apiClient := openapiclient.NewAPIClient(configuration)
	resp, r, err := apiClient.ApplicationDatabaseAPI.ResizeApplicationDatabase(context.Background(), organisation, application, instanceId).ResizeApplicationDatabaseRequest(resizeApplicationDatabaseRequest).Execute()
	if err != nil {
		fmt.Fprintf(os.Stderr, "Error when calling `ApplicationDatabaseAPI.ResizeApplicationDatabase``: %v\n", err)
		fmt.Fprintf(os.Stderr, "Full HTTP response: %v\n", r)
	}
	// response from `ResizeApplicationDatabase`: ResizeApplicationDatabaseResponse
	fmt.Fprintf(os.Stdout, "Response from `ApplicationDatabaseAPI.ResizeApplicationDatabase`: %v\n", resp)
}
```

### Path Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
**ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
**organisation** | **string** | The organisation ID | 
**application** | **string** | The application ID | 
**instanceId** | **string** | The database instance identifier | 

### Other Parameters

Other parameters are passed through a pointer to a apiResizeApplicationDatabaseRequest struct via the builder pattern


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **resizeApplicationDatabaseRequest** | [**ResizeApplicationDatabaseRequest**](ResizeApplicationDatabaseRequest.md) |  | 

### Return type

[**ResizeApplicationDatabaseResponse**](ResizeApplicationDatabaseResponse.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints)
[[Back to Model list]](../README.md#documentation-for-models)
[[Back to README]](../README.md)


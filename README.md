
# Getting Started with Payments

## Introduction

Use a single API that orchestrates the payment flow to include FraudSight, 3DS and Token creation.

__Authentication__

Set your headers

```
Authorization: {your_credentials}    
Content-Type: application/json    
WP-Api-Version: 2024-06-01
```

Replace `{your_credentials}` with your base64-encoded Basic Auth username and password.

__DNS whitelisting__

Whitelist the following URLs:

* `https://try.access.worldpay.com/`
* `https://access.worldpay.com/`

Please ensure you use DNS whitelisting, not explicit IP whitelisting. When you make a request within Access Worldpay, you should always cache the response returned.

__API collection__

A full set of API examples based on different scenarios.

* __[Download Postman collection](./collections/index.md)__

This API also includes Payment Queries functionality to retrieve and query payment information.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package HamzaPaymentsQuerySDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/HamzaPaymentsQuerySDK/1.0.0

## Test the SDK

The generated SDK also contain one or more Tests, which are contained in the Tests project. In order to invoke these test cases, you will need `NUnit 3.0 Test Adapter Extension` for Visual Studio. Once the SDK is complied, the test cases should appear in the Test Explorer window. Here, you can click `Run All` to execute these test cases.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| BasicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |

The API client can be initialized as follows:

```csharp
using Payments.Standard;
using Payments.Standard.Authentication;

namespace ConsoleApp;

PaymentsClient client = new PaymentsClient.Builder()
    .BasicAuthCredentials(
        new BasicAuthModel.Builder(
            "BasicAuthUserName",
            "BasicAuthPassword"
        )
        .Build())
    .Environment(Payments.Standard.Environment.Production)
    .Build();
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| production | **Default** Try |
| environment2 | Live |

## Authorization

This API uses the following authentication schemes.

* [`BasicAuth (Basic Authentication)`](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/auth/basic-authentication.md)

## List of APIs

* [3 DS Actions](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/controllers/3-ds-actions.md)
* [Manage Payments](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/controllers/manage-payments.md)
* [Payment Queries](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/controllers/payment-queries.md)
* [Payment](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/controllers/payment.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/MuHamza30/payments-query-dotnet-sdk/tree/1.0.0/doc/unix-date-time-converter.md)


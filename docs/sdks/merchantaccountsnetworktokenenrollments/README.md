# MerchantAccounts.NetworkTokenEnrollments

## Overview

### Available Operations

* [create](#create) - Create network token enrollment
* [list](#list) - List network token enrollments
* [get](#get) - Get network token enrollment

## create

Enroll a merchant account with a card scheme for network tokens. A rejection or timeout from the provider is not an HTTP error: the enrollment is returned with a `failed` status and an `error_code`.

### Example Usage

<!-- UsageSnippet language="php" operationID="create_network_token_enrollment" method="post" path="/merchant-accounts/{merchant_account_id}/network-token-enrollments" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Gr4vy;

$sdk = Gr4vy\SDK::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->merchantAccounts->networkTokenEnrollments->create(
    merchantAccountId: 'merchant-12345',
    requestBody: new Gr4vy\MastercardNetworkTokenEnrollmentCreate(
        legalName: 'Example Brand Ltd',
        displayName: 'Example Brand',
        websiteUrl: 'https://www.example.com',
    )

);

if ($response->networkTokenEnrollment !== null) {
    // handle response
}
```

### Parameters

| Parameter                                                                                                            | Type                                                                                                                 | Required                                                                                                             | Description                                                                                                          | Example                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `merchantAccountId`                                                                                                  | *string*                                                                                                             | :heavy_check_mark:                                                                                                   | The ID of the merchant account.                                                                                      | merchant-12345                                                                                                       |
| `requestBody`                                                                                                        | [VisaNetworkTokenEnrollmentCreate\|MastercardNetworkTokenEnrollmentCreate](../../CreateNetworkTokenEnrollmentBody.md) | :heavy_check_mark:                                                                                                   | N/A                                                                                                                  |                                                                                                                      |

### Response

**[?CreateNetworkTokenEnrollmentResponse](../../CreateNetworkTokenEnrollmentResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| Errors\Error400            | 400                        | application/json           |
| Errors\Error401            | 401                        | application/json           |
| Errors\Error403            | 403                        | application/json           |
| Errors\Error404            | 404                        | application/json           |
| Errors\Error405            | 405                        | application/json           |
| Errors\Error409            | 409                        | application/json           |
| Errors\HTTPValidationError | 422                        | application/json           |
| Errors\Error425            | 425                        | application/json           |
| Errors\Error429            | 429                        | application/json           |
| Errors\Error500            | 500                        | application/json           |
| Errors\Error502            | 502                        | application/json           |
| Errors\Error504            | 504                        | application/json           |
| Errors\APIException        | 4XX, 5XX                   | \*/\*                      |

## list

List the network token enrollments of a merchant account, newest first.

### Example Usage

<!-- UsageSnippet language="php" operationID="list_network_token_enrollments" method="get" path="/merchant-accounts/{merchant_account_id}/network-token-enrollments" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Gr4vy;

$sdk = Gr4vy\SDK::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();

$request = new Gr4vy\ListNetworkTokenEnrollmentsRequest(
    merchantAccountId: 'merchant-12345',
);

$responses = $sdk->merchantAccounts->networkTokenEnrollments->list(
    request: $request
);


foreach ($responses as $response) {
    if ($response->statusCode === 200) {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                               | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `$request`                                                                              | [Gr4vy\ListNetworkTokenEnrollmentsRequest](../../ListNetworkTokenEnrollmentsRequest.md) | :heavy_check_mark:                                                                      | The request object to use for the request.                                              |

### Response

**[?ListNetworkTokenEnrollmentsResponse](../../ListNetworkTokenEnrollmentsResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| Errors\Error400            | 400                        | application/json           |
| Errors\Error401            | 401                        | application/json           |
| Errors\Error403            | 403                        | application/json           |
| Errors\Error404            | 404                        | application/json           |
| Errors\Error405            | 405                        | application/json           |
| Errors\Error409            | 409                        | application/json           |
| Errors\HTTPValidationError | 422                        | application/json           |
| Errors\Error425            | 425                        | application/json           |
| Errors\Error429            | 429                        | application/json           |
| Errors\Error500            | 500                        | application/json           |
| Errors\Error502            | 502                        | application/json           |
| Errors\Error504            | 504                        | application/json           |
| Errors\APIException        | 4XX, 5XX                   | \*/\*                      |

## get

Get a network token enrollment of a merchant account.

### Example Usage

<!-- UsageSnippet language="php" operationID="get_network_token_enrollment" method="get" path="/merchant-accounts/{merchant_account_id}/network-token-enrollments/{network_token_enrollment_id}" -->
```php
declare(strict_types=1);

require 'vendor/autoload.php';

use Gr4vy;

$sdk = Gr4vy\SDK::builder()
    ->setSecurity(
        '<YOUR_BEARER_TOKEN_HERE>'
    )
    ->build();



$response = $sdk->merchantAccounts->networkTokenEnrollments->get(
    merchantAccountId: 'merchant-12345',
    networkTokenEnrollmentId: 'b0a3c3f2-6a8e-4d2e-9a43-1f6f3b1c2d10'

);

if ($response->networkTokenEnrollment !== null) {
    // handle response
}
```

### Parameters

| Parameter                               | Type                                    | Required                                | Description                             | Example                                 |
| --------------------------------------- | --------------------------------------- | --------------------------------------- | --------------------------------------- | --------------------------------------- |
| `merchantAccountId`                     | *string*                                | :heavy_check_mark:                      | The ID of the merchant account.         | merchant-12345                          |
| `networkTokenEnrollmentId`              | *string*                                | :heavy_check_mark:                      | The ID of the network token enrollment. | b0a3c3f2-6a8e-4d2e-9a43-1f6f3b1c2d10    |

### Response

**[?GetNetworkTokenEnrollmentResponse](../../GetNetworkTokenEnrollmentResponse.md)**

### Errors

| Error Type                 | Status Code                | Content Type               |
| -------------------------- | -------------------------- | -------------------------- |
| Errors\Error400            | 400                        | application/json           |
| Errors\Error401            | 401                        | application/json           |
| Errors\Error403            | 403                        | application/json           |
| Errors\Error404            | 404                        | application/json           |
| Errors\Error405            | 405                        | application/json           |
| Errors\Error409            | 409                        | application/json           |
| Errors\HTTPValidationError | 422                        | application/json           |
| Errors\Error425            | 425                        | application/json           |
| Errors\Error429            | 429                        | application/json           |
| Errors\Error500            | 500                        | application/json           |
| Errors\Error502            | 502                        | application/json           |
| Errors\Error504            | 504                        | application/json           |
| Errors\APIException        | 4XX, 5XX                   | \*/\*                      |
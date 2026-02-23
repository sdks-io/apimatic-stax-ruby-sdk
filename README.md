
# Getting Started with Stax (FattMerchant) API

## Introduction

API specification auto-generated from Laravel route definitions.
Base URL: https://apiprod.fattlabs.com
All routes require JWT authentication unless otherwise noted.

## Install the Package

Install the gem from the command line:

```bash
gem install apimatic-stax-sdk -v 0.0.2
```

Or add the gem to your Gemfile and run `bundle`:

```ruby
gem 'apimatic-stax-sdk', '0.0.2'
```

For additional gem details, see the [RubyGems page for the apimatic-stax-sdk gem](https://rubygems.org/gems/apimatic-stax-sdk/versions/0.0.2).

## IRB Console Usage

You can explore the SDK interactively using IRB in two ways

### 1. Use IRB with Installed Gem

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and type the following command to start the irb console.

```bash
irb
```

Now you can load the SDK in the IRB

```ruby
require 'stax_fatt_merchant_api'
include StaxFattMerchantApi
```

### 2. Use IRB within SDK

Open your system terminal (Command Prompt, Git Bash or macOS Terminal) and navigate to the root folder of SDK.

```
cd path/to/stax_fatt_merchant_api
```

Now you can start the preconfigured irb console by running the following command

```bash
ruby bin/console
```

**_Note:_** This automatically loads the SDK from lib/

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| connection | `Faraday::Connection` | The Faraday connection object passed by the SDK user for making requests |
| adapter | `Faraday::Adapter` | The Faraday adapter object passed by the SDK user for performing http requests |
| timeout | `Float` | The value to use for connection timeout. <br> **Default: 30** |
| max_retries | `Integer` | The number of times to retry an endpoint call if it fails. <br> **Default: 0** |
| retry_interval | `Float` | Pause in seconds between retries. <br> **Default: 1** |
| backoff_factor | `Float` | The amount to multiply each successive retry's interval amount by in order to provide backoff. <br> **Default: 2** |
| retry_statuses | `Array` | A list of HTTP statuses to retry. <br> **Default: [408, 413, 429, 500, 502, 503, 504, 521, 522, 524]** |
| retry_methods | `Array` | A list of HTTP methods to retry. <br> **Default: %i[get put]** |
| http_callback | `HttpCallBack` | The Http CallBack allows defining callables for pre and post API calls. |
| proxy_settings | [`ProxySettings`](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/proxy-settings.md) | Optional proxy configuration to route HTTP requests through a proxy server. |
| logging_configuration | [`LoggingConfiguration`](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/logging-configuration.md) | The SDK logging configuration for API calls |
| bearer_auth_credentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/auth/oauth-2-bearer-token.md) | The credential object for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ruby
require 'stax_fatt_merchant_api'
include StaxFattMerchantApi

client = Client.new(
  bearer_auth_credentials: BearerAuthCredentials.new(
    access_token: 'AccessToken'
  ),
  environment: Environment::PRODUCTION,
  logging_configuration: LoggingConfiguration.new(
    log_level: Logger::INFO,
    request_logging_config: RequestLoggingConfiguration.new(
      log_body: true
    ),
    response_logging_config: ResponseLoggingConfiguration.new(
      log_headers: true
    )
  )
)
```

### Environment-Based Client Initialization

```ruby
require 'stax_fatt_merchant_api'
include StaxFattMerchantApi

# Create client from environment
client = Client.from_env
```

See the [`Environment-Based Client Initialization`](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** Production |
| ENVIRONMENT2 | Development |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Team Users](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/team-users.md)
* [Team API Keys](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/team-api-keys.md)
* [Team Options](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/team-options.md)
* [Team Registration](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/team-registration.md)
* [Team Funding Accounts](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/team-funding-accounts.md)
* [Invoice Schedule](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/invoice-schedule.md)
* [Dispute File](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/dispute-file.md)
* [Payment Method](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/payment-method.md)
* [Merchant Admin](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/merchant-admin.md)
* [User Admin](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/user-admin.md)
* [Web Payment](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/web-payment.md)
* [Self](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/self.md)
* [Team](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/team.md)
* [Webhook](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/webhook.md)
* [Transaction](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/transaction.md)
* [Invoice](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/invoice.md)
* [Customer](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/customer.md)
* [Item](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/item.md)
* [File](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/file.md)
* [Integration](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/integration.md)
* [Hello Sign](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/hello-sign.md)
* [Reporting](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/reporting.md)
* [Charge](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/charge.md)
* [Credit](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/credit.md)
* [Verify](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/verify.md)
* [Terminal](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/terminal.md)
* [Sandbox](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/sandbox.md)
* [Cache](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/controllers/cache.md)

## SDK Infrastructure

### Configuration

* [ProxySettings](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/proxy-settings.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/environment-based-client-initialization.md)
* [AbstractLogger](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/abstract-logger.md)
* [LoggingConfiguration](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/logging-configuration.md)
* [RequestLoggingConfiguration](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/request-logging-configuration.md)
* [ResponseLoggingConfiguration](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/response-logging-configuration.md)

### HTTP

* [HttpResponse](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/http-response.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/api-helper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/apimatic-stax-ruby-sdk/tree/0.0.2/doc/date-time-helper.md)


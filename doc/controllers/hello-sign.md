# Hello Sign

HelloSign e-signature integration

```ruby
hello_sign_api = client.hello_sign
```

## Class Name

`HelloSignApi`

## Methods

* [Post Hello Sign Send Email](../../doc/controllers/hello-sign.md#post-hello-sign-send-email)
* [Get Hello Sign Templates](../../doc/controllers/hello-sign.md#get-hello-sign-templates)
* [Get Hello Sign Template](../../doc/controllers/hello-sign.md#get-hello-sign-template)
* [Post Hello Sign Signature Url](../../doc/controllers/hello-sign.md#post-hello-sign-signature-url)
* [Get Hello Sign Signatures](../../doc/controllers/hello-sign.md#get-hello-sign-signatures)


# Post Hello Sign Send Email

```ruby
def post_hello_sign_send_email(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
result = hello_sign_api.post_hello_sign_send_email

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Get Hello Sign Templates

```ruby
def get_hello_sign_templates
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
result = hello_sign_api.get_hello_sign_templates

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Get Hello Sign Template

```ruby
def get_hello_sign_template(template_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `template_id` | `String` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
template_id = 'string'

result = hello_sign_api.get_hello_sign_template(template_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Post Hello Sign Signature Url

```ruby
def post_hello_sign_signature_url(template_id,
                                  body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `template_id` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
template_id = 'string'

result = hello_sign_api.post_hello_sign_signature_url(template_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Get Hello Sign Signatures

```ruby
def get_hello_sign_signatures(merchant_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_id` | `UUID \| String` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
merchant_id = '27b43713-39b9-41d7-93cf-d5919bd75de9'

result = hello_sign_api.get_hello_sign_signatures(merchant_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


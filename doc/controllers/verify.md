# Verify

Card verification

```ruby
verify_api = client.verify
```

## Class Name

`VerifyApi`

## Methods

* [Get Verifications](../../doc/controllers/verify.md#get-verifications)
* [Post Verification](../../doc/controllers/verify.md#post-verification)


# Get Verifications

```ruby
def get_verifications
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
result = verify_api.get_verifications

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


# Post Verification

```ruby
def post_verification(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostVerificationRequestBodyJson`](../../doc/models/post-verification-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
body = PostVerificationRequestBodyJson.new(
  payment_method_id: '3a64f5ce-e2f7-4809-991e-45ac6e95e0ab'
)

result = verify_api.post_verification(body: body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```


The server side is very straightforward. `/sign` takes a filename, type, and size 
then returns some JSON.

**NOTE:** if the client side uploader uploads multiple files, you'll have to sign each file separately.

### Parameters

`/sign?name=5854315625_2275398b48_o.jpg&size=1269959&type=image%2Fjpeg`

or the more idiomatic:

```javascript
GET /sign
{
  "name": "5854315625_2275398b48_o.jpg",
  "size": 1269959,
  "type": "image/jpeg"
}
```

### Response
```json
{
  "acl": "public-read",
  "awsaccesskeyid": "AKIAJ7...",
  "bucket": "sandbox",
  "Cache-Control": "max-age=630720000, public",
  "Content-Type": "image/jpeg",
  "expires": "2014-03-10T20:05:20.054Z",
  "key": "uploads/5854315625_2275398b48_o.jpg",
  "policy": "eyJleHBpcmF0aW9uIjoiMj...",
  "signature": "r4wPjMzQ3JT6t42rwn6...",
  "success_action_status": "201"
}
```

These values tell the client-side where to post to, in order to make a successful request to S3.

## Rails Setup
**NOTE**: If you are using [Pundit](https://github.com/elabs/pundit) library to handle authorization in your app, rename method `policy()` listed below to something else (e. g. `s3_policy`), because `policy()` is already defined in *Pundit* and it will cause authorization error (making `policy()` *private* doesn't help either).
```ruby
def sign
  @expires = 10.hours.from_now.utc.iso8601
  render json: {
    acl: 'public-read',
    awsaccesskeyid: ENV['AWS_ACCESS_KEY_ID'],
    bucket: 'sandbox',
    expires: @expires,
    key: "uploads/#{params[:name]}",
    policy: policy,
    signature: signature,
    success_action_status: '201',
    'Content-Type' => params[:type],
    'Cache-Control' => 'max-age=630720000, public'
  }, status: :ok
end
```

**Signature** is base64-encoded JSON that creates a digest for S3 secret tokens
based on the policy.

```ruby
def signature
  Base64.strict_encode64(
    OpenSSL::HMAC.digest(
      OpenSSL::Digest::Digest.new('sha1'),
      ENV['AWS_SECRET_ACCESS_KEY'],
      policy({ secret_access_key: ENV['AWS_SECRET_ACCESS_KEY'] })
    )
  )
end
```

**Policy** is base64-encoded JSON that is used by S3 to validate that the file 
is the same as the one attached.

```ruby
def policy(options = {})
  Base64.strict_encode64(
    {
      expiration: @expires,
      conditions: [
        { bucket: 'sandbox' },
        { acl: 'public-read' },
        { expires: @expires },
        { success_action_status: '201' },
        [ 'starts-with', '$key', '' ],
        [ 'starts-with', '$Content-Type', '' ],
        [ 'starts-with', '$Cache-Control', '' ],
        [ 'content-length-range', 0, 524288000 ]
      ]
    }.to_json
  )
end
```

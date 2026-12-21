# Crypto API Notes

A small collection of notes about cryptocurrency APIs.

## What is an API?

An API allows one application to request data from another application.

For example, a cryptocurrency API can provide:

- current prices
- historical prices
- trading volume
- market capitalization
- exchange information

## Example response

A simple API request might return data like:

```json
{
  "symbol": "BTC",
  "price": 95200
}
```

The exact fields and data types depend on the API provider. Always check the provider's documentation before relying on a response field.

## Handling API responses

When working with an API, check the HTTP status code before processing the response body.

- `2xx`: the request was successful.
- `4xx`: the request or supplied credentials may be invalid.
- `5xx`: the API server encountered an error.

Also account for rate limits. If a provider returns a rate-limit response, wait before retrying and follow any retry guidance in the response headers. Avoid sending requests in a tight loop.

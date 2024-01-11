Testing technical writing

# Sample Stripe API documentation
## Introduction
### What is Stripe;
Ecommerce payment software 
### What is this API about; 
Use this API for ecommerce finance management
## How to connect to the Stripe API
To connect to the Stripe API, use https://api.stripe.com base URL.
You also need to register for an account at stripe.com to be able to get full access.

## How to authenticate to the Stripe API
go to X do X to obtain the Stripe API key.
Stripe API supports the following types of authentication
- bearer token etc etc
Give example of how it can look like.

## Requests and responses of the Stripe API
- The requests you can use
- what you can expect as a response

## Functionality
### What you can do using the Stripe API
As a developer using the Stripe API you can use it to 
- check balances e.g. on a credit card
- create charges
- check customers etc

#### Balance
You can use the balance request to check the balance availiable on a credit card.

`GET` operation is only possible for this request. 

Endpoint for this operation: 

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200: OK`

`{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "sek",
      "source_types": {
        "card": 0
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "sek",
      "source_types": {
        "card": 0
      }
    }
  ]
}`

Response code: `400 Bad Request`

`{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: parameter1",
        "param": "parameter1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_EMihZLAVAuam3x?t=1704969178",
        "type": "invalid_request_error"
    }
}`

### Parameters:
`Parameter1` - this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example
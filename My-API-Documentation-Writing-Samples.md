This is the technical writing portfolio of Jeweldeen Phoenix.

# Sample Stripe API Documentation
## Introduction 
   -> what is Stripe; what's this API all about ?
## How to connect to the Stripe API
 To connect to the Stripe API, you need use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to be able to get full access.

## How to Authenticate to the Stripe API
To authenticate your request navigate to the 'Stripe Dashboard' you need to use https://dashboard.stripe.com/test/dashboard. Type "API keys" into the search bar to land on the API keys page.

Stripe API supports the following types of authentication: 
The secret key can be in Test mode and or live mode. Restricted keys are also an option.

This is an example of an authentication request: 

curl https://api.stripe.com/v1/charges \
  -u sk_test_51P7c5DI15eGMSdW90zr4tuIpUIZRbf6LCYwCP0UbFB6fws8og2Vk63phLRahrPuOfbYrLgXco5EoG0YmRvFqRmHa0078RerW4A:
# The colon prevents curl from asking for a password.

## Request and Responses of the Stripe API

You can use the "expand" request parameter to retrieve additional information for objects in API responses. This parameter works on all API requests and can expand responses in two ways. You can expand objects by specifying their IDs, and you can request additional fields not included in default responses. Expansion can be recursive, and there's a maximum depth of four levels. You can expand multiple objects simultaneously by listing them in the "expand" array.
 
## Functionality 
what you can do what this particular API ?

You can use this API to do things such as check balances, search charges, and search customers.

### Balance 
You can use the balance request to find out the amount available on a credit card.  

`GET `operation is possible only for this request: 
End-point for this operation -> `{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes:

Code `200: OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`





   


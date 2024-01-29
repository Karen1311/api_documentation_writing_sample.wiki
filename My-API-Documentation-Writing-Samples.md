# My Sample API - Documentation

## Introduction
<This section explains generalities of this API>

<What is the product about>

<What is My Sample API about>

<What type of API is it> **My Sample API** is organized around REST.
### General characteristics of this API:
- Has predictable resource-oriented URLs.
- Accepts form-encoded request bodies.
- Returns JSON-encoded responses.
- Uses standard HTTP response codes, authentication, and verbs.

<What is My Sample API for>

<What is the target audience>

## Connection
<This section explains how to connect to My Sample API.>

<You need to use the `BASE URL`: `https://mysample.com base URL`.>
<You also need to register for an account on www.mysample.com, to be able to get full access to **My Sample API**.>

## Authentication
<This section explains how to authenticate in My Sample API>

**My Sample API** uses API keys to authenticate requests. These keys will allow you to authenticate API requests. You can view and manage your API keys in [My Sample Dashboard](https://mysample.com/login?redirect=/account/apikeys).

### How to obtain your API keys
1. Log on to [My Sample]().
2. In the search bar, type "api keys".
3. Choose "Developers > API keys" from the list.
4. Copy the Secret API Key.

### How to save the API key 
1. In the environment you will be working with **My Sample API**, create a new variable (`secret_key`).
2. Paste the secret API key you copied before, as the current value of the variable.
3. Save your changes.

Example of the keys:
|NAME|KEY|
|:---|:--|
|Publishable API key|`pk_test_51OdaR7AZv7ix6VTeM1CEHDfDF1eVtXkGC9bMDqmgs2ujTs68oIQcJphlCHLwegt1wgPiByZoHOMA3IwGLzaXiHhS00t6zgtexO`|
|Secret API key|`sk_test_51OdaR7AZv7ix6VTeM1CEHDfDF1eVtXkGC9bMDqmgs2ujTs68oIQcJphlCHLwegt1wgPiByZoHOMA3IwGLzaXiHhS00t6zgtexO`|

### General characteristics of the API keys:
- Your API keys carry many privileges, so be sure to keep them secure. Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.
- Use your API key by assigning it to MySample.apiKey. The Java library will then automatically send this key in each request.
- All API requests must be made over HTTPS (calls made over plain HTTP will fail)
- API requests without authentication will fail.

**My Sample API** supports the following types of authorization:
- API key
- Bearer Token
- OAuth 1.0

### Complete the environment setup in Postman:
1. In the left menu, select **Collections** and choose the forked **My Sample API** collection. 
2. Once **My Sample API** is opened, in the **Authorization** tab choose for the Type **Bearer Token**.
3. Complete the Token field with `{{secret_key}}` option.
4. Click the **Save** button.

> Your Secret key is ready to be used for authenticating your app?

## Request and Responses of the Stripe API
Explain what are the request they can use, what they can expect as a response.

## Functionality
What they can do with the Stripe API.
As a developer using the Stripe API you can...
- Check balance on a credit card
- ...
- ...

### Balance
You can use the balance request to find out whats is the available amount on your credit card.

For this endpoint you can use the following operation:
`GET` `{{baseUrl}}/v1/balance`


#### Responses
Response will return standard codes.

##### Codes and messages
|Code|Response|
|----|--------|
|200|OK|
|400|OK|


##### Example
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

---

#### Parameters

|Name|Description|Type|Optional|Mandatory|Default value|Example|
|----|-----------|----|--------|---------|-------------|-------|
|`parameter1`|Use it when...|x|-|-|-|
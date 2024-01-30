# My Sample API - Documentation

## About My Sample API
<This section explains generalities of this API>

<What is the product about>

<What is My Sample API about>

<What type of API is it> **My Sample API** is organized around REST.

### General characteristics of this API
- Has predictable resource-oriented URLs.
- Accepts form-encoded request bodies.
- Returns JSON-encoded responses.
- Uses standard HTTP response codes, authentication, and verbs.

<What is My Sample API for>

<What is the target audience>

### General characteristics of the API keys
- Your API keys carry many privileges, so be sure to keep them secure. Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.
- Use your API key by assigning it to [MySample.apikey](). The Java library will then automatically send this key in each request.
- All API requests must be made over HTTPS (calls made over plain HTTP will fail).
- API requests without authentication will fail.

### Types of authorizations
**My Sample API** supports the following types of authorization:
- API key
- Bearer Token
- OAuth 1.0

## Prerequisites to connect to My Sample API
In order to use **My Sample API** you will need to:
- Have a [Postman](https://www.postman.com/) account (API framework).
- Have a [My Sample](https://mysample.com) account and use the `https://api/mysample.com` base URL.

### Preparing Postman
1. Log in to Postman.
2. Search **My Sample library**.
- In the search-box, type "mysampledev" and select it from the dropdown list. 
- Once you are in the library, select the workspace "My Sample Developers".
4. Fork **My Sample API**.
- Click the **Fork** button to add **My Sample API** into your local workspace.
- Label **My Sample API's** fork with a meaningful name.
5. Click on **Fork Collection**.


## Authentication
<This section explains how to authenticate in My Sample API>

In order to use My Sample API you will need to obtain API keys to authenticate requests.

### Obtaining your API keys from My Sample API
1. Log on to [My Sample]().
2. Search "api keys" in the search-bar.
3. Select "Developers > API keys" from the list.
4. Copy the Secret API Key.

You can always find your API keys in [My Sample Dashboard]().

### Saving the API key in Postman
1. Navigate to environments and create a new working environment to use.
2. Create a new variable (`secret_key`) in the environment you will be working.
3. Paste the secret API key you copied before from My Sample Dashboard, as the current value for the variable.
4. Save your changes.
5. Set the newly setup environment as the one to use.

Example of the keys:
|NAME|KEY|
|:---|:--|
|Publishable API key|`pk_test_51OdaR7AZv7ix6VTeM1CEHDfDF1eVtXkGC9bMDqmgs2ujTs68oIQcJphlCHLwegt1wgPiByZoHOMA3IwGLzaXiHhS00t6zgtexO`|
|Secret API key|`sk_test_51OdaR7AZv7ix6VTeM1CEHDfDF1eVtXkGC9bMDqmgs2ujTs68oIQcJphlCHLwegt1wgPiByZoHOMA3IwGLzaXiHhS00t6zgtexO`|

## Complete the environment setup in Postman
1. Navigate to "Collections" in the left menu, and select the forked **My Sample API** collection. 
2. Once **My Sample API** is opened, select the type of authorization to use: **Bearer Token**.
3. Complete the Token field with `{{secret_key}}` option.
4. Click the **Save** button.

> Your Secret key is ready to be used for authenticating your app in **My Sample API**.

## Request
Details about the request to access the functionality: parameters, syntax samples.

## Responses
Details about what will an API response look like.

## Errors
Types of errors.

## Functionality
General description of what can be done with My Sample API.
List of functionalities:
- Function1
- Function2
- Function3

### Function1
Description of this function. What is the result.

- Operation: **`GET`**
- Endpoint: `{{baseUrl}}/v1/function1`

#### Request parameters

|Name|Description|Type|Optional/Mandatory|Default value|Example|
|:---|:----------|:---|:----------------:|:-----------:|:------|
|`parameter1`|Description of the parameter.|String|Optional|`Default value`|`Example`|
|`parameter2`|Description of the parameter.|Number|Optional|`Default value`|`Example`|
|`parameter3`|Description of the parameter.|Integer|Mandatory|`Default value`|`Example`|

#### Response parameters

|Name|Description|Type|Example|
|:---|:----------|:---|:------|
|`parameter1`|Description of the parameter.|String|`Example`|
|`parameter2`|Description of the parameter.|Number|`Example`|
|`parameter3`|Description of the parameter.|Integer|`Example`|

#### Response example

```
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}
```

#### Response codes
Response will return standard codes.

|Code|Status|Description|
|:---|:-----|:----------|
|`200`|`OK`|Description...|
|`400`|`FAIL`|Description...|
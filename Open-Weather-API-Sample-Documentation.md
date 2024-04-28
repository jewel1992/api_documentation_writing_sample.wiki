Technical writing sample for an API

# Open Weather API Documentation 
## Table of Contents
1. Introduction
2. Authentication
3. Endpoints
4. Error Handling
5. Best Practices
6. Additional Resources
7. Release Notes


## Introduction
Why is this API useful ?
This API allows you to get the 5-day forecast anywhere on the globe. The forecast will update every 3 hours using geographic coordinates. The API

## How to connect to the Open Weather API
To connect to the Open Weather API, you need to use the https://home.openweathermap.org/users/sign_up link to create an account to get full access. 

## Authentication
After creating an account you will hover over your user name and select 'My API keys' to access your API. Once you have an API key, include it as a query parameter in your API requests.

Example: 
` GET api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={API key}`

## Endpoint

Current Weather 

**Endpoint**: '/forecast'

Method:`GET`
URL Params:
* Required: {lat} , {lon}, & {API key}
* Success Response: 
 code: 200 OK
  * Content: See JSON schema example below
* Error Response: 
 code: 400 Bad Request
  * Content: `"message": "Nothing to geocode"`














  




Technical writing sample for an API

# Open Weather API Documentation 
## Table of Contents
1. Introduction
2. Authentication
3. Endpoint
4. Optional Parameters
5. Error Handling
6. Best Practices
7. Additional Resources
8. Release Notes


## Introduction
Why is this API useful ?

This API allows you to get the 5-day forecast anywhere on the globe. The forecast will update every 3 hours using geographic coordinates. 

*  How to connect to the Open Weather API

   To connect to the Open Weather API, you need to use the https://home.openweathermap.org/users/sign_up link to create an account to get full access. 

## Authentication
After creating an account you will hover over your user name and select 'My API keys' to access your API. Once you have an API key, include it as a query parameter in your API requests.

Example: 
` GET api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={API key}`

## Endpoint

Current Weather 

**Endpoint**: '/forecast'

![get ](https://github.com/jewel1992/api_documentation_writing_sample/assets/37346657/90dc71db-a104-4ef4-b46d-177849965064)


Required URL Parameters: {lat}, {lon}, & {appid}.

**lat**
 Shows latitude.

**lon**
Shows longitude.

**appid**
API key. 

* Success Response: 
 code: 200 OK
  * Content: See JSON schema example below
* Error Response: 
 code: 400 Bad Request
  * Content: `"message": "Nothing to geocode"`

**Example Request:**
`api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={API key}`

**Example Response:**

![weather](https://github.com/jewel1992/api_documentation_writing_sample/assets/37346657/ec96b9be-5f99-4b97-a2f2-cc2ac827d287)

## Optional Parameters

**units**

Units of measurement. standard, metric and imperial units are available. If you do not use the units parameter, standard units will be applied by default.
* Example Request:
`https://api.openweathermap.org/data/2.5/forecast?lat=57&lon=-2.15&appid={API key}&units=metric`


**mode**

Response format. JSON format is used by default. To get data in XML format use mode=xml.
* Example Request:
`api.openweathermap.org/data/2.5/weather?q=London&mode=xml`

**cnt**

A number of timestamps, which will be returned in the API response. 
* Example Request: 
`https://api.openweathermap.org/data/2.5/forecast?lat=57&lon=-2.15&cnt=3&appid={API key}`

**lang**

You can use the lang parameter to get the output in your language.
Translation is applied to the city name and description fields.

* Example Request: 
`http://api.openweathermap.org/data/2.5/forecast?id=524901&lang={lang}`

## Error Handling

Open Weather API uses standard status codes to indicate the success or failure of a request. If an error occurs, the API will return an appropriate status code along with a JSON-formatted error message.

## Best Practices

*  Limit API calls to once every 10 minutes per location to ensure optimal performance.
*  Utilize the designated endpoint (api.openweathermap.org) for free API calls and refrain from using the server's IP address. For utilize the designated endpoint (api.openweathermap.org) for free API calls and refrain from using the server's IP address.

## Additional Resources

[FAQS](https://openweathermap.org/faq): Frequently asked questions about OpenWeather API.

[API Collections](https://openweathermap.org/api#pro) : Additional API Collections for developers.

## Release Notes

Version 1.0 - January 2022

* Initial release of OpenWeather API.
* Retrieves 5 day forecast for any location on the globe
* JSON and XML formats
























# Semesta Ban - API Documentation for Merchant

**Revision History**

| Updated At | Version | By | Description | 
| --- |--- | --- | --- |
| 2022-08-27 | 0.1.0 | davidbernadi13@gmail.com | Initial documentation |

**Notes**

- Implementation may have a prefix before each endpoint described here (such as `/v1`).
- Here's all the endpoint that did not need authorization (selain yang ada disini butuh authorization header) : {{api_url}}v1/verify
- Here's all end point non master data & products related that need anonymous token : {{api_url}}v1/merchant/login
- All error or negative scenario from hit the api will have same format response such as : 

```json
{
    "status": "error",
    "request_id": "zelda.id.domainesia.com/jRRIvTeHi6-000004",
    "code": "error_code", 
    "error": "example error msg" // you can use this error message to inform the end user
}
```


**Audience**

This document is intended as a guideline for Semesta Ban developers.

### Table Of Contents:

- [Semesta Ban - Draft API](#one-notification---draft-api)
		- [Table Of Contents:](#table-of-contents)
	- [A. Authentication](#a-authentication)
		- [1. Authorization](#1-authorization)
	- [B. Merchant Related](#b-merchant-related)
		- [1. Login](#1-login)
		- [2. Merchant Profile](#2-merchant-profile)




## A. Authentication

For Web Client related API (Part B, C, D & E), authentication is based on shared domain's cookie. When the cookies are
valid, request to API will be processed. When the cookies are invalid, system will respond with `401 Unauthorized`. It
is expected that the Web Client will be responsible for redirecting the page to login page.

Upon creating an Application Client, client-id and client-secret will be given. These credentials will be used for
triggering an event from client.

### 1. Authorization

System uses token authentication (Bearer in HTTP Header get data from login).
`Authorization: Bearer {{token}}`

- If token valid / authenticated, system will authorize the requests based on user's scope
- If the requests is out of user's scope, system will respond with `403 Forbidden`
- If the token expired please hit endpoint /auth/refresh with `Authorization: Bearer {{refresh_token}}` in HTTP Header (if still got response expired please redirect user to login page) and if success renew your token and refresh from the response
- Some endpoint such as master data related, products related, login and register need anonymous token

`refresh token endpoint GET {{api_url}}v1/auth/refresh. response :`
```json
{
    "status": "ok",
    "request_id": "ONMac-36269/pEwew7CgP6-000001",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIzM2NkZThkOS1lNGM4LTQyOTUtOWZjZi1jY2M1ZDgwMjYyNGEiLCJjdXN0X25hbWUiOiJEYXZpZCBCZXJuYWRpIGFhIiwiZXhwaXJlZCI6IjIwMjItMDYtMDVUMTE6MDc6MDQuMzE3OTQ4KzA3OjAwIn0.1FE56zLdsvRyibLycX1O_tzRVOC-T27iKFvfdj8aRZU",
        "expired_at": "2022-06-05T11:07:04.317948+07:00",
        "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIzM2NkZThkOS1lNGM4LTQyOTUtOWZjZi1jY2M1ZDgwMjYyNGEiLCJjdXN0X25hbWUiOiJEYXZpZCBCZXJuYWRpIGFhIiwiZXhwaXJlZCI6IjIwMjItMDctMDVUMTE6MDc6MDQuMzE3OTY4KzA3OjAwIn0.rTVNZUalgA3V3T4PiJPZq-xMyNcSWa_f_7sd5SU411E",
        "refresh_token_expired": "2022-07-05T11:07:04.317968+07:00",
        "anonymous_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIxNDU2MWViNy03YTdjLTQ4M2MtODgyYi1iNzQ4YzFkYjY2ZjgiLCJjdXN0X25hbWUiOiIiLCJleHBpcmVkIjoiMjAyMi0wNi0wNVQxMTowNzowNC4zMTc5NDgrMDc6MDAifQ.pygQX--Us_wFKx3t8jO7q-jRmBuHzRaKwzZ5uQeJYUo",
        "anonymous_token_expired": "2022-07-04T11:07:04.317975+07:00"
    }
}
```

`get anonymous token endpoint GET {{api_url}}v1/auth/anonymous. response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000002",
    "data": {
        "anonymous_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI0NTNkYjlmZC02NWI5LTRjNDMtOTAyOS0zYzhkMGYyYmU2ZDYiLCJjdXN0X25hbWUiOiIiLCJleHBpcmVkIjoiMjAyMi0wNy0wNFQyMTowMToxMi4wMzQ0NDc4MDIrMDc6MDAifQ.kdDEzEAJ0tF1zoHjltKkTwD4-4zuFfcE-nEGst9g86g",
        "expired_at": "2022-07-04T21:01:12.034447802+07:00"
    }
}
```

## B. Merchant Related

### 1. Login

`POST {{url_api}}v1/merchant/auth/login payload :`
```json
{
    "username": "merchant1",
    "password": "merchant1"
}
```
`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/jRRIvTeHi6-000001",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIzM2NkZThkOS1lNGM4LTQyOTUtOWZjZi1jY2M1ZDgwMjYyNGEiLCJjdXN0X25hbWUiOiJEYXZpZCBCZXJuYWRpIiwiZXhwaXJlZCI6IjIwMjItMDUtMzBUMTI6MDY6MzcuMTg1ODk5NDEzKzA3OjAwIn0.eTXYgq4GIw-IIxY9ydPBa0R3kKxORAFEzFf3PCCYwKs",
        "expired_at": "2022-05-30T12:06:37.185899413+07:00",
        "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIzM2NkZThkOS1lNGM4LTQyOTUtOWZjZi1jY2M1ZDgwMjYyNGEiLCJjdXN0X25hbWUiOiJEYXZpZCBCZXJuYWRpIiwiZXhwaXJlZCI6IjIwMjItMDYtMDZUMDk6MDY6MzcuMTg2MTE5NDc0KzA3OjAwIn0.Wlb0RrUQO3aaHTCGw0DetynCmaRY622fB19_4SYMUOI",
        "refresh_token_expired": "2022-06-06T09:06:37.186119474+07:00"
    }
}
```
`failed response example :`
```json
{
    "status": "error",
    "request_id": "zelda.id.domainesia.com/jRRIvTeHi6-000006",
    "code": "ERR_INVALID_USER",
    "error": "username atau password yang anda masukan salah"
}
```

### 2. Merchant Profile

`GET {{url_api}}v1/merchant/me`

`success response :`
```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/9mwyKys8Dw-000001",
    "data": {
        "username": "merchant1",
        "outlet_id": 1,
        "outlet_name": "Semesta Ban",
        "outlet_avatar": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/merchant/default.png",
        "outlet_email": "bernadi73@gmail.com",
        "outlet_cs_number": "081217950269",
        "outlet_address": "Jl Raya Kuningan Losari KM 39,5, Desa, Bojongnegara 45188",
        "outlet_city": "Cirebon",
        "outlet_gmap_url": "https://goo.gl/maps/e2HJnDKKfzuCeMqZ9"
    }
}
```

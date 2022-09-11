
# Semesta Ban - API Documentation

**Revision History**

| Updated At | Version | By | Description | 
| --- |--- | --- | --- |
| 2022-05-30 | 0.1.0 | davidbernadi13@gmail.com | Initial draft |
| 2022-06-03 | 0.1.1 | davidbernadi13@gmail.com | Add Anonymous Token |
| 2022-06-19 | 0.2.0 | davidbernadi13@gmail.com | Add Carts Endpoint, add response cust_id for ditampilin di halaman profile |
| 2022-07-13 | 0.3.0 | davidbernadi13@gmail.com | Add Basic Transaction Endpoints |
| 2022-08-28 | 0.4.0 | davidbernadi13@gmail.com | Add Review / rating Endpoint, and many more |

**Notes**

- Implementation may have a prefix before each endpoint described here (such as `/v1`).
- Here's all the endpoint that did not need authorization (selain yang ada disini butuh authorization header) : {{api_url}}v1/verify
- Here's all end point non master data & products related that need anonymous token : {{api_url}}v1/login, {{api_url}}v1/register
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
	- [B. Customer Related](#b-customer-related)
		- [1. Login](#1-login)
		- [2. Register](#2-register)
		- [3. Get User Data](#3-get-user-data)
		- [4. Change Password](#4-resend-email-verification)
		- [5. Resend Email Verification](#5-resend-email-verification)
		- [6. Request Pin Change Email](#6-request-pin-change-email)
		- [7. Change Email](#7-change-email)
		- [8. Verify Email](#8-verify-email)
		- [9. Update Name](#9-update-name)
		- [10. Update Gender](#10-update-gender)
		- [11. Update Phone](#11-update-phone)
		- [12. Update Birthdate](#12-update-birthdate)
		- [13. Upload Profile Image](#13-upload-profile-image)
		- [14. Signin Signup Google](#14-signin-signup-google)
	- [C. Master Data Related](#c-master-data-related)
		- [1. Merk Ban](#1-merk-ban)
		- [2. Gender](#2-gender)
		- [3. Outlet](#3-outlet)
		- [4. Sort By](#4-sort-by)
		- [5. Tire Size](#5-tire-size)
		- [6. Motor Brand](#6-motor-brand)
		- [7. Motor List By Brand](#7-motor-list-by-brand)
		- [8. Payment Method](#8-payment-method)
		- [9. Toprank Motor](#9-toprank-motor)
		- [10. Asset Image](#10-asset-image)
		- [11. Tire Type](#11-tire-type)
	- [D. Products Related](#d-product-related)
		- [1. Get List Product](#1-get-list-product)
		- [2. Get Product Detail](#2-get-product-detail)
		- [3. Wishlist Add](#3-wishlist-add)
		- [4. Wishlist Remove](#4-wishlist-remove)
		- [5. Wishlist Me](#5-wishlist-me)
		- [6. Cart Add](#6-cart-add)
		- [7. Cart Remove](#7-cart-remove)
		- [8. Cart Update](#8-cart-update)
		- [9. Cart Select Deselect All](#9-cart-select-deselect-all)
		- [10. Cart Me](#10-cart-me)
	- [E. Transactions Related](#e-transactions-related)
		- [1. Submit Transaction](#1-submit-transaction)
		- [2. Inquiry Schedule](#2-inquiry-schedule)
		- [3. History Transaction](#3-history-transaction)
		- [4. Payment Instruction](#4-payment-instruction)
		- [5. Detail Transaction](#5-detail-transaction)
		- [6. Count Transactiion](#6-count-transaction)
	- [F. Ratings Related](#f-ratings-related)
		- [1. Submit Outlet Rating](#1-submit-outlet-rating)
		- [2. History Outlet Rating](#2-history-outlet-rating)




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

## B. Customer Related

### 1. Login

`POST {{url_api}}v1/login payload :`
```json
{
    "email": "davidbernadi13@gmail.com",
    "password": "tester123"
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
    "error": "email atau password yang anda masukan salah"
}
```

### 2. Register

`POST {{url_api}}v1/register payload:`

```json
{
    "name": "David Bernadi",
    "email": "davidbernadi13@gmail.com",
    "password": "tester123"
}
```

`success response:`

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

### 3. Get User Data

`GET {{url_api}}v1/users/me success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/St4meRADpz-000004",
    "data": {
        "name": "David Bernadi",
        "email": "davidbernadi13@gmail.com",
        "email_verified": true,
        "phone": "081217950269",
        "phone_verified": true,
        "gender": "",
        "avatar": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/usr/profile.png",
        "birthdate": "1996-12-13",
        "cust_id": "CUST-0003"
    }
}
```

### 4. Change Password

`POST {{url_api}}v1/users/change-password payload : `

```json
{
    "new_password": "tester123",
    "old_password": "tester456"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/m7UOANpSSo-000008",
    "data": "success"
}
```

### 5. Resend Email Verification

`POST {{url_api}}v1/users/resend-email payload : `

```json
{
    "email": "davidbernadi13@gmail.com"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/m7UOANpSSo-000008",
    "data": "success"
}
```

### 6. Request Pin Change Email

`POST {{url_api}}v1/users/request-pin-email payload : `

```json
{
    "email": "davidbernadi13@gmail.com"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/m7UOANpSSo-000010",
    "data": "success"
}
```

### 7. Change Email

`POST {{url_api}}v1/users/change-email payload : `

```json
{
    "old_email": "davidbernadi13@gmail.com",
    "new_email": "mynewemail@gmail.com",
    "code": "700111"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/m7UOANpSSo-000010",
    "data": "success"
}
```

### 8. Verify Email

`GET {{url_api}}v1/verify?params`
`List params:`

```text
- val      value of token for verification email ex : val=dummy_token_value
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/m7UOANpSSo-000010",
    "data": "success"
}
```

### 9. Update Name

`POST {{url_api}}v1/users/update-name payload : `

```json
{
    "name": "David Bernadi"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 10. Update Gender

`POST {{url_api}}v1/users/update-gender (NOTES USE VALUE GENDER FROM MASTER DATA GENDER) payload : `

```json
{
    "gender": "Perempuan"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 11. Update Phone

`POST {{url_api}}v1/users/update-phone payload : `

```json
{
    "phone": "081217950200"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 12. Update Birthdate

`POST {{url_api}}v1/users/update-birthdate payload : `

```json
{
    "birthdate": "1996-12-03" // (format yyyy-mm-dd exampole :  "1996-02-21"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 13. Upload Profile Image

`POST {{url_api}}v1/users/upload-profile-img payload : `

```things to note
- maximum file upload 1mb (if exeeded will get error)
- use login token
```

```form-data
key : profile_img
value : "example.png"
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 14. Signin Signup Google

use this endpoint either for handling signin and signup app via google gmail

`POST {{url_api}}v1/signin-google payload :`
```json
{
    "display_name": "Andre kuy",
    "email": "andre-lae@gmail.com",
    "id": "103934332868715156352",
    "photo_url": "https://lh3.googleusercontent.com/a/AItbvmnqwY2o8XBOL5h6-n11OdZCaLQJWY7tbH3vL3VY=s96-c",
    "server_auth_code": "4/0AdQt8qjSeWi3V9KFLJwnssJBhOFVGbBIhpnVRVUla0OYwMTnjhOaHMbW8_H69dl_7-Yuag"
}
```
`success response :`
```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/5JZ8G82fQv-000001",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiJhMGY3ZmQyZi0wMzAyLTQzNDMtOGIyMy00MWQ0ZWUxZjM5MmQiLCJjdXN0X25hbWUiOiJBbmRyZSBrdXkiLCJleHBpcmVkIjoiMjAyMi0wOC0xNFQxMToxMDowMy43MzIxNTMrMDc6MDAifQ.TFC-FAJYAFEs04CkPlC2k8me-_s36priW4AJvdfdMhc",
        "expired_at": "2022-08-14T11:10:03.732153+07:00",
        "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiJhMGY3ZmQyZi0wMzAyLTQzNDMtOGIyMy00MWQ0ZWUxZjM5MmQiLCJjdXN0X25hbWUiOiJBbmRyZSBrdXkiLCJleHBpcmVkIjoiMjAyMi0wOS0xMlQxMToxMDowMy43MzIzNjUrMDc6MDAifQ.WJ93dZNprXioDnjIoP-dDshhaG7ZSHG040-ukVn85Mg",
        "refresh_token_expired": "2022-09-12T11:10:03.732365+07:00"
    }
}
```


## C. Master Data Related
`(Notes : use anonymous token all for master data related endpoint)`

### 1. Merk Ban

`GET {{url_api}}v1/master-data/tire-brand success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/EfIOZn7qZD-000002",
    "data": [
        {
            "id_merk": "AHM",
            "merk": "AHM",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/merkban/ahm.png"
        },
        {
            "id_merk": "FDR",
            "merk": "FDR",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/merkban/fdr.png"
        }
    ]
}
```

### 2. Gender

`GET {{url_api}}v1/master-data/gender success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/EfIOZn7qZD-000003",
    "data": [
        {
            "value": "Laki-laki"
        },
        {
            "value": "Perempuan"
        },
        {
            "value": "Yang Lain"
        }
    ]
}
```

### 3. Outlet

`GET {{url_api}}v1/master-data/outlet success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/EfIOZn7qZD-000005",
    "data": [
        {
            "id": 1,
            "name": "Semesta Ban",
            "address": "Jl Raya Kuningan Losari KM 39,5, Desa, Bojongnegara, Kabupaten Cirebon, Jawa Barat 45188",
            "latitude": -6.890816,
            "longitude": 108.752846,
            "gmap_url": "https://goo.gl/maps/gEqkgKohXGhU8jXv8"
        }
    ]
}
```

### 4. Sort By

`GET {{url_api}}v1/master-data/sort-by success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/SDChlqmQwY-000076",
    "data": [
        {
            "value": "latest",
            "label": "Terbaru"
        },
        {
            "value": "max_price",
            "label": "Harga Tertinggi"
        },
        {
            "value": "min_price",
            "label": "Harga Terendah"
        }
    ]
}
```

### 5. Tire Size

`GET {{url_api}}v1/master-data/tire-size success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/SDChlqmQwY-000077",
    "data": [
        {
            "ring_ban": "RING 10",
            "list_ukuran": [
                {
                    "ukuran": "300-10"
                },
                {
                    "ukuran": "350-10"
                }
            ]
        },
        {
            "ring_ban": "RING 12",
            "list_ukuran": [
                {
                    "ukuran": "110/90-12"
                },
                {
                    "ukuran": "100/90-12"
                }
            ]
        }
    ]
}
```

### 6. Motor Brand

`GET {{url_api}}v1/master-data/motor-brand success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/tcjJG8Fggu-000016",
    "data": [
        {
            "id": 1,
            "nama": "Bajaj",
            "icon": "https://api.sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/merkban/bajaj.png"
        },
        {
            "id": 2,
            "nama": "Honda",
            "icon": "https://api.sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/merkban/honda.png"
        },
        {
            "id": 3,
            "nama": "Kawasaki",
            "icon": "https://api.sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/merkban/kawasaki.png"
        }
    ]
}
```

### 7. Motor List By Brand

`GET {{url_api}}v1/master-data/motor-list-by-brand?id_brand_motor=? success response : `
`note:`
```
id_brand_motor  fill this value with id brand motor from master data motor brand
```

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/tcjJG8Fggu-000261",
    "data": [
        {
            "kategori": "Motor Bebek",
            "list_motor": [
                {
                    "id": 3,
                    "nama": "Honda Blade",
                    "icon": "default.png"
                },
                {
                    "id": 4,
                    "nama": "Honda CS 1",
                    "icon": "default.png"
                },
                {
                    "id": 5,
                    "nama": "Honda Revo",
                    "icon": "default.png"
                },
                {
                    "id": 6,
                    "nama": "Honda Revo FIT",
                    "icon": "default.png"
                },
                {
                    "id": 7,
                    "nama": "Honda Revo X",
                    "icon": "default.png"
                },
                {
                    "id": 8,
                    "nama": "Honda Sonic 150",
                    "icon": "default.png"
                },
                {
                    "id": 9,
                    "nama": "Honda Supra GTR150",
                    "icon": "default.png"
                },
                {
                    "id": 10,
                    "nama": "Honda Supra X 125",
                    "icon": "default.png"
                },
                {
                    "id": 11,
                    "nama": "Honda Supra X 125 Helm-In",
                    "icon": "default.png"
                }
            ]
        },
        {
            "kategori": "Motor Matic",
            "list_motor": [
                {
                    "id": 36,
                    "nama": "Honda All New Scoopy",
                    "icon": "default.png"
                },
                {
                    "id": 37,
                    "nama": "Honda Beat Pop",
                    "icon": "default.png"
                },
                {
                    "id": 38,
                    "nama": "Honda Beat Sporty",
                    "icon": "default.png"
                },
                {
                    "id": 39,
                    "nama": "Honda Beat Street",
                    "icon": "default.png"
                },
                {
                    "id": 40,
                    "nama": "Honda Spacy",
                    "icon": "default.png"
                },
                {
                    "id": 41,
                    "nama": "Honda Vario 110",
                    "icon": "default.png"
                },
                {
                    "id": 42,
                    "nama": "Honda Vario 125",
                    "icon": "default.png"
                }
            ]
        }
    ]
}
```

### 8. Payment Method

`GET {{url_api}}v1/master-data/payment-method success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/sD64qP3ama-000003",
    "data": [
        {
            "category": "Bayar Langsung",
            "list_payment_method": [
                {
                    "id": "COD",
                    "description": "Bayar Langsung di Outlet kami",
                    "is_default": true,
                    "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/cod.png"
                }
            ]
        },
        {
            "category": "Transfer Bank",
            "list_payment_method": [
                {
                    "id": "TF_BNI",
                    "description": "Transfer Bank BNI",
                    "is_default": false,
                    "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/bni.png"
                },
                {
                    "id": "TF_BCA",
                    "description": "Transfer Bank BCA",
                    "is_default": false,
                    "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/bca.png"
                }
            ]
        }
    ]
}
```

### 9. Toprank Motor

`GET {{url_api}}v1/master-data/toprank-motor success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/iuPAcOQvVR-000001",
    "data": [
        {
            "id": 38,
            "nama": "Honda Beat Sporty",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/honda-beat.png"
        },
        {
            "id": 42,
            "nama": "Honda Vario 125",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/honda-vario-125.png"
        },
        {
            "id": 68,
            "nama": "Honda Vario 150",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/honda-vario-150.png"
        },
        {
            "id": 41,
            "nama": "Honda Vario 110",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/honda-vario-125.png"
        },
        {
            "id": 63,
            "nama": "Yamaha Soul GT",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/yamaha-soul-gt.png"
        }
    ]
}
```

### 10. Asset Image

`GET {{url_api}}v1/master-data/asset-img success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/8ZGtwM9Fsu-000001",
    "data": {
        "promo_banner": {
            "alt": "Promo Banner",
            "img_url": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/banner-promo-agustus-2022.png"
        }
    }
}
```


### 11. Tire Type

`GET {{url_api}}v1/master-data/tire-type success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/GxeYUcFcaz-000003",
    "data": [
        {
            "value": "TUBE TYPE"
        },
        {
            "value": "TUBE LESS"
        }
    ]
}
```

## D. Products Related
`(Notes : use anonymous token for products related data related endpoint)`

### 1. Get List Product

`POST {{url_api}}v1/products?params`

`request payload:`
```json
{
    "name": "", //example "IRC"
    "ukuran": [], //can multiple use array string separator ex : ["100/70-17","100/90-14"] get this data from master data tire size
    "merkban": [], //can multiple use array string separator ex : ["AHM","IRC"] (notes get this value from master data merk ban)
    "merkmotor": [1,4], ///can multiple use array int even single value keep use array get this value from master data motor brand
    "idmotor": 67, //value of id motor (example : idmotor=67) get this id from list_motor from master data motor list by brand
    "minprice": 0,
    "maxprice": 0,
    "orderby": "lastest", //value of sorting product (example : orderby=latest) get this value from master data sort by
    "limit": 10, //for pagination if needed (default 1)
    "page": 1 //  value of total data want to show per page (default 10)
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/EfIOZn7qZD-000015",
    "data": {
        "info": {
            "cur_page": 1,
            "max_page": 1,
            "limit": 10,
            "total_record": 2
        },
        "data": [
            {
                "id": 5,
                "nama_barang": "IRC TL 4 100/90-14",
                "disc": 0,
                "ukuran": "100/90-14",
                "harga_jual_final": 84000,
                "is_wishlist": false,
                "jenis_ban": "TUBE LESS",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png"
            },
            {
                "id": 1,
                "nama_barang": "IRC TL 2 100/70-17",
                "disc": 0,
                "ukuran": "100/70 - 17",
                "harga_jual_final": 84000,
                "is_wishlist": false,
                "jenis_ban": "TUBE TYPE",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png"
            }
        ]
    }
}
```

### 2. Get Product Detail

`GET {{url_api}}v1/products/detail?params`
`List params:`

```text
- id      value of the name id the product (must be integer and bigger than 0 if dont want get any error value get from api get list product)
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/J9ynwqnlur-000002",
    "data": {
        "id": 1,
        "nama_barang": "IRC TL 2 100/70-17",
        "disc": 0,
        "ukuran": "100/70 - 17",
        "harga_jual_final": 84000,
        "is_wishlist": false,
        "jenis_ban": "TUBE TYPE",
        "posisi": "BELAKANG",
        "jenis_motor": "Bebek",
        "total_terjual": 0,
        "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
        "image_list": [
            {
                "url": "product1.png",
                "is_display": "1"
            },
            {
                "url": "product2.png",
                "is_display": "0"
            }
        ],
        "product_review": [
            {
                "url": "Forger",
                "avatar": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/usr/profile.png",
                "is_display": "2022-05-30",
                "rating": 5,
                "comment": "Barangnya oke banget"
            },
            {
                "url": "Komang",
                "avatar": "",
                "is_display": "2022-05-27",
                "rating": 4,
                "comment": "Enak banget buat sunmorian sambil bawa laptop di tas"
            },
            {
                "url": "Mr J",
                "avatar": "",
                "is_display": "2022-05-30",
                "rating": 5,
                "comment": "these all only dummy comment"
            }
        ],
        "kompatibilitas": [
            {
                "url": "Honda Vario 125x",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/vario125x.png"
            },
            {
                "url": "Yamaha Nmax ABS",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/nmaxabs.png"
            },
            {
                "url": "Honda Beat 125",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/hondabeat125.png"
            }
        ]
    }
}
```

### 3. Wishlist Add

`POST {{url_api}}v1/products/wishlist/add payload : `

```json
{
    "id": 3 // product id integer get from list product response
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 4. Wishlist Remove

`POST {{url_api}}v1/products/wishlist/remove payload : `

```json
{
    "id": 3 // product id integer get from list product response
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 5. Wishlist Me

`GET {{url_api}}v1/products/wishlist/me?params?`
`List params:`

```text
- page      for pagination if needed (default 1, example page=1)
- limit     value of total data want to show per page (default 10, example limit=10)
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-36269/EfIOZn7qZD-000015",
    "data": {
        "info": {
            "cur_page": 1,
            "max_page": 1,
            "limit": 10,
            "total_record": 2
        },
        "data": [
            {
                "id": 5,
                "nama_barang": "IRC TL 4 100/90-14",
                "disc": 0,
                "ukuran": "100/90-14",
                "harga_jual_final": 84000,
                "is_wishlist": false,
                "jenis_ban": "TUBE LESS",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png"
            },
            {
                "id": 1,
                "nama_barang": "IRC TL 2 100/70-17",
                "disc": 0,
                "ukuran": "100/70 - 17",
                "harga_jual_final": 84000,
                "is_wishlist": false,
                "jenis_ban": "TUBE TYPE",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png"
            }
        ]
    }
}
```

### 6. Cart Add

`POST {{url_api}}v1/products/cart/add payload : `

```json
{
    "id": 3 // product id integer get from list product response
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 7. Cart Remove

`POST {{url_api}}v1/products/cart/remove payload : `

```json
{
    "cart_item_id": 5 // get from cart_item_id from response {{url_api}}v1/products/cart/me
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 8. Cart Update

`POST {{url_api}}v1/products/cart/update payload : `

```json
{
    "cart_item_id": 3, // get from cart_item_id from response {{url_api}}v1/products/cart/me
    "qty": 5, //must more than 0 if u want update to 0 use cart remove instead
    "is_selected": false // for select or deselect item in cart
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 9. Cart Select Deselect All

`POST {{url_api}}v1/products/cart/select-deselect-all payload : `

```json
{
    "cart_id": 2, // get from cart_item_id from response {{url_api}}v1/products/cart/me
    "is_select_all": true // true for select all item on your cart, false for deselect all item
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cS9h9n7puH-000003",
    "data": "success"
}
```

### 10. Cart Me

`GET {{url_api}}v1/products/cart/me?params?`
`List params:`

```text
- page      for pagination if needed (default 1, example page=1)
- limit     value of total data want to show per page (default 10, example limit=10)
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/554B8BJZvo-000016",
    "data": {
        "info": {
            "cur_page": 1,
            "max_page": 1,
            "limit": 10,
            "total_record": 2
        },
        "cart_id": 2,
        "data": [
            {
                "cart_item_id": 3,
                "cart_item_qty": 5,
                "cart_item_is_selected": true,
                "id": 7,
                "nama_barang": "AHM TL 3 100/90-18",
                "disc": 0,
                "ukuran": "100/90-18",
                "harga_jual_final": 84000,
                "jenis_ban": "TUBE LESS",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png"
            },
            {
                "cart_item_id": 2,
                "cart_item_qty": 1,
                "cart_item_is_selected": true,
                "id": 2,
                "nama_barang": "FDR GENZI TL 100/80-14",
                "disc": 0,
                "ukuran": "100/80-14",
                "harga_jual_final": 84000,
                "jenis_ban": "TUBE LESS",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product2.png"
            }
        ]
    }
}
```

## E. Transactions Related
`(Notes : use login token for transactions related data related endpoint)`

### 1. Submit Transaction

`POST {{url_api}}v1/transactions/submit payload : `

```json
{
    "schedule_date": "2022-07-13", //format yyyy-mm-dd
    "schedule_time": "13:00", //get schedule time
    "id_outlet": 1, //get from master data outlet
    "tran_type": "Booking Outlet", //enum types ["Booking Outlet", "Kirim Barang"] for now isi default aja Booking Outlet
    "payment_method": "COD", // get from master data payment method 
    "notes": "nanti datengnya agak telat", //optional 
    "list_product": [
        {
            "product_id": 1,
            "qty": 2,
            "price": 90000000
        },
        {
            "product_id": 2,
            "qty": 10,
            "price": 84000
        }
    ]
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/NI9xHzsz9U-000001",
    "data": {
        "status": "success",
        "invoice_id": "INV-20220830-0045"
    }
}
```

### 2. Inquiry Schedule

`GET {{url_api}}v1/transactions/inquiry/schedule success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-32204/Sbzc8HiKcs-000001",
    "data": [
        {
            "schedule_date": "2022-07-13",
            "list_schedule": [
                {
                    "schedule_time": "08:00",
                    "order_count": 0, //jaga2 barangkali kedepannya butuh 
                    "is_available": true
                },
                {
                    "schedule_time": "09:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "10:00",
                    "order_count": 3,
                    "is_available": false
                },
                {
                    "schedule_time": "11:00",
                    "order_count": 2,
                    "is_available": true
                },
                {
                    "schedule_time": "12:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "13:00",
                    "order_count": 1,
                    "is_available": true
                },
                {
                    "schedule_time": "14:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "15:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "16:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "17:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "18:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "19:00",
                    "order_count": 0,
                    "is_available": true
                }
            ]
        },
        {
            "schedule_date": "2022-07-14",
            "list_schedule": [
                {
                    "schedule_time": "08:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "09:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "10:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "11:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "12:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "13:00",
                    "order_count": 1,
                    "is_available": true
                },
                {
                    "schedule_time": "14:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "15:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "16:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "17:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "18:00",
                    "order_count": 0,
                    "is_available": true
                },
                {
                    "schedule_time": "19:00",
                    "order_count": 0,
                    "is_available": true
                }
            ]
        }
    ]
}
```

### 3. History Transaction

`POST {{url_api}}v1/transactions/history : `

```json
{
    "limit": 10, //for pagination if needed (default 1)
    "page": 1 //  value of total data want to show per page (default 10)
    "trans_status": [] //array of string value can multiple value get from enum (recommended store in contants) example : ["Menunggu Pembayaran", "Diproses"]
    //here the enum list of trans_status : ["Menunggu Pembayaran", "Menunggu Dipasang", "Diproses", "Berhasil", "Selesai", "Pesanan Dibatalkan"]
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "ONMac-32204/Slyo7NwtbZ-000002",
    "data": {
        "info": {
            "cur_page": 1,
            "max_page": 4,
            "limit": 2,
            "total_record": 7
        },
        "data": [
            {
                "invoice_id": "INV-20220728-0005",
                "status": "Menunggu Pembayaran",
                "total_amount": 180840000,
                "total_amount_formatted": "Rp180.840.000",
                "payment_method_desc": "Bayar Langsung di Outlet kami",
                "payment_method_icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/cod.png",
                "payment_due": "29 July 2022 11:53", //tanggal jatuh tempo
                "outlet_id": 1,
                "outlet_name": "Semesta Ban",
                "outlet_cs_number": "081217950269",
                "created_at": "28 July 2022",
                "list_product": [
                    {
                        "id": 1,
                        "nama_barang": "IRC TL 2 100/70-17",
                        "ukuran": "100/70-17",
                        "qty": 2,
                        "harga_satuan": 90000000,
                        "harga_satuan_formatted": "Rp90.000.000",
                        "harga_total": 180000000,
                        "harga_total_formatted": "Rp180.000.000",
                        "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
                        "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png",
                        "jenis_ban": "TUBE TYPE"
                    },
                    {
                        "id": 2,
                        "nama_barang": "FDR GENZI TL 100/80-14",
                        "ukuran": "100/80-14",
                        "qty": 10,
                        "harga_satuan": 84000,
                        "harga_satuan_formatted": "Rp84.000",
                        "harga_total": 840000,
                        "harga_total_formatted": "Rp840.000",
                        "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
                        "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product2.png",
                        "jenis_ban": "TUBE TYPE"
                    }
                ]
            },
            {
                "invoice_id": "INV-20220713-0004",
                "status": "Menunggu Pembayaran",
                "total_amount": 180840000,
                "total_amount_formatted": "Rp180.840.000",
                "payment_method_desc": "Bayar Langsung di Outlet kami",
                "payment_method_icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/cod.png",
                "outlet_id": 1,
                "outlet_name": "Semesta Ban",
                "outlet_cs_number": "081217950269",
                "payment_due": "28 July 2022 11:46",
                "created_at": "13 July 2022",
                "list_product": [
                    {
                        "id": 1,
                        "nama_barang": "IRC TL 2 100/70-17",
                        "ukuran": "100/70-17",
                        "qty": 2,
                        "harga_satuan": 90000000,
                        "harga_satuan_formatted": "Rp90.000.000",
                        "harga_total": 180000000,
                        "harga_total_formatted": "Rp180.000.000",
                        "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
                        "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png",
                        "jenis_ban": "TUBE TYPE"
                    },
                    {
                        "id": 2,
                        "nama_barang": "FDR GENZI TL 100/80-14",
                        "ukuran": "100/80-14",
                        "qty": 10,
                        "harga_satuan": 84000,
                        "harga_satuan_formatted": "Rp84.000",
                        "harga_total": 840000,
                        "harga_total_formatted": "Rp840.000",
                        "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
                        "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product2.png",
                        "jenis_ban": "TUBE TYPE"
                    }
                ]
            }
        ]
    }
}
```

### 4. Payment Instruction

`POST {{url_api}}v1/payment-instruction : `

```json
{
    "invoice_id": "INV-20220813-0044"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/YKebW7fYrs-000003",
    "data": {
        "payment_method_desc": "BCA Virtual Account",
        "payment_method_icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/bca.png",
        "total_amount_formatted": "Rp1.000.000",
        "virtual_account": "",
        "atm_title": "ATM BCA",
        "instructions_atm": [
            "Masukkan Kartu Anda.",
            "Pilih Bahasa.",
            "Masukkan PIN ATM Anda.",
            "Pilih `Menu Lainnya`.",
            "Pilih `Transfer`.",
            "Pilih Jenis rekening yang akan Anda gunakan (Contoh; `Dari Rekening Tabungan`).",
            "Pilih `Virtual Account Billing`.",
            "Masukkan nomor Virtual Account Anda (contoh: 8241002201150001).",
            "Tagihan yang harus dibayarkan akan muncul pada layar konfirmasi.",
            "Konfirmasi, apabila telah sesuai, lanjutkan transaksi.",
            "Transaksi Anda telah selesai."
        ],
        "instructions_internet_banking": [
            "Ketik alamat https://ibank.bni.co.id kemudian klik `Enter`.",
            "Masukkan User ID dan Password.",
            "Pilih menu `Transfer`.",
            "Pilih `Virtual Account Billing`.",
            "Kemudian masukan nomor Virtual Account Anda (contoh: 8241002201150001) yang hendak dibayarkan. Lalu pilih rekening debet yang akan digunakan. Kemudian tekan `lanjut`.",
            "Kemudin tagihan yang harus dibayarkan akan muncul pada layar konfirmasi.",
            "Masukkan Kode Otentikasi Token.",
            "Pembayaran Anda telah berhasil."
        ],
        "instructions_mobile_banking": [
            "Akses BNI Mobile Banking dari handphone kemudian masukkan user ID dan password.",
            "Pilih menu `Transfer`.",
            "Pilih menu `Virtual Account Billing` kemudian pilih rekening debet.",
            "Masukkan nomor Virtual Account Anda (contoh: 8241002201150001) pada menu `input baru`.",
            "Tagihan yang harus dibayarkan akan muncul pada layar konfirmasi",
            "Konfirmasi transaksi dan masukkan Password Transaksi.",
            "Pembayaran Anda Telah Berhasil."
        ]
    }
}
```

### 5. Detail Transaction

`POST {{url_api}}v1/transactions/detail : `

```json
{
    "invoice_id": "INV-20220713-0002"
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/9kdf7pKIjX-000001",
    "data": {
        "invoice_id": "INV-20220713-0002",
        "banner_information": "",
        "installation_time": "Sabtu, 16 July 2022, 13:00 WIB",
        "outlet_name": "Semesta Ban",
        "outlet_cs_number": "081217950269",
        "outlet_address": "Jl Raya Kuningan Losari KM 39,5, Desa, Bojongnegara 45188, Ciledug, Cirebon",
        "reschedule_time": "Sabtu, 16 July 2022, 13:15 WIB",
        "is_enable_review": false,
        "is_enable_reschedule": false,
        "payment_method": "COD",
        "payment_method_desc": "Bayar Langsung di Outlet kami",
        "payment_method_icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/payment_method/cod.png",
        "list_product": [
            {
                "id": 1,
                "nama_barang": "IRC TL 2 100/70-17",
                "ukuran": "100/70-17",
                "qty": 2,
                "harga_satuan": 90000000,
                "harga_satuan_formatted": "Rp90.000.000",
                "harga_total": 180000000,
                "harga_total_formatted": "Rp180.000.000",
                "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product1.png",
                "jenis_ban": "TUBE TYPE"
            },
            {
                "id": 2,
                "nama_barang": "FDR GENZI TL 100/80-14",
                "ukuran": "100/80-14",
                "qty": 10,
                "harga_satuan": 84000,
                "harga_satuan_formatted": "Rp84.000",
                "harga_total": 840000,
                "harga_total_formatted": "Rp840.000",
                "deskripsi": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Fusce eget placerat sapien, vitae lobortis tellus. Duis ullamcorper maximus fringilla. Aenean imperdiet nec sem non venenatis. Curabitur a ullamcorper metus. Vestibulum aliquet feugiat ante, vel feugiat augue consequat sed. In egestas felis lacus, in rhoncus massa pulvinar at. Mauris nisl tellus, eleifend at arcu maximus, mattis rhoncus dui. In ac augue diam. Aenean dictum libero erat, nec tempor elit vulputate ac. Nunc mollis sem massa, non eleifend metus pretium eget. Nunc vitae arcu at lectus sodales laoreet. Phasellus tellus mauris, tristique ac purus pulvinar, ultrices egestas elit. Nullam fermentum varius viverra. Suspendisse scelerisque tristique nunc at semper.",
                "display_image": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/product/product2.png",
                "jenis_ban": "TUBE LESS"
            }
        ]
    }
}
```

### 6. Count Transaction

`GET {{url_api}}v1/transactions/count : `

`success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/e7xvdBeV6P-000001",
    "data": {
        "waiting_payment": 2,
        "waiting_to_process": 0,
        "on_progress": 0,
        "succeed": 1
    }
}
```

## F. Ratings Related

### 1. Submit Outlet Rating

`POST {{url_api}}v1/ratings/outlet/submit payload :`
```
request body type : formdata
```

| Key | Type | Value | Notes | 
| --- |--- | --- | --- |
| photos | file | test.png | optional, can be multiple file |
| outlet_id | text | 1 | mandatory |
| comment | text | pelayananannya ramah | optional |
| rate | text | 1 | mandatory, isinya nilai 1-5 |

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 2. History Outlet Rating

`POST {{url_api}}v1/ratings/outlet/history : `

```json
{
    "outlet_id": 1,
    "ratings": [1,2], // rating array of int 1 sampai 5 tergantung rating yang di pilih di ui bisa multiple
    "with_media": false,
    "with_comment": false,
    "limit": 10, //for pagination if needed (default 1)
    "page": 1 //  value of total data want to show per page (default 10)
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/BTzKstsOyU-000002",
    "data": {
        "info": {
            "cur_page": 1,
            "max_page": 1,
            "limit": 10,
            "total_record": 3
        },
        "summary_rating": {
            "avg_rating": "3.8",
            "satisfy_level": "76.67%",
            "all": 12,
            "with_media": 2,
            "with_comment": 11,
            "rate_five": 6,
            "rate_four": 2,
            "rate_three": 1,
            "rate_two": 2,
            "rate_one": 1
        },
        "list": [
            {
                "id": 4,
                "customer_name": "David Slebew",
                "customer_avatar": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/usr/pic-3737862308.png",
                "rating": 2,
                "outlet_name": "Semesta Ban",
                "comment": "rating 2 hehe",
                "created_at": "2022-08-10T15:23:51Z",
                "list_images": null
            },
            {
                "id": 3,
                "customer_name": "David Slebew",
                "customer_avatar": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/usr/pic-3737862308.png",
                "rating": 2,
                "outlet_name": "Semesta Ban",
                "comment": "rating 2",
                "created_at": "2022-08-10T15:23:48Z",
                "list_images": null
            },
            {
                "id": 2,
                "customer_name": "David Slebew",
                "customer_avatar": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/usr/pic-3737862308.png",
                "rating": 1,
                "outlet_name": "Semesta Ban",
                "comment": "rating 1",
                "created_at": "2022-08-10T15:23:44Z",
                "list_images": null
            }
        ]
    }
}
```


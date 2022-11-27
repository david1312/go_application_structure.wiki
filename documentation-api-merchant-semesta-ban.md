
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
		- [12. Add Brand Motor](#12-add-brand-motor)
		- [13. Update Brand Motor](#13-update-brand-motor)
		- [14. Update Image Brand Motor](#14-update-image-brand-motor)
		- [15. Remove Brand Motor](#15-remove-brand-motor)
		- [16. Add Tire Brand](#16-add-tire-brand)
		- [17. Update Tire Brand](#17-update-tire-brand)
		- [18. Update Image Tire Brand](#18-update-image-tire-brand)
		- [19. Remove Tire Brand](#19-remove-tire-brand)
		- [20. Category Motor Get List](#20-category-motor-get-list)
		- [21. Motor Get List](#21-motor-get-list)
		- [22. Motor Add](#22-motor-add)
		- [23. Motor Update](#23-motor-update)
		- [24. Motor Update Image](#24-motor-update-image)
		- [25. Motor Remove](#25-motor-remove)
		- [26. Tire Size Raw](#26-tire-size-raw)
		- [27. Tire Size Add](#27-tire-size-add)
		- [28. Tire Size Remove](#28-tire-size-remove)
		- [29. Tire Ring Add](#29-tire-ring-add)
	- [D. Products Related](#d-product-related)
		- [1. Add Product](#1-add-product)
		- [2. Delete Product](#2-delete-product)
		- [3. Update Product](#3-update-product)
		- [4. Product Image Add](#4-product-image-add)
		- [5. Product Image Delete](#5-product-image-delete)
		- [6. Product Image Update](#6-product-image-update)
	- [E. Transactions Related](#e-transactions-related)
		- [1. Update Status Transaction](#1-update-status-transaction)
		- [2. History Transaction](#2-history-transaction)
		- [3. Transaction Detail](#3-transaction-detail)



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

### 12. Add Brand Motor

`POST {{url_api}}v1/merchant/master-data/brand-motor/add payload`

```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| name | text | Yamaha | nama brand motor (mandatory) |
| icon | file | test.png | single file (mandatory) max 1mb |

```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 13. Update Brand Motor

`POST {{url_api}}v1/merchant/master-data/brand-motor/update payload`

```json
{
    "id": 1,
    "name": "Bajaj bajuri"
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 14. Update Image Brand Motor

`POST {{url_api}}v1/merchant/master-data/brand-motor/update-image payload`

```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| id | text | 1 | id brand motor dapet dari master data brand motor (mandatory) |
| icon | file | test.png | single file (mandatory) max 1mb |

```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 15. Remove Brand Motor

`POST {{url_api}}v1/merchant/master-data/brand-motor/delete payload`

```json
{
    "id": 1
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 16. Add Tire Brand

`POST {{url_api}}v1/merchant/master-data/tire-brand/add payload`

```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| id | text | MC | id / kode unik untuk merk ban contohnya (mandatory) |
| name | text | Michelin | nama merk ban contoh (mandatory) |
| icon | file | test.png | single file (mandatory) max 1mb |
| ranking | text | 99 | ranking / prioritas merk ban untuk urutan display produk dikatalog |

```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 17. Update Tire Brand

`POST {{url_api}}v1/merchant/master-data/tire-brand/update payload`

```json
{
    "id": "MC",
    "name": "Michelin xxx",
    "ranking": 7
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 18. Update Image Tire Brand

`POST {{url_api}}v1/merchant/master-data/tire-brand/update-image payload`

```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| id | text | MC | id merk ban dapet dari master data tire brand (mandatory) |
| icon | file | test.png | single file (mandatory) max 1mb |

```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 19. Remove Tire Brand

`POST {{url_api}}v1/merchant/master-data/tire-brand/delete payload`

```json
{
    "id": "MC"
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```
### 20. Category Motor Get List

`GET {{url_api}}v1/merchant/master-data/category-motor response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/OCt7YAoETp-000001",
    "data": [
        {
            "id": 1,
            "name": "Motor Bebek",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/motor-bebek.png"
        },
        {
            "id": 2,
            "name": "Motor Matic",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/motor-matic.png"
        },
        {
            "id": 3,
            "name": "Motor Matic >125",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/motor-matic-125.png"
        },
        {
            "id": 4,
            "name": "Motor Sport",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/motor-sport.png"
        },
        {
            "id": 5,
            "name": "Motor Trail",
            "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/motor-trail.png"
        }
    ]
}
```


### 21. Motor Get List

`POST {{url_api}}v1/merchant/master-data/motor`

`request payload:`
```json
{
    "name": "", //example "honda"
    "id_brand_motor": 2, //isi value 0 jika gapake filter value ambil dari master data list brand motor
    "id_category_motor": 1, // isi value 0 jika gapake filter value ambil dari master data list category motor
    "limit": 10, //for pagination if needed (default 10)
    "page": 1 //  value of total data want to show per page (default 10)
}
```

`success response : `

```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/cH2giW8PoG-000003",
    "data": {
        "info": {
            "cur_page": 1,
            "max_page": 19,
            "limit": 2,
            "total_record": 38
        },
        "data": [
            {
                "id": 36,
                "name": "Honda All New Scoopy",
                "id_brand_motor": 2,
                "brand_motor": "Honda",
                "id_category_motor": 4,
                "category_motor": "Motor Matic",
                "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/default.png"
            },
            {
                "id": 37,
                "name": "Honda Beat Pop",
                "id_brand_motor": 1,
                "brand_motor": "Honda",
                "id_category_motor": 2,
                "category_motor": "Motor Matic",
                "icon": "https://sunmorisemestaban.com/b6350926-8a8a-49ac-ab44-b52fd01fd2bb/motor/default.png"
            }
        ]
    }
}
```

### 22. Motor Add

`POST {{url_api}}v1/merchant/master-data/motor/add payload`

```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| name | text | Michelin | nama motor contoh (mandatory) |
| id_brand_motor | text | 2 | ambil id dari value master data brand motor (mandatory) |
| id_category_motor | text | 1 | ambil id dari value master data category motor (mandatory) |
| icon | file | test.png | single file (mandatory) max 1mb |

```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 23. Motor Update

`POST {{url_api}}v1/merchant/master-data/motor/update payload`

```json
{
    "id": 144,
    "name": "x xxx",
    "id_brand_motor": 4,
    "id_category_motor": 5
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 24. Motor Update Image

`POST {{url_api}}v1/merchant/master-data/motor/update-image payload`

```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| id | text | 1 | id motor dapet master data list motor (mandatory) |
| icon | file | test.png | single file (mandatory) max 1mb |

```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 25. Motor Remove

`POST {{url_api}}v1/merchant/master-data/motor/delete payload`

```json
{
    "id": 36
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 26. Tire Size Raw

`GET {{url_api}}v1/master-data/tire-size-raw success response : `

```json
{
    "status": "ok",
    "request_id": "Davids-MacBook-Air.local/HHoVhnsxe7-000001",
    "data": [
        {
            "value": "100/70"
        },
        {
            "value": "100/80"
        },
        {
            "value": "100/90"
        }
    ]
}
```

### 27. Tire Size Add

`POST {{url_api}}v1/merchant/master-data/tire-size/add payload`

```json
{
    "tire_ring": "Ring 10",
    "tire_size": "100/70" //ambilnya dari lov tire-size-raw ya slur
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 28. Tire Size Remove

`POST {{url_api}}v1/merchant/master-data/tire-size/delete payload`

```json
{
    "id": "100/70-10" //ambil dari lov tire-size biasa dari field ukuran
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 29. Tire Ring Add

`POST {{url_api}}v1/merchant/master-data/tire-ring/add payload`

```json
{
    "size_ring": 22
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

## D. Products Related

### 1. Add Product

`POST {{url_api}}v1/merchant/products/add payload :`
```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| sku | text | 120/70-13AHM | sku / kode unik produk (mandatory) |
| name | text | AHM 120/70-13 testing | nama produk (mandatory) |
| brand_id | text | AHM | ngambil dari master data merk ban (mandatory)|
| tire_type | text | TUBE TYPE| ngambil dari master data tire type (mandatory)|
| size | text | 120/70-13 | ngambil dari master data ukuran ban (mandatory)|
| strike_price | text | 92000 | harga (mandatory)|
| price | text | 92000 | harga (mandatory)|
| stock | text | 50 | stok barang (mandatory)|
| description | text | ban ini buatan japan asli slurku | deskripsi produk (mandatory)|
| photos | file | test.png | optional, can be multiple file |

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 2. Delete Product

`POST {{url_api}}v1/merchant/products/delete payload: `

```json
{
    "id": 1
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 3. Update Product

`POST {{url_api}}v1/merchant/products/update payload`

```json
{
    "id": 28,
    "name": "nama ban diedit",
    "id_tire_brand": "IRC", // lov tire brand
    "tire_type": "TUBE LESS",
    "size": "80/80-14", 
    "strike_price": 120000,
    "price": 110000,
    "stock": 90,
    "description": "ban andalan dari planet mars"
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 4. Product Image Add

`POST {{url_api}}v1/merchant/products/images-add payload :`
```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| id | text | 1| id produk (mandatory) |
| photos | file | test.png | (mandatory) can be multiple file |

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 5. Product Image Delete

`POST {{url_api}}v1/merchant/products/images-delete payload`

```json
{
    "id": 37 // ini id image dapetnya dari product detail field image_list tergantung foto yang dipilih untuk didelete. Jadi menu hapus imagenya di halaman detail produk mungkin di gambarnya dikasih hover / tombol buat delete imagenya
}
```

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 6. Product Image Update

`POST {{url_api}}v1/merchant/products/images-update payload :`
```
request body type : formdata
```

| Key | Type | Example | Notes | 
| --- |--- | --- | --- |
| id_image | text | 1| id image dapetnya dari product detail di field image list tergantung image mana yang mau diupdate / dipilih (mandatory) |
| icon | file | test.png | (mandatory) single file |

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

## E. Transactions Related

### 1. Update Status Transaction

`POST {{url_api}}v1/merchant/transactions/update-status payload: `

```json
{
    "invoice_id": "INV-20220713-0002", //id invoice mandatory
    "status": "Diproses", // mandatory list available status : "Menunggu Pembayaran", "Menunggu Dipasang", "Diproses", "Berhasil", "Pesanan Dibatalkan", "Selesai"
    "notes": "mantulssss wesi" //optional munculkan modal alasan pembatalan jika membatalkan pesanan
}
```

```
mapping action transaction merchan
```

| status | list action / button | Notes | 
| --- |--- | --- |
| Menunggu Pembayaran | Lihat Detail, Batalkan Pesanan | hit api dengan value payload status "Pesanan Dibatalkan" ketika melakukan batalkan pesanan kemudian serta berikan inputan field alasan pembatalan sebelum submit / hit api|
| Menunggu Dipasang | Lihat Detail, Proses Pesanan, Batalkan Pesanan | hit api dengan value payload status "Diproses" ketika melakukan proses pesanan |
| Diproses | Lihat Detail, Selesaikan Pesanan | hit api dengan value payload status "Berhasil" ketika melakukan selesaikan pesanan|
| Berhasil /  Pesanan Dibatalkan / Selesai | Lihat Detail |  |

`success response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/Y8lYPJ5xQ4-000944",
    "data": "success"
}
```

### 2. History Transaction

`POST {{url_api}}v1/merchant/transactions/history : `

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

### 3. Transaction Detail

`POST {{url_api}}v1/merchant/transactions/detail : `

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
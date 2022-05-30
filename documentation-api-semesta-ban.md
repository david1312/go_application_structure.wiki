
# Semesta Ban - API Documentation

**Revision History**

| Updated At | Version | By | Description | 
| --- |--- | --- | --- |
| 2022-05-30 | 0.1.0 | davidbernadi13@gmail.com | Initial draft |

**Notes**

- Implementation may have a prefix before each endpoint described here (such as `/v1`).
- Here's all the endpoint that did not need authorization (selain yang ada disini butuh authorization header) : {{api_url}}v1/login, {{api_url}}v1/register, {{api_url}}v1/verify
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
	- [C. Master Data Related](#b-master-data-related)
		- [1. Merk Ban](#1-merk-ban)
	- [D. Products Related](#b-product-related)
		- [1. Get List Product](#1-get-list-product)
		- [2. Get Product Detail](#2-get-product-detail)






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

`refresh token endpoint GET {{api_url}}v1/auth/refresh. response :`
```json
{
    "status": "ok",
    "request_id": "zelda.id.domainesia.com/jRRIvTeHi6-000005",
    "data": {
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIzM2NkZThkOS1lNGM4LTQyOTUtOWZjZi1jY2M1ZDgwMjYyNGEiLCJjdXN0X25hbWUiOiJEYXZpZCBCZXJuYWRpIiwiZXhwaXJlZCI6IjIwMjItMDUtMzBUMTI6MjI6NDYuOTM4OTc5MTA0KzA3OjAwIn0.wLDuXWLnI2vnao00WwfaUr7GxC3jpdPgDWJ51QjBFjY",
        "expired_at": "2022-05-30T12:22:46.938979104+07:00",
        "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiIzM2NkZThkOS1lNGM4LTQyOTUtOWZjZi1jY2M1ZDgwMjYyNGEiLCJjdXN0X25hbWUiOiJEYXZpZCBCZXJuYWRpIiwiZXhwaXJlZCI6IjIwMjItMDYtMDZUMDk6MjI6NDYuOTM5MDQ1ODE1KzA3OjAwIn0.jQZRZEzy0Uj2AnUrCRWzWYbL_7L34S7W-gRp02U6Q3s",
        "refresh_token_expired": "2022-06-06T09:22:46.939045815+07:00"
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
        "birthdate": "1996-12-13"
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

`GET {{url_api}}v1/verify?params : `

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

## C. Event Related

### 1. Create Event

`POST /event`

```json
{
	"client_id": 1,
	"name": "xxx",
	"description": "xxx",
	"priority": "critical/high/medium/low",
	"active": true,
	"templates": [
		{
			"type": "whatsapp",
			"name": "xxx",
			"description": "xxx",
			"content": "xxx"
		}
	],
	"params": [
		{
			"name": "name",
			"required": true
		},
		{
			"name": "dob",
			"required": false
		},
		{
			"name": "other",
			"required": false
		}
	]
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1
	}
}
```

### 2. Update Event

`PUT /event`

```json
{
	"event_id": 1,
	"name": "xxx",
	"description": "xxx",
	"priority": "critical/high/medium/low",
	"active": true,
	"templates": [
		{
			"type": "whatsapp",
			"name": "xxx",
			"description": "xxx",
			"content": "xxx"
		}
	],
	"params": [
		{
			"name": "name",
			"required": true
		},
		{
			"name": "dob",
			"required": false
		},
		{
			"name": "other",
			"required": false
		}
	]
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

### 3. List Event

`GET /events?params`

```text
- limit      number of events returned, default 20, max 100
- page       for pagination, default 1
- id         for searching specific event id 
- name       for searching specific event which contains given name
- client_id  to filter by specific client id, by default will use client id(s) from credential
- template_type to filter event containing given template type
- is_active to filter event containing given is_active true/false
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"page_info": {
			"cur_page": 1,
			"max_page": 18,
			"limit": 10,
			"records": 143
		},
		"events": [
			{
				"id": 1,
				"client_id": 1,
				"client_name": "WOB",
				"name": "xxx",
				"description": "xxx",
				"priority": "critical/high/medium/low",
				"active": true,
				"created_at": "2021-02-22T18:07:11.000+07:00",
				"updated_at": "2021-02-22T18:07:11.000+07:00",
				"templates": [
					{
						"id": 1,
						"type": "whatsapp",
						"name": "xxx",
						"description": "xxx",
						"content": "xxx",
						"status": "WAITING APPROVAL",
						"created_at": "2021-02-22T18:07:11.000+07:00",
						"updated_at": "2021-02-22T18:07:11.000+07:00"
					}
				],
				"params": [
					{
						"name": "name",
						"required": true
					},
					{
						"name": "dob",
						"required": false
					},
					{
						"name": "other",
						"required": false
					}
				]
			}
		]
	}
}
```

### 4. Event Detail

`GET /event?params`

```text
- id event id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1,
		"client_id": 1,
		"client_name": "WOB",
		"name": "",
		"description": "",
		"priority": "critical/high/medium/low",
		"active": true,
		"created_at": "2021-02-22T18:07:11.000+07:00",
		"updated_at": "2021-02-22T18:07:11.000+07:00",
		"templates": [
			{
				"id": 1,
				"type": "whatsapp",
				"name": "",
				"description": "",
				"content": "",
				"status": false,
				"created_at": "2021-02-22T18:07:11.000+07:00",
				"updated_at": "2021-02-22T18:07:11.000+07:00"
			}
		],
		"params": [
			{
				"name": "name",
				"required": true
			},
			{
				"name": "dob",
				"required": false
			},
			{
				"name": "other",
				"required": false
			}
		]
	}
}
```

### 5. Remove Event

`DELETE /event?params`

```text
- id event id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

### 6. Trigger Event

Things to notes:

- When triggered from dashboard, it will use cookies credentials to validate which event can be triggered by user.
- When triggered from client, it will use client credential in request header.

`POST /event/trigger`

```json
{
	"event_id": 1,
	"schedule": "2021-04-01T00:00:00.000+07:00",
	"params": {
		"phone": "0891234567",
		"name": "",
		"dob": "",
		"etc": ""
	},
	"attachments": [
		{
			"name": "welcome.doc",
			"file": "base64 encoded file"
		}
	]
}
```
* `scheduled` is optional. When empty, event will be dispatch as soon as possible.
* `params` are key/value pair.
* `attachments` are specific for email.

This endpoint can receive a compressed request body. This can save some network bandwidth when the payload is big. When compression is used, please add Content-Encoding in the header. Supported compression algorithm are “gzip” and “deflate”. Also, signature should be generated using uncompressed body.

```json
{
	"status": "ok/error",
	"error": "error description if exists",
        "data": {
           "request_id": ""
        }
}
```
### 7. Trigger Event Bulk

`POST /event/trigger/bulk`

```json
{
       "event_id": 1,
       "schedule": "2021-05-28T13:01:00+07:00",
       "params": {
           "title": "Event Title Example",
           "date": "20 Juli 2020"
       },
       "recipient_params": [
           {
               "phone": "6285695128799",
               "name": "Aditya"
           },
           {
               "phone": "6287725912211",
               "sequence": "Budi"
           },
           {
               "phone": "6281217950269",
               "sequence": "Meli"
           }
       ]
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
        "data": {
           "request_id": ""
        }
}
```

### 8. Activation Event

`POST /event/activation`

```json
{
    "event_id": 1,
    "active": true
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

## D. Template Related

### 1. Template Types

`GET /template/types`

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"types": [
			{
				"name": "whatsapp",
				"required_params": [
					{
						"name": "phone",
						"required": true
					}
				]
			},
			{
				"name": "sms",
				"required_params": [
					{
						"name": "phone",
						"required": true
					}
				]
			},
			{
				"name": "email",
				"required_params": [
					{
						"name": "subject",
						"required": false
					},
					{
						"name": "from",
						"required": false
					},
					{
						"name": "to",
						"required": true
					},
					{
						"name": "cc",
						"required": false
					},
					{
						"name": "bcc",
						"required": false
					},
					{
						"name": "attachments",
						"required": false
					}
				]
			}
		]
	}
}
```

### 2. Create Template

The template priority for the same event will be based on which one get created first.

`POST /template`

```json
{
	"type": "whatsapp",
	"event_id": 1,
	"name": "xxx",
	"description": "xxx",
	"content": "xxx"
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1
	}
}
```

### 3. Update Template

`PUT /template`

```json
{
	"id": 1,
	"name": "xxx",
	"description": "xxx",
	"content": "xxx",
	"status": "draft"
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1,
        "event_id": 2,
        "name": "",
        "description": "",
        "content": "",
        "status": "DRAFT",
        "external_template_id": "",
        "created_at": "2021-04-05T06:56:39.583983Z",
        "updated_at": "2021-04-26T07:49:27.979643Z",
        "created_by": "",
        "type": "SMS",
        "priority": 1
	}
}
```

### 4. List Template

`GET /templates?params`

```text
- event_id  filter templates based on given Event
- client_id filter templates based on given Client
- name       for searching specific templates which contains given name
- template_type to filter templates containing given template type
- status 	filter templates based on given status (draft/waiting approval/approved/active/rejected)
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"page_info": {
			"cur_page": 1,
			"max_page": 18,
			"limit": 10,
			"records": 143
		},
		"templates": [
			{
				"id": 1,
				"name": "template name",
				"description": "xxx",
				"content": "xxx",
				"status": "rejected",
				"created_at": "2021-02-22T18:07:11.000+07:00",
				"updated_at": "2021-02-22T18:07:11.000+07:00",
				"type": "whatsapp",
				"priority": 1,
				"event_name": "xxx",
				"event_id": 1,
				"client_name": "xxx",
				"reason": "xxx",
				"external_template_id": "xxx"
			}
		]
	}
}
```

### 5. Template Detail

`GET /template?params`

```text
- id    template id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1,
		"name": "template name",
		"description": "xxx",
		"content": "xxx",
		"status": "rejected",
		"created_at": "2021-02-22T18:07:11.000+07:00",
		"updated_at": "2021-02-22T18:07:11.000+07:00",
		"type": "whatsapp",
		"priority": 1,
		"event_name": "xxx",
		"event_id": 1,
		"client_name": "xxx",
		"reason": "xxx",
		"external_template_id": "xxx"
	}
}
```

### 6. Remove Template

`DELETE /template?params`

```text
- id    template id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

### 7. Reorder Template Priority

`PUT /template/priority`

```json
{
	"event_id": 1,
	"template_ids": [
		4,
		3,
		1,
		2
	]
}
```

* the number of template_ids must match the number of existing templates
* the template_id must exist in the same event, cannot move template across event

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

### 8. Update Template Approval

`PUT /template/approval`

```json
{
	"id": 1,
	"status": "approved",
	"external_template_id": "xxx"
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

### 9. Count Waiting Approval Template

`GET /template/waiting-approval`

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
        "total": 20
    }
}
```

## E. Activity Related

### 1. List Activities

`GET /activities?params`

```text
- client_id     filter by client id
- event_id      filter by event id
- template_type filter by template's type
- name        	a string that will be search against client name, event name & template name
- status     	filter by status
- recipient     filter by recipient
- sending_time	filter by date sending time
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"page_info": {
			"cur_page": 1,
			"max_page": 18,
			"limit": 10,
			"records": 143
		},
		"activities": [
			{
				"id": 1,
				"client_name": "RM Mobile",
				"event_id": 1,
				"event_name": "Welcome Notification",
				"request_id": "xxx",
				"created_at": "2021-04-25T14:08:53.137966Z",
				"type": "SMS",
				"template_name": "rmm-sms-3",
				"status": "SUCCESS",
				"log_message": "xxx",
				"triggered_by": "1",
				"session_id": "xxx",
				"recipient": "081218213299",
				"client_callback": "SUCCESS",
				"last_callback": "2021-04-25T14:08:53.137966Z",
				"callback_retry": "2"
			}
		]
	}
}
```

### 2. Detail Activity

`GET /activity?params`

```text
- id   activity id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1,
		"request_id": "xxx",
		"client_name": "RM Mobile",
		"client_channel": "RM_MOBILE",
		"event_id": 1,
		"event_name": "Welcome Notification",
		"request_id": "xxx",
		"type": "EMAIL",
		"template_name": "rmm-email-3",
		"template_description": "no desc",
		"status": "SUCCESS",
		"log_message": "xxx",
		"triggered_by": "xxx",
		"session_id": "xxx",
		"recipient": "xxx"
	}
}
```

### 3. Resend Activity

`GET /activity/resend?params`

```text
- id   activity id
```

```json
{
	"status": "ok/error",
	"code": ""
}
```

## F. Dashboard Related

### 1. Statistics Dashboard

`GET /general/statistics?params`

```text
- start_date    filter by start date
- end_date      filter by end date
- client_id     filter by client id
- event_id      filter by event id
- channel 	filter by channel (whatsapp/sms/email)
```

```json
{
    "status": "ok",
    "code": 200,
    "data": {
        "total": {
            "sending": 4,
            "delivered": 6,
            "failed": 10
        },
        "sending_overview": [
            {
                "date": "2021-03-19T00:00:00Z",
                "sending": 1,
                "delivered": 1,
                "failed": 2
            },
            {
                "date": "2021-03-20T00:00:00Z",
                "sending": 0,
                "delivered": 4,
                "failed": 2
            },
            {
                "date": "2021-03-21T00:00:00Z",
                "sending": 3,
                "delivered": 2,
                "failed": 6
            }
        ],
        "dynamic_overview": [
            {
                "client": "Relationship Manager Mobile",
                "email": {
                    "sending": 0,
                    "delivered": 0,
                    "failed": 0
                },
                "sms": {
                    "sending": 0,
                    "delivered": 0,
                    "failed": 0
                },
                "whatsapp": {
                    "sending": 4,
                    "delivered": 6,
                    "failed": 10
                },
                "total": 20
            },
        ]
    }
}
```


## G. ThirdParty Callback Handler

### 1. Callback Whatsapp

`POST/v1/callback`

```json
{
       "delivered" : "SUCCESS",
       "desc" : "success",
       "other_info" : {
         "chatSessionId" : "xxx",
         "interactionId" : "xxx"    
  }
}
```

```json 
{
       "status": "ok/error"
}
```

## H. Client Callback Payload

When a callback is necessary, ONe Notif will call client's registered url with following payload:


```json
{
      "request_id": "xxx",
      "time" : "2021-03-20T00:00:00Z",
      "status" : "SUCCESS",
      "log_message" : "xxx"
}
```
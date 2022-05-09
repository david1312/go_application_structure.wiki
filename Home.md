
# Semesta Ban - API Documentation

**Revision History**

| Updated At | Version | By | Description | 
| --- |--- | --- | --- |
| 2022-05-09 | 0.1.0 | yakub.kristianto@ocbcnisp.com | Initial draft |

**Notes**

- Implementation may have a prefix before each endpoint described here (such as `/v1`).
- There are 2 kinds of client. The Web Client (aka dashboard) and the Application Client (or just client for short).
- Date are in RFC3999 format.

**Audience**

This document is intended as a guideline for ONe Notification developers. For clients who implement ONe Notification,
please refer to [Draft API - For Client](Draft-API---For-Client)

### Table Of Contents:

- [ONe Notification - Draft API](#one-notification---draft-api)
		- [Table Of Contents:](#table-of-contents)
	- [A. Authentication](#a-authentication)
		- [1. Login](#1-login)
		- [2. Authorization](#2-authorization)
		- [3. Introspect](#3-introspect)
	- [B. Client Related](#b-client-related)
		- [1. Create Client](#1-create-client)
		- [2. Update Client](#2-update-client)
		- [3. List Client](#3-list-client)
		- [4. Client Detail](#4-client-detail)
		- [5. Remove Client](#5-remove-client)
	- [C. Event Related](#c-event-related)
		- [1. Create Event](#1-create-event)
		- [2. Update Event](#2-update-event)
		- [3. List Event](#3-list-event)
		- [4. Event Detail](#4-event-detail)
		- [5. Remove Event](#5-remove-event)
		- [6. Trigger Event](#6-trigger-event)
		- [7. Activation Event](#7-activation-event)
	- [D. Template Related](#d-template-related)
		- [1. Template Types](#1-template-types)
		- [2. Create Template](#2-create-template)
		- [3. Update Template](#3-update-template)
		- [4. List Template](#4-list-template)
		- [5. Template Detail](#5-template-detail)
		- [6. Remove Template](#6-remove-template)
		- [7. Reorder Template Priority](#7-reorder-template-priority)
		- [8. Update Template Approval](#8-update-template-approval)
		- [9. Count Waiting Approval Template](#9-count-waiting-approval-template)
	- [E. Activity Related](#e-activity-related)
		- [1. List Activities](#1-list-activities)
		- [2. Detail Activity](#2-detail-activity)
		- [3. Resend Activity](#3-resend-activity)
	- [F. Dashboard Related](#f-dashboard-related)
		- [1. Statistics Dashboard](#1-statistics-dashboard)
	- [G. ThirdParty Callback Handler](#g-thirdparty-callback-handler)
		- [1. Callback Whatsapp](#1-callback-whatsapp)
	- [H. Client Callback Payload](#h-client-callback-payload)

## A. Authentication

For Web Client related API (Part B, C, D & E), authentication is based on shared domain's cookie. When the cookies are
valid, request to API will be processed. When the cookies are invalid, system will respond with `401 Unauthorized`. It
is expected that the Web Client will be responsible for redirecting the page to login page.

Upon creating an Application Client, client-id and client-secret will be given. These credentials will be used for
triggering an event from client.

### 1. Login

When system respond with `401 Unauthorized`, redirect to:

`{{oneweb_login_url}}/#redirect_url={{redirect_url}}&client_id={{client_id}}&c_domain={{c_domain}}&c_prefix={{c_prefix}}&with_param={{with_param}}`

 - If login success, web login will redirect to `{{redirect_url}}` with following parameters:
 `/#access_token={{access_token}}&refresh_token={{refresh_token}}&scope={{scope}}`

 - If login failed, web login will display error message.

### 2. Authorization

System uses token authentication (Bearer in HTTP Header).
`Authorization: Bearer {{access_token}}`

- If token valid / authenticated, system will authorize the requests based on user's scope
- If the requests is out of user's scope, system will respond with `403 Forbidden`

### 3. Introspect

`POST {{oneweb_api_url}}/api/v1/login/introspect`

```json
{
	"ClientId": "login-sso-api",
	"CookiesDomain": "apps.np.ocbcnisp.com",
	"CookiesPrefix": "one_web_sit"
}
```

```json
{
	"isSuccess": true,
	"description": "Token active.",
	"data": {
		"access_token": "{{token}}",
		"status": "active",
		"scope": "{{scope}}",
		"user_info": "{{string_json_user_info}}"
	}
}
```

```json
json_user_info
{
	"NIK": "xxxxx",
	"Username": "user.name",
	"Email": "user.name@ocbcnisp.com",
	"Branch": "xxxxx",
	"BranchName": "Branch Name",
	"Group": "xxx",
	"GroupName": "Group Name",
}
```

## B. Client Related

### 1. Create Client

`POST /client`

```json
{
	"name": "ONe Mobile",
	"channel": "ONE_MOBILE",
	"callback": "http://192.168.1.56:8123/notif_callback",
	"active": true
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
		"id": 1,
		"client_key": "xxx",
		"client_secret": "xxx"
	}
}
```

### 2. Update Client

`PUT /client`

```json
{
	"client_id": "1",
	"name": "ONe Mobile",
	"callback": "http://192.168.1.56:8123/notif_callback",
	"active": true
}
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
}
```

### 3. List Client

`GET /clients?params`

```text
- limit      number of clients returned, default 20, max 100
- page       for pagination, default 1
- id         for searching client by id 
- name       for searching clients which contain given name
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
		"clients": [
			{
				"id": 1,
				"name": "",
				"callback": {
                                    "String": "http://192.168.1.56:8123/notif_callback",
                                    "Valid": true
                                },
				"active": true,
				"created_at": "2021-02-22T18:07:11.000+07:00",
				"updated_at": {
                                   "Time": "2021-04-26T06:44:06.455407Z",
                                   "Valid": true
                                },
			}
		]
	}
}
```

### 4. Client Detail

`GET /client?params`

```text
- id    client id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists",
	"data": {
            "id": 1,
            "name": "",
            "callback": {
               "String": "http://192.168.1.56:8123/notif_callback",
               "Valid": true
            },
           "active": true,
           "created_at": "2021-03-24T07:20:37.920113Z",
           "updated_at": {
               "Time": "2021-04-26T06:44:06.455407Z",
               "Valid": true
           }
    }
}
```

### 5. Remove Client

`DELETE /client?params`

```text
- id client id
```

```json
{
	"status": "ok/error",
	"error": "error description if exists"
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
You can use **Postman**

`POST  https://fcm.googleapis.com/fcm/send`

### Header

- Content-Type: application/json

- Authorization: `key=<firebase key>`

### Body JSON/Application
```
{
	"notification": {
        "title": "Product Engineering",
        "body": "Welcome to our meetup!",
        "click_action": "http://localhost:3000/",
        "icon": "http://url-to-an-icon/icon.png"
    },
    "to": "<your push notifications token here>"
}
```
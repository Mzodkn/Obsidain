token regenerate :
## admin@

/api/me

{"email":"admin@gmail.com","role":"member","workspace":"Huddle HQ"}
## invite 
http://d03c9568e73a9b559f75043d5513685f.playat.flagyard.com/join?token=dGVhbT1tYWluJmVtYWlsPWFkbWluQGdtYWlsLmNvbSZyb2xlPW1lbWJlcg&amp;sig=d90496a42b2d8f8a177d116addcbad0afdd51f2d5fa218ecd9867a1419f939b3`

http://d03c9568e73a9b559f75043d5513685f.playat.flagyard.com/join?token=dGVhbT1tYWluJmVtYWlsPWFkbWluQGdtYWlsLmNvbSZyb2xlPW1lbWJlcg&amp;sig=d90496a42b2d8f8a177d116addcbad0afdd51f2d5fa218ecd9867a1419f939b3

```
{"token":"dGVhbT1tYWluJmVtYWlsPWFkbWluQGdtYWlsLmNvbSZyb2xlPW1lbWJlcg","sig":"d90496a42b2d8f8a177d116addcbad0afdd51f2d5fa218ecd9867a1419f939b3"}
```


## admin2
/api/me
{"email":"admin1@gmail.com","role":"member","workspace":"Huddle HQ"}
## invite 
http://d03c9568e73a9b559f75043d5513685f.playat.flagyard.com/join?token=dGVhbT1tYWluJmVtYWlsPWFkbWluMUBnbWFpbC5jb20mcm9sZT1tZW1iZXI&amp;sig=66e104824f5857099c1176d24b0c2060933c1f5af117570334fabd133a0dffd5

```
{"token":"dGVhbT1tYWluJmVtYWlsPWFkbWluMUBnbWFpbC5jb20mcm9sZT1tZW1iZXI",
"sig":"66e104824f5857099c1176d24b0c2060933c1f5af117570334fabd133a0dffd5"}
91778fcf25c6cec7a34beb4d9be2302d44036ca1d01f5750
```



## api

```
POST /api/register { "email": "string", "password": "string" }

POST /api/login { "email": "string", "password": "string" }

GET /api/workspace { }

POST /api/files/upload (Binary Data / Octet-Stream)

POST /api/files/thumbnail { "file_id": "string" }

GET /api/channels/{channel_id}/messages { }

POST /api/channels/{channel_id}/messages { "text": "string", "thumb_url": "string" }

GET /api/invite { }

POST /api/join { "token": "string", "sig": "string" }

GET /api/me { }

POST /api/workspace/settings { "video_messages": true }

```
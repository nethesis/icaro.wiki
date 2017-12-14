## THIS IS ONLY A DRAFT

Open url with these params
- http://hstest.neth.eu/hotspot/captive?digest=md5(secret+caef9b53-9923-4f0c-9407-5169c931f6a2)&uuid=caef9b53-9923-4f0c-9407-5169c931f6a2

JavaScript extract:
- digest
- uuid

POST https://hstest.neth.eu/api/utils/auth
{
    "digest": digest,
    "uuid": uuid
}

Response
{
    "token": 27a4f4e7e61ac5bc6ec4d7efd1544315c007580caf921cc504e97f9602c8c5da,
    "expires": "2017-12-15 23:59:59"
}

Use the token var to authenticate the requests from captive portal


Server generate new password
password: z]0szxr0smEwmccB -> save into db in md5

Send password to Captive crypted with digest
password: c1b5ebd45281f0480cb9c6de963e5dd420c577d8b5abdc0e45944fddc988c67d with AES

Captive decrypt with digest
password: z]0szxr0smEwmccB -> AAA-http in md5

Server checks password from captive
Auth: 1
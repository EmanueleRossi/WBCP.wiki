# User Creation
This is a non-autenticated service.

Sample URL:
    [http://127.0.0.1:8080/WBCP-1.0/rs/user/create](http://127.0.0.1:8080/WBCP-1.0/rs/user/create)

Sample JSON Request:

    {
        "lastName":"Rossi",
        "firstName":"Emanuele",
        "taxCode":"RSSMNL77R02L781Y",
        "email":"emanuele.rossi@gpi.it",
        "requestedClearPassword":"qLGGFLjS982j"
    }

# User Search, by E-Mail
This is an autenticated-only service.

Sample URL:
   [http://127.0.0.1:8080/WBCP-1.0/rs/user/email/{email}](http://127.0.0.1:8080/WBCP-1.0/rs/user/email/{email})

Call get to URL

# Login
This is a non autenticated service.

Sample URL:
   [http://127.0.0.1:8080/WBCP-1.0/rs/auth/login](http://127.0.0.1:8080/WBCP-1.0/rs/auth/login)

The service expects to be called via POST, with a form cointaining the following parameters:
* loginEmail - the e-mail address of the user;
* loginPassword - the user password;
* privateKeyBase64 - the user-private key, base64 encoded (string);

The service returns a token, following the JWT standard [http://jwt.io/](http://jwt.io/)

# Message Creation
This is an autenticated service.

Sample URL:
    [http://127.0.0.1:8080/WBCP-1.0/rs/message/create](http://127.0.0.1:8080/WBCP-1.0/rs/message/create)

    {
        "user":{
            "email":"sonia.composta@gmail.com"
        },
        "sender":{
            "email":"sonia.composta@gmail.com"
        },    
        "recipient":{
            "email":"emanuele.rossi@gmail.com"
        },
        "payload":"WBCP Secret Report! ;)"
    }

# Message Search (by instant)
This is an autenticated service.

Sample URL:
    [http://127.0.0.1:8080/WBCP-1.0/rs/message/searchByInstant/2015-01-01/2015-12-31](http://127.0.0.1:8080/WBCP-1.0/rs/message/searchByInstant/2015-01-01/2015-12-31)

Call get to URL.

# Author Retrieval (by messageId)
This is an autenticated service.

Sample URL:
    [http://127.0.0.1:8080/WBCP-1.0/rs/message/getAuthor/2}](http://127.0.0.1:8080/WBCP-1.0/rs/essage/getAuthor/2)

Call get to URL.


# Organization Creation
This is an autenticated service.

Sample URL:
http://127.0.0.1:8080/WBCP-1.0/rs/organization/create

    {
        "name":"GPI S.p.A.",
        "taxCode":"01944260221",
        "mailDomain":"gpi.it"
    }
            
# Organizations Search (full text)
This is an autenticated service.

Sample URL:
http://127.0.0.1:8080/WBCP-1.0/rs/organization/fullTextSearch/{text}

GET call to URL.

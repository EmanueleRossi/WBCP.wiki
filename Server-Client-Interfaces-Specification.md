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
   [http://127.0.0.1:8080/WBCP-web-1.0-SNAPSHOT/rs/auth/login](http://127.0.0.1:8080/WBCP-web-1.0-SNAPSHOT/rs/auth/login)

The service expects to be called via POST, with a form cointaining the following parameters:
* loginEmail - the e-mail address of the user;
* loginPassword - the user password;
* privateKeyBase64 - the user-private key, base64 encoded (string);

The service returns a token, following the JWT standard [http://jwt.io/](http://jwt.io/)


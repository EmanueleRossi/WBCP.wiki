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
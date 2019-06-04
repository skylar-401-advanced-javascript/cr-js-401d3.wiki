* OAuth - open standard for access delegation (open authorization)
* ask application for user agreement
* response_type indicates that your server wants to receive an auth code
* client_id tells the auth server which app the user is granting access to
* redirect_uri tells what server endpoint to go to
* scope tells the auth server a list of things to give access to
* state is extra information to pass to your server
* Send code and client_id and client_secret to get a token
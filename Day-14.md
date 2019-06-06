* Access Control : 
*   -role-based
*   -admin, user, etc

* Access modes : 
*   -username/password w/ POST sign in user/pass in body or basic auth
*   -cookie token
*   -bearer token

* Implementation : 
*     -model
*     -middleware
*       -authorization header
*       -cookie
*         -set req.user
*     -Routes
*       -sign up/sign in/sign out/ oauth

* Access controls :
*   -selective restrictions
*   -admin can do all
*   -editor can create or edit
*   -users can look at things
*   -RBAC(role based access controls)

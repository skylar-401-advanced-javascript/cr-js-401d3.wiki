**Context API**
* Has two pieces
* one provides context to anyone who needs it (provider)
* Must wrap content with a provider
* It has two exports, content and a default
* Any descendant of provider can get the context
* Two ways to do this:
* exported context consumer (render prop - function that returns jsx)
* context hook that gives value
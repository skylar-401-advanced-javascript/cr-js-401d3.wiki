* **Testing and deploying react**
* testing pyramid - top is slowest and most expensive, bottom is fastest and least expensive
* top - user acceptance/UI tests
* middle - Integration/DB/API/File System tests
* bottom - Unit tests
* react testing:
* snapshots - make assertions on the exact generated markup
* render testing - similar to snapshots and allows J-Query like inspection
* shallow testing - executes and renders the called/container component
* mounting - telling react to make an instance of a component and doesn't fully render it
* deploying
* npm run build
* put it up on aws s3
* create bucket and upload
* netlify deployment
* set up through gituhb
* find your repo
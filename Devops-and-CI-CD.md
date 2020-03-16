## CI
For our CI process, we used GitHub actions to run the build scripts and the testing scripts which were defined by our frontend and backend teams respectively. This is what we use to allow the merge to occur onto the master branch. 
If you pass all of the tests you can squash and merge your commits provided you have fulfilled all the other conditions to merge. We have implemented this system to ensure that code doesn't accidentally break other code.

## CD
When some code has been merged onto master we run two different build scripts one to deploy the backend and the second to deploy the frontend. This code is pushed onto Azure App service's which will serve the api and the frontend. The link for the frontend is ( https://doto.azurewebsites.net ) and the backend ( https://doto-backend.azurewebsites.net ). The App service will then set the environment variables for the backend service to add the connection string information to connect to the database.
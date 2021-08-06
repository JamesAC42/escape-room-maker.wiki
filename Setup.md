## Stack 

### Front End

- React.js + Redux
- SCSS

### Back End

- Node.js
- Express.js
- Redis
- PostgreSQL

### Setting up the development environment

1. First, you must have the following installed:

    - git
    - node.js
    - npm
    - redis
    - PostgreSQL

2. Clone the repository (or your fork if not a collaborator)
3. Open a terminal and navigate to the root folder
4. Run the command `npm install`
5. `cd` into the directory called `front/` and run `npm install` again.
6. Run the PostgreSQL server and create a database called escaperoom
7. Create a file in the root folder called `pw.json`.
9. Copy and paste the following inside the file, replacing `[username]` and `[password]` with the username and password you created when installing PostgreSQL. (The values must also have quotation marks surrounding them)

```
{
    "username": [username],
    "password": [password]
}
```

10. Create a file in the root called `config.json` and paste the following:

```
{
    "secureSession":false
}
```
11. Create a file in the root called `redisPw.json` and paste the following:

```
{
    "pw":""
}
```

### Running the application

1. Run the PostgreSQL and redis server
2. Open two terminals. In one, navigate to the root folder of the project. In the other, navigate to the directory called `front/`
3. In the root, run `npm run dev`. This starts the web server.
4. In the client, run 'npm start`. This starts the React dev server.
5. In a browser, navigate to `localhost:3001` to view the client application.
6. You can also navigate to `localhost:3501/api/testReq` to make sure the API is running. You should get some foobar JSON.

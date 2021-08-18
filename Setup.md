**How to Deploy**

1. Please install the following before beginning:
    * Node.js 14.17.4 [https://nodejs.org/en/](https://nodejs.org/en/)
    * PostgreSQL 4.26 [https://www.postgresql.org/download/](https://www.postgresql.org/download/)
    * Redis Stable 6.2 [https://redis.io/download](https://redis.io/download)
    * If you plan on making open source contributions, you will also need to install Git for version control [https://git-scm.com/book/en/v2/Getting-Started-Installing-Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

2. After installing all of the above software, download the source code from [https://github.com/JamesAC42/escape-room-maker.git](https://github.com/JamesAC42/escape-room-maker.git) by either of the following methods:
    * Method 1
        1. Open a terminal, navigate to the desired destination folder, and run the command:
        2. `git clone https://github.com/JamesAC42/escape-room-maker.git`
    * Method 2
        1. Visit [https://github.com/JamesAC42/escape-room-maker](https://github.com/JamesAC42/escape-room-maker)
        2. Click the green button that says “Code”
        3. Click “Download ZIP” to download a .zip file containing the source code
        4. Choose where you want to download the file
        5. Extract the contents of the zip folder into the desired directory
3. Open a terminal and navigate to the root directory of the source code that you just downloaded. 
4. Run the command `npm install`
5. Change directories into `front/` and run `npm install` once again
6. Find the PostgreSQL executable that was installed and make sure the service is running

    1. Open the pgAdmin application that was installed along with PostgreSQL
    2. Create a new user when prompted - remember the username and password you create
    3. Expand the tree on the left until you see a node that says “Databases”
    4. Right click `Databases -> Create -> Database`. Give it the name “escaperoom” and click “Save”
    5. Right click the newly created database node under “Databases” called “escaperoom”. Click “Query Tool”. A text editor will appear on the right.
    6. In a separate file explorer, find the project files located in `src/sql/`. There should be 3 files called `CREATE_MAPS.sql`, `CREATE_USERS.sql`, and `CREATE_REVIEWS.sql`.
    7. Open any of the 3 files and copy the text inside to the clipboard. Paste the text into the text editor that you opened in pgAdmin. 
    8. Click the small Play button in the top menu bar above the text editor to run the SQL query. It is labeled “Execute/Refresh (F5)” when you hover over it.
    9. Repeat steps 7 and 8 for the remaining 2 `.sql` files.

7. Create a new file in the root level of the source code called `pw.json`

    1. Type the following text into this file, but replace `[username]` and `[password]` with the username and password you assigned to the user when initializing the PostgreSQL database.

````
{
    "username": [username]
    "password": [password]
}
````

    1. Save the file and close it.

8. Create another file in the same location called `config.json`.

    1. Type the following text into the file:

````
{
    "secureSession":false
}
````

    1. Save the file and close it.

9. Create one more file in the same location called `redisPw.json`

    1. Type the following text into the file, exactly:

````
{
    "pw":""
}
````

    1. Save the file and close it.

10. Find the installation location of the Redis database you installed, ensure the server is running. If not, run the executable called `redis-server.exe`
11. Finally, to run the application:

    1. Make sure that the PostgreSQL and the Redis server are both running. If not, locate their installation executables and run them.
    2. Open two terminals.
    3. In the first terminal, navigate to the root folder of the source code.
        1. Run the command `npm run dev`
        2. The web server is now running on `localhost:3501`
    4. In the second terminal, navigate to the folder named `front/` in the source code
        1. Run the command `npm start`
        2. The React development server is now running on `localhost:3001`
        3. Open a web browser and enter “localhost:3001” into the URL bar. You should see the Escape Room home page render. 
    5. The front and back end of the application are now running and operational. 

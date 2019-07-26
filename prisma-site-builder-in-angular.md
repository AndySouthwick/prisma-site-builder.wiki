# CMS Built on Angular and Prisma GraphQL
1. Clone the project 
2. NPM Install

 ###The corresponding server is found at
[prism cms](https://github.com/AndySouthwick/prisma-cms)

4. [Click to clone server project](https://github.com/AndySouthwick/prisma-cms.git)

####on server project

5. `npm install -g prisma`
6. `docker-compose up -d`
7. `prisma deploy`
8. `prisma generate`
9. `node index.js` or `nodemon index.js`

I'm taking some liberties believing that you have node installed.

After project is running create a user on the gql query gui 
10. got to localhost:4000
11. run this mutation in the GUI `mutation{
  createUser(name: "<NAME OF USER>" email: "<EMAIL FOR USER>" hashed: "<PWD>){
    id
  }
}`

# CMS Built on Angular and Prisma GraphQL
1. Clone the project 
2. NPM Install

 ### The corresponding server is found at
[prism cms](https://github.com/AndySouthwick/prisma-cms)

4. [Click to clone server project](https://github.com/AndySouthwick/prisma-cms.git)

#### On server project

5. `npm install -g prisma`
6. `docker-compose up -d`
7. `prisma deploy`
8. `prisma generate`
9. `node index.js` or `nodemon index.js`

I'm taking some liberties believing that you have node installed.

After the project is running create a user on the gql query GUI 

10. got to localhost:4000
11. run this mutation in the GUI `mutation{
  createUser(name: "<NAME OF USER>" email: "<EMAIL FOR USER>" hashed: "<PWD>){
    id
  }
}`
#### on angular project
12. Copy the created user id and navigate to the page service in the Angular project and paste in as the id variable in the createNewPage function 

`createNewPage (title): Observable<any> {
     return this.apollo.mutate({
       mutation: this.createPage,
       variables: {
         title: title,
        ** id: 'cjygedbef001k0847vi3jd2yx'**
       }
     }).pipe(map(({data}) => data));
  }`

13. Navigate to the localhost:4200/dashboard or the port your Angular app is running on
14. Create a page
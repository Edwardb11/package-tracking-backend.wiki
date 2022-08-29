This is a project made in ExpressJs.

**Technologies:**

* Node(Backend.
* Express.
* Git and GitHub (Version Control).
* JSON Web Tokens.
* Sequelize ORM.
* MySQL (Database).
* Bcryptjs.

## Goal

@Get
```bash
Get packages by user
Get all packages
Get auth

```

@Post
```bash
Save packages by user
Save end user
Register client
Register staff (Administrative page)
```
 
@Put
```bash
Update package status (administrative)
Update the price of packages (administrative)
```


@Delete
```bash
delete staff
Delete packages that have not been picked up 
```

## Run locally

1. Clone the project.

```bash
git clone https://github.com/Edwardb11/package-tracking-backend
```

2. Go to the project directory.
```bash
   cd package-tracking-backend
```
3. Install dependencies.

  ```bash
 npm install
```
4. Setup your ```.env``` file using ```.env.example``` like reference.
To run this project, you will need to add the following environment variables to your ```.env``` file.

```bash
filename: .env
ACCESS_TOKEN_SECRET = jsfgfjguwrg8783wgbjs849h2fu3cnsvh8wyr8fhwfvi2g225
REFRESH_TOKEN_SECRET = 825y8i3hnfjmsbv7gwajbl7fobqrjfvbs7gbfj2q3bgh8f42

```

5. Start the Node server.
```bash
npm start
```
6. Open the development server in ```http://localhost:5000```
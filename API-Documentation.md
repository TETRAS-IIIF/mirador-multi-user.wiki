# Access to the Api Documentation

By default you can access API documentation with
- `login : toto`
- `password : changeme`

You can change this in the `.env` file by setting you own credentials to `SWAGGER_USER` and `SWAGGER_PASSWORD`

# Step by Step tour

## Step 1: Access the API Documentation
### Navigate to the API Documentation:
Open your web browser and go to the URL for the Swagger documentation: `https://arvest-backend.tetras-libre.fr/api`.

### Login :

- Username: toto
- Password: changeme

## Step 2: Understand the Endpoints
### Browse the Available Endpoints:

Swagger organizes endpoints by functionality, with each group representing different features or resources in your API (Auth, link-group-project, Tags etc...).

For each endpoint, you’ll see:
- Description: A brief overview of what the endpoint does.
- Method: The HTTP method (e.g., GET, POST, PUT, DELETE).
- Parameters: Any data or identifiers required for the endpoint (such as IDs).
- Response Examples: Expected responses, including data structure and status codes.

## Step 3: Make a Test Request with Swagger UI

### Create an Account 

- Go to the the [POST] `/link-user-group/user`
- extend it with the left arrow
- click `Try it out`
- change `mail` - `name` - `password`
- Click `Execute`

### Login 
- Go to the [POST] `/auth/login`
- extend it with the left arrow
- click `Try it out`
- Change the `mail` to the `mail` you used on the `Create an Account` section
- Change the `password` to the `password` you used on the `Create an Account` section
- Click `Execute`

The response should display an `access_token`
![image](https://github.com/user-attachments/assets/8e6265af-2e76-48aa-9b38-46a3a99a8255)

###
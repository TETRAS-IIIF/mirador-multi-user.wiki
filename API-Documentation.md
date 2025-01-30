# 📜 API Documentation Table of Contents

## 🔗 [Access to the API Documentation](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#access-to-the-api-documentation)

## 🚶 [Step by Step Tour](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#step-by-step-tour)

### 🟢 [Step 1: Access the API Documentation](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#step-1-access-the-api-documentation)
- 📍 [Navigate to the API Documentation](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#navigate-to-the-api-documentation)
- 🔑 [Login](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#login)

### 🟡 [Step 2: Understand the Endpoints](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#step-2-understand-the-endpoints)
- 🔍 [Browse the Available Endpoints](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#browse-the-available-endpoints)

### 🔵 [Step 3: Make a Test Request with Swagger UI](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#step-3-make-a-test-request-with-swagger-ui)
- ✍️ [Create an Account](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#create-an-account)
- 📧 [Valid Mail Address](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#valid-mail-address)
- 🔐 [Login](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#login)
- ℹ️ [Get Your Information](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#get-your-information)
- 🔄 [Use the API](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#use-the-api)

## ⚠️ [Handle Errors](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#handle-errors)

## 🔗 [How the Routes Are Structured](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#how-the-routes-are-structured)

## 📚 [More Information to Understand the API](https://github.com/SCENE-CE/mirador-multi-user/wiki/API-Documentation#more-information-to-understand-the-api)


# Access to the Api Documentation

By default you can access API documentation at `https://arvest-backend.tetras-libre.fr/api` with :
- `login : api`
- `password : silencerspewmagnetism`

You can change this in the `.env` file by setting you own credentials to `SWAGGER_USER` and `SWAGGER_PASSWORD`

# Step by Step tour

## Step 1: Access the API Documentation
### Navigate to the API Documentation:
Open your web browser and go to the URL for the Swagger documentation: `https://arvest-backend.tetras-libre.fr/api`.

### Login :

Ask to the administrators for access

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

### Valid mail adress

- Confirm your email address by clicking the link sent to your inbox.

### Login 
- Go to the [POST] `/auth/login`
- extend it with the left arrow
- click `Try it out`
- Change the `mail` to the `mail` you used on the `Create an Account` section
- Change the `password` to the `password` you used on the `Create an Account` section
- Click `Execute`

The response should display an `access_token`
![image](https://github.com/user-attachments/assets/8e6265af-2e76-48aa-9b38-46a3a99a8255)

- Add the token into the [Authorize] section at the top right of the documentation 

![image](https://github.com/user-attachments/assets/bc5dd20d-8496-405c-9c9d-f8596d2f89ab)

### Get your informations 

- Go to the [GET] `/auth/profile`
- extend it with the left arrow
- click `Try it out`
- Click `Execute`

### Use the Api
Create a project :
- Go to the [POST] `/link-group-project/project`
- extend it with the left arrow
- click `Try it out`
- Change the `id` to the id displayed by the `auth/profile response`
- Click `Execute`

:1st_place_medal:  you have created your own project ! 

Find another user information : 

- Go to the [GET] `/link-user-group/looking-for-user/{partialString}`
- extend it with the left arrow
- click `Try it out`
- Change the `partialString` to the user's name that you're looking for
- Click `Execute`

Share The project previously created to the user previously found : 

- Go to the [POST] `/link-group-project/project/add`
- extend it with the left arrow
- click `Try it out`
- Change the `projectId` to the project previously created
- Change the `groupId` to the user's userGroup Id that you previously retrieve from the looking for user request
- Click `Execute`

:partying_face: Well done ! 

Use curl to make a request : 

`curl -X GET "https://api-url.com/`\
`-H "Authorization: Bearer your_token_here" `\
`-H "accept: application/json"`


# Handle Errors
If an error occurs, the response will include a status code and error message:

- 400: Bad Request – check parameters or data structure.
- 401: Unauthorized – make sure you’re logged in or include the correct token.
- 404: Not Found – double-check the endpoint and resource IDs.
- 500: Contact support immediately

# How the routes are structured 

Most of the routes are named with this logic : 

if you want to use/impact `entity A` or `B` it's mostly on the road `link-A-B/ActionYouWantToPerform`

# More information to understand the API

Each user on the platform have there own `userGroup`, and this `userGroup` is used to link the `user` to other `entities`. So If you want to share a `media` to another user you need his `userGroupId`


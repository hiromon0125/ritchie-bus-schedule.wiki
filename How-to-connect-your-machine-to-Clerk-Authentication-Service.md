Clerk is an authentication service that we use to rapidly develop auth in our project. They give us simple and easy developer experience to create authentication and authorization for our app and manage sessions. They also have a very generous free tier, and we can use that to help develop for our app.

# 1. Create a new account
Go to https://dashboard.clerk.com/

# 2. Continue to create the application on their platform
1. Fill in application name
2. You can turn on any sign-in method you like(We only use google and email on our production)
3. Continue until you see a dashboard
4. Scroll down the dashboard until you see this box:

<img width="981" alt="image" src="https://github.com/user-attachments/assets/4cc52a6c-7506-4fb8-be2f-0247d42740cc" />

5. Click the clipboard button on the box

# 3. Paste the env variable to env file
1. Open the cloned project
2. Open the .env file
3. Paste the copied text into the file(You can replace the `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SERCRET_KEY`)

# 4. Setup roles(optional but needed if you need management tools)
One feature that we heavily rely on clerk for software security is a management role.
Our app has two completely separate sides. First perspective from the regular user regardless of whether they are signed in or not. Second perspective from the manager's or application maintainer's perspective. The manger is the person that would be responsible for managing the routes and making sure that the buses' schedules are always accurate. 

However, to setup the roles we need at least one user that has higher privilege. In order to create and give the role to that person, you as the developer will have to specifically go into clerk and give the role to that person responsible. Now for regular contributor, like most people reading this page, this is just going to be you, the developer, so that you have access to management features and easily test out highly privileged actions on the app. Follow the instructions below to set this up.

## 1. Create the role with high privilege

* Go to Clerk dashboard and navigate to the project's "configure" tab
* Open "Organization management" > "Roles and Permissions"
* Press "Create new role"
* You should have one role with a key of "admin"(This key is how we identify the role, so make sure you follow this step)
* It doesn't matter what permissions they have, but this is what I gave:
<img width="439" alt="image" src="https://github.com/user-attachments/assets/5a17c821-8bc4-4fcd-b522-e6fbc56901ad" />

* Additionally, you should make a default role that is for the regular user
* Double check that the default role is the non-admin role

## 2. Create an organization

I still have no idea if this is actually needed for the role, but it could get handy when we need to differentiate managers from different bus organization, so I will leave this in.

* Navigate to project's "Organizations" tab
* Press "Create organization"
* Continue filling in any information necessary until you finish creating the organization(Nothing here should change the overall behavior)

## 3. Create an account
You can skip this page if you have already created an account with this project by running the app once with clerk. At the end of this step you should be able to see your account in the "Users" tab; if not, follow these steps.

* Navigate to project's "Users" tab
* Press "Create user"
* Fill in the email, username, and password(remember these for later when you actually test the app)
* Select the organization you created in the previous instruction to "Add to organization"
* Select the higher privileged role in the "Role" 
* Finish creating the account by "Create user"

Alternatively, if you already created an account when testing the app:

* Navigate to project's "Organizations" tab
* Select the organization you just created in the previous instructions
* Navigate to "Members" tab under the organization's name
* Click "Add user"
* Select the user you used to test the app
* Select the manager role with the higher privilege
* Finish by clicking "Add user"

You should know that you can always change the roles of the account in this dashboard, but I would recommend just creating two accounts to test out both perspectives. Once you have followed all of the steps above when you run the project and navigate to the home page of the app, you should see the "manage" button in the header or if you are on mobile, when you open the profile menu there should be a similar button.

You are now officially done setting up the project and are now able to tackle any issues in this project!
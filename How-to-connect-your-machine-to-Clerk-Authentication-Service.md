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

You are now officially done setting up the project and are now able to tackle any issues in this project!


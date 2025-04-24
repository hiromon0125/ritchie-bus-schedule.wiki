> [!NOTE]
> Thanks to @Minkedup we now have a postgres docker instance that can be used instead of supabase.
> Just run `docker compose up`, and you can skip this whole doc.

This project uses supabase as the db to hold all of our data and if you need any interactions with the app, you will need access to the supabase db. Fortunately, Supabase has a free tier and you can use that to test out the app on your local machine while you are editing the code.

> [!NOTE]
> This document already assumes that you have this project cloned on your machine and have node.js installed, so if you haven't already do so now. Thanks!

# 1. Signup for supabase
Go to https://supabase.com and sign up for a new account.

# 2. Create a new project in supabase
![image](https://github.com/user-attachments/assets/e3cf30e4-e190-48d7-a009-e1b224da1091)
1. Click on New project
2. Choose your organization
3. Enter a recognizable project name 
4. Enter a strong password and store them some where safe(you will need this for further steps)
5. Once you filled those info go on to create the project

This is the web editor for your db you can come back to this dashboard to check or confirm everything is working correctly in the db.

# 3. Get the necessary env variable to your db
![image](https://github.com/user-attachments/assets/0dd235f1-5a69-4bc4-9674-f2c397d8ccde)

1. Click on "Connect"

![image](https://github.com/user-attachments/assets/61dcf59a-4027-413f-a2eb-b25d27cb8654)

2. Select the ORM tab on the top of the popup
3. Copy the text

# 4. Edit the environmental folder
1. Open the .env file that was created at the root directory(Run `cp .env.example .env` if you haven't already)
2. Paste the text copied from Supabase web site to the file(You can replace the lines with DATABASE_URL and DIRECT_URL)
3. Make sure you change the `[YOUR-PASSWORD]` to your actual password made previously with the project

# 5. Test your connection
1. Make sure your are able to run the pnpm command(if not run `npm i -g pnpm`)
2. Run `pnpm db:push`
3. Go back to the supabase web side

![image](https://github.com/user-attachments/assets/6cd00c4f-3da6-4374-87cf-af7dc56f7a1f)

4. Navigate to the "table editor" on the left menu
5. Visually check that there is a few empty tables listed

And you are done and ready to move on to setting up Clerk!
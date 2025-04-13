Thank you for your interest in contributing to Richies Bus Schedule! Contributions are what make the open-source community such an incredible place to learn, inspire, and create. Here are a few ways you can help:

## 1. Getting Started

### 1. Familiarize Yourself with the Project

* Check out our [README](https://github.com/hiromon0125/ritchie-bus-schedule?tab=readme-ov-file#tech-stack) for an overview of the project.
* [Coming soon]Explore the documentation to understand how things work.

### 2. Set Up Your Environment

* Clone our repository on your machine
```bash
git clone link
```
* Download [pnpm](https://pnpm.io/installation) on your machine
* Install the required dependencies:
```bash
pnpm install
``` 
* Copy `.env` file
```bash
cp .env.example .env
```

### 3. Connect to free external services
1. [Connect to Supabase DB](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/How-to-connect-your-machine-to-a-supabase-db)
2. [Connect to Clerk Auth](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/How-to-connect-your-machine-to-Clerk-Authentication-Service)
3. [Connect to Redis Cache](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/Connecting-to-Redis-Cache)

<details>
<summary><b>Can I skip this if I am just working on the very small section of the app?</b></summary>
No, this is not optional as pretty much every part of the app is needed for the entire application to work. While we have some CI setup to test the code, this is purely for checking formatting and type errors. This does not prevent us from deploying accidentally malformed page. This could be a different answer if we actually have an automated tests to check our code, but we do not, so visual and manual testing is needed for all features related to every section of this project.
</details>
<details>
<summary><b>Why can't we add testing?</b></summary>
While we can add testing, it is not very practical as we only use them for methods that have many edge cases and intricate requirements about how it should process requests, but this is absolutely not the case for react components. While it could be complex, it usually has one result and most of the time, it just needs to run and produce a single result. This is just one of many reason why, but for a mainly frontend project like this it is not very practical. You can also find more reasons from [the original creator of this tech stack](https://youtu.be/pvBHyip4peo?si=5IBsSC04C-5xXQb_). However, we can't just write some code and push to production and see if it works, so I require every contributor of this project to at least set up the three services above as they are very crucial component of this project, and best of all, you actually can test how these services work in development. 
</details>

### 4. Browse the Issue Tracker

* Look for [good first issues](https://github.com/hiromon0125/ritchie-bus-schedule/labels/good%20first%20issue) to start contributing.
* You can also take on feature requests or bug fixes.

## 2. How to Contribute
### 1. Reporting Bugs
* Use the [issue template](https://github.com/hiromon0125/ritchie-bus-schedule/issues/new?template=bug_report.md) to report bugs.
* Provide as much detail as possible, including steps to reproduce, expected behavior, and screenshots.

### 2. Suggesting Features
* Submit your feature ideas through the [feature request template](https://github.com/hiromon0125/ritchie-bus-schedule/issues/new?template=feature_request.md).

### 3. Submitting Code Changes
* Before starting, check for open issues or create one to discuss your idea.
* Create a new branch for your work:
```bash
git checkout -b your-branch-name
```
Make your changes and write meaningful commit messages:
```bash
git commit -m "Brief description of your changes"
```
Push your branch and create a pull request:
```bash
git push
```

### 4. Testing

* There is an automatic deployment tool that we use to Vercel that can only be triggered by Hiro's commit. Just contact Hiro and he can test your code for you.

### 5. Code Style Guidelines

* We use prettier to style our code, so make sure you run prettier CLI or have the proper extension on your IDE.

## 3. Community Guidelines

* Be respectful and inclusive.
* Use clear and concise language when communicating.
<!--
Read our [Code of Conduct](https://github.com/hiromon0125/ritchie-bus-schedule/wiki/_new#link-to-code-of-conduct).
-->

## 4. Join the Discussion
* Use the [Discussions](https://github.com/hiromon0125/ritchie-bus-schedule/discussions) for any help you need to get started

## 5. Acknowledgments
We appreciate every contribution, big or small. Thank you for helping make Richies Bus Schedule better for everyone! 🚀
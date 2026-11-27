User Manual: Creating a GitHub Repository and Making the First Commit

1. Introduction

This user manual explains how to create a GitHub repository, add a project file, and make the first commit. GitHub is an online platform that helps developers store, manage, and track changes to their project files.

2. Prerequisites

Before starting, the user needs:

1. A computer with or mobile phone internet access.
2. A web browser such as Google Chrome.
3. A GitHub account.
4. Git installed on the computer.
5. Basic computer knowledge.

3. Step-by-Step Procedure

Step 1: Open a web browser

Action: Open a web browser on your computer.

Expected result: The browser opens successfully.

Step 2: Visit GitHub

Action: Enter https://github.com in the browser's address bar.

Expected result: The GitHub homepage appears.

Step 3: Sign in to GitHub

Action: Enter your GitHub username and password to sign in.

Expected result: Your GitHub dashboard appears.

Step 4: Start creating a repository

Action: Click the plus (+) icon and select New repository.

Expected result: The repository creation page opens.

Step 5: Enter a repository name

Action: Type a suitable name in the Repository name field.

Expected result: The repository name appears in the field.

Step 6: Add a description

Action: Enter a short description of the project.

Expected result: The project description appears in the description field.

Step 7: Choose repository visibility

Action: Select Public or Private.

Expected result: Your preferred repository visibility is selected.

Step 8: Add a README file

Action: Select the Add a README file option.

Expected result: The README option is selected.

Step 9: Create the repository

Action: Click Create repository.

Expected result: GitHub creates the repository and displays its main page.

Step 10: Open the terminal

Action: Open the terminal application on your computer.

Expected result: A terminal window appears.

Step 11: Clone the repository

Action: Run the following command, replacing USERNAME and REPOSITORY-NAME with your actual GitHub username and repository name.

git clone https://github.com/USERNAME/REPOSITORY-NAME.git

Expected result: A local copy of the repository is downloaded to your computer.

Step 12: Open the repository folder

Action: Navigate into the downloaded repository folder.

cd REPOSITORY-NAME

Expected result: The terminal is now inside the repository folder.

Step 13: Create a Python file

Action: Create a file named "hello.py".

Expected result: The new Python file appears in the repository folder.

Step 14: Add content to the file

Action: Write the following Python statement in "hello.py".

print("Hello, GitHub!")

Expected result: The Python statement is saved in the file.

Step 15: Stage the file

Action: Run the following command.

git add hello.py

Expected result: Git stages the new file for committing.

Step 16: Make the first commit

Action: Run the following command.

git commit -m "Add first Python file"

Expected result: Git records the changes with the specified commit message.

Step 17: Push changes to GitHub

Action: Run the following command.

git push origin main

Expected result: The committed file is uploaded to the GitHub repository.

4. Screenshot Description

A screenshot should be included showing the GitHub repository after the first commit.

The screenshot should clearly display:

- The repository name.
- The README.md file.
- The hello.py file.
- The commit message "Add first Python file".

This screenshot provides evidence that the repository was created and the first commit was successfully uploaded.

5. Troubleshooting

Common problem: Authentication failed

This error may occur when Git cannot authenticate the user's GitHub account.

Solution:

1. Check that you are using the correct GitHub account.
2. Follow GitHub's authentication instructions.
3. Use a Personal Access Token or another approved authentication method when using HTTPS.

6. Conclusion

Creating a GitHub repository and making the first commit helps beginners understand how to store project files online and track changes. Following these steps makes it easier to manage and share software development projects.
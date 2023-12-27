# **ASSIGNMENT-01**
## Q1: Virtualization 

## 1.Download and install Virtual Box 

STEP 1: Visit the official VirtualBox website: [Virtual  Box](https://www.virtualbox.org/) 

STEP 2: Navigate to the "Downloads" section. 

STEP 3: Download the installer for your operating system (Windows). 

STEP 4: Run the installer and follow the on-screen instructions to install VirtualBox. Once installed, open VirtualBox.

![image](https://github.com/Shreeraksha-senthil/73772114207_React/assets/147336892/8a673747-7367-4a27-93ce-d65fa41824a1)

![Screenshot 2023-12-01 194132](https://github.com/Shreeraksha-senthil/73772114207_React/assets/147336892/250548cd-54a2-4841-8372-df2d44f0157c)


## 2.Download the Ubuntu VM from osboxes.org 

STEP 1: Click this link: [osboxes.org](https://www.osboxes.org)

STEP 2: Open "Virtual Machines" from the menu.

STEP 3: Install Ubuntu 23.10 Mantic Minotaur virtual machine.

STEP 4: Make sure the 64-bit VirtualBox (VDI) version is selected.

![image](https://github.com/Shreeraksha-senthil/73772114207_React/assets/147336892/9e817abe-3727-4762-befc-293fe37f63cb)


## 3.Import the Ubuntu VM in the virtual box by creating a new VM 

STEP 1: Launch VirtualBox.

STEP 2: Press "File" and then "Import Appliance."

STEP 3: Navigate to and choose the downloaded Ubuntu VM (VDI) file in the import wizard.

STEP 4: As you proceed, change the parameters as necessary.

STEP 5: Select "Import" to start a fresh virtual machine (VM) from the downloaded image.

STEP 6: Select the newly imported virtual machine and click "Start" to start it.

![Screenshot 2023-12-01 201624](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/3525ce59-82d2-40fa-a695-f5a86f176b3f)

![Screenshot 2023-12-01 201648](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/021d87e9-913e-4a0d-90c2-fe73bc94d0fc)

![Screenshot 2023-12-01 201712](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/ef80e529-21a4-4428-9eae-d30d11c146b5)

![Screenshot 2023-12-01 201733](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/5e97e458-05db-4293-a0b6-7da9982fb706)

![Screenshot 2023-12-01 201801](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/71db6e2b-6a72-450a-8c9a-126c09ce73b5)


## 4.Take a Screenshot of the Ubuntu Login Screen

![Screenshot 2023-12-14 182306](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/3768a260-d75f-4008-baa6-6823d3388015)

![WhatsApp Image 2023-12-01 at 21 29 39_d54aeb60](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/17974bf4-cb55-47e4-a117-c3ede36394ed)


## Q2: Git + GitHub 

## 1.Install Git in the Ubuntu VM 

STEP 1: Open a terminal in the Ubuntu VM

STEP 2: Use the below commands to install git

        sudo apt update
        sudo apt install git
        git --version 

![WhatsApp Image 2023-12-23 at 19 38 24_8ee3d8d3](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/a973a45e-a322-4d3f-8374-be4e25e24149)

## 2.Create a GitHub Account

STEP 1: Launch a browser in the Ubuntu virtual machine.

STEP 2: Please visit [github](https://github.com).

STEP 3: Select "Sign up."

STEP 4: Enter all necessary information, including your personal email address.

STEP 5: Finish the process of creating an account.

![WhatsApp Image 2023-12-23 at 19 38 46_6594bd54](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/cabe4528-572d-4852-8e6f-8ba10a6d5737)

## 3.Create a Remote Repo in GitHub with the Name as Register_Number

STEP 1: Open your GitHub account and log in.

STEP 2: In the upper right corner, click the "+" symbol and select "New repository."

STEP 3: Put your register number in the repository's name.

STEP 4: Optionally include a description and, if necessary, start with a README.

STEP 5: Navigate to "Create repository."

![WhatsApp Image 2023-12-23 at 19 42 34_c898d5e9](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/7b627d85-55f9-46d5-a3d5-335ce4cd1c97)


## 4.Create a File in the Format Register_Number.txt

STEP 1: Open the terminal and navigate to the directory you want.

STEP 2: Type the commands listed below into the terminal. 

        touch filename.txt
        vi filename.txt

STEP 3: Write the data listed below in the file as soon as the vi editor opens.

a. Name:

b. Department:

c. Year:

d. Register Number:

e. Area of Interest:

STEP 3: Use the given command to display the output 

        cat filename.txt

![WhatsApp Image 2023-12-23 at 19 49 51_33c83b61](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/dfb5f6f9-93ab-4aa6-b377-996b9ee9a25b)


## 5.Add the File to the Staging Area

STEP 1: Locate and Open to your local repository directory.
     
        cd /path/to/your/repository

STEP 2: Use the below command to create a new Git repository.

        git init

STEP 3: Check the Status.

        git status

STEP 4: Use the below commands in the terminal to add the file to the staging area

        git add origin "https://github.com/<git user name>/<git repository name>.git"
        git remote -v
        git config --global user.name <git user name>
        git config --global user.email <email>
        git add .     

![WhatsApp Image 2023-12-23 at 22 32 34_b67de6db](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/0ffad49a-994d-4fea-8293-01aa55285de8)


## 6.Commit the File to the Repo 

STEP 1: Use the command given below to commit the file to repo

        git commit -m "FILE ADDED SUCCESSFULLY"

![WhatsApp Image 2023-12-23 at 22 32 34_8528224f](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c8298c04-94ea-46ad-96d7-88eec9b14591)

## 7.Push the File to the Remote Repo 

STEP 1: Use the command given below to push the file in the repo

        git push origin master

![WhatsApp Image 2023-12-23 at 22 33 10_fdcf1102](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/6c73398e-31b9-4950-9898-08d514259cd1)


## Q3: Jenkins 

## 1.Download and Install Jenkins in the Ubuntu VM

STEP 1: USe the listed commands to download and install jenkins in the terminal

       # Open a terminal in the Ubuntu VM
       sudo apt update
       sudo apt install openjdk-11-jdk   # Install Java (if not installed)
       wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
       sudo sh -c 'echo deb http://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
       sudo apt update
       sudo apt install jenkins
       sudo systemctl start jenkins
       sudo systemctl enable jenkins

![WhatsApp Image 2023-12-23 at 23 12 01_f36324ba](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c59c11ec-a32c-4ccf-a423-752764d67b86)


![WhatsApp Image 2023-12-23 at 23 12 53_1c8eca48](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/208404c1-d9b4-463c-8ce2-8cc4fe5b091b)


![WhatsApp Image 2023-12-24 at 11 11 31_9c687b93](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/339198e5-6921-408b-966a-09706e695ada)


## 2.Configure Jenkins with Your Register Number User Name

STEP 1: Open a browser, then type http://localhost:8080 into it.

STEP 2: Jenkins can be unlocked with the original admin password by following the on-screen instructions.

STEP 3: Use this to get the original admin password.

        sudo cat /var/lib/jenkins/secrets/initialAdminPassword  //is the code to copy.

STEP 4: Install the required plugins on Jenkins and set up an admin user account with your registration number as the login.

![WhatsApp Image 2023-12-24 at 11 11 59_7b3aa3b1](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c22ae97f-a439-43e3-b189-f9f4e7adaf83)

## 3.Create a Freestyle Project 

STEP 1: Enter Jenkins and log in.

STEP 2: In the Jenkins dashboard, select "New Item".

STEP 3: Type REGISTER_NUMBER_CI_JOB as the name.

STEP 4: Select the "Freestyle project" option and press "OK."

STEP 5: Within the project setup:

a.Include a construction step: run a shell.

b.Fill out the command box with:

        echo "Register Number: YOUR_REGISTER_NUMBER"

STEP 6: Conserve the configuration.

![WhatsApp Image 2023-12-24 at 16 31 11_5ca1d4c7](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/0297d3ae-ee58-4beb-bd8a-4a2ecbf7d4b7)

![WhatsApp Image 2023-12-24 at 16 32 30_b48fbb02](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/59b24f2a-8606-403c-80df-0eade2551545)


## Q4: Create react app 

## 1.Create a Basic React App 
       
        npx create-react-app my-react-app
        cd my-react-app

![WhatsApp Image 2023-12-24 at 15 41 29_d1bb9881](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/91de4fd0-d169-409a-bb33-9486db8557ef)

![WhatsApp Image 2023-12-24 at 15 41 49_30068f02](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/aa921e0c-2af4-492e-a85e-4c34635dc963)


## 2.Edit the App to Display Details

STEP 1: Open the src/App.js file in your preferred text editor.

        import React from 'react';
        import './App.css';

        function App() {
        return (
        <div className="App">
        <br /><br />
        <table>
          <thead>
            <tr>
              <th colSpan="2">
                <br /><br />Student Profile<br /><br />
              </th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Name</td>
              <td className="area">SHREERAKSHA T S</td>
            </tr>
            <tr>
              <td>Register Number</td>
              <td className="area">73772114207</td>
            </tr>
            <tr>
              <td>Department</td>
              <td className="area">Computer Science and Engineering</td>
            </tr>
            <tr>
              <td>Year</td>
              <td className="area">3rd Year</td>
            </tr>
            <tr>
              <td>Area of Interest</td>
              <td className="area">Web Development and Testing</td>
            </tr>
          </tbody>
          </table>
          </div>
          );
          }

          export default App;

## 3.Test the App Locally and Take a Screenshot 

STEP 1: To reun this use the below command 

        npm start

STEP 2: Browse to http://localhost:3000 in your open browser.

STEP 3: Check to see if the app shows the student information.

 
![WhatsApp Image 2023-12-27 at 19 41 56_e2368e7e](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/7abef2a8-e023-4d1d-965c-cd53bf890550)

![WhatsApp Image 2023-12-24 at 15 33 40_b1c5f497](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/e75d2955-efd6-433b-a864-64551bbbdd48)


![WhatsApp Image 2023-12-24 at 16 11 30_821f3341](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/b626ad1a-62d9-45a3-bad8-39435f4c5637)

## 4.Deploy the App to GitHub Pages

STEP 1: To Install gh-pages package as a development dependency

        # Install gh-pages package as a development dependency
        npm install gh-pages --save-dev

        # Add homepage property to package.json
        # Replace "username" with your GitHub username and "repository-name" with your repository name
        # Example: "homepage": "https://username.github.io/repository-name"

STEP 2: Add the following scripts to the package.json file.

        "scripts": {
        "predeploy": "npm run build",
        "deploy": "gh-pages -d build",
        // other scripts...
        }

STEP 3: Deploy the app to GitHub PageS

        npm run deploy

![WhatsApp Image 2023-12-26 at 20 52 55_8358150f](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/e77caaa3-159b-4c19-a476-da024b034b39)

![WhatsApp Image 2023-12-26 at 20 59 59_4b2185ff](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/c34c1962-e60b-49a6-ae4d-92d2632bbf1b)


## Q5: Deploy the app in Github Pages via Jenkins 

## 1.Create a New Freestyle Job in Jenkins 

STEP 1: Enter Jenkins and log in.

STEP 2: In the Jenkins dashboard, select "New Item".

STEP 3: Type REGISTER_NUMBER_REACT_JOB as the name.

STEP 4: Select the "Freestyle project" option and press "OK."

![WhatsApp Image 2023-12-26 at 21 06 46_b1bc876c](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/dcb03ce2-f879-432b-a0e6-78b9095314e5)

![WhatsApp Image 2023-12-26 at 21 07 15_37de598a](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/2b7657cb-acc8-499d-8bf5-2e1fc442ab9c)


## 2.Automate the Deployment of the Code in the Jenkins Job

STEP 1: Visit to the configuration of the job

STEP 2: Choose Git under "Source Code Management" and enter the repository URL.

STEP 3: You can select whether to build on code changes or on a periodic basis in the "Build Triggers" section.

STEP 4: Add a build step to the "Build" section:

        npm install
        npm run deploy

STEP 5: This assumes that your package.json file has the necessary scripts for deployment.

![WhatsApp Image 2023-12-26 at 21 37 50_0efb0d8f](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/d82e5a27-a802-4e87-8d4a-c482a564d5ce)


![WhatsApp Image 2023-12-26 at 21 38 19_1d59d171](https://github.com/Shreeraksha-senthil/73772114207/assets/147336892/04efd0e9-5a17-4258-ab7b-52d58a431756)


## Q6: Video Creation Assignment

GOOGLE DRIVE LINK: [Click](https://drive.google.com/drive/folders/1eaOVEZWI1OeAglkHUFt153y0TCpNK2rs)

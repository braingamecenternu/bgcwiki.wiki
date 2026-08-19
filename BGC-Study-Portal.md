# What is the portal? 

The [Brain Game Center (BGC) Study Portal](https://braingamecenter.org/) is a powerful study management tool developed and used for most studies conducted in our lab. The BGC Study Portal communicates with our secure servers where participant data is stored allowing us to track their daily progress during active studies. Researchers using our study portal for their research will have access to the following features:

* A dashboard containing high-level information about the number of participants in the study, how many are active vs inactive, and how many have completed their sessions 
* View information about the participants involved in the study, such as their logging name, study status, condition, sessions completed, and much more.  
* Creating server codes. 
* Access to scoring assessments with detailed instructions **(coming soon)**
* View detailed analytics about each participant’s performance **(coming soon)**
* Export data collected with BGC software to a CSV **(coming soon)**
* Create and configure your own study protocol **(coming soon)**

## Adding Users to the Interviewer App
1. Navigate to the BGC Portal:https://ucrbraingamecenter.org/
2. From the main menu, select User Management, then click Add User.
3. Enter the user’s email address. Under Permissions, select the appropriate role: Scoring Interviewer or Scoring Reviewer
4. After the user is added, they will receive an automated email from AWS prompting them to set their password. The user must complete this step before logging in.
5. Once the password is set, the user can log in to the Interviewer App using their email and password at:
https://actinterviewer.braingamecenter.org/login

## Anonymous Server Codes 

### Adding Passwords
To add a password to an anonymous server code, the protocol file must be edited manually. Add the following text to the protocol file and replace the example password with the password you would like to use:

`"Env": {`

    "Password": "write what you want password to be"

`},`

This protocol file includes an example where the password is set to go1 for Session 2: [Saving_Memo.json](https://github.com/user-attachments/files/27499125/Saving_Memo.json)

## Duplicating a Study 

As of July 26, 2024, we have introduced a feature that allows you to duplicate an existing portal setup by a programmer. This duplication includes all associated conditions, protocols, and server codes. Initially, only the person duplicating the portal will have access; additional team members can be added later. Please note that if your study requires a user-facing registration page, a programmer will still need to set this up. To duplicate a study on the portal, follow these steps:

1. Log on to the [BGC portal](https://ucrbraingamecenter.org/login)
2. Navigate to "Duplicate Study" of the left side panel 
3. Select the study you are trying to duplicate from drop down menu
4. Name the new study 
5. Give the new study an acronym 
6. Give the new study a new upload directory
7. Select "Submit"
8. Confirm that you see the study you created under active studies 

Audrey or a programmer will need to follow these steps:

1. Log in to AWS and navigate to bgcgamfiles → PART/ → Studies/. 
2. Create a new folder using the acronym for your new study.
3. Go to the study you duplicated, and download all the batteries, conditions, and protocols from each corresponding folder. You will need to download each file individually.
4. Organize the downloaded files into separate folders, ensuring the folders are named exactly as follows (without slashes):
   * Battery
   * Conditions
   * Protocols
5. Once the folders are ready, upload them to the new folder you created in step 1.

## Resetting Profiles 
Details instructions regarding how to reset user profiles can be found [here](https://docs.google.com/document/d/1IP43qO19qn3hqHD9GTtt6jl3N5hWqxLJAtmiHPFuH_g/edit?usp=share_link).

## Randomization

Each study uses a matrix of conditions, where each condition has a counter tracking the number of assigned participants. When assigning a participant, the system:
1. Identifies the lowest-count conditions
2. Randomly selects among them
3. Assigns the participant and increments the counter

Randomization can also occur in two stages:

* Participants are first assigned to a main condition
* Then randomized within its sub-conditions

### Balancing Logic
* The system prioritizes least-filled conditions, so they become balanced over time 
* Higher-count conditions are skipped until others catch up

#### Example:
If A = 5, B = 5, C = 6 → next assignment goes to A or B, not C

### Adding Conditions
* New conditions start with a low count
* They are prioritized automatically until they catch up
* Manual adjustments can speed up or smooth balancing if needed

### Dropout
* Dropout is not factored into randomization
* Counters reflect assignments, not completions / dropped participants 
* Rebalancing (if needed) must be handled separately

## Scoring

The portal provides tools for scoring a variety of assessments. Currently, it supports scoring for the following tasks:
* Boston Naming Test – https://drive.google.com/file/d/1DYo6EtEvwbn8M8WRky1DXVa9pACm3jTK/view?ts=699dba8d
* Complex Figures – https://drive.google.com/file/d/1wewmC_Br_Oq586fZ1m8kMlKsdEwijTo0/view?ts=699dbac0
* Word List – https://drive.google.com/file/d/1c3b3ZZ6zX0tUwvmuWaQwj--OqOyT5F3e/view?ts=699dbab7

# Portal Requests

* If you have a portal request, please create a ticket using [Mackenzie’s Portal Request Template](https://bgc.youtrack.cloud/articles/PORTAL-A-18/Template-for-Portal-Request-Tickets) and assign it to her in YouTrack. This step is critical because without assignment, the request may not be seen or completed.

* Mackenzie reviews tickets at the beginning of each day, so there is no need to send a direct message on Slack to notify her unless it is urgent.

* For urgent requests, message both Katherine and Mackenzie directly on Slack.

* Graduate students should use the [Tech Needs Agenda](https://docs.google.com/document/d/1qFvhqk7B9eEfYSAORjg6oTqAptGs96BRmXSNGqI_SHs/edit?usp=sharing) to get support with creating tickets if needed.

# Creating Server Codes

Creating server codes requires a high level of attention to detail. Every part of the process should be checked carefully before a code is finalized, as even a small mistake or incorrect entry can cause the server code to fail or create unexpected issues. When following the instructions below, take the time to verify each detail to help prevent errors and ensure that the server codes are created correctly and reliably.

## Before Creating Your Code

Before creating your server code, test each individual battery on PART Next using the device(s) the code is intended for. During testing, ensure each battery is functioning exactly as specified. Only move on to server code creation once you have confirmed each battery is working.

## Creating Your Code

Follow the instructions below to create your server code. Edits should only made to the fields specified below.

**Open the Portal**
1. Log into the BGC Portal
2. Click “Server Codes” from the column on the left
3. At the top of the screen, click the “CREATE CODES” button.

**Study Settings Page**
1. Edit the following fields:
    * **Study Name:** Type in your server code in ALL CAPS with no spaces
    * **Upload Directory:** In all caps with no spaces, type in your upload directory using the the format of SERVERCODE_YYYY_MM

        `Example: GILTDUTCHTEST_2026_08`

2. Check off “I have my own battery files to upload”
3. Click the “Upload Batteries” button to move to the next page

**Upload Batteries Page**
1. Drag in ALL batteries that will be used for your server code. This includes sub-batteries.
2. Click the “Session Elements” button to move to the next page.

**Session Elements Page**
1. Edit the “End” Element
    * Click the pencil icon to the right of the End element
    * In the instructions section, type the following text: Congratulations on completing your session! Click Quit to exit.
    * Check off “Show Quit Button”
    * Click Finish Edit
2. Create a new element for a battery
    * Click the “Add element” button
    * Leave the element type set to “Battery”
    * Click on the pencil icon next to your new battery element
    * Select a battery from the dropdown
    * Click Finish Edit
3. Repeat the above instructions until ALL the batteries you uploaded have been created into elements.
4. Click the “Sessions” button to move to the next page.

**Sessions Page**

On this page, you will use your session elements to build each individual session under your server code.
> Note: You must build a session for EACH corresponding session within your server code, even if each session is the exact same. For example, if you are creating a server code with 10 sessions of the same complex corsi battery, you will create 10 sessions on this page.
1. Creating Session 1
    * Click the Pencil icon next to Session 1
    * Click “Add Element” and use the drop down to select which element you would like to add. 
> Note: Do not change the number under the “How Many?” section. Instead, if you would like a certain battery to run more than once, add it in again as another session element to repeat it.
    * Repeat the “Add Element” process till all components of your session have been included.
    * The order of your session elements is the order in which they will appear when played. If you need to re-order your session elements, use the up and down arrows to shift the order.
    * Once you are done, click “Finish Edit”
2. Adding more sessions (if required)
    * If your server code has more than one session, click “Add Session” and repeat the instructions above until you have created all the sessions needed
3. Click the “Protocols” button to move to the next page.

**Protocols Page**
Unless you are creating a complex set of server codes for a large study, you will only require one protocol. Follow the instructions below.

1. Click the Pencil icon next to Protocol 1
2. Edit the name to be the title of your server code.
3. Edit the description to briefly describe what your server code consists of.
4. If you have more than one session, add in the rest.
    * Click the “Add Session” button and select the appropriate session from the drop down.
    * Repeat until you have added in all sessions. DO NOT touch the “How Many” section.
    * If done properly, your protocol should include all the sessions you previously created in successive numerical order.

> Note: Contrary to what the portal says, adding in the same sessions multiple times DOES NOT work. This is why, during your Session creation, you were instructed to create separate sessions even if they are the exact same.

5. Once done, click “Finish Edit”, and then click “Conditions” to move to the next page

**Conditions Page**
1. Click on the Pencil icon next to “Code 0”
2. In the server code box, delete “code0”, and enter in your own server code in all lower-case, with no spaces.
3. Add in a short description of your server code.
4. IF your server code includes auditory tasks, check off “Require Max Volume”
5. Click “Finish Edit”
6. Click “Submit”

## Post-Server Code Creation
After you have created your server code, there are a few things you must do.

1. Confirm your server code was created.
    * Under the Server Code page of the portal, click “View Codes”
    * Go to the last page and check that your server code now appears.
2. Confirm that your server code works as intended.
    * Download BGC Next and play through your ENTIRE server code to confirm that there are no bugs and there were no issues during its creation.
3. On AWS, open up the server code’s Upload Directory and check that all the logs were created and uploaded without issue.
4. Once you have confirmed it works as intended, add it to the Master BGC Science Server Code list.
    * **Column A:** Enter the date you created it
    * **Column B:** Enter the study or who it was created for
    * **Column C:** Indicate whether it is for an active study or if it is a test code
    * **Column D:** Enter the study date range or indicate it is a test code
    * **Column E:** Enter in your server code
    * **Column F:** Describe the components of your server code (how many sessions/what is in each session)
    * **Column G:** Enter in the server code’s Upload Directory.




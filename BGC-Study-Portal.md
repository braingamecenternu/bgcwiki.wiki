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
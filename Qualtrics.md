# How to add a Second Signature via Retake Link
Retake links in Qualtrics allow a submitted survey response to be reopened and edited. This feature is particularly useful for our lab procedures, which require a second signature from the experimenter after the participant has completed their portion. This guide outlines how to generate and use a retake link, how to automate email notifications to the BGC email account, and how to ensure the experimenter's section is hidden from the participant.
<br> <br> For more information, visit: https://www.qualtrics.com/support/survey-platform/data-and-analysis-module/retake-survey-link/#IssuingLinks

## Setting up a Retake Link
Navigate to the Workflows tab of your survey. Create a new workflow and select ‘Started when an event is received’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 36 37 PM" src="https://github.com/user-attachments/assets/8f04d257-525a-4157-862d-ba558f20187f" />

Select the ‘Survey Response’ event.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 37 39 PM" src="https://github.com/user-attachments/assets/a7ddb031-9393-487a-80d9-fed8f9473248" />

Choose the types of responses that will trigger the workflow. See types of survey response events for more information about these options. Most of the time, you’ll choose Newly created responses.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 38 06 PM" src="https://github.com/user-attachments/assets/0f5b5aae-f299-4b54-8b1a-d26c9945aaac" />

Click finish and then click the plus sign (+) and select ‘Add a condition’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 38 22 PM" src="https://github.com/user-attachments/assets/333e0743-fd1b-46fd-ac82-70fc1bb3804e" />

Create a condition for ‘Embedded Data Q_URL doesn’t contain Q_R’.
> Note: Adding this condition ensures that only the original survey response prompts a retake link by checking that the URL associated with this response doesn’t contain the retake tag. Without this condition, the respondent will also receive this email workflow after they take their retake link survey.

<img width="550" alt="Screenshot 2025-05-05 at 3 38 40 PM" src="https://github.com/user-attachments/assets/30a87488-877c-4b18-8533-229d066d300f" />

Navigate to the Distributions tab of your survey. Select Anonymous Link and click Copy survey link to copy the anonymous link for your survey. Return to the Workflows tab and select the workflow you created earlier.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 39 03 PM" src="https://github.com/user-attachments/assets/8e72ea54-15b6-439d-89e5-9ca5e0c3dfba" />

In the workflow, click the plus sign (+) and select ‘Add a task’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 39 19 PM" src="https://github.com/user-attachments/assets/28b0ed47-13c4-4b48-9b42-946f5d350076" />

Choose the email task.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 39 33 PM" src="https://github.com/user-attachments/assets/9c389fff-2b27-45f9-ae88-cd7fc13e627e" />

Paste the anonymous link into the body of the email. Be careful that you don’t paste in a hyperlink here! This can prevent you from properly editing your link. If your anonymous link is blue and clickable, then highlight the text and click the break hyperlink icon.

Append ‘?Q_R=’ to the end of the URL.
> Example: If the URL was brandid.qualtrics.com/jfe/form/SV_1234567890, then the link is now brandid.qualtrics.com/jfe/form/SV_1234567890?Q_R=

<br> <img width="500" alt="Screenshot 2025-05-05 at 3 39 58 PM" src="https://github.com/user-attachments/assets/bea8305c-b5ec-4022-bdb1-60fca7344a82" />

Place your cursor after the equal sign in your URL and click the piped text icon {a}. Hover over Response and select ‘Response ID’.
> Example: After selecting Response ID, your link should look like this: brandid.qualtrics.com/jfe/form/SV_1234567890?Q_R=${e://Field/ResponseID}

<br> <img width="500" alt="Screenshot 2025-05-05 at 3 41 02 PM" src="https://github.com/user-attachments/assets/3c49d87f-c043-4c32-af6f-dfc5b4b8170b" />

If you want the retake link response to replace the original response, append ‘&Q_R_DEL=1’ to the end of the link, after the Response ID piped text. If you want to keep the original response, skip this step.
> Example: If you wanted the retake to replace the original response, your link would look like this: brandid.qualtrics.com/jfe/form/SV_1234567890?Q_R=${e://Field/ResponseID}&Q_R_DEL=1

<br> <img width="500" alt="Screenshot 2025-05-05 at 3 42 10 PM" src="https://github.com/user-attachments/assets/2d86f1c8-4665-4281-888b-dda7b97a3f2c" />

Finish setting up your email task. Be sure to include some text other than the link as the BGC’s email account will flag it as spam and it will not appear in the inbox. When finished, click ‘Save’.

The individual who receives the email task will be provided with a link that opens the original survey response, allowing them to review the submission and add their signature.

## Displaying Certain Content During Retakes
Once you’ve finished building your survey questions, navigate to the Survey flow. Click ‘Add a New Element Here’ and select ‘Embedded Data’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 42 41 PM" src="https://github.com/user-attachments/assets/b0e3fcbb-d5ab-4d93-b840-9464155d3977" />

Add the field ‘Q_URL’. Move your embedded data element to the top of your survey flow and click ‘Apply’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 43 02 PM" src="https://github.com/user-attachments/assets/3823f725-b6e1-4047-a226-1e6cbc6a4cc3" />

In the survey builder, find the question that you want to only appear during retakes. Under Question behavior, select ‘Display logic’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 43 18 PM" src="https://github.com/user-attachments/assets/23353f01-606b-4155-bde8-bce72fc1b687" />

Choose ‘Embedded Data’ to base the logic on. Enter ‘Q_URL’ as the embedded data field. Select ‘Contains’ as the operator for your logic and enter ‘Q_R’ as the embedded data value.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 43 44 PM" src="https://github.com/user-attachments/assets/409531d2-0148-40b1-9be3-d27e79f51bf1" />

Click the plus sign ( + ) to add a second logic condition. Make sure the logic conditions are separated by ‘Or’. Create a condition for ‘Embedded Data Q_URL Contains Q_R_DEL’ and click ‘Save’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 44 09 PM" src="https://github.com/user-attachments/assets/f979b627-1e9a-427a-936d-abbfce76ef40" />

# How to automate Subject ID Assignment and timed survey exit in Qualtrics
This protocol walks through how to set up your Participant Info Sheet and configure your Qualtrics survey to automatically assign Subject IDs and end the survey after displaying the ID for 5 seconds. This setup helps prevent participant error and ensures each Subject ID is uniquely assigned and recorded.

## Setting up your Participant Info Sheet
Make sure that the Participant Info sheet has its header ONLY on the first row. If the top two rows are merged, qualtrics will not be able to identify the subject IDs and mark off the ones that have been used.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 44 41 PM" src="https://github.com/user-attachments/assets/06889b60-73d5-4f8b-946c-08fa574aa4d8" />

Make sure there is a column designated for if the participant ID has been assigned. The code will need to make note of the subejct IDs that have been used in order to assign the next one. In the Assigned column, put 'N' next to every Subject ID. Once it is assigned, it will be marked with a 'Y'.

On your participant info sheet, Navigate to ‘Extensions’ and ‘Apps Script’. Remove the existing text and add in this block of code from [Automating ID assignment_scripts](https://docs.google.com/document/d/1pyKv1pmG8Sw6tdjoc6pbqdqYSpbyuMZzWpeOjdWHRKQ/edit?usp=sharing) and paste it in. Select ‘Save project to drive’ and then ‘Deploy’ and ‘New Deployment’. Select the Gear icon and select ‘Web-App’. Make sure ‘Anyone’ has access. Click ‘Deploy’
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 44 52 PM" src="https://github.com/user-attachments/assets/30b0933b-4049-45f1-99a3-e7432a6eedc4" />

Copy the Web app URL and save it  — we will need it later. Close out of Apps Script and keep the participant sheet open.

## Setting up Qualtrics
Navigate back to the consent form and create a separate block below the main portion. Add a question and select the “Text/Graphic” question type. Add in the text: 

> “Thank you for completing the survey! Your Subject ID is: ${e://Field/SubjectID} Please save this ID for your records.” 

Once you’ve finished building your survey questions, navigate to the Survey flow.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 45 27 PM" src="https://github.com/user-attachments/assets/c5164d62-df55-4771-86b8-91b0ba3e7d47" />

Click Add a New Element Here and select Embedded Data. Set ‘SubjectID’ as the new field. Select ‘Move’ and drag the embedded data block to the top — above the consent form block. 
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 46 05 PM" src="https://github.com/user-attachments/assets/f9603734-b46d-4b7d-9380-035aae6fbf3b" />


Click Add a New Element Here and select Web Service. Drag the Web Service block above the embedded date block. Insert the Google Script Web-App URL into the URL section and select ‘Test’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 46 21 PM" src="https://github.com/user-attachments/assets/f5107d31-1e5b-47ca-81f8-09a8f0e1a125" />

Once you hit ‘test’, it will show you fields to select as embedded data. Select SubjectID. Check that an example value has been populated. If it does, select SubjectID and add the embedded data.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 46 40 PM" src="https://github.com/user-attachments/assets/777e62fc-78e4-41f3-ba3a-9bb8a69feed1" />

Select ‘Apply’ in the bottom right corner. Go back to the survey builder and select ‘Publish’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 47 17 PM" src="https://github.com/user-attachments/assets/1710da02-fd5f-4562-b4db-b3576af785ab" />

## Timed Survey Exit
Navigate to the SubjectID block in the consent form and select the question block. Navigate to ‘Question Behavior’ and select ‘JavaScript’. 
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 48 10 PM" src="https://github.com/user-attachments/assets/edd4f2e6-558b-4480-a11a-ed589e6f81ac" />

Open [AutoEnd_QualtricsJS](https://docs.google.com/document/d/15qauk2DGyPmv91sflo40oqDUxnSN8e_CAGSsrlTq9xI/edit?usp=sharing) and paste the code into the JS window that appears. Click ‘Save’.
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 48 24 PM" src="https://github.com/user-attachments/assets/f9133525-ee91-47b9-afe0-66c13fadb985" />

Your survey is now ready to go! To test it, open an incognito window and use the anonymous link to fill out the form. It will be successful if: the next Subject ID available is displayed, the subject ID screen pushes you to the end of the survey after 5 seconds, and the SubjectID used is marked with a ‘Y’ in the participant info sheet. 
<br> <img width="500" alt="Screenshot 2025-05-05 at 3 48 49 PM" src="https://github.com/user-attachments/assets/8776ed13-990d-4089-a09a-6aa48feee4a0" />



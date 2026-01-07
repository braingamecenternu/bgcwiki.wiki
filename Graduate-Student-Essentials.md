# Accessing Google Workspace 

As a graduate student, please note that your northeastern.edu email address does not grant access to Google services such as Drive, Docs, and Slides. Instead, you should use your husky.neu.edu email address for these services. Your password remains the same as for your northeastern.edu email.

Here is an example of the email addresses:

* Northeastern Email: gamez.ma@northeastern.edu
* Google Workspace Email: gamez.ma@husky.neu.edu

# Free Printing

For general information about campus printing, please refer to this [link](https://coe.northeastern.edu/computer/general-resources/printing/). As a graduate student, you are allocated $120 of free printing credit each semester. To print documents, upload them through the designated [site](https://papercut.northeastern.edu/user). You can then collect your print job at any PaperCut print station across campus. You can also [print directly via email](https://service.northeastern.edu/tech?id=kb_article&sysparm_article=KB0013831&sys_kb_id=2ee1725647112ed021a92501e36d4349&spa=1) or check out [other printing options listed here](https://service.northeastern.edu/tech?id=kb_article_view&sysparm_article=KB0013844&sys_kb_id=2e4fd78bc3e4e290d3101c5ce0013180#mcetoc_1fia2fa6r1q).

# Discovery/Explorer: How to Access Lab Storage

What is it? [Explorer](https://rc.northeastern.edu/2025/04/30/all-about-explorer-and-the-new-h200-gpus/) (formerly Discoverly) is a High Performance Computing (HPC) Cluster to which we have access as Northeastern Gradutate students. Main use cases are:

* Running heavier processes (e.g., fMRI analyses)
* Project and data archive

The [Open OnDemand](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Food.explorer.northeastern.edu%2F&data=05%7C02%7Cz.primack%40northeastern.edu%7C2dec56163410483a705e08ddfc483b9a%7Ca8eec281aaa34daeac9b9a398b9215e7%7C0%7C0%7C638944109356275492%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=fjPJ8PCZnNLeTMAkM%2BlLuW4NdtpfuOtxCksilUosXPQ%3D&reserved=0) website provides graphical interface to many applications (shell, Jupyterlab, R, MATLAB, etc).

[Here](https://rc-docs.northeastern.edu/en/explorer-main/best-practices/transition.html) is the quick start guide to Explorer. Northeastern Research Computing folks have pretty good documentation.

For our lab, we have 2 storage spaces (“PI-owned partitions”) on the cluster:
* /projects/BGC – to be used for ongoing projects 
     * Put projects in /projects/BGC/projects/
     * Additional /projects/BGC/ directories available for reusable process helpers (e.g., /projects/BGC/container_images/)
* /projects/SoundMindCollaboratory – to be used to as an archive and long-term storage for inactive projects
     * Before storage, project directories should:
          * Have a README.txt file that explain the contents of the directory
          * Be compressed/zipped for data storage
          * Zip file should be named such as project_name_fullProjectDirectorySize.zip
* For Cluster assistance: 
     * Email [rchelp@northeastern.edu](mailto:rchelp@northeastern.edu) for dedicated cluster help
     * Go to RC office hours for general help, held every:
          * Wednesday from 3-4 EST: [link for Wednesday Office Hours](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fnortheastern.zoom.us%2Fj%2F92041124566&data=05%7C02%7Cz.primack%40northeastern.edu%7C7f03e7174c314260679608ddfc49e167%7Ca8eec281aaa34daeac9b9a398b9215e7%7C0%7C0%7C638944116421408686%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=Ch6Sy1kM2ymjIcigsAwI76CtgGyKrUf6UITw%2FlnpoQY%3D&reserved=0)
          * Thursday from 11-12 EST: [link for Thursday Office Hours](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fnortheastern.zoom.us%2Fj%2F94304265138&data=05%7C02%7Cz.primack%40northeastern.edu%7C2dec56163410483a705e08ddfc483b9a%7Ca8eec281aaa34daeac9b9a398b9215e7%7C0%7C0%7C638944109356332455%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=PLhRDbEUCe6Me2CJ5IvJQO%2F%2FM8zI5xYYykfld9Ehid8%3D&reserved=0)
* For cluster access, ask RC-help (above) – they will likely ask the that the PI grant access via the following instructions:
     * “To add members to your project, you must be on a node in the short partition. You can start an interactive session there with:
srun -p short --constraint=ib --pty bash
The command to add members is:
project <project_name> add members <username1,username2,...>
For detailed instructions on how to add users to the group, please refer to our documentation at:
[https://rc-docs.northeastern.edu/en/explorer-main/managingprojects/index.html](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Frc-docs.northeastern.edu%2Fen%2Fexplorer-main%2Fmanagingprojects%2Findex.html&data=05%7C02%7Cz.primack%40northeastern.edu%7C2dec56163410483a705e08ddfc483b9a%7Ca8eec281aaa34daeac9b9a398b9215e7%7C0%7C0%7C638944109356349397%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=FtPvOtNcFAOjt29iKCUTq3uCIppldJPazy4ePUGM3Ic%3D&reserved=0)”
         * Your username is the same as your email (without @...)
     * After RC-help or PI has granted access to the cluster, it may take 3ish hours to activate.
         * If it is not working, try restarting the web server via:
[OOD](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Food.explorer.northeastern.edu%2Fpun%2Fsys%2Fdashboard&data=05%7C02%7Cz.primack%40northeastern.edu%7C2dec56163410483a705e08ddfc483b9a%7Ca8eec281aaa34daeac9b9a398b9215e7%7C0%7C0%7C638944109356691274%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=lCqeHKe5sYHCPBTDfkcDjYBqnBWcxTebrUxrJIGx1lI%3D&reserved=0) → Sign-in (if not already signed in) → Help (Question mark)→ Restart Web Server

# HippocampOS

HippocampOS is the Mac Studio 3 Ultra we acquired in Spring 2025. It is currently next to Quentin’s desk in the ISEC 6th floor Bullpen. 

[Here](https://docs.google.com/document/d/1NIlu0C3aYVIIYblYcmcikNMjcEC2P0T1y3IRR2vLMUU/edit?usp=sharing) is a link to the general documentation.

# Poster Printing

1. Psychology Department – Nightingale Hall: head to NI 125 and an administrator can direct you to the printer (and provide a USB if you do not bring your own; Cloie also has a key and a USB if going after hours). 
Bring an adapter if your computer does not have a USB port – you can [rent them from Snell library](https://service.northeastern.edu/tech?id=sc_category&sys_id=b805ea7fdb45cdd0ca10819b13961934&catalog_id=-1) if needed (no cost with Husky ID). This is by far the best option for graduate students and staff but is not available for use by RAs (hence, all other options listed are *backups*).
* Cost: Free
* Paper quality: Best (glossy)
* Size limit: None
For additional instructions, see also: the [NEW_PosterPrinterGuide](https://northeastern.sharepoint.com/sites/PsychologyGraduateProgramandStudents/Shared%20Documents/Forms/AllItems.aspx?csf=1&web=1&e=mLp2Zt&ovuser=a8eec281%2Daaa3%2D4dae%2Dac9b%2D9a398b9215e7%2Cdobias%2Ec%40northeastern%2Eedu&OR=Teams%2DHL&CT=1753722599795&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiI1MC8yNTA3MDMxODgwOSJ9&CID=0143b6a1%2Dd08b%2D9000%2D76d1%2Da23e793886c2&cidOR=SPO&FolderCTID=0x012000B478161779620C4B970C926D231CEDC6&id=%2Fsites%2FPsychologyGraduateProgramandStudents%2FShared%20Documents%2FGeneral%2FNEW%5FPosterPrinterGuide) (from the [Psychology Graduate Program and Students](https://teams.microsoft.com/l/channel/19%3A8c2_PO6Nzop3J-dP8hwfSJIiHZzQ4JVFRtay8ge3ea81%40thread.tacv2/General?groupId=814b60f6-0991-44c3-aa71-6230e00d6bba&tenantId=a8eec281-aaa3-4dae-ac9b-9a398b9215e7) Teams channel) OR the [Poster Printing Resources](https://drive.google.com/drive/u/0/folders/17b8VZe-ietfgdZnXyucxWso9U2nHn58N) (from the [NEU Psych Grad Student Resources Drive](https://drive.google.com/drive/u/0/folders/0ACyiVORE5XcoUk9PVA) – requires grad student access)

2. Makerspace – EXP Building: head to the [Makerspace](https://makerspaces.northeastern.edu/spaces/exp-makerspace/) and the volunteers there can direct you to the printer. You must complete the EXP makerspace orientation training ahead of time. They can provide a USB for you to upload your poster to the printer (or you can bring your own/borrow Cloie’s). Bring an adapter if your computer does not have a USB port – you can [rent them from Snell library](https://service.northeastern.edu/tech?id=sc_category&sys_id=b805ea7fdb45cdd0ca10819b13961934&catalog_id=-1) if needed (no cost with Husky ID).
* Cost: Free
* Paper quality: Good (normal printer paper quality)
* Size limit: 2ft for either height or width (solution: print in two halves & tape together)

3. CAMD – Ryder Hall: head to the [Media Center](https://camd.northeastern.edu/media-studios/media-center/) in Ryder Hall – this option is exclusively for CAMD students. If you are not a CAMD student but would like to print here, you will need to ask a CAMD student to come with you to give you access to the printer. Upon arrival, please specify that you would like to use the plotter printer (otherwise it will be a much more expensive print job).
* Cost: Under $10
* Paper quality: Good (normal printer paper quality)
* Size limit: None

4. NU reprographics – Ell Hall: Visit this website for instructions: https://collegiatepress.com/northeastern/. Poster pickup is in the basement of Ell Hall – this option is very costly, so we recommend prioritizing one of the other options if/whenever possible unless you have ample funding and can be reimbursed. Please note: this option also takes 3 business days, so plan ahead if going this route.
* Cost: Over $70 for a 3x5ft poster
* Paper quality: Best (glossy)
* Size limit: None

5. Other options – Online: If ordered in advance, multiple websites have good poster printing. [Spoonflower](https://www.spoonflower.com/) makes cloth posters for $30. Paper poster printing services can range from $60-$100. [PhD Posters](https://phdposters.com/branch/boston) has pickup locations in Boston.

# Funding Sources

* National Science Foundation Graduate Research Fellowship Program (NSF-GRFP) https://www.nsf.gov/funding/opportunities/grfp-nsf-graduate-research-fellowship-program (First two years of grad school)
* Department of Defense National Defense Science and Engineering Graduate Fellowship Program (DoD NDSEG) https://ndseg.sysplus.com/ (First two years of grad school)
* Johns Hopkins repository of graduate student funding opportunities – https://research.jhu.edu/rdt/funding-opportunities/graduate/ (this is a great list and is universally applicable even though generated/maintained by one university)
* Northeastern College of Science fellowships & scholarships for graduate students – https://undergraduate.northeastern.edu/research/fellowships-scholarships/search/#/?years=graduate-students&p=1
* [NEU Psych Grad Student Resources Drive](https://drive.google.com/drive/u/0/folders/0ACyiVORE5XcoUk9PVA) (requires grad student access) – the [Grants/Funding](https://drive.google.com/drive/u/0/folders/1a3k8YQkruKYPzSTuC57GDLJ1Dnb_z0LV) folder includes a [Guide to Travel Funding](https://docs.google.com/document/d/16HXaNo8vBh06BAFKCJAybvH1JwlUq6mwZA9yJIBfsr0/edit?usp=share_link) as well as examples of successful applications for NSF GRFP, NIH F31, etc.)
* National Institutes of Health Predoctoral Individual National Research Service Award (NIH F31) – https://grants.nih.gov/funding/activity-codes/F31
[Brie Reid’s website](https://www.briemreid.com/resources/writing-a-successful-k99r00-nih-grant) also has a helpful FAQ on K99s, R00s, T32s and F32s – definitely worth checking out
* Northeastern University Dissertation Completion Fellowships – https://phd.northeastern.edu/opportunity/northeastern-university-dissertation-completion-fellowships-12/ 
* Northeastern University PhD Network Travel Funding – https://phd.northeastern.edu/network/resources/travelfunding/ 
* Northeastern University Graduate Fellowship Club – https://forms.office.com/pages/responsepage.aspx?id=gcLuqKOqrk2sm5o5i5IV50QIBLkjNN1MjfdjQjjs7h1UMDdaRjBJUDBGSkxGSE43VDJDQ1czSjZQSS4u&route=shorturl (right now is just summer 2025 but I feel certain that this will be a reoccurring resource)
* Northeastern’s PIE (Psychologists for Equity & Inclusion) website has a *ton* of funding opportunities listed under “resources → research → grants and funding”: https://www.psychdeineu.com/resources 
* American Psychological Foundation – Scholarships, Grants, and Awards: https://ampsychfdn.org/funding/
* Northeastern University Phd Network Funding Opportunities: https://airtable.com/applS0tDaEMjurlH5/shrJaLVGHZPCX0z3z/tblqh0Dz3EGktK2F8
* Northeastern subscribes to Pivot-RP, a nice database of grants and has filtering options for young investigators: https://pivot.proquest.com/ 
* Northeastern University PhD Graduate Education Funding Opportunities: https://phd.northeastern.edu/opportunity/
* Department of Defense (DoD) – Science, Mathematics and Research for Transformation (SMART) Scholarship Program: https://www.smartscholarship.org/smart/en?id=smart_opportunities
* Activate Fellowship – The two-year Activate Fellowship provides early-stage science entrepreneurs with funding, technical resources, and unparalleled support from a network of scientists, engineers, investors, commercial partners, and fellow entrepreneurs:[ https://activate.org/the-fellowship](https://activate.org/the-fellowship)
* Department of Defense’s National Defense Science and Engineering Graduate Fellowship Program (NDSEG) – this fellowship is awarded to applicants who intend to pursue a doctoral degree aligned to the DoD services Broad Agency Announcements (BAAs):[ https://ndseg.sysplus.com](https://ndseg.sysplus.com/)

# PsyLink

Graduate student often us PsyLink to find participants for studies. PsyLink serves as a centralized platform for managing student participant recruitment and scheduling within Northeastern’s Psychology Department. It streamlines the process for researchers to post studies, manage participant sign-ups, and track compensation. The PsyLink Manual can be found [here](https://docs.google.com/document/d/12NHHl8-R_dimr4iCYv0Lv-DTgkawY8aBoZNpGUXv0vM/edit?usp=sharing).

# Travel Reimbursement

As of July 2025, graduate students can submit receipts/materials for travel reimbursement directly on [Concur](https://finance.northeastern.edu/tools/concur/access/). Here is Northeastern’s [User Guide](https://finance.northeastern.edu/wp-content/uploads/Concur-User-Guide.pdf) and list of [user resources](https://finance.northeastern.edu/tools/concur/use-this-tool/). There is also a [Concur User Guide for Reimbursements](https://docs.google.com/presentation/d/1C-xRG5HkJV1oqtYwi_pNtdOVVoCHTh9saiyPsEdUdHY/edit?usp=share_link) in the [NEU Psych Grad Student Resources Drive](https://drive.google.com/drive/u/0/folders/0ACyiVORE5XcoUk9PVA) (requires grad student access). Look on the [Psychology Graduate Program and Students](https://teams.microsoft.com/l/channel/19%3A8c2_PO6Nzop3J-dP8hwfSJIiHZzQ4JVFRtay8ge3ea81%40thread.tacv2/General?groupId=814b60f6-0991-44c3-aa71-6230e00d6bba&tenantId=a8eec281-aaa3-4dae-ac9b-9a398b9215e7) Teams channel for the most up-to-date information regarding this process, or email [PsychDGS@northeastern.edu](mailto:PsychDGS@northeastern.edu).

# Study Support Template 

While filling out the [Internal Research Support Form](https://docs.google.com/forms/d/e/1FAIpQLScu2W4PBkUF9NjcCSDmYysc7GkeCgN-wmFLq-uEtp2W8WOM6A/viewform) (see item #2 in the [Lab Manual](https://docs.google.com/document/d/1DZLBiR4vzng7GFyE2vD6d3ADjO-5ibR90dJuU3P8J3I/edit?tab=t.0#heading=h.moscep6o5fm0) -> Lab Resources -> Request Forms), keep in mind that the study support template below represents the information that will be organized by the management team. Providing information about the following (beyond what is already in the form itself) will ensure that requests can be moved through the pipeline efficiently: [Study Info_Template](https://docs.google.com/document/d/1ks2f_FWauU2ZUScdVyttUfmMn1J2ViMF5M2-cP7ysIs/edit?usp=sharing)

# Northeastern Psychologists for Inclusion and Equity (PIE)

Graduate students should all consider joining or subscribing to updates from PIE. The website also has a great list of resources ranging from academia and research to mental health: https://www.psychdeineu.com/resources 

# Northeastern Psych department listservs

* Lab members can self-subscribe to the department-general list by sending an email to [psych-all-request@listserv.neu.edu](mailto:psych-all-request@listserv.neu.edu) with the word "subscribe" as the first line of the message body.
* PhD students can self-subscribe to the PhD student-specific list by sending an email to to [psych-phd-request@listserv.neu.edu](mailto:psych-phd-request@listserv.neu.edu) with the word “subscribe” as the first line of the message body.

# SMC/BGC Guest Speaker Planning Guide

[SMC/BGC Guest Speaker Planning Guide](https://docs.google.com/document/d/1kNRWMoZEpZ-gADXuMaP5L2f65J15xYB4cqfXLkMGQGs/edit?tab=t.0#heading=h.sr5ihc3r1j6t) – a living document to help grad students assist with administrative or logistical details related to lab visitors, particularly those who are traveling and/or presenting as part of their visit to our lab (or to Northeastern).

# Data Visualization Resources

* Northeastern’s Library has a great list of tools compiled – https://subjectguides.lib.neu.edu/dataviz?utm_source=Master+NECOS+Email+List&utm_campaign=ede83fe664-EMAIL_CAMPAIGN_2024_08_12_11_01_COPY_01&utm_medium=email&utm_term=0_-2a920d390d-379926862 
* R Graph Gallery: a collection of code & examples for plots – https://r-graph-gallery.com/
* “Coloring for Colorblindness” tool to keep in mind for presentations or data visualization – https://davidmathlogic.com/colorblind/#%23D81B60-%231E88E5-%23FFC107-%23004D40

# University Resources for Writing

* The Writing Center – https://cssh.northeastern.edu/writingcenter/tutoring/first-visit/ 
* International Tutoring Center – https://international.northeastern.edu/gss/tutoring/ 
* Peer Tutoring (not only for undergrads) – https://undergraduate.northeastern.edu/peer-tutoring/ 

# University Resources for Health & Wellbeing

* WeCare – https://studentlife.northeastern.edu/we-care/: Call (617) 373-7591 or email [wecare@northeastern.edu](mailto:wecare@northeastern.edu) 
* Counseling Services – https://www.northeastern.edu/uhcs/counseling-services/: Call 24/7 (877) 223-9477 or email [find@northeastern.edu](mailto:find@northeastern.edu)
* Center for Spirituality and Dialogue (Ell Hall 2nd floor) – https://spirituallife.northeastern.edu/about: Call (617) 373-2728 or email csds@northeastern.edu

# Joining CBH the listserv(s)

* cbh-all is for all members of CBH.
* cbh-trainees is for graduate students and postdocs.
* cbh-staff is for other staff, including administrative staff, research coordinators, etc.

The email lists are managed by traditional listserv software that accepts commands by email:
* Commands should be sent to [listserv@listserv.neu.edu](mailto:listserv@listserv.neu.edu).
* To subscribe, in the body of the email type: subscribe <list name>
* For example: subscribe cbh-all
* You will get an automated reply asking you to confirm your request. Click the link (if you see one), or alternately you can reply with: OK
* You will get an acknowledgement email when you have been subscribed.

You can also issue multiple commands in a single email:
* subscribe cbh-all
* subscribe cbh-trainees
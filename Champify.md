# What is Champify?

Are you trying to set up a community?  What tools are you providing to ensure that your champions can learn the skills necessary to support your wider organization? Champify demonstrates a way of providing an academy like experience to ramp-up your champions, along with a Power Virtual Agent that helps app makers reach out to your network of champions.

## Screenshots of canvas app

#### Start screen
Below is the start screen - the champ (in training :)). Here the champ selects the technology that they want to specialize in:

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/champify-startScreen.jpg" width="900" height="auto"></img>

#### Course selection screen
When they select a technology, they can select from a number of courses, starting at beginner level, working up to 'Champ':

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/champifyCourseScreen.jpg" width="900" height="auto"></img>

#### Course contents and progress screen
Now the user has selected a course, they are taken to a screen containing curated video content that they need to focus on

<img src="https://github.com/stjeffer/PowerPlatformAdminGovernance/blob/main/img/champify-contentScreen.jpg" width="900" height="auto"></img>

## Course completion

Upon completion of a champ level course, the user will be provided with an opportunity to register the level of support that they would like to offer the community.  In this example app, a reusable component is displayed. The logic to register the champion is not provided as there are multiple methods in which you intend on building a community. This provides you with an opportunity to think about what level of assistance your champions can offer, and how you want to store this data.

## Solution - component details 

The solution contains multiple components. The purpose of each is defined below:

### Dataverse tables
Please note:  only custom columns are documented below - standard tables are omitted for brevity.

#### Champs
This table is used as a central register of your champions network.  It contains information about the technology that the champion has chosen to offer assistance in, and the level of help they can offer.  Below is detailed information about the Dataverse table.

Column | Type and usage
------|------
AssistanceOffered | Whole number. This is populated when the champion registers the level of assistance that they are offering.  0 is no assistance, 1 is assistance in community discussions and email, 2 is hands-on assistance.
Technology | Text. This is used to track which technologies champions have chosen to offer assistance in.
Name | Text.  This is the email address of the champion.

#### Course
Text. This table stores descriptive data about a course.  This is used in the course description screen.  During deployment, Data is imported into this table via an Excel spreadsheet.

Column | Type and usage
------|------
CourseCode | Text. This is the identifier that you want to assign to your course.  An example: APP-01 (could represent Power Apps course, Id 1).
CourseDescription | Text. Displays the description of your course.
CourseLevel | Text. This helps identify what level of experience is required to complete the course. This is left as text to easily allow you to change based on your definition (example: Beginner, Intermediate, Advanced. Or 100, 200, 300).
CourseTechnology | Text. Describes the technology that the course is for, example: Power Apps.
CourseTitle | Text. primary name column.  This is the title of your course, example: 'Get started with Power Apps'

#### CourseContent
This table contains the content for your course. Content should be curated, and the Excel spreadsheet populated with the following data:

Column | Type and usage
------|------
Course | Lookup. This column is used to associate course content with the course.
CourseCode | Text. Used to associate course content with the course.
VideoDuration | Integer.  This represents the duration of the video.
YouTubeThumbnailCode | Text. The thumbnail code for the video.
YouTubeUrl | URL. The URL to the video


#### CourseProgress
This table tracks student progress through a course. When a student finishes a video, it is recorded in this table.

Column | Type and usage
------|------
CourseCode | Text. The ID for the course that the student has completed content in.
Name | This column stores the email address of the student .
VideoId | GUID. This is the identifier of the video.

#### CourseStudent
This table is used to track which courses students are working on.

Column | Type and usage
------|------
Name | Text. This is the email address of the student

### Power Virtual Agent

There is also the opportunity to import the PVA bot into your environment.  The PVA bot that is included with this solution is used in other examples, so there are topics included that are not required for Champify, but are included in the solution for ease of packaging and maintenance.  The PVA bot (champify topics) are an example of how you can utilise your list of champions to help app makers find the type of assistance that they require.

The topics are listed below:

Topic | Description
------|------
Greeting | Modified OOTB topic. This topic has been modified to include a menu of skills that the bot can perform.
Goodbye | OOTB topic
Get help | Custom topic. There are no trigger phrases for this topic. It asks the user to select what level of assistance they are asking for.  Based on the selection, a Power Automate cloud flow is called, which iterates over the Champs table (see dataverse tables) and returns the closest champion (based on department, office, city, country) whom matches the level of assistance required.
Common app processes | Custom topic. Not used in Champify
App advice | Custom topic. Not used in Champify
Lesson 4 - A topic with a condition, variables.. | OOTB topic
Lesson 3 - A topic with a condition, variables.. | OOTB topic
Lesson 2 - A simple topic with a condition.. | OOTB topic
Lesson 1 - A simple topic.. | OOTB topic
Escalate | OOTB topic
End of conversation | OOTB topic
Confirmed Success | OOTB topic
Confirmed failure | OOTB topic
Goodbye | OOTB topic
Start over | OOTB topic
Thank you | OOTB topic
Escalate | OOTB Topic

### Power Automate cloud flows

The solution contains a number of flows used throughout.  The table below provides an overview:

Flow title | Description
------|------
Set-AppEnvironment | Not used in Champify
New-TrialEnvironmentForDemo | Not used in Champify
New-ServiceAccountExample | Not used in Champify
New-PowerUserEnvironmentRequest | Not used in Champify
Get-Champ | This flow is initialized via the Power Virtual Agent.  It iterates over the Champs Dataverse table and returns the first match depending on  Assistance type required (Email support, Hands-on assistance), and the user/ champ location (Department, Office, City, Country)
[Deployment] - Reset CDS entity data | This removes all data from Champify related tables
[Deployment] - Import course data into Champify | This imports data from the Excel spreadsheet (see Excel spreadsheet). The spreadsheet should be saved in your OneDrive for Business, and the locations (in this flow) should be updated to reflect.

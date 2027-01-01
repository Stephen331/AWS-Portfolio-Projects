A static website on AWS S3 was created through the following steps:

## Step 1
Navigate to the Amazon S3 service in the searchbar in AWS Management Console.
Create Bucket.

## Step 2
While in Create bucket, first enter a unique bucket name.
Then select the preferred AWS Region.
Configure Object Ownership settings.
Uncheck Block all public access, should the website be publically accessible.
Keep Bucket Versioning and default encryption disabled.
Click Create Bucket.

## Step 3
Open the created bucket, and then hit Upload.
In there, select Add files or Add folders to upload HTML, CSS, JavaScript, and image files.
When completed, click Close.

## Step 4
Navigate to the S3's bucket's Permissions tab.
In there, click Edit under Block Public Access, and uncheck Block all public access.
Save changes, and when a box pops up, type "confirm".
Under Object Ownership, click on Edit.
In there, select ACLs enabled, check the acknowledgement option, and hit Save changes.

## Step 5
Open the bucket's Objects section.
In there, select all uploaded files, then click on Actions.
In the drop down list for Actions, choose Make Public Using ACL.
Hit Make Public.

## Step 6
Look for the uploaded HTML file.
Copy its Object URL.
Open a new web browser and paste the Object URL.

![AWS-S3-Static-Website](static_website_s3.png)

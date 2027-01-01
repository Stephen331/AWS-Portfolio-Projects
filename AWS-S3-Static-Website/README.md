# S3 Static Website
A static website on AWS S3 was created through the following steps:

### Step 1
Navigate to the Amazon S3 service in the searchbar in AWS Management Console.<br>
Hit **Create Bucket**.

### Step 2
While in **Create bucket**, first enter a unique bucket name.<br>
Then select the preferred AWS Region.<br>
**Configure Object Ownership settings**.<br>
Uncheck **Block all public access**, should the website be publically accessible.<br>
Keep **Bucket Versioning** and default encryption disabled.<br>
Click **Create Bucket**.<br>

### Step 3
Open the created bucket, and then hit **Upload**.<br>
In there, select **Add files** or**Add folders** to upload HTML, CSS, JavaScript, and image files.<br>
When completed, click **Close**.<br>

### Step 4
Navigate to the S3's bucket's **Permissions tab**.<br>
In there, click **Edit** under **Block Public Access**, and uncheck **Block all public access**.<br>
Save changes, and when a box pops up, type "confirm".<br>
Under **Object Ownership**, click on **Edit**.<br>
In there, select **ACLs enabled**, check the acknowledgement option, and hit **Save changes**.<br>

### Step 5
Open the bucket's **Objects** section.<br>
In there, select all uploaded files, then click on **Actions**.<br>
In the drop down list for **Actions**, choose **Make Public Using ACL**.<br>
Hit **Make Public**.<br>

### Step 6
Look for the uploaded HTML file.<br>
Copy its **Object UR**L.<br>
Open a new web browser and paste the **Object URL**.<br>

![AWS-S3-Static-Website](static_website_s3.png)

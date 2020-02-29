* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [Configuration](#Configuration)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
Create Object storage and host a static html file on AWS S3 bucket. Should include both wiki link and a 2-minute video link about the work done.

# Steps
### Create AWS Account
Navigate to the [AWS Console](https://aws.amazon.com/console/) and Create a new account. Continue through the prompts until the account is created.

![Create AWS Account](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Create%20AWS%20Account.png)

### Create S3 Bucket
Next navigate to the S3 section on the console and Create Bucket. Complete prompts until the bucket is created.

![Create S3 Bucket](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Create%20Bucket.png)

### Upload Files
Inside the bucket, click the Upload button to add the required files. Continue through the prompts to add the files.

![Upload Files](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Upload%20Files.png)

![Upload Files-2](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Upload%20Files-2.png)

### Unblock Public Access
Navigate to the "Permissions" tab, click the "Block public access" button then "Edit" button to set the "Block all public access" to "Off" then click "Save".

![Unblock Public Access](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Unblock%20Public%20Access.png)

### Set Bucket Policy
Next click the "Bucket Policy" button. In the Bucket Policy Editor, enter the policies you wish to implement to allow access to the bucket contents then click save. You will be warned about public access. We used:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::cs5551lab4/*"
        }
    ]
}
```

![Set Bucket Policy](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Set%20Bucket%20Policy.png)

### Set Static Hosting
Navigate to the "Properties" tab and click on Static Web Hosting. Fill in the required fields.

![Set Static Hosting](https://github.com/JAWolfe04/CS5551-Lab-5/blob/master/Documentation/Set%20Static%20Hosting.png)

### Host Static HTML
The following are the resulting page links:

[Bill Yerkes's Static HTML Page](https://umkclab5.s3.us-east-2.amazonaws.com/testpage.html)

[Jonathan Wolfe's Static HTML Page](http://cs5551lab4.s3-website.us-east-2.amazonaws.com)

# Youtube Video
Bill Yerkes's video:

[![Video Demonstration](https://img.youtube.com/vi/Ep33lPxNSxQ/0.jpg)](https://www.youtube.com/watch?v=Ep33lPxNSxQ)

Jonathan Wolfe's video:

[![Video Demonstration](https://img.youtube.com/vi/0Uvztq9tKP8/0.jpg)](https://www.youtube.com/watch?v=0Uvztq9tKP8)

# Configuration
* Enabled static web hosting to "Use this bucket to host a website" and "WeatherApp.html" as Index Document
* For "Block public access", "Block all public access" is off
* The Bucket Policy is configured as follows:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::cs5551lab4/*"
        }
    ]
}
```

# References
1. [How to Host your static web app on AWS S3 in 10 steps.](https://dev.to/samueldaviddelacruz/how-to-host-your-static-web-app-on-aws-s3-in-10-steps-3kgp)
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
![]()

### Create S3 Bucket
![]()

### Upload Files
![]()
![]()

### Unblock Public Access
![]()

### Set Bucket Policy
![]()

### Set Static Hosting
![]()

### Host Static HTML
[Bill Yerkes's Bucket Page](https://umkclab5.s3.us-east-2.amazonaws.com/testpage.html)
[Jonathan Wolfe's Bucket Page](http://cs5551lab4.s3-website.us-east-2.amazonaws.com)

# Youtube Video
Bill Yerkes's video:

[![Video Demonstration](https://img.youtube.com/vi/Ep33lPxNSxQ/0.jpg)](https://www.youtube.com/watch?v=Ep33lPxNSxQ)

Jonathan Wolfe's video:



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
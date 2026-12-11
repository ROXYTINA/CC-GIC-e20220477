# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Bucket name:** my-bucket-667713107217
- **Date completed:** 11/12/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

Amazon S3 (upload): You click Upload. The console sends a PUT request, and S3 stores the file as an object in my bucket.
Amazon S3 (event notification): The bucket has an event notification for PUT. S3 sends an event to the Lambda function.
AWS Lambda (invocation): Lambda starts the function educative-lambda-function with that event. It assumes LabRole to get temporary credentials.
AWS Lambda calling S3 (move): The function reads the bucket name and key from the event and works out the file type from the extension, for example png. It calls copy_object to copy the file into png/<filename>, then delete_object on the original. S3 has no "move", so this is copy plus delete.
AWS Lambda calling S3 (count): It calls list_objects_v2 to list each type folder and count the files in it.
Amazon CloudWatch Logs: The function runs print('We have 1 png file(s).'). Lambda sends everything written to stdout to the log group /aws/lambda/educative-lambda-function, where you see it in the newest log stream.
AWS IAM: IAM checks every S3 and Logs call against LabRole.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

The function writes into the same bucket that triggers it. An upload is a PUT event, but the function's copy_object is a Copy event. If you listen only to PUT, the function's own copy doesn't start it again.

With All object create events (PUT, POST, Copy, multipart upload), every copy would start the function again:

In this lab: The second run would try to copy png/file.png to png/file.png, which S3 refuses. The function would error and Lambda would retry it.
With code that writes a new key each time: Each copy would trigger another run, which would write another object, and so on. The result would be a recursive loop that runs forever and drives up cost.


3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

S3 access to the bucket: s3:GetObject, s3:PutObject, s3:DeleteObject and s3:ListBucket. The function needs these to copy, delete and list objects.
CloudWatch Logs access: logs:CreateLogGroup, logs:CreateLogStream and logs:PutLogEvents. The function needs these to write its output to CloudWatch.

The role also needs a trust policy that lets lambda.amazonaws.com assume it. That is what makes it usable as an execution role.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

AWS runs it. Lambda is serverless: when an event arrives, AWS provisions a managed execution environment, runs your function, and shuts it down when it's idle. You never patch, scale or start or stop a server.

You pay only for what you use:

Requests: The number of invocations.
Compute time: Duration in milliseconds multiplied by the memory you configured (GB-seconds).
Related services: S3 storage and requests, and CloudWatch Logs storage and ingestion.

You pay nothing while the function is idle.

## Clean up

- [X] Lambda function deleted.
- [X] S3 bucket emptied and deleted.

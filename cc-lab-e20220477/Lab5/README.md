# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Date completed:** 30/11/2026
---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post you created.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

Screenshots of any error messages you met, and what you did about them.

---

## Questions

1. Signup writes to the Aurora **writer** endpoint and login reads from the **reader** endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

The cluster has only one instance, the writer, so the reader endpoint has no replica to route to. Aurora then sends reader connections to the writer instance. The app still works because login only runs a SELECT, which the writer can serve just as well as a replica. The cost is that reads and writes share one instance, so there is no read scaling and no standby to fail over to.

2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

The RDS user_post table stores only the post id (username plus time) and the username, which records who posted what. The DynamoDB posts table stores the post's content: post_id (the partition key, matching the SQL id), title, content, and the optional media URL. /get_posts first runs SELECT id, username FROM user_post. For each row it calls get_item on DynamoDB with post_id equal to that id, adds the username to the returned item, and puts it in the result list. The join happens in application code, not in a database. If an ID is missing from DynamoDB, the endpoint returns a 404 error.

3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

The ID contains no date, so both cases produce the same ID. id is the primary key of user_post, so the second insert fails with a duplicate key error. The code catches it and returns a 500 "Error creating Post", and the second post is lost. The SQL insert runs before the DynamoDB write, so DynamoDB is never touched. In practice, a user can never post twice at the same time of day. A fix would be to add the date, or use a UUID.

4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

The lab's design says post data can vary from post to post: some posts have certain fields and others don't (media is optional). DynamoDB is schema-flexible, so each item can have different attributes. A SQL table needs a fixed set of columns, which suits the users and user_post data, where every row has the same fields.

5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

- Plain-text passwords: anyone who gets access to the database (a leak, a stolen backup, or an admin) can read every password directly, and users often reuse them elsewhere. The backend also prints the signup data to the console, which puts passwords in logs. Passwords should be hashed with something like bcrypt.
- Public-read S3 bucket: anyone with an object URL can download uploaded media with no login or access control, so a user's private or sensitive upload is exposed. The URLs follow a guessable pattern (posts/username+time/filename), and public traffic can also run up costs.

## Clean up

- [X] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [X] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [X] S3 bucket emptied and deleted.
- [X] DynamoDB table `posts` deleted.

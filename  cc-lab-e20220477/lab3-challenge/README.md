# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Bucket name:** clab-datastore-111
- **Date completed:** 30/11/2026

---

## 1. Bucket

![Bucket list](../Lab3/images/01-bucket.png)

## 2. Object ownership
 
![Object Ownership](../Lab3/images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](../Lab3/images/03a-bucket-policy.png)

![Public object loaded in the browser](../Lab3/images/03b-public-object.png)

![Private object denied](../Lab3/images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. You turned off parts of **Block Public Access** for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?

Block Public Access overrides bucket policies and ACLs, so while it was on, S3 would have rejected or ignored my public-read policy and public/index.html could never have been opened by an anonymous visitor. I had to turn it off so the policy could take effect. It is still safe for everything outside public/ because the policy has only one Allow statement, for s3:GetObject on arn:aws:s3:::BUCKET-NAME/public/*. Nothing allows access to any other prefix or to objects at the root, so S3 denies them by default. My test confirmed this: private.txt at the bucket root returned AccessDenied, while public/index.html loaded.

2. What is a **noncurrent version**? Give an example from your own test.

With versioning enabled, uploading an object with a key that already exists doesn't overwrite the old data. S3 stores the new upload as the current version, and the older copy becomes a noncurrent version. In my test I uploaded public/index.html containing "Version 1", then edited it to "Version 2" and uploaded it again. The object URL now served Version 2, and with Show versions turned on I could see the Version 1 file still stored as a noncurrent version.

3. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

Standard-IA costs less per GB than S3 Standard, so old versions get cheaper to keep, and they stay available if needed. The content team updates pages often and wants old versions kept, so deleting would remove their ability to roll back to an earlier page or recover from a mistaken overwrite. Moving them after 30 days keeps that history at lower cost. Old versions are rarely read, which suits Standard-IA's lower storage price and higher retrieval fee.


## Clean up

- [X] All object versions deleted and the bucket deleted.

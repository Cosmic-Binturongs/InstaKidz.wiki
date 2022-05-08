# Setting up the local .env

## Where to set up the .env
In the main back-end directory
Use ```touch .env``` to create the file


## Contents and Format
```
SECRET_KEY='woah buddy'
DB_USER='slothstagram_admin'
DB_PASSWORD='KristenBell'
DB_HOST='localhost'
DB_PORT=5432

S3_USER='slothstagram_admin'
S3_ACCESS_KEY='AKIAQQ6NKHOVMN763K62'
S3_SECRET_KEY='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'
S3_BUCKET_NAME='instagram-kidz'
S3_REGION='us-east-1'
```
As we deploy and update, these will change, be more explicit, and/or will not be stated explicitly for security. Keys and password in private project communications.
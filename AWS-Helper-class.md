This is a helper class to help you upload the Jars and delete buckets and its contents with just one click ;)

## How to use it?
First define the name of your bucket in the static field _S3 PROJECT BUCKET NAME_

You can initialize the AWSObject with your hard-coded credentials by intserting your Access Key and Secret Key in the constructor os AWSObject. Or using your credentials in the folder **.aws/credentials** in your computer by using the empty constructor

In the method **uploadJars** select which files and Jars you want to upload

In the method **deleteS3Buckets** select which bucket you want to delete

**Run** the program and select what do you want to do :)
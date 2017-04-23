

# <a name="download">Download the project</a>
if have a windows https://git-scm.com/download/win Please install git for windows
```
Git clone https://github.com/pullyvan/pry.git
```
## Nodejs

After you clone the project please install the amazon awk packages for nodejs, 
To make this you have to install nodejs 
```
https://nodejs.org/en/
```
go to the download project location and do
```
npm install
```
then you can install aws package
```
npm install aws-sdk
```
# <a name="configure">Configure</a> 
Create a credentials folder at ~/.aws/ and file ~/.aws/credentials on Mac/Linux or C:\Users\USERNAME\.aws\credentials on Windows
```
[default]
aws_access_key_id = 
aws_secret_access_key = 
```
you can see our key on <a href="https://console.aws.amazon.com/iam/home?region=us-west-2#/security_credential">
https://console.aws.amazon.com/iam/home?region=us-west-2#/security_credential</a>
please use the root account if don't have the access please contact paco (you have to click on new key and then it will show you the secret key and the access key) 

# <a name="use">Use</a>
insert this in each db file 
```
var AWS = require("aws-sdk");

AWS.config.update({
  region: "us-west-2",
  endpoint: "https://dynamodb.us-west-2.amazonaws.com"
});

var dynamodb = new AWS.DynamoDB();
import AWS = require('aws-sdk');
// import AWS object without services
import AWS = require('aws-sdk/global');
// import individual service
import S3 = require('aws-sdk/clients/s3');
```

# <a name="troubleshoot">Troubleshoot</a>
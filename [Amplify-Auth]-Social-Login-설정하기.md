# Outline

Amplify auth update를 통해 Social Login을 설정하는 방법 공유

<br>

# Description

- 아래의 명령어를 순차적으로 실행한다
  - Interactive 하게 출력되는 질문에 대한 답변은 " " 로 표시하였다

<br>

```bash
$ amplify auth update
Please note that certain attributes may not be overwritten if you choose to use defaults settings.

You have configured resources that might depend on this Cognito resource.  Updating this Cognito resource could have unintended side effects.

Using service: Cognito, provided by: "awscloudformation"
 What do you want to do? "Apply default configuration with Social Provider (Federation)"
 What domain name prefix do you want to use? "social-kendra"
 Enter your redirect signin URI: "https://admin.kendra.fun/"
 Do you want to add another redirect signin URI?  "No"
 Enter your redirect signout URI: "https://admin.kendra.fun/"
 Do you want to add another redirect signout URI? "No"
 Select the identity providers you want to configure for your user pool: "Facebook, Google"
  
 You've opted to allow users to authenticate via Facebook.  If you haven't already, you'll need to g
o to https://developers.facebook.com and create an App ID. 
 
 Enter your Facebook App ID for your OAuth flow:  "YOUR_FACEBOOK_APP_ID"
 Enter your Facebook App Secret for your OAuth flow:  "YOUR_FACEBOOK_APP_SECRET"
  
 You've opted to allow users to authenticate via Google.  If you haven't already, you'll need to go 
to https://developers.google.com/identity and create an App ID. 
 
 Enter your Google Web Client ID for your OAuth flow:  "YOUR_GOOGLE_WEB_CLIENT_ID"
 Enter your Google Web Client Secret for your OAuth flow:  "YOUR_GOOGLE_WEB_CLIENT_SECRET"
Succesfully updated the Lambda function locally
Successfully updated resource kendrabuttonhosting84e32663 locally

Some next steps:
"amplify push" will build all your local backend resources and provision it in the cloud
"amplify publish" will build all your local backend and frontend resources (if you have hosting category added) and provision it in the cloud
```


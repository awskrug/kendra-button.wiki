## 1. AWS 계정 세팅
`~/.aws/credentials` 에 프로젝트에서 사용할 AWS 계정 정보를 추가한다
```
[kendra-geoseong]
aws_access_key_id=*****
aws_secret_access_key=*****
```

`~/.aws/config` 에 `~/.aws/credentials` 에 설정한 profile 이름을 추가한다
- 이 세팅을 해야 Amplify CLI로 프로필을 고를 때 목록에 나온다.
```
[profile kendra-geoseong]
region=ap-northeast-2
```

## 2. Amplify CLI로 프로젝트 생성
```
$ amplify init                                                                                               [22:57:32]
Note: It is recommended to run this command from the root of your app directory
? Enter a name for the project kendrabutton
? Enter a name for the environment dev
? Choose your default editor: Visual Studio Code
? Choose the type of app that you're building javascript
Please tell us about your project
? What javascript framework are you using react
? Source Directory Path:  frontend/kendra-button-front
? Distribution Directory Path: frontend/kendra-button-front/out
? Build Command:  yarn export
? Start Command: npm run-script start
Using default provider  awscloudformation

For more information on AWS Profiles, see:
https://docs.aws.amazon.com/cli/latest/userguide/cli-multiple-profiles.html

? Do you want to use an AWS profile? Yes
? Please choose the profile you want to use kendra-geoseong
Adding backend environment dev to AWS Amplify Console app: d298m1p2nkufko
⠼ Initializing project in the cloud...
...

```

### 3. Amplify 프로젝트 생성 확인
```
$ amplify console
```
웹 브라우저가 뜨면서 AWS Console을 통하여 방금 생성한 Amplify 프로젝트 화면으로 이동된다.

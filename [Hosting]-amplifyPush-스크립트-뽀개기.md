amplify의 환경을 `dev`만 사용하다가 `prod`를 추가를 해서 그에 맞게 배포를 하려다 보니 amplify 배포 스크립트가 말썽이다.

```yml
version: 1
backend:
  phases:
    build:
      commands:
        - cd frontend/kendra-button-front
        - chmod +x amplfypush.sh
        - ./amplfypush.sh -e prod
```

amplfypush.sh 파일의 -e (environment) 를 prod로 했는데, amplify build에서는 dev stack의 리소스 정보를 받아온다.

```
# Executing command: ./amplfypush.sh -e prod
2020-09-17T14:08:44.115Z [INFO]: # Getting Amplify CLI Cloud-Formation stack info from environment cache
2020-09-17T14:08:44.148Z [INFO]: # Start initializing Amplify environment: prod
2020-09-17T14:08:44.149Z [INFO]: STACKINFO={
                                 "awscloudformation": {
                                 "AuthRoleName": "amplify-kendrabuttonhosting-dev-213422-authRole",
                                 "UnauthRoleArn": "arn:aws:iam::213888382832:role/amplify-kendrabuttonhosting-dev-213422-unauthRole",
                                 "AuthRoleArn": "arn:aws:iam::213888382832:role/amplify-kendrabuttonhosting-dev-213422-authRole",
                                 "Region": "us-west-2",
                                 "DeploymentBucketName": "amplify-kendrabuttonhosting-dev-213422-deployment",
                                 "UnauthRoleName": "amplify-kendrabuttonhosting-dev-213422-unauthRole",
                                 "StackName": "amplify-kendrabuttonhosting-dev-213422",
                                 "StackId": "arn:aws:cloudformation:us-west-2:213888382832:stack/amplify-kendrabuttonhosting-dev-213422/e2d50750-abdf-11ea-9c3d-0a0a0dac92f4",
                                 "AmplifyAppId": "dcj1fh5deo5r3"
                                 },
```

원래 AWS 문서의 [Deploying the Backend with Your Front End](https://docs.aws.amazon.com/amplify/latest/userguide/build-settings.html#frontend-with-backend) 를 참고해서 `amplifyPush` 스크립트를 사용하려고 했는데 에러가 계속 발생했었다.

그래서 찾았던 게 AWS 직원인 [swaminator](https://gist.github.com/swaminator)가 공유한 [amplifyPush 쉘스크립트 내용](https://gist.github.com/swaminator/7408de774e24ecf031d0d9928f1fbae5)이었고, 이 내용을 긁어다가 직접 `amplfypush.sh` 파일을 만들어 그 안에 넣어서 빌드 이미지에서 실행을 시키는 방식으로 배포를 잘 해왔었다.
> 그런데 지금 긁어왔다는 스크립트 내용을 보니 지금까지 내가 써 왔던 스크립트 내용과 조금 달랐다. 정확한 출처를 잊어버린듯 하다;

현재 amplify-console 리포에 있는 [amplifyPush.sh](https://github.com/aws-amplify/amplify-console/blob/master/scripts/amplifyPush.sh) 내용을 다시 확인 해 보니 swaminator가 공유한 쉘스크립트와 동일해서 이번엔 로컬에서 내가 만든 파일을 활용하지 않고 `amplifyPush` 스크립트를 다시활용 해 보기로 한다

```yml
version: 1
backend:
  phases:
    build:
      commands:
        - cd frontend/kendra-button-front
        - amplifyPush -e prod
        # - chmod +x amplfypush.sh
        # - ./amplfypush.sh -e prod
...
```
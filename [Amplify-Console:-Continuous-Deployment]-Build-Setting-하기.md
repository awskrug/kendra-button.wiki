현재 백엔드와 프론트엔드가 혼재해 있는 mono repo에선 Amplify Build Setting이 아주 까다롭다

특히 aws-exports.js파일의 경로를 찾지 못하는 경우가 발생되는데,
```
Module not found: Can't resolve '../aws-exports' in '/codebuild/output/src380284122/src/kendra-button/frontend/kendra-button-front/src/pages'
```

### amplify.yml 세팅
이럴 땐 특정 폴더를 들어가서 amplify의 환경을 받아오는 스크립트가 필요하다... 그런데 이렇게 알아보면서 굳이 이런 수고스러운 세팅을 왜 해야 하나 라는 불만이 넘쳤다.

- [AWS문서: 프런트엔드와 함께 백엔드 배포](https://docs.aws.amazon.com/ko_kr/amplify/latest/userguide/build-settings.html#frontend-with-backend)

### amplifyPush 스크립트 사용
- [amplifyPush 스크립트 사용법](https://gist.github.com/swaminator/7408de774e24ecf031d0d9928f1fbae5)
```
amplifyPush --environment dev
```

- 이후 빌드 시 콘솔 내 에러
<img width="1326" alt="스크린샷 2020-06-09 오전 12 50 54" src="https://user-images.githubusercontent.com/19166187/84052319-5ebbdc00-a9eb-11ea-8363-176e50ef399f.png">

```
Your app does not have a role and you're attempting to interact with AWS resources
In order for you to interact with AWS resources you need to attach a role to your app. This can be done in the General Settings page in the console
```

- 빌드 이미지 내에서의 주요 에러
```
Error: AWS access credentials can not be found.
```

- IAM에서 직접 Role 생성 후 Amplify General setting에 생성한 Role 붙이기: 여기서부터 정말 맘에 안듦..
  - [AWS문서: 애플리케이션 연결 시 Amplify 콘솔에 서비스 역할 추가](https://docs.aws.amazon.com/ko_kr/amplify/latest/userguide/how-to-service-role-amplify-console.html)

### ampliyPush 스크립트 동작
```
amplifyPush --environment dev
```

- Amplify 빌드 이미지 내에서 이 명령이 실행되면, 새로운 amplify 리소스가 CloudFormation를 통해서 새로 생성된다..
- 그러다가 자체적으로 에러가 나온다.. 그러면서 에러 나온다.. ㅡㅡ;
<img width="724" alt="스크린샷 2020-06-09 오전 1 16 52" src="https://user-images.githubusercontent.com/19166187/84054846-eeaf5500-a9ee-11ea-92c9-4c291f3fa136.png">

  - UpdateRolesWithIDPFunction: The runtime parameter of nodejs8.10 is no longer supported for creating or updating AWS Lambda functions. We recommend you use the new runtime (nodejs12.x) while creating or updating functions. (Service: AWSLambdaInternal; Status Code: 400; Error Code: InvalidParameterValueException; Request ID: 1e17a1bb-87d9-4ba4-b330-edb071157b10)

---

~지금까지 무작정 따라했는데, 보니까 백엔드 배포를 위한 스크립트를 하고 있었다.~

~나는 이미 백엔드 배포를 완료 했고, 빌드 이미지 안에 amplify pull 을 통해서 숨겨진 amplify 프로젝트를 받아오기만 하면 된다..~

amplify 빌드 이미지에서 amplify pull 을 인식하지 못했던 기억을 되살려서..

Build Image setting에서 Amplify CLI 패키지를 추가했다.

<img width="615" alt="스크린샷 2020-06-09 오전 2 01 39" src="https://user-images.githubusercontent.com/19166187/84059241-33d68580-a9f5-11ea-8b77-b19b2febfc79.png">

...

10분이 지나도 멈춰있길래 실패한듯 하다.

<img width="1046" alt="스크린샷 2020-06-09 오전 2 17 13" src="https://user-images.githubusercontent.com/19166187/84060527-59648e80-a9f7-11ea-8f4d-678cc434fc15.png">


그래서 **Amplify Discord**에 질문을 올렸다. 반응이 없었다.

그래서 삽질한 내역을 정리해서 [amplify-console의 issue](https://github.com/aws-amplify/amplify-console/issues/750)에 올렸고, 시간이 지나 자체 amplify pull 쉘스크립트를 통해서 amplify의 내용을 받아올 수 있었다.
- 그에 대한 내용은 [여기서 확인](https://github.com/aws-amplify/amplify-console/issues/750#issuecomment-643393811) 가능.

해당 리포의 Wiki에도 남겼다.
- [[Amplify Environment] 쉘 스크립트로 Amplify 프로젝트 파일 받아오는 명령](https://github.com/awskrug/kendra-button/wiki/%5BAmplify-Environment%5D-%EC%89%98-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8%EB%A1%9C-Amplify-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%ED%8C%8C%EC%9D%BC-%EB%B0%9B%EC%95%84%EC%98%A4%EB%8A%94-%EB%AA%85%EB%A0%B9)
현재 백엔드와 프론트엔드가 혼재해 있는 mono repo에선 Amplify Build Setting이 아주 까다롭다

특히 aws-exports.js파일의 경로를 찾지 못하는 경우가 발생되는데,
```
Module not found: Can't resolve '../aws-exports' in '/codebuild/output/src380284122/src/kendra-button/frontend/kendra-button-front/src/pages'
```

### amplify.yml 세팅
이럴 땐 특정 폴더를 들어가서 amplify의 환경을 받아오는 스크립트가 필요하다... 그런데 이렇게 알아보면서 굳이 이런 수고스러운 세팅을 왜 해야 하나 라는 불만이 넘쳤다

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
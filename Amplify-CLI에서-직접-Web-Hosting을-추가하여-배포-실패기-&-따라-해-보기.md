## 따라하기
그대로 따라했다. 앱 이름 빼고..
그 전에 밑에 error log를 먼저 정독해서 반면교사를 삼길 바란다..

### Git-based deployment
- [`(딱 우리 환경)` YouTube Tutorial: Deploying a Next app to AWS with AWS Amplify Git-based deployments](https://www.youtube.com/watch?v=g-63px0PtTg)
  - build setting(`amplify.yml`)은 연결된 리포지토리의 루트 경로에 위치를 시켜 놓으면 그것을 읽어서 빌드 및 배포를 진행한다.
  - [관련 AWS Document](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html#step-2-confirm-build-settings-for-the-front-end)
    > Important: Verify that the build commands and build output directory (that is, artifacts > baseDirectory) is accurate. If you need to modify this information, choose Edit to open the YML editor. You can save your build settings on our servers, or you can download the YML and add it to the root of your repo (for monorepos, store the YML at the app’s root directory).

### Manual Deployment
- [YouTube Tutorial: Amplify Console Hosting - Manual Deploys from the Amplify CLI](https://www.youtube.com/watch?v=CBqXEx22oy4)

### Previews: GitHub repo의 PR 'check' 탭과 Amplify web hosting 앱을 연동시키기
- [YouTube Tutorial: How to Enable Pull Request Previews with Amplify Console Hosting](https://www.youtube.com/watch?v=NMln6UpcodE)
![스크린샷 2020-06-06 오전 1 29 17](https://user-images.githubusercontent.com/19166187/83901187-4fdbec00-a795-11ea-9026-e851151907e2.png)
![스크린샷 2020-06-06 오전 1 29 59](https://user-images.githubusercontent.com/19166187/83901177-4c486500-a795-11ea-8c2b-efdbdb782706.png)


## error log
- 내가 amplify web console에서 amplify project를 삭제한 이후에 시도 해 본 것이다..
  - 이유는 amplify cli로 `amplify pull`을 해서 `Web Hosting`에 대한 관리를 하려고 했는데, 직접 CLI로 생성했던 `Auth`만 있고 Web Hosting은 받아와 지지 않았다.
  - 그래서 프로젝트를 다시 지우고 amplify cli로 직접 Web Hosting을 만들어보고자 함이 프로젝트를 삭제한 이유이다.
    - 다 내가 몰라서 삽질 한 것이다..
```
$ amplify add hosting

? Select the plugin module to execute (Use arrow keys)
❯ Hosting with Amplify Console (Managed hosting with custom domains, Continuous deployment) 
  Amazon CloudFront and S3

App `{내가 지운 amplify app id}` not found.

NotFoundException: App `{내가 지운 amplify app id}` not found.
    at Object.extractError (/Users/geoseong/.npm-packages/lib/node_modules/@aws-amplify/cli/node_modules/aws-sdk/lib/protocol/json.js:51:27)
```

- `frontend/amplify/backend/amplify-meta.json`, `frontend/amplify/team-provider-info.json`, 그리고 `frontend/amplify/#current-cloud-backend/amplify-meta.json`에 보면 내가 지운 amplify app id인 `AmplifyAppId` 잔재가 남아 있다.
```
  "AmplifyAppId": "{내가 지운 amplify app id}"
```

- AWS 웹 콘솔에서 amplify 프로젝트를 다시 생성한다.
  - Deploy에서 `GET STARTED` 버튼을 눌러서 github repository와 연동한다.
  - 생성 후 좌측 메뉴를 펼쳐서 General을 들어간 후, `App ARN`에 있는 것 중 가장 마지막에 있는 id부분을 Copy한다.
    - `arn:aws:amplify:{region}:{account}:apps/{새로추가된 amplify id}`

- `frontend/amplify/backend/amplify-meta.json`, `frontend/amplify/team-provider-info.json`, `frontend/amplify/#current-cloud-backend/amplify-meta.json`에 남아 있는 잔재`AmplifyAppId` 를 새로운 amplify id로 바꿔치기 해 본다.
```
  "AmplifyAppId": "{내가 지운 amplify app id}"
```

- 이제 다시 web hosting을 cli로 추가 해 보자.
```
$ amplify add hosting

? Select the plugin module to execute Hosting with Amplify Console (Managed hosting with custom domains, Continuous deployment)

You have already connected branches to your Amplify Console app. Please visit the Amplify Console to manage your branches.
```
- 요건 이미 콘솔에 세팅 해 놨으니 아무런 액션도 안했다는 것이다.
- 그래서 `amplify pull` 을 해 보았으나 역시 아무런 반응이 없었다.

- CloudFormation의 Stack의 Resources나 Output, Parameter, Template 어디에도 기존의 남아 있는 잔재 `AmplifyAppId`가 없었다. `AmplifyAppId` 자체가 없다. 연결이 안되어 있는 것 같아 보인다.

- 그치만 분명 `amplify add hosting`을 하기 전에는 `frontend/amplify/backend/amplify-meta.json`, `frontend/amplify/team-provider-info.json`, `frontend/amplify/#current-cloud-backend/amplify-meta.json`의 `AmplifyAppId` 값을 새로운 amplify id로 바꿔치기 했는데도 `amplify add hosting` 실행을 하면 예전 `AmplifyAppId` 값으로 되돌려져 있다.

- **연결 고리를 찾지 못하겠다.** Manual하게 바꾸는 방법도 모르겠다.

- 프로젝트를 지우고 다시 할 수 밖에...
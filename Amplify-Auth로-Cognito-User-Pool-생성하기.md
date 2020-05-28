아래 문서를 보면서 step by step으로 따라하기
- [Getting Started: AUTHENTICATION](https://docs.amplify.aws/lib/auth/getting-started/q/platform/js#authentication-with-amplify)

1. 프로젝트의 `frontend` 폴더에 들어가서 Amplify CLI를 입력한다
```
amplify add auth
```

2. CloudFormation에 amplify 리소스 생성시키는 Stack이 만들어지면서 Cognito UserPool이 생성된다.

3. React Amplify Framework 및 ui library를 설치한다. (Amplify에선 개발자가 편하게 쓰라고 자체 UI library가 존재한다)
```
yarn add aws-amplify @aws-amplify/ui-react
```

4. withAuthenticator를 `pages/_app.tsx`의 컴포넌트에다가 씌우면 Amplify 자체제공 회원 로그인/가입/비번찾기 화면이 나온다
처음 localhost:3000을 들어가면 Amplify UI가 뜨고, 로그인을 하면 그 이후에 `pages/index.tsx`에 대한 내용이 나오게 된다.
```
import React from 'react';
import { withAuthenticator, AmplifySignOut } from '@aws-amplify/ui-react';

const App = () => (
  <div>
    <AmplifySignOut />
    My App
  </div>
);

export default withAuthenticator(App);
```
아래 문서를 보면서 step by step으로 따라하기
- [Getting Started: AUTHENTICATION](https://docs.amplify.aws/lib/auth/getting-started/q/platform/js#authentication-with-amplify)

1. 프로젝트의 `frontend` 폴더에 들어가서 Amplify CLI를 입력한다

- [Getting Started: Authentication with Amplify](https://docs.amplify.aws/lib/auth/getting-started/q/platform/js#authentication-with-amplify)
```
amplify add auth
...

? Do you want to use the default authentication and security configuration? Default configuration
? How do you want users to be able to sign in? Username
? Do you want to configure advanced settings?  No, I am done.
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

5. `next dev` CLI를 실행해서 개발서버를 켜면, 로그인 UI는 잘 뜨지만, 그 이후에 에러가 나온다.
![스크린샷 2020-05-30 오후 1 52 38](https://user-images.githubusercontent.com/19166187/83319852-e3388d00-a27c-11ea-998d-ef1aac45e380.png)

6. 5번과 같은 에러 증상에 대한 해결책을 아직까지 찾지 못해서 `withAuthenticator` 방식이 아닌 `AmplifyAuthenticator`, `AmplifySignOut`, `AmplifySignUp` 등의 UI 컴포넌트를 직접 import해서 사용하기로 했다
```
import {
  AmplifyAuthenticator,
  AmplifySignIn,
  AmplifySignOut,
  AmplifySignUp,
} from '@aws-amplify/ui-react';

const Authenticator = ({ children }) => {
  return (
    <AmplifyAuthenticator usernameAlias='email'>
      <AmplifySignUp
        slot='sign-up'
        usernameAlias='email'
        formFields={[
          {
            type: 'email',
            label: 'Custom email Label',
            placeholder: 'custom email placeholder',
            required: true,
          },
          {
            type: 'password',
            label: 'Custom Password Label',
            placeholder: 'custom password placeholder',
            required: true,
          },
          {
            type: 'phone_number',
            label: 'Custom Phone Label',
            placeholder: 'custom Phone placeholder',
            required: false,
          },
        ]}
      />
      <AmplifySignOut />
      {children}
    </AmplifyAuthenticator>
  );
};

export { Authenticator };

```
## 외부 non-AppSync GraphQL API 호출 시 Header 없이 호출시키는 방법

[Medium: AWS Amplify API Library로 외부 graphql API 호출 해 보기](https://medium.com/@parkopp/amplify-api-library%EB%A1%9C-%EC%99%B8%EB%B6%80-graphql-api-%ED%98%B8%EC%B6%9C-%ED%95%B4-%EB%B3%B4%EA%B8%B0-8ca5930d511f)

## 외부 GraphQL API에 Header를 넣어서 호출시키는 방법
### Amplify & Apollo client와 함께 사용
Amplify Docs에 대표적으로 소개되고 있는 방법이다
- [Amplify Docs: Using AWS AppSync SDK](https://docs.amplify.aws/lib/graphqlapi/authz/q/platform/js#using-aws-appsync-sdk)
- [YouTube: How to deploy an Apollo GraphQL server running in AWS Lambda with Amplify Functions](https://www.youtube.com/watch?v=IFl7cEToXxI)

```js
import AWSAppSyncClient, { AUTH_TYPE } from 'aws-appsync';
import awsconfig from './aws-exports';

const client = new AWSAppSyncClient({
  url: awsconfig.aws_appsync_graphqlEndpoint,
  region: awsconfig.aws_appsync_region,
  auth: {
    type: AUTH_TYPE.API_KEY,
    apiKey: awsconfig.aws_appsync_apiKey,
  },
});
```

### Amplify 만으로 사용
- [Amplify Docs: Set Custom Request Headers for non-AppSync GraphQL APIs](https://docs.amplify.aws/lib/graphqlapi/create-or-re-use-existing-backend/q/platform/js#set-custom-request-headers-for-non-appsync-graphql-apis)
- [Medium: Introducing the AWS Amplify GraphQL Client](https://medium.com/@dabit3/introducing-the-aws-amplify-graphql-client-8a1a1e514fde)

```js
Amplify.configure({
  API: {
    graphql_endpoint: 'https:/www.example.com/my-graphql-endpoint',
    graphql_headers: async () => ({
      'My-Custom-Header': 'my value'
    })
  }
});
```
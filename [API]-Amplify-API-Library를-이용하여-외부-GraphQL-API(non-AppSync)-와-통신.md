### 외부 non-AppSync GraphQL API 호출 시 Header 없이 호출시키는 방법

[Medium: AWS Amplify API Library로 외부 graphql API 호출 해 보기](https://medium.com/@parkopp/amplify-api-library%EB%A1%9C-%EC%99%B8%EB%B6%80-graphql-api-%ED%98%B8%EC%B6%9C-%ED%95%B4-%EB%B3%B4%EA%B8%B0-8ca5930d511f)

### 외부 GraphQL API에 Header를 넣어서 호출시키는 방법
- Lambda에 세팅해 놓았고,
- Cognito User Pool의 jwt token을 Authorization 헤더에 넣어서 호출하는 방법
  - [How to deploy an Apollo GraphQL server running in AWS Lambda with Amplify Functions](https://www.youtube.com/watch?v=IFl7cEToXxI)
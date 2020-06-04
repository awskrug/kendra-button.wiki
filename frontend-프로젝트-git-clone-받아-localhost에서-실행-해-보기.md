1. $ git clone https://github.com/awskrug/kendra-button.git
1. $ cd frontend/kendra-button-front
1. 현재 AWS Profile 상태 확인해서 양자택일하기
  - 팀이 만든 amplify project의 리소스에 접근하고 싶다면
    1. 팀 리더로부터 IAM User account 정보(aws_access_key_id, aws_secret_access_key)를 받아 로컬에 configure 한다
    1. $ amplify pull
  - 나의 AWS account에 개별적으로 리소스를 만들어서 테스트 해 보고 싶다면
    - $ amplify init
      1. 이 옵션은 Manual로 입력하자 -> `Distribution Directory Path: src/out`
1. npm install (or yarn)
1. npm start (or yarn start)

- 위의 amplify 설정 확인 및 변경은 `frontend/kendra-button-front/amplify/.config/project-config.json`에서 확인 가능
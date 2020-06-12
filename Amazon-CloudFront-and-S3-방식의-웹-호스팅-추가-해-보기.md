## Amazon CloudFront and S3 방식 웹 호스팅 추가 해 보기

## CLI 시연

$ amplify add hosting

? Select the plugin module to execute `Amazon CloudFront and S3`

? Select the environment setup: `PROD (S3 with CloudFront using HTTPS)`

? hosting bucket name `kendrabuttonhosting`

Static webhosting is disabled for the hosting bucket when CloudFront Distribution is enabled.

You can now publish your app using the following command:

Command: amplify publish

---

## 주의

만약에 amplify publish를 할 때 경로를 못 잡겠다는 에러가 나온다면,

```
$ amplify publish

✖ There was an error pulling the backend environment dev.
An error occured during the push operation: ENOENT: no such file or directory, open '/Users/geoseong/Documents/Study/AWS/kendra-button/amplify/team-provider-info.json'
FAIL: 1
```

`frontend/kendra-button-front/amplify/.config/local-env-info.json` 파일에 들어가서 경로를 고쳐주자.
```json
{
    "projectPath": "[고쳐줄 경로]",
    "defaultEditor": "vscode",
    "envName": "dev"
}
```
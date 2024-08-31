## 📌 이전 세미나 과제 내용
1. s3 버킷을 생성하고
2. IAM 서비스에서 사용자 생성, 엑세스 키 발급
3. 배포용 레포지토리 생성 
4. 엑세스 키 추가, 워크플로우 설정
5. 과제 관련 설명, 배포 후 화면, 링크 작성

## 🌟 어려웠던 점
1. 생성된 리액트 루트 디렉토리 안에 들어가서 깃 init을 해야 하는 걸 몰라서 에러 발생으로 어려움을 느꼈다.
2. yarn start를 하면 경고로만 뜨던 사항들이 배포할 때 모두 에러로 받아들여진다. => 배포 실패

## ✨ 해결을 위해 했던 노력
구글링을 열심히 했습니다

## 📚 위의 과정에서 알게된 점 혹은 느낀점
1. 리액트 루트 디렉토리를 통째로 올리면 배포가 안된다.
<br/> => 리액트 프로젝트를 생성하면 생기는 프로젝트 **루트 디렉토리로 이동한 후에 git init을 실행**해야지 배포 실패가 안 뜬다.
2. CI는 기본 true로 설정되어 있고, 그 경우 경고를 에러로 인식한다.
<br/> => 워크플로우 파일 내용에서 name: build 항목 안에 <**run: CI='false' npm run build**>를 입력해 주면 배포 과정에서 경고 사항들을 에러로 받아들이지 않고 넘길 수 있게 된다. 
3. 특정 레포지토리 클론 후 다른 레포지토리에 연결하는 경우 <**git remote remove origin**>을 입력해서 기존 클론 받은 레포와의 연결을 꼭 해제해야 한다.

## 🦁 아기사자들과 나누고 싶은 정보
위에 제가 알게된 점 + <br/>
CI를 false로 설정하고 경고를 무시하는 경우 실제로 필요한 경고도 모두 무시될 수 있기 때문에 <br/>
빌드 과정에서 발생하는 모든 경고를 이해하고, 무시해도 되는지를 확실히 판단하고 사용하는 게 좋다.


## 🪄 배포된 화면
**로그인이 안돼서 사용자 이름이 뜨지 않는 점 참고해 주세요~**
<img width="1440" alt="스크린샷 2024-08-31 오후 10 58 53" src="https://github.com/user-attachments/assets/ecea59d9-7b60-48c5-8f08-3013639efade">
<img width="1440" alt="스크린샷 2024-08-31 오후 11 02 24" src="https://github.com/user-attachments/assets/0a5d0ecc-3386-477b-88f6-7df826ebd584">
<img width="1440" alt="스크린샷 2024-08-31 오후 11 02 50" src="https://github.com/user-attachments/assets/4015584c-9763-4e7d-9f49-102a0f564ae8">
<img width="1440" alt="스크린샷 2024-08-31 오후 11 05 09" src="https://github.com/user-attachments/assets/59f69ef8-68e1-42f5-91b9-b5f6cc24a925">
<img width="1440" alt="스크린샷 2024-08-31 오후 11 05 55" src="https://github.com/user-attachments/assets/026b997e-2be4-4064-b03e-5dc3576fbf9f">
<img width="1440" alt="스크린샷 2024-08-31 오후 11 09 21" src="https://github.com/user-attachments/assets/81a13e9a-0e09-4f47-9a70-dc1cbc2cea4c">






## 🔗 배포 링크
http://hwyunjung-bucket.s3-website.ap-northeast-2.amazonaws.com/

## 🔗 레퍼런스
https://velog.io/@zemma0618/GitHub-Actions-Treating-warnings-as-errors-because-process.env.CI-true-%EC%97%90%EB%9F%AC
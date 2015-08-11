https://travis-ci.org  
위 홈페이지에서 (자신이 어드민 권한을 갖고 있는 저장소에 한하여) 저장소에 travis ci가 동작할 수 있도록 추가합니다.

그 후에 .travis.yml파일을 프로젝트 최상위에 추가하고, 커밋하고 푸쉬해서 travis CI를 사용할 수 있습니다.  
기본 설정으로는 빌드 성공/실패 여부를 github에 설정된 메일로 메일을 보내줍니다.  

기본 설정에서는 badge가 표시되지 않습니다.  
badge를 표현하려면 README.md에 다음과 같은 코드를 추가하여야 합니다.
```
[![Build Status](https://travis-ci.org/JeongMinCha/apus.svg)](https://travis-ci.org/JeongMinCha/apus)
```
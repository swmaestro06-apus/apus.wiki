https://travis-ci.org  
위 홈페이지에서 (자신이 어드민 권한을 갖고 있는 저장소에 한하여) 저장소에 travis ci가 동작할 수 있도록 추가합니다.
* travis-ci.org 접속
* 자신의 저장소와 연동
* My Repositories에서 +버튼을 클릭하여 연동하고자 하는 저장소에 체크를 함.

그 후에 .travis.yml파일을 프로젝트 최상위에 추가하고, 커밋하고 푸쉬해서 travis CI를 사용할 수 있습니다.  
기본 설정으로는 빌드 성공/실패 여부를 github에 설정된 메일로 메일을 보내줍니다.  

기본 설정에서는 badge가 표시되지 않습니다.  
badge를 표현하려면 README.md에 다음과 같은 코드를 추가하여야 합니다.  
(아래 코드에서 사용자 이름과 프로젝트 명을 적당히 변경하여 사용할 수 있습니다. 혹은, travis-ci 홈페이지에서 프로젝트 명 우측에 있는 배지 이미지를 클릭하신 후에 Markdown으로 형식을 선택한 후에 나오는 텍스트 코드를 복사하여 README.md파일에 복사 붙여넣기를 하면 됩니다.)
```
[![Build Status](https://travis-ci.org/JeongMinCha/apus.svg)](https://travis-ci.org/JeongMinCha/apus)
```



현재 fork를 뜬 제 계정 저장소에 travis CI를 연동해두었습니다. 아직 자동화 빌드를 어떤식으로 할지 설정을 하지 않았기 때문에 기본적인 .travis.yml 파일만 존재하여서 제대로 된 빌드가 실행되지 않고, 실패가 뜨는 상황입니다.  

기본적으로 아무런 설정없이 yml파일을 작성하는 경우, 아래와 같은 명령어를 치는 것과 동일하며, 그에 대한 결과를 보여줍니다.
```
./configure && make && make test
```

ps. 그리고 Travis CI를 연동하면 push하자마자 결과가 나오진 않습니다 보통 한 15초 정도는 기다리셔야 할 겁니다. (가장 쉬운 예제 프로젝트에서도 그 정도 걸렸으니, 더 오래 기다리셔야 할 수도 있습니다.)
Linux 개발환경 사용하므로, Linux기준으로 설명합니다.  
### Linux Requirements
These are the base requirements to build and use Google Test from a source  
package (as described below):  
* GNU-compatible Make or gmake  
* POSIX-standard shell  
* POSIX(-2) Regular Expressions (regex.h)  
* A C++98-standard-compliant compiler  

1. 구글테스트 프레임워크를 다운로드 받습니다.  
$ wget http://googletest.googlecode.com/files/gtest-1.7.0.zip  

2. 다운받은 압축파일을 압축해제하고, 빌드합니다.  
$ unzip gtest-1.7.0.zip  
$ cd gtest-1.7.0  
$ ./configure  
$ make  

3. 환경변수 설정 (GTEST_DIR이 gtest-1.7.0 폴더를 가리키도록 적당히 사용할 것)  
$ export GTEST_DIR=$(pwd)  

4. test 코드 작성 후 빌드한다.  
$ g++ -isystem ${GTEST_DIR}/include -pthread -I${GTEST_DIR} -c ${GTEST_DIR}/src/gtest-all.cc  
(-c 옵션의 아규먼트에 원하는 테스트 코드를 입력하면 됩니다.)  
$ ar -rv libgtest.a gtest-all.o
(gtest-all.o는 앞과정에서 생성된 오브젝트 파일을 가리킴)

5. 생성된 libgtest.a 폴더를 lib폴더에 옮긴다.  
$ mv libgtest.a lib  

6. 만들어진 라이브러리와 헤더파일을 시스템에 설치한다.  
$ sudo cp -a include/gtest /usr/include  
$ sudo cp -a lib/.libs/* /usr/lib/  

7. 링커의 캐쉬를 업데이트하고, GNU 링커가 추가된 라이브러리를 제대로 인식하는지 체크해봅니다.  
$ sudo ldconfig -v | grep gtest  
이 때 아래의 결과를 볼 수 있을 것입니다. (그렇지 않은 경우 제대로 수행하지 못한 것)  
libgtest.so.0 -> libgtest.so.0.0.0  
libgtest_main.so.0 -> libgtest_main.so.0.0.0  

### 사용법
이제, 링커를 사용할때 -lgtest 옵션을 주어서 google test framework 라이브러리를 링크할 수 있습니다. 만약에 test에 대한 main routine을 작성하지 않을 경우, -lgtest_main 옵션을 명시적으로 주어야 합니다.  
$ g++ ... -I$GOOGLETESTDIR/include -L$GOOGLETESTDIR/lib -lgtest -lpthread  

### 예제
samples/폴더 아래에 있는 sample1.cc 와 sample_unittest.cc 파일에 대해서 예제를 진행해보도록 하겠습니다.
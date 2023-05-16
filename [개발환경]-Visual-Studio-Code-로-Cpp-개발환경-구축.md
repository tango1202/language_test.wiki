# 개요

Visual Studio Code 에서 C++ 을 사용하려면, MinGW(GNU C++)와 C/C++ Extension 설치가 필요합니다.

# Visual Studio Code 설치
다음 링크에서 Visual Studio Code 를 다운로드 받고 설치합니다.
[Visual Studio Code(https://code.visualstudio.com/download)](https://code.visualstudio.com/download)

# 컴파일러 설치(GNU C++ 컴파일러)

1. 다음 링크에서 MinGW(Minimalist GNU for Windows)를 다운로드 받습니다.
[MinGW(https://sourceforge.net/projects/mingw/files/latest/download)](https://sourceforge.net/projects/mingw/files/latest/download)

2. `minggw-get-set`을 실행하여 설치합니다.

3. MinGW installation에서 `mingw-developer-toolkit`, `minw32-base`, `minw32-gcc-g++`, `msys-base`를 선택하고 `Mark for Installation`을 선택합니다.
![image](https://github.com/tango1202/cppTest/assets/133472501/d7eb06a8-7965-41d7-9040-8ebd57600f80)

4. `Installation/Apply Changes` 를 실행후, 대화상자에서 `Apply`를 실행합니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/ded4f1af-f97e-4d2f-9b6e-5d73b9557449)
![image](https://github.com/tango1202/cppTest/assets/133472501/f465e21e-c383-4d8f-b2d5-c247339c558c)

5. `제어판/시스템 환경 변수 편집`(sysdm.cpl) 을 실행하여 대화상자에서 `환경변수` 버튼을 클릭하여 `Path` 에 `MinGW/bin` 폴더를 추가합니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/a9b07170-4305-4f08-9ff2-6e12a5dc1c28)
![image](https://github.com/tango1202/cppTest/assets/133472501/6562f7ac-6204-46d9-bccc-12aa90b895ff)
![image](https://github.com/tango1202/cppTest/assets/133472501/9c32ac39-e86a-46c8-b2d8-7e14eaa4fb9f)

6. Path 설정을 확인하기 위해 `cmd` 를 실행하여 `gcc -v`를 입력하여 버전을 확인합니다.
![image](https://github.com/tango1202/cppTest/assets/133472501/a91a70a6-4cd0-4604-8dc8-3c1e1efde81f)

# Visual Studio Code Extension 설치

1. `Extension`(Ctrl+Shift+X) 탭을 클릭하여 Extension을 실행합니다. 

2. `C++`로 검색하고 `C/C++` 와 `C/C++ Extension Pack`을 설치후 반영 확인을 위해 Visual Studio Code를 재실행합니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/04b71b8d-971d-401f-96b4-9ff94541e706)


# C++ 코드 작성과 빌드 구성
1. `File/Open Folder` 를 실행하여 작업 폴더를 엽니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/d2e4130b-5668-4333-b4c4-49f1e472526c)

2. `New File, New Folder` 버튼을 이용하여 `main.cpp` 파일을 생성합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/e62557ba-1fd0-43cc-b353-ee3b890aebd1)

3. 하기 코드를 작성합니다.

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!!!" << std::endl;
    return 0;
}
```

4. `Run/debug`(F5)를 눌러 디버깅을 시작하면, 컴파일러 선택 화면이 나옵니다. `g++.exe`를 선택합니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/ccd28f43-ce02-4454-b87d-84df9de9d0d8)

5. 실행결과로 `EXPLORER`에 `.vscode`폴더가 추가되고, `Debug Console`에 `Hello world!!!` 가 표시됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/cf70d9fc-376a-4667-932e-02b89f701aa5)

6. `.vscode`에는 `task.json`파일이 있고, `g++.exe`로 컴파일 및 디버깅 하기 위한 정보들이 포함됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/703fe678-4f8f-46bd-860b-aae56c1d4f4c)


# C++ 속성 설정

1. `View/Command Palette`(Ctrl+Shift+P) 실행후  `C/C++ : Edit Configurations(UI)`을 실행합니다. 
2. `C++ standard`를 `C++23`으로 변경합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/fdf8f25d-5438-49a4-b25d-bd89f8d55a8c)


3. 그러면 `.vscode` 에 `c_cpp_properties.json` 파일이 생성됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/2e7393d6-dc91-42d2-bc00-b6a2582081f8)










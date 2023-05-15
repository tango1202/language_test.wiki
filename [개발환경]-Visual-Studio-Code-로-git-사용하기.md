# 개요
git 을 설치했다면 Visual Studio Code에서 UI를 통해 git을 사용할 수 있습니다.

# Git 초기화

1. git을 `commit` 하기 위해선 `user.email`과 `user.name`설정이 필요합니다. 설정되지 않았다면, `TERMINAL`에 하기와 같이 입력합니다.

```ini
git config --global user.email "xxx@xxx.com"
git config --global user.name "myname"
```
2. Visual Studio에서 git 관리할 폴더를 열고, `Source Control\Initialize Repository`을 실행합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/bcc5faf8-6544-46b1-b24f-28472efe9b62)

3. 그러면 폴더내의 파일들이 `Changes`에 표시됩니다. 이때 파일탭등 파일정보에 `U`가 표시됩니다.(Untracked 되었다는 표시입니다.)
# 이미지에 강조 추가 필요
![image](https://github.com/tango1202/language_test/assets/133472501/4e4cfd29-c92f-4821-b4b6-5bd0025e9379)

4. .vscode폴더의 json 파일들과 exe 파일은 관리할 필요가 없으므로, `.gitignore`에 작성하여 제외시킵니다. `EXPLORER` 에서 `New File`(
![image](https://github.com/tango1202/language_test/assets/133472501/4a8f190a-134f-4f5e-bc5e-a3b43828e4e5)
) 을 선택하여 새파일을 생성합니다. 파일명을 `.gitignore`로 작성 하고, 파일 본문에는 하기 내용을 입력합니다. 작업을 마쳤으면 저장합니다.(이때 `.gitignore`파일은 꼭 git에서 관리하는 root 폴더에 작성해야 합니다.)

```ini
.vscode/
*.exe
```

![image](https://github.com/tango1202/language_test/assets/133472501/2001d348-029e-47ba-a107-0625e6258135)

5. `Source Control`을 확인하면, `.gitignore` 와 `main.cpp`만 Untracked로 관리되는 걸 확인할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/a63e853b-a7f6-4c86-b04b-d5b14d412a7b)

# Git 기본사용(add, commit)

1. 파일을 `staged`상태로 전환하는 `add`를 하기 위해서는 파일 옆의 `+` 버튼을 클릭합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/10e2bb47-4df0-4c3d-b430-a773001534ba)

2. 그러면 `Staged Changes` 로 옮겨지고, 이후 `-` 버튼을 클릭하여 취소할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/89a6894a-b424-4633-9294-691ba1c8566e)

3. 상단 메시지를 입력하고 `Commit` 버튼을 클릭합니다.(메시지를 입력하지 않으면 커밋 메시지 에디터가 표시됩니다.) 

![image](https://github.com/tango1202/language_test/assets/133472501/7e818160-f33b-4bea-82b7-8d68f5206ab2)

4. `main.cpp` 도 커밋(main 파일 커밋입니다. 로 메시지 입력)하고 나면, 하기와 같이 `Source Control`의 관리 대상 파일들이 모두 사라집니다.

![image](https://github.com/tango1202/language_test/assets/133472501/f85a16a1-7b3c-4924-a6d3-d45241238fba)

# 수정 파일 비교

1. `main.cpp` 파일을 하기와 같이 수정하고 저장합니다. 이때 파일탭 상단에 `M`이 표시됩니다.(Modified 되었다는 표시입니다.) 또한 `Source Control`에서 `main.cpp` 파일을 선택하면, 수정된 코드를 비교하여 확인할 수 있습니다.(왼쪽은 commit된 곳의 파일, 오른쪽은 현재 Working Tree에서 수정된 파일)

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!!!" << std::endl;
    std::cout << "코드를 추가했습니다" << std::endl;
    return 0;
}
```

![image](https://github.com/tango1202/language_test/assets/133472501/725e89fd-2eec-43cd-b99d-4af27b2390a7)


2. `TERMINAL`에서 git 관련 명령들을 그대로 사용할 수 있습니다. 수정된 main.cpp 파일 정보가 보입니다.

![image](https://github.com/tango1202/language_test/assets/133472501/e477e518-4afb-4c34-adc5-d2f407dae8bb)

# Git 커밋 되돌리기

1. `Source Control/...메뉴/Commit/Undo Last Commit`을 사용하면 직전 Commit을 취소할 수 있습니다. `revert`처럼 이전 커밋 상태로 전환하는게 아니라, 커밋 명령을 취소한 상태(staged로 상태 전환)이어서 비교적 안전하고, 커밋 관리도 깔끔하게 할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/b148ca5d-ff35-4698-8e2d-93e2955cbad1)

# GitLens 사용

1. Extension 에서 GitLens를 검색하여 install 합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/959d9ba0-9b3b-4e36-82df-19280e6a9a38)

2. 그러면 `Source Control` 에 하기와 같이 다양한 메뉴가 표시됩니다. `COMMITS`에서 'Show Commit Graph`를 실행하여, 커밋 상황을 확인 할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/c25a7e1d-e03d-4dbb-8161-5311a1458fdb)


# Git History 사용

1. Extension 에서 Git History를 검색하여 install 합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/10d0bff3-f177-4a00-9744-7d7df2009630)

2. `View\Command Palette`(Ctrl+Shift+P) 를 실행하고, Git View History(git log)를 실행합니다. 그러면, 하기와 같이 커밋 목록이 표시되고, 특정 커밋을 선택하면, 커밋된 파일 목록이 나타납니다.

![image](https://github.com/tango1202/language_test/assets/133472501/b335f816-65c3-4e3f-870b-87226b4513a6)

3. 하기 메뉴를 통해 파일 내용 보기(View), 작업공간 파일(Working Tree)과 비교하기(Workspace)등을 수행할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/08e132fc-4c57-46d2-8cee-18fe450d4553)





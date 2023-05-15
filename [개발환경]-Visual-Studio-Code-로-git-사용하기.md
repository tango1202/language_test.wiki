# 개요
git 을 설치했다면 Visual Studio Code에서 UI를 통해 git을 사용할 수 있습니다.

# Git 초기화 및 기본 사용

1. git을 `commit` 하기 위해선 `user.email`과 `user.name`설정이 필요합니다. 설정되지 않았다면, `TERMINAL`에 하기와 같이 입력합니다.

```ini
git config --global user.email "xxx@xxx.com"
git config --global user.name "myname"
```
2. Visual Studio에서 git 관리할 폴더를 열고, `Source Control\Initialize Repository`을 실행합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/ec2b6887-a273-4ad9-811d-a4732b03733e)

3. 그러면 폴더내의 파일들이 `Changes`에 표시됩니다. 이때 파일탭 상단에 `U`가 표시됩니다.(Untracked 되었다는 표시입니다.)
 
![image](https://github.com/tango1202/language_test/assets/133472501/c44effa1-ddae-4d63-9bd5-fac08e5a51c2)

4. .vscode폴더의 파일들과 exe파일은 관리할 필요가 없으므로, `.gitignore`에 작성하여 제외시킵니다. `EXPLORER` 에서 root 폴더에 `New File`(
![image](https://github.com/tango1202/cppTest/assets/133472501/5da8e6be-bcf3-4fad-b82c-328d54f3368e)
) 을 선택하여 새파일을 생성하고, 하기와 같이 파일명을 `.gitignore`로 작성후 하기 내용을 작성후 저장합니다.

```ini
.vscode/
*.exe
```

![image](https://github.com/tango1202/language_test/assets/133472501/34f014a7-f914-4977-ac79-8cb005129767)

5. `Source Control`을 확인하면, `.gitignore` 와 `main.cpp`만 Untracked로 관리되는 걸 확인할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/9c4467c3-7cc6-405f-9c08-187cc198b2d6)

6. 파일을 `staged`상태로 전환하는 `add`를 하기 위해서는 파일 옆의 `+` 버튼을 클릭합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/68b3ef73-6bf4-49d0-8794-0fbe5f8ea612)

7. 그러면 `Staged Changes` 로 옮겨지고, 이후 `-` 버튼을 클릭하여 취소할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/6cc0093e-fb6b-43e0-ad88-2f4748dc0968)

8. `Commit`을 위해서는 상단 메시지를 입력하고 `Commit` 버튼을 클릭합니다.(메시지를 입력하지 않으면 커밋 메시지 에디터가 표시됩니다.) 

![image](https://github.com/tango1202/language_test/assets/133472501/c9b75521-a74a-4840-8e11-415127cdf281)

9. `main.cpp` 도 커밋(main 파일 커밋입니다. 로 메시지 입력)하고 나면, 하기와 같이 `Source Control`의 관리 대상 파일들이 모두 사라집니다.

![image](https://github.com/tango1202/language_test/assets/133472501/af5e9f8f-7267-473f-add7-94f45ad1c9ba)

10. `main.cpp` 파일을 하기와 같이 수정하고 저장합니다. 이때 파일탭 상단에 `M`가 표시됩니다.(Modified 되었다는 표시입니다.), 또한 `Source Control`에서 `main.cpp` 파일을 선택하면, 수정된 코드를 비교하여 확인할 수 있습니다.(왼쪽은 commit된 곳의 파일, 오른쪽은 현재 Working Tree에서 수정된 파일)

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!!!" << std::endl;
    std::cout << "코드를 추가했습니다" << std::endl;
    return 0;
}
```

![image](https://github.com/tango1202/language_test/assets/133472501/16c5163e-24fd-48d2-9bda-07b764ead4d4)


11. `TERMINAL`에서 git 관련 명령들을 그대로 사용할 수 있습니다. 수정된 main.cpp 파일 정보가 보입니다.

![image](https://github.com/tango1202/language_test/assets/133472501/73e01a00-dd1b-48a2-9b9e-ec0afb193f97)

12. `Source Control/...메뉴/Commit/Undo Last Commit`을 사용하면 직전 Commit을 취소할 수 있습니다. `revert`처럼 이전 커밋 상태로 전환하는게 아니라, 커밋 명령을 취소한 상태(staged로 상태 전환)이어서 비교적 안전하고, 커밋 관리도 깔끔하게 할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/8f856dc3-eeb7-47b4-b7c8-a79e2ba8269e)

# GitLens 사용

1. Extension 에서 GitLens를 검색하여 install 합니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/7efa5174-bf53-4a37-8da4-002e9f060ea7)

2. 그러면 `Source Control` 에 하기와 같이 다양한 메뉴가 표시됩니다. `COMMITS`에서 'Show Commit Graph`를 실행하여, 커밋 상황을 확인 할 수 있습니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/924eca5b-042b-4ed5-a76f-29b4a9c108ee)


# Git History 사용

1. Extension 에서 Git History를 검색하여 install 합니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/75dbf8d9-3d6a-4525-bf62-d366ba653f00)

2. `View\Command Palette`(Ctrl+Shift+P) 를 실행하고, Git View History(git log)를 실행합니다. 그러면, 하기와 같이 커밋 목록이 표시되고, 특정 커밋을 선택하면, 커밋된 파일 목록이 나타납니다.

![image](https://github.com/tango1202/language_test/assets/133472501/81256a90-e8e8-4332-855e-9f4c9588b332)

3. 하기 메뉴를 통해파일 내용 보기(View), 작업공간 파일과 비교하기(Workspace)등을 수행할 수 있습니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/babf14fc-60df-42a1-873f-89ecba6924a6)





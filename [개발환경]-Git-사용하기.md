# 개요

Git은 소스코드의 이력을 관리하는 편리한 도구 입니다.

로컬 레포지토리를 통해 자신의 코드를 관리하고, 원격 레포지토리를 통해 다른 사람과 협업하여 공동개발을 할 수 있습니다.

![image](https://github.com/tango1202/cppTest/assets/133472501/018e320f-92da-4c3c-b83c-7f7629715066)



# Git 설치
다음 링크에서 git 을 다운로드 받고 설치합니다.
[git(https://www.git-scm.com/downloads)](https://www.git-scm.com/downloads)

# Git 초기화

1. git을 `commit` 하기 위해선 `user.email`과 `user.name`설정이 필요합니다. 하기와 같이 설정합니다.

```ini
git config --global user.email "xxx@xxx.com"
git config --global user.name "myname"
```

2. 탐색기에서 git 관리를 하고 싶은 폴더에서 우클릭하여 git bash를 실행합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/535e0410-4611-434d-9ad4-53a406d55b92)

3. `git status`를 실행하여 상태를 확인합니다. git을 초기화 하지 않아 오류 메시지가 나옵니다.

![image](https://github.com/tango1202/language_test/assets/133472501/c301b9f6-9a75-477d-a7f1-15eb42b2f82e)

4. `git init`를 실행하여 초기화 합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/073aac6a-1ba4-466e-8915-15d4cb27d3e1)

5. `git status` 를 실행하여 상태를 확인합니다. 아직 `commit` 되지 않았고, `main.cpp`파일과 `main.exe`파일이 `untracked`로 되어 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/298b80db-d4c1-474d-a40d-265c56996623)

6. exe 파일의 경우는 이력관리가 필요없으므로 `.gitignore` 파일을 다음과 같이 만들어 `*.exe` 를 추가합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/5dc172b7-c7fc-492c-aa58-58122c2c5311)

7. `git status`를 다시 실행하면 `.gitignore`가 추가되고, `exe`파일이 빠진게 확인됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/9bd09fa4-a431-4af0-b037-c44ebfb46f44)

# Git 기본 사용(add, commit)

1. `git add .`을 실행하여 파일을 `staged` 상태로 전환합니다. (참고로 `git add *`을 사용하면 delete 된 파일은 staged가 되지 않습니다)`git status`를 사용해서 확인하면, 아직 `commit` 되지 않았고, .gitignore와 main.cpp가 `staged` 상태임을 알려줍니다. (또한 `git rm --cached`로 `unstage` 할 수 있다고 안내합니다.)

![image](https://github.com/tango1202/language_test/assets/133472501/f54493e6-4cdd-481f-b586-0bd2bfbef9fd)

2. `git commit`을 실행하면 메시지 작성을 위한 편집창이 하기와 같이 나타납니다.

![image](https://github.com/tango1202/language_test/assets/133472501/74de560d-2a09-438c-ab1b-2685ffd3a8da)

3. `insert`키를 눌러 메시지 작성후(#이 있는 라인을 지우고 메시지 작성) `ESC`누르고 :wq를 눌러 에디트창을 닫습니다. 그러면 하기와 같이 `commit` 성공 메시지가 표시됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/b109446a-90fa-406f-8e2f-62e8c3382c9c)
![image](https://github.com/tango1202/language_test/assets/133472501/4551c1b0-7f5c-4bec-a4ed-440a2b1bd519)


4. `git status`를 실행하여 `commit`된 상태를 확인합니다. 혹은 `git log`를 이용하여 커밋 메시지와 함께 볼 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/55586908-eff6-4a8e-90f1-278fbe0db38d)

5. 커밋 메시지를 수정하고 싶다면 `git commit --amend`로 가장 최근 커밋의 메시지를 수정할 수 있습니다. 2번의 에디트 창이 표시됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/6937d1c8-437c-4c82-9521-74ef22f5be6d)

# Git 커밋 되돌리기(revert)

1. 본 따라하기로 파일이 삭제되니, 안전한곳에 파일을 보관하시기 바랍니다.

2. `git log --oneline`을 실행하여 되돌릴 커밋의 id를 확인합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/3ea8346b-e4e1-426b-af4a-c79eea0345ad)

3. `git revert id` 를 입력하여 되돌릴 커밋을 되돌립니다. 그러면, 커밋 메시지 편집창이 표시되고, 편집창에 메시지를 작성합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/befe02a3-99aa-47f5-b4e6-6a8c82ec3342)

상기 메시지를 보면 파일들이 delete되어 커밋 명령을 취소한 상태(staged로 상태 전환)가 아니라 이전 커밋 상태(.gitignore와 main.cpp가 없는 상태)로 전환되는 것을 알 수 있습니다. 신규 파일 추가가 있었다면 낭패를 볼 수 있으니 신중하게 사용해야 합니다.











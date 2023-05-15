# 개요

Github는 git을 사용하여 소스코드를 관리하는 원격 저장소 서비스 입니다. Git이 설치되어 있어야 하며, Github에 회원가입을 해야 사용할 수 있습니다.

# 설정방법

1. [Github(https://github.com)](https://github.com)] 에서 회원가입을 합니다.
2. 기본 레지스트리를 생성합니다.
3. Github에서 자동으로 생성하는 레포지토리는 `main`으로 설정되어 있기에 이를 `master`로 변경해 줍니다. `Settings` 탭의 `Default branch`를 수정하시면 됩니다.

![image](https://github.com/tango1202/language_test/assets/133472501/6c18369c-a494-4ade-afd9-3517f399a396)

4. `Code`탭의 코드버튼에서 원격 주소를 확인합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/bd985573-d384-4392-ad6e-4b6d76a065f5)

5. `TERMINAL`에서 하기 코드를 입력하여 원격지 레포지토리를 `origin`으로 설정합니다.(일반적으로 원격지의 이름은 origin 으로 설정합니다.)
```ini
git remote add origin https://github.com/tango1202/language_test.git
```
![image](https://github.com/tango1202/language_test/assets/133472501/75e092b0-936b-48cd-99db-57759bd49902)

5. `git remote`로 원격지 이름을 확인합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/ab56c912-0bde-4e00-89f7-5e1cc23059a0)

# 원격지 레포지토리에서 가져오기(pull)

1. 일반적으로 원격지에 `push`하기 전에 원격지의 내용을 `pull`하는 것이 좋습니다.(Working Tree에 작업중인것이 있다면 미리 commit 하는 것이 좋습니다.) `--allow-unrelated-histories`은 서로 관련 기록이 없는 이질적인 프로젝트를 병합할때 사용합니다. 최초에만 1회 사용합니다.
```ini
git pull origin master --allow-unrelated-histories
```

2. 상기 `pull` 명령을 실행하면 하기와 같이 깃허브 로그인을 요청합니다.

![image](https://github.com/tango1202/language_test/assets/133472501/82d28b6c-3c63-4c0c-9190-047a963e7acd)

3. `Sign in with your browser` 를 선택하고 로그인을 진행합니다.(세션이 끊어지기 전까지 1회만 진행하면 됩니다.)

![image](https://github.com/tango1202/language_test/assets/133472501/349870ef-9fe2-4229-bdaf-b567dfa2aab6)

4. `pull`이 완료되면 하기와 같이 메시지가 나타납니다. 가장 하단에 보면 깃허브의 `README.md`가 생성되었다는 메시지가 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/08183d52-d244-47ac-b17c-03c44c6c9dc1)

# 원격지 레포지토리로 내보내기(push)

1. `push` 전에 깃허브의 레포지토리를 확인합니다. 이직 로컬 내용이 반영되지는 않았습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/7730190b-0bc4-4431-ae75-a774c961408d)

2. `TERMINAL`에서 하기 코드를 입력하여 로컬 내용을 원격지 master 에 `push`합니다.(`pull`의 경우에서처럼 깃허브 로그인을 요청합니다.)
```ini
git push origin master
```
![image](https://github.com/tango1202/language_test/assets/133472501/7b5cfec6-6613-489c-a939-f13ca3decc11)


3. 다시 깃허브의 레포지토리를 확인하면, source_code 폴더의 파일들과 .gitignore가 추가된 것을 확인할 수 있습니다.

![image](https://github.com/tango1202/language_test/assets/133472501/63073c54-69f6-4fbe-ae30-b47dccb1aa5e)







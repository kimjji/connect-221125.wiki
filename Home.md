# Git Study
## Clone & Commit
### make sure you configure your 'user.name' and 'user.email' in git
최초 commit 할때 아래와 같은 에러가 발생하는데,

```cmd
*** Please tell me who you are.

Run

  git config --global user.email "you@example.com"
  git config --global user.name "Your Name"

to set your account's default identity.
Omit --global to set the identity only in this repository.

fatal: no email was given and auto-detection is disabled
```
user.name 과 user.email 이 설정하지 않아서 발생하는 것이다.

```
> git config --global user.name "사용자 이름"
> git config --global user.email "이메일"
```
와 같이 설정하면 에러가 발생하지 않는다.
만약, 다른 정보를 사용하고 싶은 경우 _config_ 를 제거하고 변경된 정보로 입력하면 된다.

## Push
변경된 내용들을 commit 하더라도 실제로 github 에는 적용이되지 않는다. 실제로 local 에만 저장됬을 뿐 remote 저장소인 github 에는 아무 영향이 없다. (이를 분산버전관리라고 한다.) local 에 저장된 변경 내용은 PUSH 해야 remote 에 적용된다.
# make sure you configure your 'user.name' and 'user.email' in git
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



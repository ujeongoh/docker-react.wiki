SSH 키 생성하고 등록하기

1. SSH 키 생성하기
$ ssh-keygen -t ed25519 -C “깃허브 이메일주소”
￼
<img width="496" alt="Generating publicprivate ed25519 key pair" src="https://user-images.githubusercontent.com/103317018/162580287-622cb342-186f-4959-945d-2d545d32f729.png">

Generating public/private algorithm key pair.
Enter a file in which to save the key (/Users/oh/.ssh/id_ed25519): 
—> enter 누름

Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
—> passphrase 입력하고 enter 누르거나 없으면 enter만 누름

2. SSH Agent 시작하기
$ eval "$(ssh-agent -s)"
￼
개발환경에 따라 커맨드가 달라지거나 root access 권한이 있어야함
sudo -s , exec ssh-agent bash, exec ssh-agent zsh… 

3. SSH Config파일 설정하기

아래 커맨드로 Config파일을 연다. 파일이 없다면 생성해준다.
$ open ~/.ssh/config
> The file /Users/you/.ssh/config does not exist.

Config 파일 생성하고 하기 내용 붙여넣기
$ touch ~/.ssh/config
——————————————————
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
—————————————————— 

4. SSH Agent에 SSH Private Key를 추가한다. PassPhrase가 있다면 키체인에 추가한다.
$ ssh-add -K ~/.ssh/id_ed25519

5. 생성된 SSH Key를 깃허브 계정에 추가한다.
￼SSH 키 생성하고 등록하기

1. SSH 키 생성하기
$ ssh-keygen -t ed25519 -C “깃허브 이메일주소”
￼
Generating public/private algorithm key pair.
Enter a file in which to save the key (/Users/oh/.ssh/id_ed25519): 
—> enter 누름

Enter passphrase (empty for no passphrase): [Type a passphrase]
Enter same passphrase again: [Type passphrase again]
—> passphrase 입력하고 enter 누르거나 없으면 enter만 누름

2. SSH Agent 시작하기
$ eval "$(ssh-agent -s)"
￼
개발환경에 따라 커맨드가 달라지거나 root access 권한이 있어야함
sudo -s , exec ssh-agent bash, exec ssh-agent zsh… 

3. SSH Config파일 설정하기

아래 커맨드로 Config파일을 연다. 파일이 없다면 생성해준다.
$ open ~/.ssh/config
> The file /Users/you/.ssh/config does not exist.

Config 파일 생성하고 하기 내용 붙여넣기
$ touch ~/.ssh/config
——————————————————
Host *
  AddKeysToAgent yes
  UseKeychain yes
  IdentityFile ~/.ssh/id_ed25519
—————————————————— 

4. SSH Agent에 SSH Private Key를 추가한다. PassPhrase가 있다면 키체인에 추가한다.
$ ssh-add -K ~/.ssh/id_ed25519

5. 생성된 SSH Key를 깃허브 계정에 추가한다.
￼
SSH and GPG Keys 탭의 New SSH Key 버튼 클릭

￼
SSH Public Key를 클립보드에 복사하여 붙여넣기
$ pbcopy < ~/.ssh/id_ed25519.pub


SSH and GPG Keys 탭의 New SSH Key 버튼 클릭

￼
SSH Public Key를 클립보드에 복사하여 붙여넣기
$ pbcopy < ~/.ssh/id_ed25519.pub


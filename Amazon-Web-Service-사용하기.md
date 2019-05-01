## 시작하기
### 주의할 점
* 꼭 해외 결제가 되는 카드(마스터 카드 등등)을 준비해야 합니다.
* 강제로 1달러가 빠져 나가는데 다시 들어온다고는 하는데 흠좀무입니다

### 가입하기
1. 일단 먼저 신상정보를 작성합니다
2. 그리고 전화번호와 주소를 작성하는 란이 나오는데 전화번호는 인증이 오기 때문에 전화번호만 제대로 적습니다.
3. 카드를 적는데 마스터 카드나 비자 카드와 같은 해외에서도 사용 가능한 카드만 됩니다.

## 구성하기
### 기본적인 구성단계
1. EC2 서비스를 선택하고 인스턴트 시작을 클릭합니다.
2. Amazon Linux AMI 64-bit를 선택합니다.
3. 가만히 놔두고 검토 및 실행을 클릭합니다.
4. 시작하기를 누르고 '새 키 페어 생성'을 누릅니다.
5. 키페어의 이름을 적고 **잘 다운**하고 인스턴트를 봅니다.
6. 이런 저런 정보가 뜨는데 그 중 밑 부분에 중요한 정보가 많습니다.
    * 퍼블릭 DNS(IPv4) : 실제 서버에 접속하는 데 필요한 DNS입니다
    * 프라이빗 IP
### CMD로 리눅스 접속하기
 * 인스턴스 창의 '연결'을 누르시면 자세한 명령어가 나옵니다.
 * 자세한 건 [[여기](https://github.com/kaonmir/Linux_Server/blob/master/OpenSSH%EB%A1%9C%20%EC%95%84%EB%A7%88%EC%A1%B4%20%EC%A0%91%EC%86%8D%ED%95%98%EA%B8%B0.md)] 참조
### 키페어 없이 비밀번호로 AWS에 접속하기
```bash
$ sudo vim /etc/ssh/sshd_config
vim에서 #PasswordAuthentication yes을 PasswordAuthentication yes로 바꾼다.

$ sudo useradd -m [account]
$ sudo passwd [account] 하고 비밀번호 입력
```
* 이제 만든 계정으로 `ssh [account]@[public ip]`하면 된다.
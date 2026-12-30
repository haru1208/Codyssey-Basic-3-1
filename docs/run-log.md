# 클라우드 인스턴스 및 AI API 실행 기록

- 클라우드: AWS, 서울 리전(ap-northeast-2)
- 요금 플랜: 무료 플랜
- 루트 사용자: 인증 앱으로 MFA 설정 완료

## 1. 실습용 IAM 사용자 접근

루트 계정이 아닌 실습용 IAM 사용자로 콘솔에 접속했습니다.

```txt
계정 메뉴
  practice-user @ ****-****-****
리전 선택
  아시아 태평양(서울) ap-northeast-2
```

루트 계정은 거의 모든 일을 할 수 있어서, 정보가 새어 나가면 피해가 큽니다. 그래서 실습에는 필요한 권한만 준 IAM 사용자를 썼습니다.

연결한 권한 정책은 다음과 같습니다.

| 정책 | 용도 |
|---|---|
| AmazonEC2FullAccess | EC2 인스턴스 생성과 삭제 |
| AWSCloudShellFullAccess | CloudShell 사용 |
| AWSCloudTrail_ReadOnlyAccess | CloudTrail 이벤트 기록 조회 |

CloudShell에서 계정 번호와 사용자 ARN을 확인했습니다. 공개 저장소이므로 계정 번호와 사용자 ID는 `*`로 가렸습니다.

```txt
~ $ aws sts get-caller-identity
{
    "UserId": "AIDA*****************",
    "Account": "************",
    "Arn": "arn:aws:iam::************:user/practice-user"
}
```

## 2. 인스턴스 생성과 키 접속

### 생성한 인스턴스

| 항목 | 값 |
|---|---|
| 이름 | practice-server |
| 인스턴스 ID | i-0830690427dedb7bc |
| 인스턴스 유형 | t3.micro (크레딧 사양: 표준) |
| 운영체제 | Ubuntu Server 26.04 LTS |
| 시작 시간 | 2026-12-19 22:39:39 (한국 시간) |
| 퍼블릭 IPv4 주소 | 54.180.2.162 |
| EBS 볼륨 | 8GiB, gp3 |

운영체제를 선택한 이유: Ubuntu LTS는 오랫동안 보안 업데이트를 받는 버전이고, 실습 조건인 Python 3.10 이상이 기본으로 들어 있어 따로 설치하지 않아도 됩니다.

### 키페어

| 항목 | 값 |
|---|---|
| 이름 | practice-key |
| 보관 위치 | 내 컴퓨터의 `C:\Users\a\Downloads\practice-key.pem` (저장소에는 넣지 않았고, 실습 후 삭제함) |
| 생성 시각 | 2026-12-19 22:35:49 (한국 시간) |

CloudShell에서 키페어를 조회했습니다. 출력의 시각은 세계 표준시(UTC)이며, 9시간을 더하면 한국 시간입니다.

```txt
~ $ aws ec2 describe-key-pairs --key-names practice-key --query "KeyPairs[].[KeyPairId,KeyName,CreateTime]" --output table
-------------------------------------------------------------------------------
|                              DescribeKeyPairs                               |
+------------------------+---------------+------------------------------------+
|  key-0c1b427286b44afe8 |  practice-key |  2026-12-19T13:35:49.931000+00:00  |
+------------------------+---------------+------------------------------------+
```

### 키 파일을 잃어버리면

- 키 파일은 만들 때 한 번만 내려받을 수 있어서, 잃어버리면 같은 파일을 다시 받을 수 없습니다.
- 서버는 계속 실행되고 요금도 나가지만, 그 키로는 더 이상 SSH 접속을 할 수 없습니다.
- 접속하려면 별도의 복구 방법으로 새 키를 등록하거나, 새 키페어로 서버를 다시 만들어야 합니다.
- 다른 사람이 키 파일을 가져가면 서버에 접속을 시도할 수 있습니다. 이번에는 SSH를 내 IP에서만 허용해서 다른 곳에서의 접속을 한 번 더 막았습니다.

### EBS 볼륨

```txt
~ $ aws ec2 describe-volumes --filters Name=attachment.instance-id,Values=i-0830690427dedb7bc --query "Volumes[].[VolumeId,Size,CreateTime]" --output table
--------------------------------------------------------------------
|                          DescribeVolumes                         |
+------------------------+----+------------------------------------+
|  vol-030f484e50d5ddde9 |  8 |  2026-12-19T13:39:40.750000+00:00  |
+------------------------+----+------------------------------------+
```

### 보안 그룹의 SSH 허용 출처

SSH 22번 포트는 내 IP 주소 한 곳에서만 접근할 수 있게 했습니다. `/32`는 주소 하나만 허용한다는 뜻입니다. 공개 저장소이므로 내 IP 주소의 뒷부분은 `***`로 가렸습니다.

```txt
~ $ aws ec2 describe-security-groups --group-names launch-wizard-1 --query "SecurityGroups[].[GroupId,GroupName,IpPermissions]" --output json
[
    [
        "sg-03a50d4c24a2e06cb",
        "launch-wizard-1",
        [
            {
                "IpProtocol": "tcp",
                "FromPort": 22,
                "ToPort": 22,
                "UserIdGroupPairs": [],
                "IpRanges": [
                    {
                        "CidrIp": "112.148.***.***/32"
                    }
                ],
                "Ipv6Ranges": [],
                "PrefixListIds": []
            }
        ]
    ]
]
```

### 접속 전 키 파일 권한

키 파일을 본인만 읽을 수 있게 제한했습니다. `(R)`은 읽기 권한입니다.

```txt
PS E:\Codyssey\Codyssey-Basic-3-1> icacls "$env:USERPROFILE\Downloads\practice-key.pem"
C:\Users\a\Downloads\practice-key.pem DESKTOP-94UA49D\a:(R)

Successfully processed 1 files; Failed processing 0 files
```

### SSH 접속과 명령어 실행

접속 환영 문구 중 일부는 `(중략)`으로 줄였습니다.

```txt
PS E:\Codyssey\Codyssey-Basic-3-1> ssh -i "$env:USERPROFILE\Downloads\practice-key.pem" ubuntu@54.180.2.162
The authenticity of host '54.180.2.162 (54.180.2.162)' can't be established.
ED25519 key fingerprint is SHA256:nwojVacfQleJD6Cbi32Y7XcsN5K7m09B5tJQWJfIiaY.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '54.180.2.162' (ED25519) to the list of known hosts.
Welcome to Ubuntu 26.04.1 LTS (GNU/Linux 7.0.0-1021-aws x86_64)
(중략)
ubuntu@ip-172-31-37-158:~$ hostname
ip-172-31-37-158
ubuntu@ip-172-31-37-158:~$ whoami
ubuntu
ubuntu@ip-172-31-37-158:~$ python3 --version
Python 3.14.4
```

## 3. 인스턴스 내부 웹 서버 응답

Nginx를 설치하고 페이지를 만든 뒤, 인스턴스 안에서 HTTP 200 응답을 확인했습니다.

설치 명령어:

```bash
sudo apt update
sudo apt install -y nginx
```

실행 상태와 응답 확인:

```txt
ubuntu@ip-172-31-37-158:~$ systemctl is-active nginx
active
ubuntu@ip-172-31-37-158:~$ echo "Hello Codyssey! My First AWS Web Server" | sudo tee /var/www/html/index.html
Hello Codyssey! My First AWS Web Server
ubuntu@ip-172-31-37-158:~$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sat, 19 Dec 2026 13:46:03 GMT
Content-Type: text/html
Content-Length: 40
Last-Modified: Sat, 19 Dec 2026 13:45:58 GMT
Connection: keep-alive
ETag: "6b268a96-28"
Accept-Ranges: bytes
```

웹 서버로 Nginx를 선택한 이유: 이전 Docker 실습에서 Nginx 기반 이미지로 웹페이지를 띄워 본 경험이 있어서, 이번에는 직접 설치해 보았습니다.

### 200 응답으로 확인한 것과 확인하지 않은 것

| 구분 | 내용 |
|---|---|
| 확인한 것 | 서버 안에서 Nginx가 실행 중이고, `localhost` 요청에 정상으로 응답함 |
| 확인하지 않은 것 | 인터넷에서 이 페이지에 접속되는지 |
| 확인하지 않은 것 | 브라우저에서 페이지가 어떻게 보이는지 |

200 응답으로 서버 안에서 웹 서버가 정상으로 답하는 것까지 확인했습니다. 하지만 인터넷에서 접속되는지는 확인하지 않았습니다. 미션이 서버 안에서 확인하는 것이라, 보안 그룹에서 바깥에서 들어오는 웹 접속(HTTP)은 일부러 열지 않았습니다.

## 4. AI API 호출과 키 관리

- 서비스: Google Gemini API (무료 등급, 결제 수단 등록 없음)
- 모델: gemini-3.8-flash
- 데이터 사용 정책: 무료로 쓰면 입력과 응답이 Google 제품 개선에 쓰이고 사람이 검토할 수 있습니다. 그래서 개인정보는 입력하지 않았습니다. ([Gemini API 약관](https://aistudio.google.com/docs/terms))

### 환경변수 설정 (키 값 제외)

`read -rs`로 키를 화면에 보이지 않게 입력하고, `export`로 프로그램이 읽을 수 있는 환경변수로 만들었습니다.

```txt
ubuntu@ip-172-31-37-158:~$ read -rs AI_API_KEY
ubuntu@ip-172-31-37-158:~$ export AI_API_KEY
ubuntu@ip-172-31-37-158:~$ printenv | grep -c AI_API_KEY
1
```

키 값이 저장될 수 있는 위치:

| 위치 | 이번 실습에서 |
|---|---|
| 현재 셸의 환경변수 | 저장됨. 실습 후 `unset`으로 삭제 |
| 셸 기록(`~/.bash_history`) | 키를 명령어에 직접 쓰지 않아 남지 않음 |
| 설정 파일(`~/.bashrc`, `.env`) | 사용하지 않음 |
| 코드(`call_once.py`) | 환경변수 이름만 적고 값은 적지 않음 |

환경변수를 선택한 이유:

키를 코드에 적으면 코드를 공개했을 때 누구나 제 키를 쓸 수 있습니다. 환경변수는 키를 암호화하는 것이 아니라, 코드와 따로 떼어 서버에 잠깐 적어 두는 방법입니다. 그래서 코드를 공개해도 키는 보이지 않고, 다 쓴 뒤에는 직접 지웠습니다.

### 호출 결과

첫 호출은 시간 초과로 실패했고, 같은 파일을 다시 실행해 응답을 받았습니다. 오류 내용은 [troubleshooting.md](troubleshooting.md)에 기록했습니다.

응답 중 `signature`는 AI 서비스가 붙인 긴 확인용 값이라 `(중략)`으로 줄였습니다. API 키가 아니며, 나머지는 원문 그대로입니다.

```txt
ubuntu@ip-172-31-37-158:~$ python3 call_once.py
[요청] 한 문장으로 자기소개를 써 주세요
[상태 코드] 200
[응답 본문]
{"id":"v1_ChdVSXdtYTYyckVmaksycm9QOHFxZTBBSRIXVUl3bWE2MnJFZmpLMnJvUDhxcWUwQUk","status":"completed","usage":{"total_tokens":948,"total_input_tokens":10,"input_tokens_by_modality":[{"modality":"text","tokens":10}],"total_cached_tokens":0,"total_output_tokens":259,"total_tool_use_tokens":0,"total_thought_tokens":679,"initial_input_tokens":10},"created":"2026-12-19T13:53:41Z","updated":"2026-12-19T13:53:41Z","service_tier":"standard","steps":[{"signature":"(중략)","type":"thought"},{"content":[{"text":"**저(AI)의 자기소개:**\n\"안녕하세요! 저는 다양한 지식과 창의적인 아이디어로 당신의 일상과 업무를 돕는 AI 어시스턴트입니다.\"\n\n---\n\n혹시 **질문자님 본인의 자기소개**가 필요하신 거라면, 상황에 맞춰 아래 문장 중 하나를 골라 괄호 부분을 채워 사용해 보세요!\n\n1. **취업/면접용:**\n   > \"저는 [직무 분야]에 대한 깊은 열정과 빠른 실행력을 바탕으로, 조직과 함께 지속적으로 성장해 나가는 [이름]입니다.\"\n\n2. **비즈니스/네트워킹용:**\n   > \"복잡한 문제를 단순하게 해결하고, 사람과 사람을 연결하여 새로운 가치를 만들어내는 [직무/직책] [이름]입니다.\"\n\n3. **SNS/캐주얼한 모임용:**\n   > \"새로운 경험에 주저 없이 뛰어들며, 주변에 긍정적인 에너지를 전하는 것을 좋아하는 [이름]입니다.\"\n\n*(원하시는 특정 상황이나 강조하고 싶은 키워드를 알려주시면 딱 맞게 다시 써드릴 수 있습니다!)*","type":"text"}],"type":"model_output"}],"object":"interaction","model":"gemini-3.8-flash"}
```

### 실습 후 키 제거 확인

파일과 셸 기록에서 키 값을 찾아 남아 있지 않은 것을 확인한 뒤, 환경변수에서 삭제했습니다.

```txt
ubuntu@ip-172-31-37-158:~$ history -a
ubuntu@ip-172-31-37-158:~$ grep -rlF -- "$AI_API_KEY" ~ || echo "not found"
not found
ubuntu@ip-172-31-37-158:~$ unset AI_API_KEY
ubuntu@ip-172-31-37-158:~$ printenv | grep -c AI_API_KEY
0
```

## 5. 보너스: 인스턴스를 껐다가 다시 켜기

요구사항 2에서 만든 인스턴스(`i-0830690427dedb7bc`)를 중지했다가 다시 시작하고, 전후를 비교했습니다.

### 끄기 전

```txt
ubuntu@ip-172-31-37-158:~$ export TEST_MEMO=hello
ubuntu@ip-172-31-37-158:~$ printenv TEST_MEMO
hello
ubuntu@ip-172-31-37-158:~$ ls -l ~/call_once.py /var/www/html/index.html
-rw-rw-r-- 1 ubuntu ubuntu 1096 Dec 19 13:51 /home/ubuntu/call_once.py
-rw-r--r-- 1 root   root     40 Dec 19 13:45 /var/www/html/index.html
ubuntu@ip-172-31-37-158:~$ uptime -s
2026-12-19 13:39:44
```

### 중지된 동안의 콘솔 화면

```txt
인스턴스 ID        i-0830690427dedb7bc
인스턴스 상태      중지됨
퍼블릭 IPv4 주소   –
프라이빗 IPv4 주소 172.31.37.158
```

### 다시 켠 뒤

```txt
ubuntu@ip-172-31-37-158:~$ printenv TEST_MEMO || echo "no memo"
no memo
ubuntu@ip-172-31-37-158:~$ ls -l ~/call_once.py /var/www/html/index.html
-rw-rw-r-- 1 ubuntu ubuntu 1096 Dec 19 13:51 /home/ubuntu/call_once.py
-rw-r--r-- 1 root   root     40 Dec 19 13:45 /var/www/html/index.html
ubuntu@ip-172-31-37-158:~$ uptime -s
2026-12-19 13:59:40
ubuntu@ip-172-31-37-158:~$ systemctl is-active nginx
active
ubuntu@ip-172-31-37-158:~$ curl -I http://localhost
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Date: Sat, 19 Dec 2026 14:01:00 GMT
Content-Type: text/html
Content-Length: 40
Last-Modified: Sat, 19 Dec 2026 13:45:58 GMT
Connection: keep-alive
ETag: "6b268a96-28"
Accept-Ranges: bytes
```

### 남은 것과 사라진 것

| 대상 | 결과 | 이유 |
|---|---|---|
| 인스턴스 ID | 남음 | 중지는 전원을 끄는 것이고, 인스턴스를 삭제하지 않습니다. |
| 파일(`call_once.py`, `index.html`) | 남음 | EBS 볼륨에 저장되어 있습니다. |
| 프라이빗 IPv4 주소 | 남음 | 중지해도 인스턴스에 그대로 붙어 있습니다. |
| Nginx 실행 | 멈췄다가 다시 실행됨 | 부팅할 때 자동으로 시작되도록 설치됐습니다. |
| 환경변수 `TEST_MEMO` | 사라짐 | 접속한 셸의 메모리에만 있던 값입니다. |
| 공인 IPv4 주소 | 사라지고 새 주소로 바뀜 | 중지할 때 반납하고, 시작할 때 새로 받습니다. 새 주소는 [cleanup-checklist.md](cleanup-checklist.md)에 적었습니다. |

### 서버를 오래 켜 둘 때 먼저 확인할 것

서버를 오래 켜 둔다면 비용을 가장 먼저 확인하겠습니다. 서버는 아무도 쓰지 않아도 켜져 있는 동안 요금이 계속 나가기 때문입니다. 그래서 쓴 금액과 남은 크레딧을 확인하고, 예산 알림도 걸어 두겠습니다.

확인 순서:

1. 요금과 남은 크레딧: 서버는 쓰지 않아도 켜져 있는 동안 비용이 발생합니다.
2. SSH 허용 출처: 22번 포트가 내 IP에만 열려 있는지 확인합니다.
3. 다시 켜질 때를 대비한 설정: 필요한 프로그램이 자동으로 시작되는지, 바뀌면 안 되는 주소나 값이 있는지 확인합니다.
4. 보안 업데이트와 남은 디스크 공간을 확인합니다.

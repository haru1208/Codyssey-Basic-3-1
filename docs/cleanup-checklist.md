# 클라우드 자원 점검 및 정리 체크리스트

- 리전: 서울(ap-northeast-2)
- 표의 시각은 한국 시간(KST)이고, 명령어 출력의 시각은 세계 표준시(UTC)입니다. UTC에 9시간을 더하면 한국 시간입니다.

## 자원 목록

| 자원 | 식별자 | 생성 시각 | 과금 시작 시점 | 정리 후 조회 결과 |
|---|---|---|---|---|
| EC2 인스턴스 | i-0830690427dedb7bc | 2026-12-19 22:39:39 | `실행 중` 상태가 된 때부터 | 종료됨(terminated) |
| 키페어 | key-0c1b427286b44afe8 (practice-key) | 2026-12-19 22:35:49 | 과금 항목으로 확인되지 않음 | 목록 0개 |
| EBS 볼륨 | vol-030f484e50d5ddde9 | 2026-12-19 22:39:40 | 볼륨이 생성된 때부터 | 목록 0개 |
| 보안 그룹 | sg-03a50d4c24a2e06cb (launch-wizard-1) | 해당 없음 | 추가 요금 없음 | 목록에 없음 (기본 그룹 default만 남음) |
| 공인 IPv4 주소 | 3.35.10.160 | 해당 없음 | 주소가 할당된 때부터 | 인스턴스 종료로 반납됨 |

## 자원이 생긴 원인과 관계

| 자원 | 생성 원인 | 구분 | 없어진 방법 |
|---|---|---|---|
| 키페어 | 콘솔에서 `새 키 페어 생성`을 누름 | 직접 생성 | 직접 삭제 |
| EC2 인스턴스 | 콘솔에서 `인스턴스 시작`을 누름 | 직접 생성 | 직접 종료 |
| 보안 그룹 | 인스턴스를 만들 때 함께 생성됨 | 동반 생성 | 직접 삭제 |
| EBS 볼륨 | 인스턴스를 만들 때 함께 생성됨 | 동반 생성 | 인스턴스를 종료할 때 함께 삭제됨 |
| 공인 IPv4 주소 | 인스턴스가 켜질 때 자동으로 할당됨 | 동반 생성 | 인스턴스를 종료할 때 함께 반납됨 |

직접 만든 것은 키페어와 서버이고, 저장 공간과 인터넷 주소, 보안 그룹은 서버를 만들 때 함께 생겼습니다. 함께 생겼다고 모두 함께 사라지지는 않아서, 보안 그룹은 따로 지우고 남은 것이 없는지 다시 조회했습니다.

## 정리 명령어와 조회 결과

인스턴스는 콘솔에서 종료했고, 보안 그룹과 키페어는 CloudShell에서 삭제했습니다.

```txt
~ $ aws ec2 delete-security-group --group-id sg-03a50d4c24a2e06cb
{
    "Return": true,
    "GroupId": "sg-03a50d4c24a2e06cb"
}
~ $ aws ec2 delete-key-pair --key-name practice-key
{
    "Return": true,
    "KeyPairId": "key-0c1b427286b44afe8"
}
```

삭제한 뒤 다시 조회했습니다.

```txt
~ $ aws ec2 describe-instances --instance-ids i-0830690427dedb7bc --query "Reservations[].Instances[].[InstanceId,State.Name]" --output json
[
    [
        "i-0830690427dedb7bc",
        "terminated"
    ]
]
~ $ aws ec2 describe-volumes --query "Volumes[].VolumeId" --output json
[]
~ $ aws ec2 describe-key-pairs --query "KeyPairs[].KeyName" --output json
[]
~ $ aws ec2 describe-security-groups --query "SecurityGroups[].[GroupId,GroupName]" --output json
[
    [
        "sg-0479ea9adae5d24c4",
        "default"
    ]
]
```

내 컴퓨터에 저장한 키 파일도 삭제했습니다. `False`는 파일이 없다는 뜻입니다.

```txt
PS E:\Codyssey\Codyssey-Basic-3-1> Test-Path "$env:USERPROFILE\Downloads\practice-key.pem"
False
```

## CloudTrail 이벤트 기록

| 이벤트 | 시각(KST) | 사용자 | 인스턴스 ID |
|---|---|---|---|
| RunInstances (생성) | 2026-12-19 22:39:40 | practice-user | i-0830690427dedb7bc |
| TerminateInstances (종료) | 2026-12-19 23:03:42 | practice-user | i-0830690427dedb7bc |

```txt
~ $ aws cloudtrail lookup-events --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-0830690427dedb7bc --query "Events[?EventName=='RunInstances' || EventName=='TerminateInstances'].[EventTime,EventName,Username,Resources[?ResourceType=='AWS::EC2::Instance'].ResourceName | [0]]" --output table
---------------------------------------------------------------------------------------------
|                                       LookupEvents                                        |
+----------------------------+---------------------+----------------+-----------------------+
|  2026-12-19T14:03:42+00:00 |  TerminateInstances |  practice-user |  i-0830690427dedb7bc  |
|  2026-12-19T13:39:40+00:00 |  RunInstances       |  practice-user |  i-0830690427dedb7bc  |
+----------------------------+---------------------+----------------+-----------------------+
```

## 자원별 비용

| 자원 | 과금 기준 | 중지하면 | 근거 |
|---|---|---|---|
| EC2 인스턴스 | 실행 중인 동안 초 단위, 시작할 때마다 최소 60초 | 과금이 멈춤 | [EC2 수명 주기](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html) |
| EBS 볼륨 | 만든 용량 기준, 삭제할 때까지 | 계속 과금됨 | [EBS 요금](https://aws.amazon.com/ebs/pricing/) |
| 공인 IPv4 주소 | 시간당 0.005달러, 초 단위, 최소 60초 | 자동 할당 주소는 반납되어 멈춤 | [VPC 요금](https://aws.amazon.com/vpc/pricing/) |
| 보안 그룹 | 추가 요금 없음 | 해당 없음 | [보안 그룹 문서](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html) |
| 키페어 | 공식 문서에서 요금 항목을 찾지 못함 | 해당 없음 | [키페어 문서](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) |

**중지하지 않고 종료한 이유:** 서버 요금은 켜져 있는 동안만 나가지만, 저장 공간은 서버를 꺼도 파일이 남아 있어서 계속 요금이 나갑니다. 그래서 중지만 하지 않고 종료까지 한 뒤, 저장 공간이 남지 않았는지 다시 조회했습니다.

**비용 발생 여부:** 이 계정은 무료 플랜이라, 유료 플랜으로 바꾸지 않는 한 요금이 청구되지 않습니다. ([무료 플랜 안내](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html))

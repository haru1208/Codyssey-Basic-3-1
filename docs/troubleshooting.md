# 오류 및 조치 기록

## 요약

| 오류 | 메시지에서 본 단서 | 원인 | 수정하거나 조치한 내용 | 결과 |
|---|---|---|---|---|
| 1. 키 파일 삭제 거부 | `액세스가 거부되었습니다` | 키 파일 권한이 본인 읽기 `(R)`뿐이었음 | 권한을 `(F)`로 바꾸고 다시 삭제 | 삭제 완료 |
| 2. AI API 시간 초과 | `read operation timed out` | 60초 안에 응답을 받지 못함. 늦어진 이유는 확인하지 못함 | 바꾸지 않고 다시 실행해 일시적인 문제인지 확인 | 200 응답 |
| 3. Compute Optimizer 권한 없음 | `not authorized to perform` | 해당 기능의 조회 권한을 주지 않음 | 실습에 필요 없어 권한을 추가하지 않음 | 실습에 영향 없음 |

## 1. 키 파일 삭제 시 액세스 거부

**상황:** 자원을 정리한 뒤, 내 컴퓨터에 저장한 키 파일을 삭제하려고 했습니다.

**오류 메시지 원문:**

```txt
PS E:\Codyssey\Codyssey-Basic-3-1> Remove-Item -Force "$env:USERPROFILE\Downloads\practice-key.pem"
Remove-Item : C:\Users\a\Downloads\practice-key.pem 항목을 제거할 수 없습니다. 경로에 대한 액세스가 거부되었습니다.
위치 줄:1 문자:1
+ Remove-Item -Force "$env:USERPROFILE\Downloads\practice-key.pem"
+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidArgument: (C:\Users\a\Downloads\practice-key.pem:File 
   Info) [Remove-Item], ArgumentException
    + FullyQualifiedErrorId : RemoveFileSystemItemArgumentError,Microsoft.PowerShell.Comma 
   nds.RemoveItemCommand
```

**원인 확인:**

1. 오류 메시지의 "경로에 대한 액세스가 거부되었습니다"를 보고, 파일이 없는 문제가 아니라 권한 문제라고 판단했습니다.
2. SSH 접속 전에 확인한 권한 기록이 `DESKTOP-94UA49D\a:(R)`이었습니다. 본인에게도 읽기 권한만 있어서 삭제할 수 없었습니다.

**수정한 내용:** 본인 권한을 읽기 `(R)`에서 모든 권한 `(F)`로 바꾼 뒤, 같은 삭제 명령어를 다시 실행했습니다.

```txt
PS E:\Codyssey\Codyssey-Basic-3-1> icacls "$env:USERPROFILE\Downloads\practice-key.pem" /grant:r "${env:USERNAME}:(F)"
processed file: C:\Users\a\Downloads\practice-key.pem
Successfully processed 1 files; Failed processing 0 files
PS E:\Codyssey\Codyssey-Basic-3-1> Remove-Item -Force "$env:USERPROFILE\Downloads\practice-key.pem"
PS E:\Codyssey\Codyssey-Basic-3-1> Test-Path "$env:USERPROFILE\Downloads\practice-key.pem"
False
```

**결과:** 권한만 바꾸고 같은 명령어를 실행했을 때 삭제됐으므로, 원인이 파일 권한이었음을 확인했습니다. `False`는 파일이 없다는 뜻입니다.

## 2. AI API 호출 시간 초과

**상황:** 인스턴스 안에서 `call_once.py`로 Gemini API를 처음 호출했습니다.

**오류 메시지 원문:**

```txt
ubuntu@ip-172-31-37-158:~$ python3 call_once.py
[요청] 한 문장으로 자기소개를 써 주세요
[연결 오류] The read operation timed out
```

**원인 좁히기:**

- 연결이 아니라 읽기(read) 단계에서 시간이 초과됐습니다. 요청을 보낸 뒤 정해 둔 60초 안에 응답을 받지 못했다는 뜻입니다.
- 401이나 403 같은 상태 코드가 오지 않아, 키나 권한 문제라는 증거는 없었습니다.

**조치:** 일시적인 지연인지 확인하려고 코드와 키를 바꾸지 않고 같은 명령어를 다시 실행했습니다.

**결과:** 상태 코드 200과 응답 본문을 받았습니다. 같은 조건에서 성공했으므로 일시적인 응답 지연으로 보이지만, 정확한 원인은 확인하지 못했습니다.

## 3. Compute Optimizer 권한 없음

**상황:** IAM 사용자 `practice-user`로 EC2 인스턴스 상세 화면을 열었습니다.

**오류 메시지 원문:**

```txt
User: arn:aws:iam::232524103598:user/practice-user is not authorized to perform: compute-optimizer:GetEnrollmentStatus on resource: * because no identity-based policy allows the compute-optimizer:GetEnrollmentStatus action
```

**원인:** Compute Optimizer는 인스턴스 크기를 추천하는 기능이며, `practice-user`에게는 이 기능을 조회할 권한을 주지 않았습니다.

**조치:** 실습에 필요하지 않은 기능이므로 권한을 추가하지 않았습니다.

**결과:** 인스턴스는 `실행 중` 상태였고, 접속과 실습에는 영향이 없었습니다.

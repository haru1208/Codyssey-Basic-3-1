# 오류 및 조치 기록

## 1. AI API 호출 시간 초과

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

## 2. Compute Optimizer 권한 없음

**상황:** IAM 사용자 `practice-user`로 EC2 인스턴스 상세 화면을 열었습니다.

**오류 메시지 원문:**

```txt
User: arn:aws:iam::232524103598:user/practice-user is not authorized to perform: compute-optimizer:GetEnrollmentStatus on resource: * because no identity-based policy allows the compute-optimizer:GetEnrollmentStatus action
```

**원인:** Compute Optimizer는 인스턴스 크기를 추천하는 기능이며, `practice-user`에게는 이 기능을 조회할 권한을 주지 않았습니다.

**조치:** 실습에 필요하지 않은 기능이므로 권한을 추가하지 않았습니다.

**결과:** 인스턴스는 `실행 중` 상태였고, 접속과 실습에는 영향이 없었습니다.

## 3. 키 파일 삭제 시 액세스 거부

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

**원인:** SSH 접속 전에 키 파일 권한을 본인 읽기 `(R)`로만 제한해서, 본인도 파일을 삭제할 권한이 없었습니다.

**조치:** 본인에게 모든 권한 `(F)`를 다시 준 뒤 삭제했습니다.

```txt
PS E:\Codyssey\Codyssey-Basic-3-1> icacls "$env:USERPROFILE\Downloads\practice-key.pem" /grant:r "${env:USERNAME}:(F)"
processed file: C:\Users\a\Downloads\practice-key.pem
Successfully processed 1 files; Failed processing 0 files
PS E:\Codyssey\Codyssey-Basic-3-1> Remove-Item -Force "$env:USERPROFILE\Downloads\practice-key.pem"
PS E:\Codyssey\Codyssey-Basic-3-1> Test-Path "$env:USERPROFILE\Downloads\practice-key.pem"
False
```

**결과:** `False`가 나와 키 파일이 삭제된 것을 확인했습니다.

# Preventive Maintenance

**-이 경로의 코드들은 AWS Systems manager Automations을 위한 한 줄짜리(One-line) 코드입니다. <br>**


**-Linux Boot Check<br>**
리눅스 부팅 후 정상 상태인지 여부 확인

**-Linux Reboot<br>**
리눅스 재부팅 (시간 여유 주고 자동 재부팅)

**-Linux Update<br>**
OS 가리지 않고, 버전 가리지 않는 리눅스 전체 호환 업데이트
커널 패닉 등 사전 보완로직 적용
(보완필요)

**-Linux Version Check<br>**
리눅스 커널 버전 확인 (작업 전 확인용)

**-Windows PreCheck&Update<br>**
윈도우 파일 업데이트 전 묶여있는 패치나 재부팅 사전 확인 후 그에 대한 조치용도
(보완필요)

**-Windows Boot Check<br>**
윈도우 부팅 후 정상 상태인지 여부 확인

**-Windows Reboot<br>**
윈도우 재부팅 (시간 여유 주고 자동 재부팅)

**-WindowsS3PatchFileDownload<br>**
윈도우 버전에 맞는 KB 버전과 파일명을 기입하고, 지정된 S3 버킷 경로에서 서버 OS 버전에 맞는 파일을 다운로드하여 고정 이름 파일을 C:\TempPM 경로에 다운받아 생성
아래 Windows Update by File based 코드와 연계용으로 사용

**-Windows Update by File based<br>**
특정 경로 C:\TempPM 내 고정 이름 값 업데이트 파일을 확인하여 패치 수행
위 WindowsS3PatchFileDownload 코드와 연계용으로 사용

**-WindowsServerVersion<br>**
윈도우 빌드 버전 확인 (작업 전 확인용)

**-AWS Ondemaned Backup tagged<br>**
태깅기반 인스턴스에 대한 온디맨드 백업 수행 (기존 AWS BAckup에는 스케줄링 백업만 지원하고 온디맨드 백업 기능이 없음)

**-AWS instance Tagging<br>**
지정된 작업 대상에 대해 tag기반 Automation(run command)를 수행하기 위한 태깅 작업
인스턴스 ID 값만 기입하면 됌.



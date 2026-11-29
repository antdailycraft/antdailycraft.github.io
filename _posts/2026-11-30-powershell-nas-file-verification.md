---
layout: post
title: "관리자 PowerShell에서 못 찾던 NAS 파일, 일반 창에서는 열렸다"
date: "2026-11-30T00:00:00+09:00"
author: picsen
categories: [tutorial]
tags: [PowerShell, NAS, ComfyUI, Windows, Orca]
description: "ComfyUI 결과물을 NAS로 복사한 뒤 관리자 창과 일반 창에서 확인 결과가 달랐다. 해시가 일치한 파일과 원인을 확인하지 못한 경로 오류를 기록했다."
ai_assisted: true
updated_at: "2026-11-30"
last_verified_at: "2026-11-30"
review_status: partial
---

ComfyUI 결과물 약 77.3GiB를 네트워크 저장장치(NAS)로 복사했다.

로컬 원본을 정리하기 전에 두 파일의 내용으로 계산한 값인 SHA-256 해시를 비교했다. 해시가 일치한 파일은 3,676개로 약 75.87GiB였다.

관리자 PowerShell에서 일부 NAS 파일을 확인하려 하자 경로를 찾을 수 없다는 오류가 떴다. 스크립트는 해당 원본을 건너뛰었고 검증하지 못한 원본은 보존했다.

별도로 다시 확인했을 때, 앞서 검증한 3,676개는 모두 NAS에 있었고 원본과 크기도 같았다.

## 세 가지 현상에서 확인한 것

| 현상 | 확인 결과 |
| --- | --- |
| 관리자 PowerShell에서 NAS 파일을 찾지 못했다. | 이후 일반 창에서 대표 파일을 읽었고 원본과 SHA-256이 일치했다. 앞선 경로 오류의 원인은 확인하지 못했다. |
| Orca가 관리자 PowerShell에 입력하지 못했다. | 이 사례에서는 Windows가 두 프로그램의 권한 차이로 입력을 차단했다. |
| 삭제 명령에 `blocked by policy`가 표시됐다. | 도구의 자동 승인 정책이 해당 명령을 차단했다. |

## 같은 경로를 다시 확인할 때

아래는 가상 경로를 사용한 읽기 전용 명령이다. 두 창에서 같은 폴더와 파일을 지정하면 폴더 접근, 파일 정보 조회, 내용 읽기 중 어느 단계에서 결과가 달라지는지 비교할 수 있다. 마지막 두 줄은 현재 사용자와 네트워크 연결 목록을 보여 준다.

```powershell
Test-Path -LiteralPath '\\NAS\공유폴더'
Get-Item -LiteralPath '\\NAS\공유폴더\대상파일.png'
Get-FileHash -LiteralPath '\\NAS\공유폴더\대상파일.png' -Algorithm SHA256
whoami
net use
```

나중에 일반 PowerShell에서 폴더를 확인하자 `Test-Path`가 `True`를 반환했고 대표 파일의 해시도 일치했다.

다만 창을 바꾸는 사이 확인 시점과 Windows 세션도 달라졌다. 어느 차이가 앞선 경로 오류를 일으켰는지는 확정할 수 없다.

Microsoft는 드라이브 문자에 연결한 네트워크 드라이브가 관리자 창에서 보이지 않는 사례를 설명한다. 이번에는 서버와 공유 이름으로 시작하는 UNC 경로를 직접 입력했다. 문서가 다루는 드라이브 문자 매핑만으로 이번 오류의 원인을 입증할 수는 없다. [Microsoft Learn의 네트워크 드라이브 매핑 설명](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/mapped-drives-not-available-from-elevated-command)

정리 기준은 복사한 뒤 원본과 사본의 해시를 비교하고, 일치가 확인된 원본만 정리 대상으로 삼는 것이다. 이번에 기록한 약 75.87GiB는 해시가 일치한 파일의 용량이다. 원본 삭제 완료 여부와 실제 확보한 공간은 확인하지 못했다.

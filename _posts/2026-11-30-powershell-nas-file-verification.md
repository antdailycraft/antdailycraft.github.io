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

아들 녀석이 요즘 자기 PC의 남은 공간이 너무 빨리 줄어드는 것 같다고 했다. 그래서 뭐가 그렇게 자리를 차지하나 살펴봤다.

AI 폴더 하나가 428.6GiB였다.

그중 ComfyUI 모델이 273GiB로 제일 컸다. 결과물만 따로 봐도 77.3GiB. 일단 결과물부터 NAS로 옮기기로 했다.

네트워크 저장장치(NAS)에 복사는 끝났다. 이제 PC에서 원본을 지워도 될지 사본을 확인할 차례였다.

파일 내용이 같은지 보려고 원본과 사본의 SHA-256 해시를 각각 계산해 비교했다. 값이 일치한 파일은 3,676개, 약 75.87GiB였다.

나중에 다시 살펴봤을 때도 이 파일들은 모두 NAS에 있었고 크기도 각각 원본과 같았다.

그런데 모든 파일의 해시를 비교할 수 있었던 건 아니다. 관리자 PowerShell에서 일부 NAS 파일을 읽으려 하자 경로를 찾을 수 없다는 오류가 떴다. 확인 스크립트가 그 파일들을 건너뛰어서 원본은 그대로 두었다.

## 확인하다 마주친 세 가지 문제

| 현상 | 확인 결과 |
| --- | --- |
| 관리자 PowerShell에서 NAS 파일을 찾지 못했다. | 이후 일반 창에서 대표 파일을 읽었고 원본과 SHA-256이 일치했다. 앞선 경로 오류의 원인은 확인하지 못했다. |
| Orca가 관리자 PowerShell에 입력하지 못했다. | 이 사례에서는 Windows가 두 프로그램의 권한 차이로 입력을 차단했다. |
| 삭제 명령에 `blocked by policy`가 표시됐다. | 도구의 자동 승인 정책이 해당 명령을 차단했다. |

## 같은 경로를 다시 확인할 때

아래는 읽기 전용 명령이다. 경로는 예시로 넣었다. 두 창에서 같은 폴더와 파일을 지정하면 폴더 접근, 파일 정보 조회, 내용 읽기 중 어느 단계에서 결과가 달라지는지 비교할 수 있다. 마지막 두 줄은 현재 사용자와 네트워크 연결 목록을 보여 준다.

```powershell
Test-Path -LiteralPath '\\NAS\공유폴더'
Get-Item -LiteralPath '\\NAS\공유폴더\대상파일.png'
Get-FileHash -LiteralPath '\\NAS\공유폴더\대상파일.png' -Algorithm SHA256
whoami
net use
```

나중에 일반 PowerShell 창을 열어 같은 폴더를 확인하니 이번에는 `Test-Path`의 답이 `True`였다. 대표 파일 하나를 읽어 보니 해시도 원본과 같았다.

일반 창에서 다시 확인했을 때는 시간도 좀 지났고 Windows 세션도 달랐다. 처음에 왜 경로를 찾지 못했는지는 알 수 없다.

Microsoft는 드라이브 문자에 연결한 네트워크 드라이브가 관리자 창에서 보이지 않는 사례를 설명한다.

이번에는 서버와 공유 이름으로 시작하는 UNC 경로를 직접 입력했다. 그래서 드라이브 문자를 다룬 이 문서만으로는 왜 오류가 났는지 알기 어렵다. [Microsoft Learn의 네트워크 드라이브 매핑 설명](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/mapped-drives-not-available-from-elevated-command)

아들 PC에서는 NAS 사본과 해시가 일치한 파일만 지우기로 했다.

그래서 아들 PC에 자리가 얼마나 났을까. 사본까지 확인한 파일을 다 합치면 약 75.87GiB다. 원본 삭제가 끝났는지, 실제로 공간이 얼마나 늘었는지는 확인하지 못했다.

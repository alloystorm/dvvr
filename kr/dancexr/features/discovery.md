---
layout: release
title: DanceXR Discovery
locale: ko-KR
---

# DanceXR Discovery

DanceXR Discovery는 DeviantArt에서 콘텐츠를 찾아 DanceXR 콘텐츠 라이브러리에 설치하는 앱입니다. 다운로드와 압축 해제는 Discovery에서 처리하며, 설치한 모델 등은 DanceXR에서 불러옵니다.

## Windows에서 설정하기 {#windows-setup}

Windows 버전에 포함된 [DanceXR Launcher](../download)에서 Discovery를 설치, 업데이트하거나 복구할 수 있습니다. 직접 설치한다면 DanceXR 런타임들과 공유 `content` 폴더가 있는 위치에 압축을 풉니다.

```
DanceXR Root Folder
├─ content
├─ DanceXR HD Pro_WIN64
├─ DanceXR RT Pro_WIN64
└─ dancexr-discovery-win32-x64
```

사용하려는 런타임이 콘텐츠 폴더에 접근할 수 있어야 합니다. 별도의 라이브러리에 설치한 모델은 현재 목록에 표시되지 않습니다. 지원하는 폴더 및 패키지 구조는 [콘텐츠 라이브러리](../preparecontent)를 참고하세요.

## 처음 다운로드하기 {#first-download}

1. Discovery를 열고 안내에 따라 DeviantArt 계정 접근을 허용합니다. 이 권한은 콘텐츠 검색과 즐겨찾기 관리에 사용됩니다.
2. 지원하는 모델이나 에셋을 다운로드합니다. 다운로드와 압축 해제가 모두 끝날 때까지 기다립니다.
3. DanceXR의 콘텐츠 브라우저에서 해당 라이브러리 목록을 확인합니다. 이미 DanceXR을 실행 중이었다면 목록을 다시 스캔하거나 열어 보세요.
4. 여러 항목을 설치하기 전에 하나를 불러와 모델과 텍스처가 정상인지 확인합니다.

Android 또는 Quest로 파일을 옮기기 전에 [모바일용 콘텐츠 라이브러리 설정](../content_android_quest)을 확인하세요. 저장 경로와 권한이 Windows와 다릅니다. [Google Drive 통합](googledrive)으로도 공유 폴더를 동기화할 수 있습니다.

## 콘텐츠가 표시되지 않는 경우 {#if-content-does-not-appear}

다운로드와 압축 해제가 완료됐는지, 두 앱에서 같은 콘텐츠 라이브러리를 사용하는지, 지원되는 모델 또는 모션이 패키지에 들어 있는지 확인하세요. 텍스처가 보이지 않으면 패키지를 열어 모델과 텍스처가 원래의 폴더 구조대로 있는지 확인합니다. 인증에 실패하면 DeviantArt 계정 권한을 확인한 뒤 재시도하세요.

{% include video id="bMtgN0cNJm8" provider="youtube" %}

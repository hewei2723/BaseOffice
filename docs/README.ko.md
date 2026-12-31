# BaseOffice

[English](../README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어** · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md)

[공식 웹사이트](https://office.lttac.cn/en/) · [릴리스](https://github.com/hewei2723/BaseOffice/releases) · [이슈](https://github.com/hewei2723/BaseOffice/issues)

BaseOffice는 Android와 HarmonyOS용 문서 뷰어 및 편집기입니다. Office 문서, PDF, 전자책, Markdown, 소스 코드를 지원합니다. 기기에서 파일을 분석하고 화면에 표시하므로 오프라인에서도 문서를 읽고, 본문을 검색하고, 중요한 부분을 강조 표시할 수 있습니다. Word 문단, 스프레드시트, 일반 텍스트, Markdown을 편집할 수 있습니다.

기존 Office 바이너리 형식(DOC, XLS, PPT)을 직접 읽어 페이지, 워크시트, 슬라이드의 원래 레이아웃을 표시합니다. 파일을 미리 변환하거나 Microsoft Office 또는 WPS Office를 설치할 필요가 없습니다.

이 저장소는 설치 파일과 릴리스 노트를 배포하고 이슈를 관리하는 곳입니다. BaseOffice는 광고가 없는 무료 비공개 소스 앱입니다. 기기에 저장된 문서는 로그인 없이 열 수 있습니다.

## 화면 미리 보기

| 홈 | 파일 관리 | Excel |
| :---: | :---: | :---: |
| [![최근에 연 문서 목록](../media/appgallery/en/01-home.png)](../media/appgallery/en/01-home.png) | [![파일과 폴더 정리 화면](../media/appgallery/en/02-files.png)](../media/appgallery/en/02-files.png) | [![등산 계획을 정리한 워크시트](../media/appgallery/en/03-office.png)](../media/appgallery/en/03-office.png) |

| 전자책 | 강조 표시 및 메모 | 소스 코드 |
| :---: | :---: | :---: |
| [![EPUB 전자책 읽기 화면](../media/appgallery/en/04-reading.png)](../media/appgallery/en/04-reading.png) | [![텍스트 선택 시 표시되는 주석 메뉴](../media/appgallery/en/05-notes.png)](../media/appgallery/en/05-notes.png) | [![구문 강조가 적용된 코드 화면](../media/appgallery/en/06-text.png)](../media/appgallery/en/06-text.png) |

## 설치

| 플랫폼 | 최소 지원 버전 | 다운로드 |
| --- | --- | --- |
| Android | Android 5.0 | [공식 웹사이트 APK](https://office.lttac.cn/en/) |
| Android | Android 7.0 | [Google Play](https://play.google.com/store/apps/details?id=cn.lttac.office) |
| HarmonyOS | HarmonyOS 5.0 | [Huawei AppGallery](https://appgallery.huawei.com/app/detail?id=cn.lttac.office) |

Android 패키지 이름은 `cn.lttac.office`이며 공식 웹사이트에서 제공하는 APK의 크기는 약 4MB입니다.

## 이전 버전 Office 문서와의 호환성

파일에 저장된 글자 서식, 이미지 위치, 표 구조를 읽어 원래 레이아웃에 맞게 표시합니다.

| 형식 | 원본 레이아웃 | 편집 및 저장 |
| --- | --- | --- |
| Word (`.doc`) | 문단 서식, 삽화, 표, 페이지 나누기를 유지하여 페이지 단위로 표시합니다. | 문단을 편집한 후 `.docx` 파일로 따로 저장합니다. |
| Excel (`.xls`) | 행과 열의 구조, 셀 서식, 워크시트 구분을 유지합니다. | 편집 후 `.xlsx` 파일로 따로 저장합니다. |
| PowerPoint (`.ppt`) | 각 슬라이드에서 텍스트와 이미지의 상대적인 위치를 유지합니다. | 미리 보기와 슬라이드 쇼만 지원합니다. |

Word 상단 도구 모음에서 원본 보기와 화면 너비에 맞춰 줄을 바꾸는 읽기 모드 사이를 전환할 수 있습니다. Excel의 카드 보기에서는 한 행의 열 제목과 값을 세로로 나열합니다. 여러 행을 비교할 때는 그리드 보기로 전환할 수 있습니다.

## 파일 형식 및 기능

| 유형 | 확장자 | 주요 기능 |
| --- | --- | --- |
| Word | `.doc`, `.docx` | 원본 보기, 화면 너비에 맞춘 읽기, 목차 이동, 본문 검색, 문단 편집 |
| Excel 및 구분 기호로 분리된 텍스트 | `.xls`, `.xlsx`, `.xlsm`, `.csv`, `.tsv` | 여러 시트, 정렬, 필터, 셀 편집, 행과 열 조작. XLSM은 읽기 전용 |
| PowerPoint | `.ppt`, `.pptx` | 슬라이드 축소판, 확대 및 축소, 전체 화면 발표, 단계별 애니메이션 |
| PDF | `.pdf` | 목차 이동, 본문 검색, 텍스트 선택 및 복사, 강조 표시 |
| 전자책 | `.epub`, `.mobi`, `.prc`, `.azw`, `.azw3` | 목차, 삽화, 각주, 본문 검색, 읽던 위치 저장 |
| 도움말 파일 | `.chm` | 목차 이동, 텍스트와 이미지 표시, 본문 검색 |
| 일반 텍스트 및 Markdown | `.txt`, `.md`, `.log` | 텍스트 편집, TXT 장 자동 인식, Markdown 표와 수식 및 로컬 이미지 표시 |
| 소스 코드 및 설정 파일 | `.py`, `.js`, `.kt`, `.json`, `.xml`, `.ini`, `.yaml` | 구문 강조, 줄 번호, 텍스트 편집 |
| 벡터 이미지 | `.svg` | 오프라인 표시, 확대 및 축소, 배경 전환 |

### 호환성 안내

- Excel 수식은 파일에 저장된 계산 결과를 표시하며 수식을 다시 계산하지 않습니다.
- PowerPoint의 일부 복잡한 화면 전환은 간소화됩니다. 삽입된 오디오와 동영상은 재생되지 않습니다.
- PDF 검색과 복사에는 텍스트 레이어가 필요합니다. 이미지만 있는 스캔 문서는 먼저 문자 인식(OCR)을 거쳐야 합니다.
- 암호로 보호된 Word, Excel, PowerPoint 및 PDF 파일은 암호 입력 후 읽기 전용으로 열립니다.

## 파일 관리 및 기기 내 처리

시스템 파일 선택기를 사용하거나 파일 관리자, 이메일, 메신저의 ‘다른 앱으로 열기’ 메뉴에서 BaseOffice를 선택합니다. 홈 화면에서 최근 문서, 폴더, 파일 유형별로 문서를 찾고 파일 이름과 본문을 검색할 수 있습니다.

파일 분석, 화면 배치, 검색은 기기에서 처리하며 문서를 처리하기 위해 서버에 업로드하지 않습니다. 업데이트 확인과 원격 Git 저장소 복제, 풀, 푸시에는 네트워크 연결이 필요합니다. [개인정보 처리방침](https://liteoffice.hewei2723.workers.dev/)

## 문제 신고 및 기능 제안

버그 신고와 기능 제안은 [GitHub Issues](https://github.com/hewei2723/BaseOffice/issues)에 등록해 주세요. 호환성 문제를 신고할 때는 기기 모델, 운영 체제 및 앱 버전, 파일 형식, 재현 단계, 예상 결과와 실제 결과를 기재해 주세요. 레이아웃 문제라면 페이지 번호, 워크시트 또는 셀 위치도 알려 주세요. 스크린샷과 예제 파일에서 민감한 정보를 삭제한 후 첨부해 주세요.

---
id: "kavita-ios-client"
title: "Kavita iOS 앱·아이패드 클라이언트 연결 가이드: OPDS 스트리밍 및 읽기 진행률 동기화 (2026)"
excerpt: "Kavita는 공식 iOS 앱이 없지만, 만화캡슐 1.47에서 Kavita OPDS를 네이티브 지원합니다! 아이디·비밀번호 직결 로그인, HTTP Range 대용량 CBZ 즉시 스트리밍, 읽기 진행률 서버 자동 동기화 방법을 안내합니다."
category: "튜토리얼"
readTime: "5 min read"
date: "2026年12月9日"
tags: ["Kavita", "Komga", "NAS", "OPDS", "CBZ", "iPad", "튜토리얼"]
image: "https://mangacapsule.com/images/blog/komga-ios-client_0.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# Kavita iOS 앱·아이패드 클라이언트 연결 가이드: 아이폰·아이패드에서 Kavita 만화 서버 보는 법

결론부터 말씀드리면 **Kavita는 현재 공식 네이티브 iOS / iPadOS 앱이 없습니다.** 공식적으로 안내하는 모바일 접속 방식은 웹 브라우저 리더 또는 OPDS를 지원하는 서드파티 앱인데요. 사파리 웹 버전은 오프라인 캐시, 기기 내장 Waifu2X AI 화질 업스케일링, 여백 자동 자르기, 양면 만화 분할·반 페이지 이동 같은 전용 제스처가 아쉽고, 기존 범용 OPDS 앱들은 수백 MB짜리 압축파일이 다 받아질 때까지 첫 페이지조차 열지 못하거나 읽은 진행률이 Kavita 서버로 돌아가지 않는 불편함이 있었습니다.

**만화캡슐 1.47 버전**에서는 Kavita 전용 최적화를 통해 **아이디·비밀번호 직결 로그인**, **HTTP Range 기반 대용량 압축파일 즉시 스트리밍**, 그리고 **Kavita 서버로의 읽기 진행률 자동 동기화**를 모두 지원합니다.

> 안내: 만화캡슐은 개인 로컬 파일 및 자가 호스팅 서버용 만화 뷰어이며 만화 파일을 제공하지 않습니다. 네트워크 책장(OPDS / SMB / WebDAV) 연결은 Pro 멤버십 기능입니다.

## 방법 1: OPDS로 Kavita 네이티브 연결하기 (1.47 전용 최적화)

Kavita에서 시리즈(Series), 권수, 읽기 목록과 메타데이터를 정성껏 정리해 두셨다면 OPDS 연결을 통해 Kavita의 서재 구조를 아이패드에서 그대로 탐색할 수 있습니다.

만화캡슐(1.47 이상)의 책장 사이드바에서 **네트워크 책장 추가 → OPDS 추가 (Komga / Kavita)**를 선택한 뒤 아래 두 가지 방식 중 편한 방법으로 입력하세요.

### 입력 방식 A: 서버 루트 주소 + 아이디·비밀번호 (가장 간편함)
1. **서버 주소**: Kavita 기본 접속 주소를 그대로 입력합니다. 예: `http://192.168.1.100:5000` (`5000`은 Kavita 기본 포트이며, 리버스 프록시나 HTTPS 도메인을 쓰신다면 해당 주소를 입력).
2. **사용자 이름 및 비밀번호**: 평소 Kavita 웹페이지에 로그인하는 계정 정보를 입력합니다.
3. 연결을 누르면 만화캡슐이 자동으로 Kavita 로그인 인증을 거쳐 OPDS API 키를 받아오고 서재를 마운트합니다.

### 입력 방식 B: Kavita 전용 OPDS URL 바로 붙여넣기
1. Kavita 웹 설정 화면(User Settings → 3rd Party Clients)에서 본인의 **OPDS URL**(`http://서버주소:5000/api/opds/xxxx-api-key`)을 복사합니다.
2. 복사한 전체 링크를 만화캡슐의 **서버 주소** 칸에 붙여넣습니다. 이 경우 **사용자 이름과 비밀번호는 비워둔 채** 바로 저장하면 연결됩니다.

### 1.47 버전이 해결한 기존 OPDS의 2가지 고질적 문제

- **HTTP Range 온디맨드 스트리밍(즉시 열기)**: 서버에서 페이지 스트리밍 확장(PSE)을 제공하지 않는 도서라도 `ZIP / CBZ / EPUB / PDF` 형식이라면 중앙 목차 인덱스와 현재 보고 있는 몇 페이지만 HTTP Range로 부분 요청해 수백 MB 단행본도 몇 초 만에 열립니다. 책을 닫으면 불필요한 백그라운드 다운로드도 즉시 깔끔하게 정리됩니다.
- **읽기 진행률 Kavita 서버 자동 동기화**: 아이패드나 아이폰에서 페이지를 넘기면 현재 읽은 위치가 Kavita 서버로 자동 반영되어, 나중에 PC 웹 브라우저로 Kavita에 접속해도 읽던 페이지부터 바로 이어서 볼 수 있습니다.

## 방법 2: SMB / WebDAV로 NAS 원본 만화 폴더 직접 마운트하기

Komga와 마찬가지로 Kavita 역시 시놀로지(Synology), 유그린(UGREEN), fnOS, Unraid, TrueNAS 등 NAS의 공유 폴더를 읽어들입니다. 이미 폴더를 `작품명 / 01권.cbz` 형태로 깔끔하게 정리해 두셨다면 서버 프로그램을 거치지 않고 **SMB**나 **WebDAV**로 공유 폴더를 직접 연결해 읽는 것도 매우 쾌적합니다.

## Kavita OPDS 연결 vs SMB/WebDAV 폴더 직결 비교

| 비교 항목 | 1.47 Kavita OPDS 연결 | SMB / WebDAV 폴더 직결 |
|---|---|---|
| **시리즈·컬렉션 메타데이터 유지** | ✅ Kavita 서재·시리즈 구조 그대로 표시 | NAS 원본 폴더 트리 구조로 표시 |
| **Kavita 웹 버전과 진도 동기화** | ✅ 읽은 페이지 서버로 자동 반영 | ❌ Apple 기기 간 iCloud 동기화만 지원 |
| **대용량 ZIP / CBZ 열기 속도** | ✅ HTTP Range 스트리밍으로 즉시 열람 | ✅ 네이티브 스트리밍으로 즉시 열람 |
| **새로 넣은 파일 반영 속도** | Kavita 라이브러리 스캔 후 표시 | ✅ 폴더 새로고침 즉시 표시 |
| **서버 컨테이너 의존성** | Kavita 컨테이너 실행 필요 | NAS 기본 파일 공유만 켜져 있으면 동작 |

정리하면 **Kavita로 서재를 관리하며 PC 웹 브라우저와 아이패드를 오가며 읽는 분께는 '방법 1(OPDS)'이 가장 완벽**하고, 애플 기기(아이폰·아이패드·Mac)끼리만 NAS 폴더를 가볍게 본다면 SMB/WebDAV 직결도 훌륭합니다. 두 방식을 사이드바에 동시에 등록해 두고 써도 전혀 충돌하지 않습니다.

## 자주 묻는 질문 (FAQ)

### Kavita에 있는 일부 만화를 열 때 왜 여전히 전체 파일 다운로드가 진행되나요?
서버에 저장된 원본 압축 포맷 차이 때문입니다. **`ZIP / CBZ / EPUB / PDF`**는 HTTP Range 부분 읽기를 지원해 즉시 스트리밍되지만, **`RAR / CBR` 및 `MOBI`** 포맷은 솔리드/순차 압축 구조 특성상 원격에서 중간 페이지만 꺼내 읽을 수 없어 전체 파일을 로컬 캐시로 먼저 받은 뒤 압축을 해제합니다. NAS 만화 서재는 `.cbz` 또는 `.zip` 포맷으로 통일해 두는 것을 권장합니다([CBZ·CBR 만화 압축파일 가이드](/ko/cbz-cbr-reader/) 참고).

### 집 밖에서 아이패드로 집의 Kavita 서버에 안전하게 접속하려면 어떻게 하나요?
공유기 포트포워딩 없이 가상 사설망을 구성해 주는 **Tailscale**이나 WireGuard를 쓰는 것이 가장 간편하고 안전합니다. 연결 후 Tailscale 가상 내부 IP와 `5000` 포트를 그대로 넣으면 카페나 이동 중에도 집처럼 스트리밍할 수 있습니다([Tailscale 원격 NAS 만화 접속 Q&A](/ko/blog/nas-remote-access-manga-tailscale-webdav) 참고). 공인 도메인으로 외부 노출할 경우에는 계정과 API 키 보호를 위해 반드시 HTTPS 인증서를 적용하세요.

### Komga도 함께 쓸 수 있나요? 또 Kavita 책장을 남에게 안 보이게 숨길 수도 있나요?
둘 다 가능합니다. 동일한 `OPDS (Komga / Kavita)` 메뉴에서 OPDS v2([Komga](/ko/blog/komga-ios-client))를 먼저 자동 감지하고, 아닐 경우 Kavita 로그인 및 OPDS v1 폴백을 자동으로 수행합니다. 또한 1.47에 추가된 [스텔스 개인정보 모드](/ko/blog/hide-manga-privacy-mode-ipad)를 켜고 사이드바에서 `⋯ → 디스크 숨기기`를 선택하면 평소에는 Kavita 서재를 완전히 숨겨둘 수 있습니다.

---

> 📥 [App Store에서 만화캡슐 다운로드](https://apps.apple.com/kr/app/id6737119574)
>
> 🔗 함께 읽으면 좋은 가이드:
> - [만화캡슐 1.47 버전 업데이트 안내](/ko/blog/release-log-1.47)
> - [Komga iOS 클라이언트? 아이폰·아이패드 연결 가이드](/ko/blog/komga-ios-client)
> - [WebDAV·SMB로 NAS 만화 연결 및 문제 해결 튜토리얼](/ko/blog/webdav-smb-nas-manga-tutorial)
> - [NAS 만화 뷰어 완벽 가이드](/ko/nas-manga-reader/)

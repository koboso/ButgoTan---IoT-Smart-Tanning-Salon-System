# ButgoTan - Unmanned Tanning Room System

> QR 기반 무인 태닝룸 출입 통제 및 운영 관리 시스템

**다중 지점**의 무인 태닝룸을 IoT 도어락 + QR 코드 기반으로 완전 자동화하여, 예약부터 출입·기계 제어·결제·회원 관리까지 무인 운영합니다.

[![Built by Hadeulsoft](https://img.shields.io/badge/Built%20by-Hadeulsoft-blueviolet)](https://hadeul.com)
[![Website](https://img.shields.io/badge/Website-hadeul.com-blue)](https://hadeul.com)

---

## Overview

ButgoTan은 [하들소프트(Hadeulsoft)](https://hadeul.com)에서 개발한 무인 태닝룸 통합 운영 시스템입니다. Raspberry Pi + OpenCV 기반 QR 스캐너가 출입문과 태닝 기계를 제어하고, 웹 기반 예약·결제·회원 관리 시스템과 실시간 연동하여 24시간 무인 운영을 실현합니다.

### Key Features

- **QR 코드 출입 통제** — 예약 시간 기반 1회용 QR 코드 발급, 출입문·태닝기계 이중 인증
- **실시간 예약 시스템** — 30분 단위 타임라인 기반 룸 예약, 시즌별 운영시간 자동 관리
- **다중 지점 관리** — 지점별 독립 운영 (상품·공지·예약·도어락) 통합 관리
- **IoT 도어락 제어** — Raspberry Pi GPIO 기반 전자식 도어락 원격 제어
- **구독형 회원권** — 10회권/20회권/VIP 무제한 등 다양한 이용권 + 자동 만료 관리
- **락커 관리** — 물리 락커 배정·만료·상태 추적 + SMS 알림
- **통합 결제** — KCP 신용카드 + PayApp 모바일 결제 + 가상계좌
- **관리자 대시보드** — 예약 현황, 도어락 상태, 회원 관리, 결제 내역 통합 조회

---

## Tech Stack

| Category | Technologies |
|----------|-------------|
| **Frontend** | HTML5, CSS3, JavaScript, jQuery, FullCalendar |
| **Backend** | CMS |
| **Database** | MySQL |
| **IoT** | Python3, OpenCV, pyzbar, RPi.GPIO (Raspberry Pi) |
| **Infra** | Docker, Nginx, PHP-FPM |
| **Notification** | SMS/LMS (SMS5 Plugin), KakaoTalk |
| **UI Library** | Font Awesome, Animsition.js, Moment.js |

---

## Architecture

```
[사용자 모바일]
  → 회원가입 / 이용권 구매 
  → 룸 예약 (타임라인 기반)
  → QR 코드 발급 (시간 제한)
  → 매장 방문

[Raspberry Pi (매장 설치)]
  → 카메라 → OpenCV QR 스캔
  → 서버 API 검증 요청
  → GPIO → 도어락 해제 (1초 펄스)

[관리자 대시보드]
  → 예약 현황 / 도어락 상태
  → 회원 · 결제 · 락커 관리
  → 지점별 공지사항 · SMS 발송
```

### QR 코드 이중 인증

| 단계 | QR 유형 | 유효 시간 |
|------|---------|----------|
| 1단계 | 출입문 QR | 예약 시간 전후 1시간 |
| 2단계 | 태닝기계 QR | 예약 20분 전 ~ 시작 15분 후 |

QR 코드에 예약 정보·시리얼·지점 코드·만료 시간이 인코딩되어 서버 검증 후 도어락 해제

---

## System Components

### Reservation System
- 30분 단위 타임라인 기반 예약
- 시즌별 운영시간 자동 전환 (하절기/동절기)
- 지점별 휴무일·차단일 관리 (CSV 기반)
- 예약 30분 전 생성, 30분 전 취소 규칙

### Membership & Subscription
- 이용권: 10회권 (40일), 20회권 (60일), VIP 무제한
- 지점별 만료일 자동 계산
- 잔여 횟수·잔여일 실시간 표시
- 로션 패키지 연동

### Locker Management
- 물리 락커 번호 자동 배정
- 상태 관리: 사용 가능 / 사용 중 / 점검 중
- 이용권 만료 시 자동 점검 전환
- 락커 정보 SMS 전송

### Multi-Branch Support
- 지점별 독립 상품·가격 체계
- 지점별 공지사항·운영시간
- 지점 코드 기반 도어락·기계 시리얼 관리
- 관리자 권한: 슈퍼 / 그룹 / 게시판 3단계

---

## IoT Hardware Integration

### Raspberry Pi Door Controller

| Component | Specification |
|-----------|--------------|
| **Board** | Raspberry Pi (Python 3) |
| **Camera** | 카메라 모듈 |
| **QR Engine** | OpenCV + pyzbar |
| **Door Lock** | GPIO BCM Pin ,솔레노이드 릴레이 |
| **Activation** | 1초 펄스 신호로 도어락 해제 |
| **Startup** |  자동 실행 |
| **Monitoring** | 카메라 헬스체크 + 바코드 검증 루프 |

---

## Docker Development Environment

```yaml
Services:
  - Nginx (alpine) → port
  - PHP-FPM    → custom build
  - MySQL      → port

Volume:
  - ./butgotan:/var/www/html (live reload)
  - mysql_data (persistent)
```

---

## Admin Features

- 예약 검색 (이름·날짜·전화번호 기반)
- 도어락 디바이스 등록·상태 관리
- 락커 배정·만료·일괄 관리
- 회원 이용권·결제 내역 조회
- 지점별 공지사항 관리
- SMS/LMS 예약 알림 발송
- FullCalendar 기반 예약 캘린더 뷰

---

## Performance

| Metric | Value |
|--------|-------|
| 무인 운영 | **24/7** |
| QR 인증 단계 | **2단계** (출입문 + 기계) |
| 예약 단위 | **30분** 간격 |
| 다중 지점 | 지점별 독립 운영 |
| 결제 수단 | **3종** (신용카드 · 모바일 · 가상계좌) |
| IoT 응답 | 도어락 해제 **1초** 이내 |

---

## Screenshots

> *Coming soon*

---

## About

이 프로젝트는 [하들소프트(Hadeulsoft)](https://hadeul.com)에서 개발·운영하고 있습니다.

하들소프트는 AI, 게임, 소프트웨어 개발 전문 기업으로, 도메인 특화 AI 솔루션과 엔터프라이즈 시스템을 구축합니다.

- **홈페이지**: [hadeul.com](https://hadeul.com)
- **서비스**: AI 솔루션 · 게임 개발 · 소프트웨어 개발 · IT 컨설팅
- **문의**: [hadeul.com/inquiry](https://hadeul.com/inquiry)

### Developer

| | |
|---|---|
| **소속** | 하들소프트 개발팀 |
| **담당** | 양동건 책임연구원 |
| **이메일** | ydg@hadeul.com |

## License

This project is proprietary software. All rights reserved.

---

<p align="center">
  <b>Developed by <a href="https://hadeul.com">하들소프트 (Hadeulsoft)</a></b><br>
  AI · Game · Software Development<br><br>
  <a href="https://hadeul.com">🌐 hadeul.com</a>
</p>

<p align="right">
  <a href="./README.md">日本語</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <strong>한국어</strong> ·
  <a href="./README.ru.md">Русский</a>
</p>

<p align="center">
  <img src="./assets/profile-hero.svg" alt="AZSOFT.JP — Systems Engineer / Independent Builder" width="100%">
</p>

<p align="center">
  <strong>낯선 아이디어를 실제로 동작하는 시스템으로.</strong><br>
  <sub>AI 시스템, 미디어 처리, 디바이스 연동, 자동화의 경계를 만들고 있습니다.</sub>
</p>

<p align="center">
  <a href="https://azsoft.jp">Website</a> ·
  <a href="https://github.com/Azsoft-jp?tab=repositories">Repositories</a>
</p>

## 소개

본업으로 인프라 운영을 담당하면서, 브라우저·디바이스·미디어·AI가 만나는 영역의 개인 프로젝트를 개발하고 있습니다.

아이디어를 그럴듯한 데모에서 끝내지 않고, 구현, 성능, 안전성, 관측 가능성, 단계적 성능 저하와 장애 복구까지 함께 설계해 실제로 사용할 수 있는 시스템으로 만드는 것을 중요하게 생각합니다.

| 영역 | 주요 관심사 |
| --- | --- |
| **AI Systems** | 상태 분석, 페르소나와 메모리, 음성 생성, 오케스트레이션 |
| **Browser & Devices** | Web Bluetooth, 광학 통신, 로컬 우선 디바이스 워크플로 |
| **Media & Audio** | 음악 분석, Web Audio, WebCodecs, 실시간 처리 |
| **Operations** | 자동화, 관측 가능성, 재현성, 장애 복구, 문서 정합성 |

## 주요 프로젝트

| 프로젝트 | 설명 | 상태 |
| --- | --- | --- |
| **[DeckGhost](https://github.com/Azsoft-jp/DeckGhost-public)** | 음악 분석과 기법 지식 베이스를 사용해 선곡, CUE, 트랜지션, EQ, 페이더, FX의 연주 계획을 생성하고 실행하는 브라우저 기반 알고리즘 DJ 엔진입니다. | `PUBLIC` `ACTIVE` |
| **[MCard-StarterKit](https://github.com/Azsoft-jp/MCard-StarterKit)** | 미디어 변환, 프레임 생성, BLE 전송, 재시도 제어, 에뮬레이션을 통합한 전자 배지형 디바이스용 로컬 우선 실험 플랫폼입니다. | `PUBLIC` `ACTIVE` |
| **[ColorGrid-Tx](https://github.com/Azsoft-jp/ColorGrid-Tx)** | 디스플레이와 카메라를 사용하며, 적응형 비전, 오류 정정, 손실 감지, 양방향 재전송을 지원하는 광학 데이터 전송 프로토콜입니다. | `PUBLIC` `EXPERIMENTAL` |
| **[WaveformGen](https://github.com/Azsoft-jp/WF-GEN)** | 이미지와 오디오로 파형 애니메이션 MP4를 생성하는 5개 언어 지원 브라우저 도구입니다. WebCodecs와 Web Worker로 서버 업로드 없이 처리합니다. | `PUBLIC` `STABLE` |
| **[anticat](https://github.com/Azsoft-jp/anticat)** | 단어, 불리언, 숫자, 논리, 순서를 “반대편”으로 변환하는 결정론적 Rust Unix 필터입니다. | `PUBLIC` `LAB` |

## 비공개 R&D

### Project Janus

게임 상태 분석, 페르소나와 메모리, 음성 생성, 방송 제어를 연결하는 AI 해설 및 스트리밍 플랫폼을 개발하고 있습니다.

공개 코드를 전시하기 위한 프로젝트가 아니라, 안전 경계와 감사 가능성을 유지하면서 인지, 판단, 발화, 조작 시스템을 통합하기 위한 개인 연구입니다.

`PRIVATE` `ACTIVE DEVELOPMENT`

## 엔지니어링 원칙

> **Evidence before assertion.** 주장하기 전에 근거와 정보의 최신성을 확인합니다.
>
> **Useful before flashy.** 화려함보다 실제로 쓸 수 있다는 것을 먼저 증명합니다.
>
> **Design includes operations.** 구현뿐 아니라 관측, 성능 저하, 복구, 변경까지 설계합니다.

## 기술 도구

`TypeScript` · `Node.js` · `React` · `Python` · `Rust` · `Web Audio` · `WebCodecs` · `WebGL` · `Web Bluetooth` · `Cloudflare` · `Docker` · `Linux`

---

<sub>일본어 `README.md`가 기준 문서이며, 번역본은 그 내용을 따릅니다.</sub>

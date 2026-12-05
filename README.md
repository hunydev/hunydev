<a href="https://g729.huny.dev/#quality">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hunydev/hunydev/main/assets/cover-dark-mobile.png">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/hunydev/hunydev/main/assets/cover-light-mobile.png">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hunydev/hunydev/main/assets/cover-dark.png">
    <img src="https://raw.githubusercontent.com/hunydev/hunydev/main/assets/cover-light.png" width="960" alt="후니데브 · Hun Jang. G.729A 코덱을 거친 음성 8.04초의 파형과 스펙트로그램. 눌러서 원음과 비교해 들을 수 있습니다.">
  </picture>
</a>

음성 합성 추론 엔진과 SDK를 개발합니다. 문장 속 기호를 어떻게 읽을지 정하는 일부터, 합성한 목소리를 전화망으로 보내는 일까지 다룹니다.

[포트폴리오](https://hunydev.github.io/) · [개발 블로그](https://blog.huny.dev/) · [이력서](https://cv.huny.dev/)

### 문장을 어떻게 읽을까

[TTS Text Frontend](https://github.com/hunydev/tts-text-frontend)는 C11로 만든 다국어 음성 합성 전처리기입니다. 같은 `Apple`도 어떤 언어의 문장에 들어 있느냐에 따라 다르게 처리합니다.

```diff
- Apple은 사과입니다.
+ 애플은 사과입니다.
  Apple released the iPhone.
```

[내 문장으로 테스트하기 ↗](https://ttf.huny.dev/)

### 같은 목소리, 다른 코덱

[g729](https://github.com/hunydev/g729)는 Go로 구현한 G.729A 호환 음성 코덱입니다. 8 kHz 음성 10 ms에 해당하는 80개 샘플을 10바이트로 인코딩합니다. 표지에 담긴 파형은 이 코덱으로 인코딩한 뒤 다시 디코딩한 음성입니다.

[원음과 비교해 듣기](https://g729.huny.dev/#quality) · [블라인드 청취 테스트](https://g729.huny.dev/#arena) · [브라우저에서 코덱 실행](https://g729.huny.dev/#wasm)

<details>
<summary>같은 음성을 WaveSpec에서 분석한 화면 보기</summary>

[![WaveSpec에서 코덱 출력 파일을 분석한 화면. 파형과 스펙트로그램, 통합 라우드니스 -26.7 LUFS가 표시됩니다.](assets/wavespec.webp)](https://wavespec.huny.dev/)

[WaveSpec](https://wavespec.huny.dev/)에 파일을 열면 브라우저 안에서 파형, 주파수 분포, 라우드니스를 확인할 수 있습니다. 이 샘플은 약 3.84 kHz에서 대역이 끊깁니다.

</details>

### 함께 공개한 도구

- **[AutoPad](https://github.com/hunydev/autopad)** · Windows에서 방금 복사한 문장을 알림창에서 고치거나, 캡처한 이미지에 바로 표시를 남깁니다. [제품 페이지 ↗](https://autopad.huny.dev/)
- **[rc](https://github.com/hunydev/rc)** · 터미널에서 시작한 명령을 브라우저에서 조작합니다. 탭을 닫았다 돌아와도 프로세스와 출력이 그대로 남습니다.
- **[QA Hub](https://github.com/hunydev/qa-hub)** · 테스터가 채팅에 남긴 증상을 QA 에이전트가 코드와 대조해 티켓으로 정리하고, 수정 후에는 같은 테스터에게 재확인을 요청합니다. [동작 과정 ↗](https://qa.huny.dev/)
- **[RAW PCM 탐색기](https://github.com/hunydev/pcm-huny-dev)** · 헤더 없는 오디오의 포맷을 모를 때 비트 깊이와 바이트 순서를 바꿔 가며 파형을 보고 소리를 들어 봅니다. [파일 열기 ↗](https://pcm.huny.dev/)

# 컨테이너 적재 계산기 (container-loader-web)

20ft·40ft 냉동/드라이 컨테이너와 국내 화물차 적재량을 박스 규격별로 계산하고, 3D·측면·단면 도면으로 바로 확인하는 무료 웹 계산기입니다.

- **배포 주소**: https://pinklagoonglobal-sys.github.io/container-loader-web/
- **소스**: `index.html` (단일 파일, 외부 라이브러리 없음)
- **내장 데이터**: 컨테이너 16종 · 대표 박스 100종 · 계단식 배치 자동 계산 · 상하좌우 3D 회전

---

## 💰 광고 / 제휴 슬롯 위치

`index.html` 안에 수익화용 슬롯 2곳을 주석으로 표시해 두었습니다.

### 1) Google AdSense (상단 `<head>` — `[수익화 1]`)

`index.html` 10번째 줄 부근의 주석을 해제하고 `ca-pub-XXXXXXXXXXXXXXXX`을 본인 AdSense 게시자 ID로 바꿉니다.

```html
<!-- [수익화 1] Google AdSense 승인 후 아래 주석을 해제하고 본인 ca-pub ID를 입력하세요. -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
```

> AdSense는 사이트 검토·승인 후 코드를 넣는 것이 안전합니다. 승인 전에는 주석 상태로 두세요.

### 2) 하단 반응형 광고 / 쿠팡파트너스 영역 (`[수익화 2]`)

`index.html` 2719번째 줄 부근의 `<section class="card" ... aria-label="광고 및 제휴 안내">` 블록입니다.
현재는 안내 문구만 있는 자리표시자이며, 이 영역을 AdSense 광고 단위 또는 쿠팡파트너스 배너로 교체하면 됩니다.

교체 예시(AdSense 반응형):

```html
<section class="card" style="text-align:center; padding:16px;" aria-label="광고">
  <ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="0000000000" data-ad-format="auto" data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</section>
```

쿠팡파트너스 배너/링크를 넣을 때는 아래 필수 문구를 함께 표시하세요.

> 이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.

---

## 배포 방법

GitHub Pages(`main` 브랜치 루트)로 자동 배포됩니다. `index.html`을 수정해 `main`에 푸시하면 1~2분 안에 반영됩니다.

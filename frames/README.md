# 프로필 프레임 10종 (바로 적용 팩)

레벨이 오를수록 화려해지는 원형 아바타 오버레이입니다.
모든 PNG는 **1024×1024**, 배경/가운데 아바타 영역 투명입니다.

## 파일

| 레벨 | 파일 | 이름 | 희귀도 |
|---|---|---|---|
| 1 | `overlays/01_iron_circle.png` | 아이언 서클 | common |
| 2 | `overlays/02_bronze_aura.png` | 브론즈 오라 | common |
| 3 | `overlays/03_silver_wing.png` | 실버 윙 | uncommon |
| 4 | `overlays/04_rose_veil.png` | 로즈 베일 | uncommon |
| 5 | `overlays/05_gold_halo.png` | 골드 헤일로 | rare |
| 6 | `overlays/06_sapphire_tide.png` | 사파이어 타이드 | rare |
| 7 | `overlays/07_phoenix_flare.png` | 피닉스 플레어 | epic |
| 8 | `overlays/08_nightshade.png` | 나이트셰이드 | epic |
| 9 | `overlays/09_galaxy_lord.png` | 갤럭시 로드 | legendary |
| 10 | `overlays/10_divine_emperor.png` | 디바인 엠페러 | mythic |

- `thumbs/` : 선택 UI용 256px 썸네일
- `previews/` : 어두운 배경 미리보기 JPG
- `frames.json` : 이름/레벨/컬러 메타데이터
- `preview.html` : 브라우저에서 바로 확인

## 적용 방법

아바타 사진을 원으로 자른 뒤, 프레임 PNG를 **위에** 올립니다.
안쪽 구멍 반지름은 전체 크기의 **24.8%** 입니다.

```html
<div class="pf">
  <img class="pf-photo" src="user.jpg" alt="" />
  <img class="pf-frame" src="overlays/07_phoenix_flare.png" alt="" />
</div>
```

```css
.pf { position: relative; width: 120px; height: 120px; }
.pf-photo {
  position: absolute;
  inset: 25.2%;
  width: 49.6%;
  height: 49.6%;
  border-radius: 50%;
  object-fit: cover;
}
.pf-frame {
  position: absolute; inset: 0;
  width: 100%; height: 100%;
  pointer-events: none;
}
```

채팅 아바타와 프로필에 같은 PNG를 쓰면 위치가 동일합니다.
Lv.7 이상은 `preview.html`처럼 약한 scale + brightness 애니메이션을 주면 GIF급으로 보입니다.

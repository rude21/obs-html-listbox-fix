---
name: obs-html-listbox-fix
description: OBS 브라우저 소스(Browser Source)에서 HTML select/listbox/드롭다운이 열리지 않거나 클릭이 안 되는 문제를 해결하는 스킬. OBS, CEF, 브라우저 소스, HTML 상호작용, select 안 열림, 드롭다운 문제, 리스트박스 클릭 안 됨 등의 키워드가 나오면 반드시 이 스킬을 참고할 것. 커스텀 드롭다운 코드 생성 및 OBS 환경 최적화 HTML 작성 시에도 사용.
---

# OBS HTML 리스트박스(Select) 안 열리는 문제 해결 스킬

## 문제 개요

OBS Studio의 브라우저 소스(Browser Source)는 내장 **CEF(Chromium Embedded Framework)** 를 사용하는데,
이 환경에서는 HTML 네이티브 `<select>` 드롭다운이 **정상적으로 열리지 않거나 클릭이 무시**되는 현상이 발생한다.

### 증상
- `<select>` 클릭해도 옵션 목록이 안 펼쳐짐
- 드롭다운 자체가 아예 반응 없음
- OBS 상호작용 창에서는 되는데 오버레이에서는 안 됨
- `pointer-events`나 CSS 문제로 오인하는 경우 많음

### 근본 원인
OBS CEF는 **네이티브 OS 드롭다운 UI를 렌더링하지 않는다.** `<select>`는 OS 네이티브 팝업에 의존하는데, CEF 샌드박스 환경에서 이 팝업이 차단된다.

---

## 해결 방법 (우선순위 순)

### 방법 1 - 커스텀 드롭다운으로 완전 교체 (권장)

네이티브 `<select>` 대신 **div + ul 기반 커스텀 드롭다운**을 만든다.
CEF 제약을 완전히 우회하며 가장 안정적이다.

```html
<!DOCTYPE html>
<html>
<head>
<style>
  .custom-select {
    position: relative;
    width: 200px;
    font-family: sans-serif;
    user-select: none;
  }
  .selected {
    padding: 8px 12px;
    background: #1e1e2e;
    color: #cdd6f4;
    border: 1px solid #585b70;
    border-radius: 6px;
    cursor: pointer;
  }
  .selected:hover { background: #313244; }
  .options {
    display: none;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    background: #1e1e2e;
    border: 1px solid #585b70;
    border-radius: 6px;
    list-style: none;
    margin: 4px 0 0;
    padding: 4px 0;
    z-index: 9999;
  }
  .options li {
    padding: 8px 12px;
    color: #cdd6f4;
    cursor: pointer;
  }
  .options li:hover { background: #45475a; }
  .options.open { display: block; }
</style>
</head>
<body>

<div class="custom-select">
  <div class="selected" id="selectedVal">선택하세요 &#9660;</div>
  <ul class="options" id="optionList">
    <li>옵션 1</li>
    <li>옵션 2</li>
    <li>옵션 3</li>
  </ul>
</div>

<script>
  const selected = document.getElementById('selectedVal');
  const optionList = document.getElementById('optionList');

  selected.addEventListener('click', () => {
    optionList.classList.toggle('open');
  });

  optionList.querySelectorAll('li').forEach(item => {
    item.addEventListener('click', () => {
      selected.textContent = item.textContent + ' \u25BC';
      optionList.classList.remove('open');
      // 선택된 값 사용: item.textContent
    });
  });

  // 바깥 클릭 시 닫기
  document.addEventListener('click', (e) => {
    if (!e.target.closest('.custom-select')) {
      optionList.classList.remove('open');
    }
  });
</script>
</body>
</html>
```

---

### 방법 2 - `size` 속성으로 항상 펼쳐진 리스트박스

드롭다운 대신 **항상 열려있는 리스트 형태**로 바꾼다. 클릭 문제를 우회할 수 있다.

```html
<select size="5" style="width:200px; background:#1e1e2e; color:#fff; border:1px solid #585b70;">
  <option value="1">옵션 1</option>
  <option value="2">옵션 2</option>
  <option value="3">옵션 3</option>
</select>
```

> `size` 속성이 2 이상이면 네이티브 팝업 없이 렌더링되어 CEF에서도 동작한다.

---

### 방법 3 - OBS 상호작용(Interact) 창 사용

1. OBS에서 브라우저 소스 **우클릭**
2. **"상호작용(Interact)"** 클릭
3. 열린 창에서 select 조작

> 오버레이 표시용이 아닌 **설정/제어 목적**의 UI라면 이 방법으로도 충분하다.

---

### 방법 4 - CSS `pointer-events` 차단 여부 확인

브라우저 소스 커스텀 CSS에 아래 코드가 있으면 제거한다.

```css
/* 이런 코드가 있으면 클릭 전체가 막힘 */
* { pointer-events: none; }
body { pointer-events: none; }
```

OBS 기본 투명 배경 CSS:
```css
/* 이것만 있어야 정상 */
body { background-color: rgba(0, 0, 0, 0); margin: 0; overflow: hidden; }
```

---

## Claude가 해야 할 일

이 스킬이 트리거되면:

1. **사용자의 현재 HTML 코드가 있으면** -> 해당 `<select>`를 커스텀 드롭다운으로 교체해준다.
2. **코드가 없으면** -> 방법 1의 커스텀 드롭다운 완성 예제를 제공한다.
3. 사용자가 원하는 옵션 목록, 색상, 크기를 물어보고 반영한다.
4. 결과물은 **단일 HTML 파일**로 제공한다 (OBS에 바로 붙여쓸 수 있도록).
5. 아티팩트 출력을 요청받으면 오른쪽 아티팩트 창에 HTML로 출력한다.

---

## 주의사항

| 상황 | 대처 |
|------|------|
| `z-index` 문제로 옵션이 다른 요소 뒤에 숨음 | `.options`에 `z-index: 9999` 추가 |
| 여러 커스텀 드롭다운 사용 시 동시에 열림 | 다른 드롭다운 열 때 기존 것 닫는 로직 추가 |
| OBS 버전 28 미만 | CEF 버전이 낮아 추가 호환성 이슈 가능, 업데이트 권장 |
| 브라우저 소스 해상도 설정 | 드롭다운 위치가 잘릴 수 있으니 너비/높이 여유 확보 |

---

## 참고

- OBS 공식 포럼: `<select>` 관련 이슈 다수 보고됨
- CEF 이슈 트래커: Native popup UI not supported in offscreen rendering 모드
- 대안 라이브러리: Select2, Choices.js, Tom Select (CDN으로 불러와 사용 가능)

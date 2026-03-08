# OBS HTML Listbox Fix - Claude Code Skill

> **OBS 브라우저 소스에서 `<select>` 드롭다운이 안 열리는 문제를 자동으로 해결하는 Claude Code 스킬**
>
> **A Claude Code skill that automatically fixes the `<select>` dropdown not opening in OBS Browser Source**

---

## 한국어 (Korean)

### 이게 뭔가요?

OBS Studio에서 브라우저 소스(Browser Source)로 HTML을 쓸 때, `<select>` 드롭다운이 클릭해도 열리지 않는 문제가 있습니다. 이건 OBS가 사용하는 CEF(Chromium Embedded Framework)가 OS 네이티브 팝업 UI를 지원하지 않기 때문입니다.

이 스킬을 설치하면, Claude Code(또는 Claude)가 OBS 관련 HTML 작업을 할 때 **자동으로 이 문제를 감지하고 커스텀 드롭다운으로 교체**해줍니다.

### 설치 방법

#### 방법 1: Claude Code 규칙으로 설치 (추천)

Claude Code CLI를 사용하는 경우, 글로벌 규칙으로 설치합니다:

```bash
# 1. 규칙 디렉토리 생성 (없으면)
mkdir -p ~/.claude/rules

# 2. 스킬 파일 복사
curl -o ~/.claude/rules/obs-html-listbox.md \
  https://raw.githubusercontent.com/rude21/obs-html-listbox-fix/main/obs_SKILL.md
```

설치 후 Claude Code를 실행하면 자동으로 적용됩니다.

#### 방법 2: 프로젝트 단위로 설치

특정 프로젝트에서만 사용하려면:

```bash
# 프로젝트 루트에서
mkdir -p .claude/rules
curl -o .claude/rules/obs-html-listbox.md \
  https://raw.githubusercontent.com/rude21/obs-html-listbox-fix/main/obs_SKILL.md
```

#### 방법 3: Claude 웹/앱에서 프로젝트 지식으로 사용

1. 이 저장소에서 `obs_SKILL.md` 파일을 다운로드합니다
2. Claude 웹 또는 데스크톱 앱에서 프로젝트를 열고
3. 프로젝트 지식(Project Knowledge)에 파일을 추가합니다

### 사용 방법

설치 후에는 **별도 명령 없이 자동으로 작동**합니다.

아래와 같은 상황에서 Claude가 자동으로 스킬을 적용합니다:

| 상황 | Claude의 동작 |
|------|---------------|
| "OBS 브라우저 소스용 HTML 만들어줘" | 처음부터 커스텀 드롭다운으로 생성 |
| "이 HTML에 드롭다운 추가해줘" (OBS 컨텍스트) | `<select>` 대신 커스텀 드롭다운 사용 |
| "OBS에서 select가 안 열려" | 원인 설명 + 커스텀 드롭다운으로 교체 |
| 기존 HTML에 `<select>`가 있는 코드 수정 | 자동으로 커스텀 드롭다운으로 변환 |

#### 예시 대화

```
사용자: OBS 브라우저 소스에서 쓸 투표 화면 HTML 만들어줘.
       옵션 3개 선택할 수 있는 드롭다운 넣어줘.

Claude: (스킬 자동 적용)
       OBS CEF에서는 네이티브 <select>가 동작하지 않으므로,
       커스텀 드롭다운으로 만들어드리겠습니다.
       [커스텀 드롭다운이 포함된 완성 HTML 제공]
```

```
사용자: 이 HTML 코드에서 select가 OBS에서 안 열려요.
       [HTML 코드 붙여넣기]

Claude: (스킬 자동 적용)
       OBS 브라우저 소스의 CEF 환경에서는 네이티브 <select>가
       지원되지 않습니다. 커스텀 드롭다운으로 교체해드리겠습니다.
       [수정된 HTML 코드 제공]
```

### 해결 방법 요약

이 스킬은 4가지 해결 방법을 제공합니다:

1. **커스텀 드롭다운 (권장)** - div + ul 기반, CEF 제약 완전 우회
2. **`size` 속성** - `<select size="5">`로 항상 펼쳐진 리스트
3. **OBS 상호작용 창** - 우클릭 > 상호작용(Interact)으로 조작
4. **CSS 점검** - `pointer-events: none` 등 차단 요소 확인

### 주의사항

- `.options`에 반드시 `z-index: 9999` 설정
- 여러 드롭다운 사용 시 다른 것 닫는 로직 필요
- OBS 28 미만은 CEF 호환성 이슈 가능 (업데이트 권장)
- 브라우저 소스 해상도에 여유를 두어 드롭다운 잘림 방지
- OBS 기본 CSS: `body { background-color: rgba(0,0,0,0); margin:0; overflow:hidden; }`

---

## English

### What is this?

When using HTML as a Browser Source in OBS Studio, native `<select>` dropdowns **do not work** - clicking them does nothing. This happens because OBS uses CEF (Chromium Embedded Framework), which cannot render native OS popup UI elements.

This skill makes Claude Code (or Claude) **automatically detect and replace** native `<select>` elements with custom div-based dropdowns when working on OBS-related HTML.

### Installation

#### Method 1: Install as Claude Code global rule (Recommended)

If you use the Claude Code CLI:

```bash
# 1. Create the rules directory (if it doesn't exist)
mkdir -p ~/.claude/rules

# 2. Download the skill file
curl -o ~/.claude/rules/obs-html-listbox.md \
  https://raw.githubusercontent.com/rude21/obs-html-listbox-fix/main/obs_SKILL.md
```

The skill is automatically applied when you run Claude Code.

#### Method 2: Install per project

To use it in a specific project only:

```bash
# From your project root
mkdir -p .claude/rules
curl -o .claude/rules/obs-html-listbox.md \
  https://raw.githubusercontent.com/rude21/obs-html-listbox-fix/main/obs_SKILL.md
```

#### Method 3: Use as Project Knowledge in Claude Web/Desktop

1. Download the `obs_SKILL.md` file from this repository
2. Open a Project in Claude web or desktop app
3. Add the file to Project Knowledge

### How to Use

After installation, **it works automatically** - no special commands needed.

Claude will apply this skill in the following situations:

| Situation | Claude's Action |
|-----------|-----------------|
| "Create HTML for OBS browser source" | Generates custom dropdowns from the start |
| "Add a dropdown to this HTML" (OBS context) | Uses custom dropdown instead of `<select>` |
| "My select doesn't open in OBS" | Explains the cause + replaces with custom dropdown |
| Editing existing HTML that contains `<select>` | Automatically converts to custom dropdown |

#### Example Conversations

```
User: Create a voting overlay HTML for OBS browser source.
      Include a dropdown with 3 options.

Claude: (skill auto-applied)
       Since native <select> doesn't work in OBS CEF,
       I'll create a custom dropdown for you.
       [Provides complete HTML with custom dropdown]
```

```
User: The select element in this HTML doesn't open in OBS.
      [pastes HTML code]

Claude: (skill auto-applied)
       Native <select> is not supported in OBS Browser Source's
       CEF environment. I'll replace it with a custom dropdown.
       [Provides fixed HTML code]
```

### Solution Summary

This skill provides 4 solutions (in priority order):

1. **Custom Dropdown (Recommended)** - div + ul based, completely bypasses CEF limitations
2. **`size` attribute** - `<select size="5">` renders as an always-open list
3. **OBS Interact Window** - Right-click source > Interact to manipulate UI
4. **CSS Check** - Verify no `pointer-events: none` blocking clicks

### Important Notes

- Always set `z-index: 9999` on the `.options` element
- When using multiple dropdowns, add logic to close others when opening one
- OBS versions below 28 may have additional CEF compatibility issues (update recommended)
- Allow enough space in browser source resolution to prevent dropdown clipping
- OBS default CSS: `body { background-color: rgba(0,0,0,0); margin:0; overflow:hidden; }`

---

## Technical Details

### Why does `<select>` fail in OBS?

OBS Browser Source uses **CEF in offscreen rendering mode**. In this mode:

- The browser engine renders to a texture, not a real window
- Native OS UI elements (dropdown popups, file dialogs, tooltips) **cannot be created**
- `<select>` relies on the OS to render its dropdown popup
- Since the OS popup never appears, the dropdown appears "broken"

This is a **known CEF limitation**, not an OBS bug. It affects all applications using CEF in offscreen mode.

### How the custom dropdown works

The custom dropdown replaces the native `<select>` with pure HTML/CSS/JS:

```
Native <select>          Custom Dropdown
+------------------+     +------------------+
| Option 1       v |     | Option 1       v |  <-- div.selected
+------------------+     +------------------+
| Option 2         |     | Option 2         |  <-- ul.options > li
| Option 3         |     | Option 3         |
+------------------+     +------------------+
  (OS popup - BLOCKED)     (HTML element - WORKS)
```

- **Click handling**: Pure JavaScript `addEventListener`
- **Open/close**: CSS class toggle (`.open`)
- **Outside click**: `document.addEventListener('click')` with `closest()` check
- **Styling**: Fully customizable CSS (Catppuccin Mocha theme by default)

### Browser compatibility

| Environment | Native `<select>` | Custom Dropdown |
|-------------|-------------------|-----------------|
| OBS Browser Source | Not working | Working |
| OBS Interact Window | Working | Working |
| Chrome/Firefox/Edge | Working | Working |
| Electron apps | Depends on config | Working |

---

## License

MIT License - Feel free to use, modify, and distribute.

## Contributing

Issues and Pull Requests are welcome! If you find a new OBS/CEF quirk or have a better dropdown implementation, please share.

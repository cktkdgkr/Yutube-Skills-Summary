# Claude Code 공통 스킬 설치 설명서

기준일 2026-12-30 · 대상: Windows 10/11의 Claude Code (IDE 확장 또는 터미널)

1단계부터 6단계까지의 코드는 2026-12-30에 Windows 11, Node.js 26, Claude Code 2.1.346(Antigravity IDE 확장)에서 그대로 실행해 확인했다. 설치 뒤 새 대화에서 스킬이 보이고 공통 규칙대로 고르는 것, 차단 규칙이 막는 것, Playwright MCP가 브라우저를 여는 것도 확인했다. 영상 파일을 끝까지 만드는 것은 그 컴퓨터에 FFmpeg가 없어 확인하지 못했다.

이 설명서대로 설치하면, 그 컴퓨터에서 어느 프로젝트 폴더를 열든 아래 항목을 Claude Code가 일의 종류에 맞춰 스스로 골라 쓴다. 항목 이름을 직접 부를 필요가 없다. 모든 컴퓨터에 똑같이 깔리도록 받는 버전을 고정해 두었다.

설치는 전부 그 컴퓨터 안에서 끝난다. Claude 계정(claude.ai)에는 아무것도 올라가지 않는다.

## 이 설명서를 쓰는 두 가지 방법

- **Claude Code에게 맡기기.** 설치할 컴퓨터에서 이 파일을 연 폴더로 Claude Code를 켜고 이렇게 말한다.
  > 이 설명서의 1단계부터 7단계까지 순서대로 실행해줘. 스크립트는 고치지 말고 그대로 실행하고, 단계마다 확인 결과를 보여줘. 준비물이 없으면 설치하기 전에 나에게 물어봐.
- **직접 하기.** Windows PowerShell을 열고 각 단계의 코드를 통째로 붙여 넣는다.

어느 쪽이든 1단계부터 순서대로 한다. 중간 단계만 골라서 하면 꼬인다.

## 무엇이 깔리는가

| 항목 | 하는 일 | 받는 곳 | 깔리는 곳 |
|---|---|---|---|
| 공통 규칙 (CLAUDE.md) | 어떤 일에 어떤 도구를 쓸지 정한 규칙. 자동 선택과 꼬임 방지를 맡는다 | Claude Code 기본 기능 | `.claude\CLAUDE.md` |
| 규칙 한 줄씩 쌓기 | 같은 지적을 두 번 받으면 규칙으로 적는다 | 공통 규칙의 한 줄 | 위 파일 |
| 스킬 | 아래 폴더 하나하나가 스킬이다 | Claude Code 기본 기능 | `.claude\skills\` |
| /effort | 생각하는 깊이 조절 | Claude Code 기본 명령 | 설치 없음 |
| grill-me | 일을 시작하기 전에 요구사항을 묻는다 | GitHub `mattpocock/skills` | 스킬 폴더 2개 |
| claude-code-setup | 프로젝트에 맞는 자동화를 추천한다 | GitHub `anthropics/claude-plugins-official` | 스킬 폴더 1개 |
| HyperFrames | HTML로 영상을 만든다 | GitHub `heygen-com/hyperframes` | 스킬 폴더 21개 |
| taste-skill | 화면(웹 UI) 디자인과 화면 문구 | GitHub `Leonxlnx/taste-skill` | 스킬 폴더 2개 |
| Playwright MCP | 브라우저를 열어 화면과 동작을 확인한다 | npm `@playwright/mcp` | 사용자 범위 MCP 서버 |

여기서 `.claude`는 `C:\Users\<사용자 이름>\.claude` 폴더다. 이 폴더는 프로젝트 폴더와 따로 있지만, 그 컴퓨터의 모든 프로젝트에 적용된다.

일부러 넣지 않은 것: Superpowers, Ponytail, frontend-design, MarkItDown. 위 항목과 역할이 겹치거나 모든 대화에 끼어들어서 뺐다. 다시 넣지 않는다.

## 1단계. 준비물 확인

| 프로그램 | 필요한 이유 | 없을 때 설치 명령 |
|---|---|---|
| Claude Code 2.1.346 이상 | 이 설명서의 설정 항목을 모두 지원하는 것을 확인한 버전 | IDE의 확장 목록에서 업데이트 |
| Node.js 22 이상 | taste-skill의 스크립트, HyperFrames, Playwright MCP가 Node로 돈다 | `winget install OpenJS.NodeJS.LTS` |
| Git for Windows | taste-skill이 작업 끝에 돌리는 점검 명령이 Git Bash 문법으로 쓰여 있다 | `winget install Git.Git` |
| Chrome 또는 Edge | 화면 확인에 쓴다. Edge는 Windows에 들어 있다 | `winget install Google.Chrome` |
| FFmpeg | HyperFrames가 영상 파일을 만들 때 쓴다. 영상을 만들지 않을 컴퓨터라면 없어도 된다 | `winget install Gyan.FFmpeg` |

아래 코드로 한 번에 확인한다. 아무것도 바꾸지 않는다.

```powershell
function Show-Tool($label, $cmd, $arg) {
  $c = try { Get-Command $cmd -ErrorAction Stop } catch { $null }
  if ($c) { $out = & $c.Source $arg; '{0,-20} 있음  {1}' -f $label, @($out)[0] }
  else    { '{0,-20} 없음' -f $label }
}
Show-Tool 'Node.js (22 이상)' 'node'   '--version'
Show-Tool 'Git for Windows'   'git'    '--version'
Show-Tool 'FFmpeg'            'ffmpeg' '-version'
$pf86 = ${env:ProgramFiles(x86)}
$bash = "$env:ProgramFiles\Git\bin\bash.exe", "$pf86\Git\bin\bash.exe", "$env:LOCALAPPDATA\Programs\Git\bin\bash.exe" |
  Where-Object { Test-Path $_ } | Select-Object -First 1
'{0,-20} {1}' -f 'Git Bash', $(if ($bash) { "있음  $bash" } else { '없음' })
$browser = "$env:ProgramFiles\Google\Chrome\Application\chrome.exe", "$pf86\Google\Chrome\Application\chrome.exe",
  "$pf86\Microsoft\Edge\Application\msedge.exe", "$env:ProgramFiles\Microsoft\Edge\Application\msedge.exe" |
  Where-Object { Test-Path $_ }
'{0,-20} {1}' -f 'Chrome 또는 Edge', $(if ($browser) { '있음  ' + ($browser -join ' , ') } else { '없음' })
```

프로그램을 새로 설치했다면 PowerShell 창과 IDE를 닫았다가 다시 연 뒤 다음 단계로 간다. 그래야 새 프로그램을 찾는다.

영상에 내레이션 음성, 배경음악, 받아쓰기 자막을 넣으려면 프로그램이 더 필요하다. 이 설치에서는 HeyGen 로그인을 쓰지 않으므로 그 기능들은 컴퓨터 안의 프로그램으로 돌아가기 때문이다. 설치가 끝난 뒤 Claude Code에게 `npx hyperframes@0.8.61 doctor`를 실행해 달라고 하면 빠진 것과 설치 방법을 알려 준다. 화면만 있는 영상에는 필요 없다.

## 2단계. 겹치는 것이 이미 있는지 확인

같은 항목이 다른 방식으로 이미 깔려 있으면 같은 스킬이 두 벌 생겨, Claude Code가 어느 쪽을 쓸지 흔들린다. 아래 코드는 확인만 한다.

```powershell
$cl = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $env:USERPROFILE '.claude' }
$names = 'design-taste-frontend taste-copywriting grilling grill-me claude-automation-recommender embedded-captions faceless-explainer figma general-video hyperframes hyperframes-animation hyperframes-audio hyperframes-cli hyperframes-core hyperframes-creative hyperframes-keyframes hyperframes-registry hyperframes-studio media-use motion-graphics music-to-video pr-to-video product-launch-video remotion-to-hyperframes slideshow talking-head-recut' -split ' '
'[1] 같은 이름으로 이미 있는 스킬 폴더'
$names | Where-Object { Test-Path (Join-Path $cl "skills\$_") }
'[2] 플러그인으로 깔려 있는 같은 항목'
$sf = Join-Path $cl 'settings.json'
if (Test-Path $sf) {
  $ep = (Get-Content $sf -Raw -Encoding UTF8 | ConvertFrom-Json).enabledPlugins
  if ($ep) { $ep.PSObject.Properties.Name | Where-Object { $_ -match 'superpowers|ponytail|frontend-design|hyperframes|taste|mattpocock|claude-code-setup|playwright' } }
}
'[3] 공통 규칙 파일이 이미 있는가'
Test-Path (Join-Path $cl 'CLAUDE.md')
```

결과에 따라 이렇게 한다.

- **[1]에 이름이 나오면** 예전에 깔아 둔 것이다. 3단계는 이미 있는 폴더를 건드리지 않고 건너뛴 뒤, 내용이 기준과 같은지만 알려 준다. 다르다고 나오면 그 폴더를 `.claude\skills` 밖으로 옮기고 3단계를 다시 실행한다.
- **[2]에 이름이 나오면** Claude Code 입력창에 `/plugins`를 쳐서 그 플러그인을 제거한다. 플러그인으로 깔린 스킬은 이름이 달라서(예: `hyperframes:hyperframes`) 이 설명서의 규칙과 맞지 않는다.
- **[3]이 True면** 4단계에서 기존 내용을 지우지 말고 뒤에 덧붙인다.

## 3단계. 스킬 받기

아래 코드는 GitHub 네 곳에서 정해 둔 커밋의 파일을 받아, 필요한 폴더 26개만 `.claude\skills\` 아래에 넣는다. 그다음 폴더마다 파일 수와 크기를 기준값과 비교한다. 받는 양은 약 240MB다.

표의 한 줄은 `저장소 | 커밋 | 저장소 안 위치 | 원래 폴더 이름 | 설치 이름 | 파일 수 | 바이트`다.

```powershell
$ErrorActionPreference = 'Stop'
$plan = @'
Leonxlnx/taste-skill|033b4aa63209158a6a8dd90c8a20bc2e782efbca|skills|taste-skill|design-taste-frontend|3531|117243499
Leonxlnx/taste-skill|033b4aa63209158a6a8dd90c8a20bc2e782efbca|skills|taste-copywriting|taste-copywriting|1|2332
mattpocock/skills|49dd158d1076134a641b33efb035946536778336|skills/productivity|grilling|grilling|2|2162
mattpocock/skills|49dd158d1076134a641b33efb035946536778336|skills/productivity|grill-me|grill-me|2|294
anthropics/claude-plugins-official|c9308d8f85c0dd11919e9c9620743e5246980241|plugins/claude-code-setup/skills|claude-automation-recommender|claude-automation-recommender|6|44383
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes|hyperframes|26|137376
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-core|hyperframes-core|11|94622
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-animation|hyperframes-animation|122|1228431
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-keyframes|hyperframes-keyframes|3|22813
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-audio|hyperframes-audio|7|100036
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-creative|hyperframes-creative|79|1206887
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-registry|hyperframes-registry|12|80289
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-studio|hyperframes-studio|1|3661
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|hyperframes-cli|hyperframes-cli|11|118455
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|media-use|media-use|88|1693994
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|figma|figma|2|23081
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|general-video|general-video|4|28238
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|motion-graphics|motion-graphics|23|115055
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|slideshow|slideshow|2|77909
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|embedded-captions|embedded-captions|142|3493343
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|talking-head-recut|talking-head-recut|28|521609
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|music-to-video|music-to-video|169|6226172
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|pr-to-video|pr-to-video|30|351452
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|product-launch-video|product-launch-video|30|314703
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|faceless-explainer|faceless-explainer|24|268375
heygen-com/hyperframes|8d2b6e7bdc1c2c26d1abf64ef075c00a1bb230a2|skills|remotion-to-hyperframes|remotion-to-hyperframes|77|177970
'@

$cl     = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $env:USERPROFILE '.claude' }
$skills = Join-Path $cl 'skills'
$work   = Join-Path $env:TEMP ('ccsk' + (Get-Date -Format 'MMddHHmmss'))
$tar    = Join-Path $env:SystemRoot 'System32\tar.exe'
$curl   = Join-Path $env:SystemRoot 'System32\curl.exe'
New-Item -ItemType Directory -Force $skills, $work | Out-Null

$rows = $plan -split "`r?`n" | Where-Object { $_.Trim() } | ForEach-Object {
  $p = $_.Trim() -split '\|'
  [pscustomobject]@{ Repo = $p[0]; Sha = $p[1]; Root = $p[2]; Folder = $p[3]; Name = $p[4]; Files = [int]$p[5]; Bytes = [long]$p[6] }
}

$n = 0
foreach ($g in ($rows | Group-Object Repo)) {
  $n++
  $sha   = $g.Group[0].Sha
  $root  = $g.Group[0].Root
  $top   = ($g.Name -split '/')[1] + '-' + $sha
  $arc   = Join-Path $work "$n.tar.gz"
  $stage = Join-Path $work "s$n"
  New-Item -ItemType Directory -Force $stage | Out-Null
  Write-Host "받는 중: $($g.Name)"
  & $curl -sSL --fail -o $arc "https://github.com/$($g.Name)/archive/$sha.tar.gz"
  if ($LASTEXITCODE -ne 0) { throw "내려받기 실패: $($g.Name). 인터넷 연결이나 회사망 차단을 확인한다." }
  $strip = 1 + ($root -split '/').Count
  & $tar -xzf $arc -C $stage "--strip-components=$strip" "$top/$root"
  if ($LASTEXITCODE -ne 0) { throw "압축 풀기 실패: $($g.Name)" }
  foreach ($r in $g.Group) {
    $src = Join-Path $stage $r.Folder
    $dst = Join-Path $skills $r.Name
    if (-not (Test-Path (Join-Path $src 'SKILL.md'))) { throw "받은 파일에 $($r.Folder) 폴더가 없다: $($g.Name)" }
    if (Test-Path $dst) { Write-Host "이미 있어 건너뜀: $($r.Name)" } else { Copy-Item $src $dst -Recurse }
  }
}

$bad = 0
foreach ($r in $rows) {
  $dst = Join-Path $skills $r.Name
  if (-not (Test-Path $dst)) { $bad++; '{0,-30} 없음' -f $r.Name; continue }
  $m  = Get-ChildItem $dst -Recurse -File -Force | Measure-Object Length -Sum
  $ok = ($m.Count -eq $r.Files) -and ([long]$m.Sum -eq $r.Bytes)
  if (-not $ok) { $bad++ }
  '{0,-30} {1,5}개 {2,10}바이트  {3}' -f $r.Name, $m.Count, $m.Sum, $(if ($ok) { '같음' } else { "다름 (기준 $($r.Files)개 $($r.Bytes)바이트)" })
}
Remove-Item $work -Recurse -Force
if ($bad) { Write-Host "기준과 다른 폴더가 $bad 개 있다. 그 폴더를 skills 밖으로 옮기고 이 코드를 다시 실행한다." }
else      { Write-Host "폴더 $($rows.Count)개가 모두 기준과 같다." }
```

마지막 줄에 `폴더 26개가 모두 기준과 같다.`가 나오면 끝이다. 이 코드는 여러 번 실행해도 된다. 이미 있는 폴더는 건드리지 않고 비교만 다시 한다.

폴더 이름은 바꾸지 않는다. taste-skill의 작업 끝 점검은 `design-taste-frontend`라는 폴더 이름으로 자기 파일을 찾고, HyperFrames 스킬들은 서로를 `../이름/` 경로로 읽는다.

## 4단계. 공통 규칙 파일 (CLAUDE.md)

`.claude\CLAUDE.md`에 아래 내용을 넣는다. Claude Code는 대화를 시작할 때마다 이 파일을 읽고, 일을 나눠 맡기는 하위 에이전트에게도 전달한다. 어떤 일에 어떤 스킬을 쓸지, 겹칠 때 어느 쪽이 맡는지가 여기에 적혀 있어서 이름을 부르지 않아도 맞는 스킬이 쓰인다.

직접 할 때는 `notepad "$env:USERPROFILE\.claude\CLAUDE.md"`로 열어 붙여 넣고, UTF-8로 저장한다. 파일이 이미 있으면 기존 내용 뒤에 붙인다.

````markdown
# 공통 규칙 (이 컴퓨터의 모든 프로젝트)

- 답은 한국어로 한다.
- 아래 스킬과 도구는 내가 이름을 부르지 않아도, 일이 해당되면 스스로 골라 쓴다. 해당되지 않는 일에는 쓰지 않는다.

## Claude 계정에 남기지 않기

- 아티팩트, Claude Docs 문서, 클라우드 세션, 예약 작업은 만들지 않는다. claude.ai 커넥터도 추가하지 않는다.
- 문서, 보고서, 발표 자료, 표는 이 컴퓨터의 파일로 만든다.

## 화면 (웹 UI)

- 웹사이트, 랜딩 페이지, 제품 페이지, 포트폴리오, 대시보드를 새로 만들거나, 다시 디자인하거나, 평가할 때는 `design-taste-frontend` 스킬을 쓴다. 화면 디자인 스킬은 이것 하나만 쓴다.
- 화면에 들어갈 문구를 쓰거나 고칠 때는 `taste-copywriting` 스킬을 쓴다. 문구가 한국어면 영어와 독일어에만 해당하는 규칙은 건너뛴다.
- 이미 있는 화면의 작은 수정(문구 한 줄, 색, 간격, 오류)은 스킬 없이 바로 고친다. 프로젝트에 정해진 디자인 규칙이 있으면 그것을 먼저 따른다.
- 이 스킬의 스크립트에 넘기는 설명은 공개해도 되는 내용만 영어로 쓴다. 회사 이름, 사람 이름, 내부 정보는 넣지 않는다.

## 화면 확인

- `design-taste-frontend`로 만든 화면은 그 스킬에 들어 있는 확인 절차로 본다.
- playwright 도구는 클릭, 입력, 페이지 이동 같은 동작을 확인할 때와, 위 스킬을 쓰지 않은 웹 화면을 확인할 때 쓴다. 같은 화면을 두 가지 방법으로 거듭 확인하지 않는다.
- playwright로는 이 컴퓨터의 주소(localhost, 127.0.0.1)만 연다. HTML 파일은 `file://` 주소로는 열리지 않으니 이 컴퓨터에서 서버로 띄워서 연다. 그 밖의 사이트는 내가 열라고 한 것만 열고, 아니면 먼저 묻는다. 로그인 정보는 입력하지 않는다.
- `.playwright-mcp`와 `.taste-skill` 폴더는 확인 작업이 남기는 폴더다. git을 쓰는 프로젝트에서는 커밋하지 않는다.

## 영상

- 영상 파일, 모션 그래픽, 자막 입히기를 요청받으면 `hyperframes` 스킬부터 연다. 나머지 HyperFrames 스킬은 그 스킬의 안내에 따라 이름으로 불러 쓴다.
- 웹 페이지 안의 애니메이션과 전환 효과는 영상이 아니라 화면 작업이다.
- HyperFrames 스킬 21개는 검토한 버전(0.8.61)으로 모두 설치되어 있다. 스킬 글이 시키더라도 `npx hyperframes skills …`, `npx skills add …`, `upgrade`는 실행하지 않고, 갱신할지 묻지도 않는다. 다른 버전이 덮어쓰면 컴퓨터마다 동작이 달라진다.
- 명령은 스킬과 같은 버전인 `npx hyperframes@0.8.61 …`로 실행한다.
- 로그인(`auth login`), 클라우드 렌더(`cloud`, `lambda`, `cloudrun`), 올리기(`publish`)는 쓰지 않는다. 스킬이 로그인을 권하는 단계에서는 묻지 말고 이 컴퓨터에서 처리하는 방식으로 계속한다.

## 발표 자료와 문서

- 발표 자료는 pptx 파일로, 문서는 md나 docx 파일로 만든다. 그 형식을 다루는 스킬(pptx, docx 등)이 있으면 그것을 쓴다.
- HyperFrames의 `slideshow`는 내가 영상이나 HTML 슬라이드쇼로 만들어 달라고 할 때만 쓴다.

## 시작 전에 묻기

- 새 기능, 큰 구조 변경, 지시가 모호해서 결과가 크게 달라질 일은 시작 전에 `grilling` 스킬로 묻는다.
- 작은 수정, 조회, 분명한 지시에는 쓰지 않는다. 내가 묻지 말고 진행하라고 하면 건너뛴다.
- `design-taste-frontend`나 `hyperframes`가 자기 절차로 묻는 일에는 `grilling`을 겹쳐 쓰지 않는다.

## Claude Code 설정 추천

- 무엇을 자동화하면 좋을지, Claude Code 설정을 어떻게 고칠지 물으면 `claude-automation-recommender` 스킬을 쓴다. 웹 검색은 하지 않고 스킬에 들어 있는 목록으로 추천한다.
- 추천까지만 한다. 플러그인, 스킬, MCP 서버, 훅을 새로 깔거나 지우는 일은 내가 승인한 뒤에만 한다.
- Superpowers, Ponytail, frontend-design, MarkItDown은 일부러 뺀 것이니 다시 권하지 않는다.

## 규칙 쌓기

- 같은 지적을 두 번 받으면 그 내용을 한 줄 규칙으로 적자고 제안한다. 모든 프로젝트에 해당하면 이 파일에, 한 프로젝트에만 해당하면 그 프로젝트의 CLAUDE.md에 적는다. 내가 승인하면 한 줄만 추가한다.
````

"Claude 계정에 남기지 않기" 부분은 계정에 흔적을 남기지 않는다는 원칙을 모든 프로젝트에 적용한다. 아티팩트나 Claude Docs를 쓰려는 컴퓨터라면 그 두 줄을 뺀다.

## 5단계. 설정 파일 (settings.json)

`.claude\settings.json`에 세 가지를 더한다. 이미 있는 다른 설정은 그대로 둔다.

| 더하는 것 | 내용 | 이유 |
|---|---|---|
| `env` | `HYPERFRAMES_SKIP_SKILLS=1` | HyperFrames가 새 영상 프로젝트를 만들 때마다 자기 스킬을 최신본으로 덮어쓰는 동작을 끈다 |
| | `HYPERFRAMES_NO_UPDATE_CHECK=1` | 새 버전이 있다는 안내를 끈다. 이 안내를 보고 Claude가 버전을 올리려 들지 않게 한다 |
| | `HYPERFRAMES_NO_TELEMETRY=1` | 사용 기록과 평가를 밖으로 보내지 않는다 |
| `skillOverrides` | HyperFrames 스킬 20개를 `name-only`로 | 21개 중 입구인 `hyperframes` 하나만 설명을 보이고, 나머지는 이름만 보인다. 영상과 상관없는 일에 끼어드는 것을 막고, 스킬 목록이 차지하는 자리도 줄인다. 입구 스킬이 나머지를 이름으로 불러 쓰므로 기능은 그대로다 |
| `permissions.deny` | 스킬 갱신, 최신판(`@latest`) 실행, 로그인, 클라우드 렌더, 올리기 명령 차단 | 4단계의 규칙을 어기고 실행하려 해도 막힌다 |

아래 코드는 기존 파일을 `settings.json.bak-날짜시각`으로 복사해 둔 뒤 위 항목만 더한다. 파일이 올바른 JSON이 아니면 아무것도 바꾸지 않고 멈춘다.

```powershell
$cl = if ($env:CLAUDE_CONFIG_DIR) { $env:CLAUDE_CONFIG_DIR } else { Join-Path $env:USERPROFILE '.claude' }
$settings = Join-Path $cl 'settings.json'
$js = @'
const fs = require('fs'), path = require('path');
const file = process.argv[2];
let s = {};
if (fs.existsSync(file)) {
  let raw = fs.readFileSync(file, 'utf8');
  if (raw.charCodeAt(0) === 0xFEFF) raw = raw.slice(1);
  if (raw.trim()) {
    try { s = JSON.parse(raw); } catch (e) { console.error('ERROR: settings.json is not valid JSON. Nothing changed. ' + e.message); process.exit(1); }
  }
  if (typeof s !== 'object' || s === null || Array.isArray(s)) { console.error('ERROR: settings.json is not a JSON object. Nothing changed.'); process.exit(1); }
  const d = new Date(), p = n => String(n).padStart(2, '0');
  fs.copyFileSync(file, file + '.bak-' + d.getFullYear() + p(d.getMonth() + 1) + p(d.getDate()) + '-' + p(d.getHours()) + p(d.getMinutes()) + p(d.getSeconds()));
}
s.env = Object.assign({}, s.env, {
  HYPERFRAMES_SKIP_SKILLS: '1', HYPERFRAMES_NO_UPDATE_CHECK: '1', HYPERFRAMES_NO_TELEMETRY: '1'
});
s.skillOverrides = Object.assign({}, s.skillOverrides);
for (const n of ['hyperframes-core', 'hyperframes-animation', 'hyperframes-keyframes', 'hyperframes-audio',
  'hyperframes-creative', 'hyperframes-registry', 'hyperframes-studio', 'hyperframes-cli', 'media-use', 'figma',
  'general-video', 'motion-graphics', 'slideshow', 'embedded-captions', 'talking-head-recut', 'music-to-video',
  'pr-to-video', 'product-launch-video', 'faceless-explainer', 'remotion-to-hyperframes']) s.skillOverrides[n] = 'name-only';
const patterns = ['npx*hyperframes* skills*', 'npx*skills add*hyperframes*', 'npx*hyperframes@latest*',
  'npx*hyperframes* auth login*', 'npx*hyperframes* cloud render*', 'npx*hyperframes publish*',
  'npx*hyperframes@0.8.61 publish*'];
const deny = [];
for (const tool of ['Bash', 'PowerShell']) for (const p of patterns) deny.push(tool + '(' + p + ')');
s.permissions = Object.assign({}, s.permissions);
s.permissions.deny = Array.from(new Set([].concat(s.permissions.deny || [], deny)));
fs.mkdirSync(path.dirname(file), { recursive: true });
fs.writeFileSync(file, JSON.stringify(s, null, 2) + '\n', 'utf8');
console.log('OK: settings.json updated');
'@
$tmp = Join-Path $env:TEMP 'cc-merge-settings.js'
[IO.File]::WriteAllText($tmp, $js, (New-Object Text.UTF8Encoding $false))
node $tmp $settings
Remove-Item $tmp
```

`OK: settings.json updated`가 나오면 된 것이다.

이어서 HyperFrames 자체의 설정 파일에도 사용 기록 전송을 꺼 둔다. 위의 `env` 설정은 Claude Code가 실행하는 명령에만 적용되므로, 그 밖의 경우까지 막아 두는 것이다. 이 명령은 그 컴퓨터의 `C:\Users\<사용자 이름>\.hyperframes\config.json`만 바꾼다.

```powershell
$env:HYPERFRAMES_SKIP_SKILLS = '1'; $env:HYPERFRAMES_NO_UPDATE_CHECK = '1'; $env:HYPERFRAMES_NO_TELEMETRY = '1'
npx.cmd -y hyperframes@0.8.61 telemetry disable
```

`Telemetry disabled`가 나오면 된 것이다. PowerShell에서 직접 실행할 때는 `npx`가 아니라 `npx.cmd`라고 쓴다. `npx`만 쓰면 스크립트 실행이 막힌 컴퓨터에서 오류가 난다.

## 6단계. Playwright MCP 등록

브라우저를 다루는 도구다. 사용자 범위로 등록하면 모든 프로젝트에서 쓸 수 있다. `--isolated`는 브라우저 기록과 로그인 상태를 디스크에 남기지 않게 한다.

```powershell
$claude = (Get-Command claude -ErrorAction SilentlyContinue).Source
if (-not $claude) {
  $claude = Get-ChildItem (Join-Path $env:USERPROFILE '.*\extensions\anthropic.claude-code-*\resources\native-binary\claude.exe') -ErrorAction SilentlyContinue |
    Sort-Object { [version]($_.FullName -replace '.*anthropic\.claude-code-(\d+\.\d+\.\d+).*', '$1') } |
    Select-Object -Last 1 -ExpandProperty FullName
}
if (-not $claude) { throw 'claude 실행 파일을 찾지 못했다. 아래의 /mcp 화면으로 등록한다.' }
& $claude mcp add --scope user playwright -- npx -y '@playwright/mcp@0.0.88' --isolated
& $claude mcp get playwright
& $claude plugin validate (Join-Path $env:USERPROFILE '.claude\skills')
```

- `mcp get`의 결과에 `Status: √ Connected`가 보이면 등록된 것이다. `mcp add`가 이미 있다고 하면 전에 등록한 것이니 그대로 둔다.
- 마지막 줄은 3단계에서 넣은 스킬 파일의 형식을 검사한다. `Validation passed`가 나오면 된 것이다.
- Chrome이 없고 Edge만 있는 컴퓨터는 명령 끝에 `--browser msedge`를 붙인다.
- `--web` 옵션은 쓰지 않는다. 그 옵션은 서버를 Claude 계정에 커넥터로 올린다.
- 실행 파일을 찾지 못하면 Claude Code 입력창에서 `/mcp` → **Add server** → 이름 `playwright` → stdio 선택 → 명령 `npx -y @playwright/mcp@0.0.88 --isolated` → 범위 User 순서로 등록한다.

## 7단계. 확인

Claude Code 패널에서 **새 대화**를 연다. 명령 팔레트(`Ctrl+Shift+P`)에서 **Claude Code: Open in New Tab**을 실행하면 열린다. 설치 전부터 열려 있던 대화창에 메시지를 이어 보내는 것은 새 대화가 아니다. 새 대화에서도 아래 확인이 통과하지 않으면 IDE 창을 닫았다가 다시 연다.

항목마다 읽히는 때가 다르다.

| 항목 | 읽히는 때 | 설치 전부터 열려 있던 대화에서는 |
|---|---|---|
| 스킬 | 폴더가 바뀌면 바로 | 바로 보인다 |
| 설정(차단 규칙, HyperFrames 환경 변수, 이름만 보이기) | 파일이 바뀌면 바로 | 바로 적용된다 |
| 공통 규칙(CLAUDE.md) | 대화를 시작할 때 | 들어오지 않는다. 대화가 길어져 자동으로 요약되면 그때 다시 읽는다 |
| Playwright MCP | 대화를 시작할 때 | 연결되지 않는다 |

1. 입력창에 `/mcp`를 쳐서 `playwright`가 연결됨으로 보이는지 본다.
2. Claude Code에게 이렇게 묻는다.
   > 지금 쓸 수 있는 스킬 중에 design-taste-frontend, taste-copywriting, hyperframes, grilling, claude-automation-recommender가 있는지, 그리고 공통 규칙(CLAUDE.md)에서 화면 작업에 쓰라고 한 스킬이 무엇인지 알려줘.

   다섯 개가 모두 있고 `design-taste-frontend`라고 답하면 스킬과 규칙이 모두 읽힌 것이다.
3. 실제로 골라 쓰는지는 아래처럼 스킬 이름 없이 일을 시켜 보면 안다.

| 이렇게 시키면 | 이것을 쓴다 |
|---|---|
| 동네 빵집 소개 페이지 하나 만들어줘 | `design-taste-frontend` |
| 방금 만든 페이지에서 메뉴 버튼이 눌리는지 확인해줘 | playwright |
| 10초짜리 제품 소개 영상 만들어줘 | `hyperframes` |
| 예약 기능을 새로 넣고 싶어 | `grilling` (질문부터 한다) |
| 이 프로젝트에 맞는 Claude Code 자동화 추천해줘 | `claude-automation-recommender` |

## 알아 둘 것

- 이 도구들은 작업한 프로젝트 폴더에 작업용 폴더를 남긴다. Playwright MCP는 `.playwright-mcp`(화면 구조 기록과 스크린샷), taste-skill은 `.taste-skill`(확인 결과)이다. 지워도 된다.
- Playwright MCP는 브라우저 창을 화면에 띄운다. 창 없이 돌리려면 등록 명령 끝에 `--headless`를 붙인다. 이미 등록했다면 `& $claude mcp remove playwright --scope user`로 지운 뒤 다시 등록한다.
- Playwright MCP는 `file://` 주소를 열지 않는다. HTML 파일은 그 컴퓨터에서 서버로 띄워 `localhost` 주소로 연다. 공통 규칙에 적혀 있어서 Claude Code가 그렇게 한다.
- HyperFrames는 `C:\Users\<사용자 이름>\.hyperframes` 폴더에 자기 설정을 둔다.
- HyperFrames의 `doctor`는 새 버전이 있다고 알려 준다. 그 안내대로 올리지 않는다. 올릴 때는 아래 "버전을 올릴 때"를 따른다.

## 하지 말 것

아래는 모두 같은 스킬이 두 벌이 되거나, 고정한 버전이 바뀌거나, 계정에 흔적이 남는 원인이다.

- `/plugins`에서 hyperframes, taste-skill, mattpocock-skills, claude-code-setup, playwright, frontend-design, superpowers, ponytail을 설치하지 않는다.
- `npx hyperframes skills …`나 `npx skills add …`를 실행하지 않는다. 고정한 버전을 최신본으로 덮어쓰고, 다른 AI 도구의 폴더에도 스킬을 복사한다.
- 터미널에서 직접 `npx hyperframes init`을 실행하지 않는다. 5단계의 설정은 Claude Code가 실행하는 명령에만 적용되므로, 직접 실행하면 스킬이 덮어써진다. 영상 작업은 Claude Code에게 시킨다.
- `.claude\skills` 안의 폴더 이름을 바꾸거나, 같은 스킬을 프로젝트 폴더의 `.claude\skills`에 또 넣지 않는다.
- Claude 앱(claude.ai)의 설정 화면에 이 스킬들을 올리지 않는다. 계정에 남고, 같은 이름의 스킬이 내려와 겹친다.
- 한 컴퓨터에서만 버전을 올리지 않는다.

## 문제가 생기면

| 증상 | 볼 곳 |
|---|---|
| 3단계에서 내려받기 실패 | 인터넷 연결, 회사망의 GitHub 차단 여부 |
| 스킬이 보이지 않는다 | 새 대화를 시작했는지, 폴더가 `.claude\skills\이름\SKILL.md` 모양인지 |
| 화면 작업이 끝날 때마다 오류 문구가 뜬다 | Git for Windows가 있는지, 폴더 이름이 `design-taste-frontend`인지 |
| playwright가 연결되지 않는다 | Node.js 버전, Chrome이나 Edge가 있는지 |
| 영상이 만들어지지 않는다 | FFmpeg가 있는지. Claude Code에게 `npx hyperframes@0.8.61 doctor`를 실행해 달라고 하면 빠진 것을 알려 준다 |

## 버전을 올릴 때

스킬과 프로그램 버전은 한 벌로 고정되어 있다. 올릴 때는 이 설명서를 먼저 고치고, 모든 컴퓨터에서 같은 설명서로 다시 설치한다.

1. 한 컴퓨터에서 Claude Code에게 새 버전을 검토하게 하고, 3단계 표의 커밋·파일 수·바이트, 4단계와 5단계에 적힌 `0.8.61`, 6단계의 `0.0.88`을 함께 바꾼다.
2. 각 컴퓨터에서 바뀐 스킬 폴더를 `.claude\skills` 밖으로 옮기고 3단계부터 다시 한다.

## 지울 때

- 3단계 표의 설치 이름과 같은 폴더 26개를 `.claude\skills`에서 지운다.
- `.claude\CLAUDE.md`에서 4단계의 내용을 지운다.
- `.claude\settings.json`에서 5단계에 더한 항목을 지우거나, 백업 파일로 되돌린다.
- 6단계의 코드에서 `mcp add …` 줄을 `& $claude mcp remove playwright --scope user`로 바꿔 실행한다.

## 선택 사항: 계정에 남기지 않기를 설정으로도 막기

4단계의 규칙은 Claude가 따르는 지시다. 아예 도구를 없애려면 `settings.json`에 아래를 더한다. 아티팩트 기능이 꺼지고, 아티팩트와 Claude Docs 도구가 Claude에게 보이지 않게 된다. 원할 때만 한다.

```json
{
  "enableArtifact": false,
  "permissions": {
    "deny": ["mcp__claude-artifacts__*", "mcp__claude_ai_Claude_Docs__*"]
  }
}
```

`permissions.deny`는 5단계에서 만든 목록에 두 줄을 더하는 것이다. 목록을 통째로 바꾸지 않는다.

## 이렇게 정한 이유

- **플러그인이 아니라 스킬 폴더로 넣는다.** 플러그인은 받는 시점에 따라 버전이 달라질 수 있고, 플러그인에 든 스킬은 설정으로 하나씩 조절할 수 없다. 폴더로 넣으면 모든 컴퓨터가 같은 커밋을 쓰고, HyperFrames처럼 스킬이 많은 것을 입구 하나만 보이게 줄일 수 있다.
- **HyperFrames는 스킬과 실행 프로그램을 같은 버전(0.8.61)으로 묶는다.** 이 도구는 쓸 때마다 스킬을 최신본으로 바꾸도록 만들어져 있다. 그대로 두면 컴퓨터마다, 날마다 버전이 달라진다.
- **mattpocock/skills는 두 폴더만 받는다.** 전체를 넣으면 코드 리뷰, 조사처럼 이미 있는 기능과 겹치는 스킬이 함께 들어온다. `grill-me`는 사람이 `/grill-me`로 부르는 입구이고, 실제 내용은 `grilling`에 있어서 둘을 같이 넣는다. Claude가 스스로 쓰는 쪽은 `grilling`이다.
- **화면 스킬은 하나만 둔다.** 디자인 스킬이 둘이면 같은 요청에 서로 다른 방향이 섞인다.
- **/effort는 사람이 고르는 값이다.** Claude가 대화 중에 스스로 바꿀 수 없다. 입력창에 `/effort`를 쳐서 고르면 그 컴퓨터에 모델별 기본값으로 저장된다. `max`만은 그 대화에서만 적용된다.

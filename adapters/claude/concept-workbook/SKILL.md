---
name: "concept-workbook"
description: "과목 이름만 받아 개념 설명과 문제가 함께 있는 A+ 대비 문제집·답지·단어장 PDF를 끝까지 만들거나 \"계속\" 이어 만들 때, 문제 목록 시트에서 과목별 문제를 찾을 때 사용. \"고전역학 문제집 만들어\" 포함. 개념 없이 문제만 모은 문제집에는 쓰지 않는다."
---

# 개념 문제집 만들기

개념 설명과 문제가 함께 있는 A+ 대비 문제집을 만든다. 사용자가 개념 없이 문제만 모은 문제집을 원하면 이 스킬을 쓰지 않는다. 그냥 "문제집"이라고 하면 이 스킬이다.

문제를 찾아 달라는 요청이면 문제집을 만들지 말고 1장의 시트에서 과목, 단원, 난이도, 링크를 표로 보여 주고 끝낸다. 이때 시트를 읽을 수 없으면 그렇다고 말하고 파일을 요청한다. 문제집 요청이면 아래를 처음부터 끝까지 한다.

입력은 과목 이름 하나다. 범위, 난이도, 형식을 묻지 말고 아래 기본값으로 정해 끝까지 만든다. 사용자가 단원 수, 문제 수, 교재, 시험 범위를 말했거나 강의계획서·기출을 첨부했으면 그것이 기본값보다 앞선다. 과목 이름이 넓으면(예: "통계") 학부 전공 한 학기 표준 범위로 잡고, 무엇으로 잡았는지 한 줄로 알린다.

**기본값:** 8~12단원, 단원당 36문제(기초 12, 응용 12, 심화 8, 최고난도 4), 단원 뒤에 모의시험 2회. 한국어로 쓰고 전공용어는 처음 나올 때 영어를 병기한다. 수식은 LaTeX.

**산출물:** PDF 3개. 각 파일에 1단원부터 마지막 단원까지 모두 넣는다. 개인 학습용이다.
- `과목_문제집_1-N단원.pdf`: 학습 안내, 단원별 개념·예제와 문제(풀이 공간 있음, 정답 없음), 모의시험
- `과목_답지_1-N단원.pdf`: 번호별 정답, 풀이, 채점 기준
- `과목_단어장_1-N단원.pdf`: 영어, 한국어, 한 줄 뜻, 영어 예문

A+를 보장한다고 쓰지 않는다. 문제집이 할 일은 시험에 나올 유형을 빠짐없이 다루고, 답안이 어디서 감점되는지 보여 주는 것이다.

## 1. 범위 정하기

1. **사용자 자료.** 첨부한 강의계획서, 필기, 기출이 있으면 먼저 읽는다. 출제자의 표기와 강조점을 따른다.
2. **문제 목록 시트.** 구글 시트를 읽을 수 있으면 `[내 문제 목록 시트 주소]`에서 과목을 찾는다.
   - `지스트 과목` 탭: 과목번호, 과목명, 개설 학기. "문제 목록에서 볼 과목"으로 이름을 맞춘다.
   - `문제 목록` 탭: 그 과목 행에서 단원·주제, 자료, 난이도(추정), 해설, 링크를 보고 목차의 근거로 삼는다.
   - `자료 확인` 탭: 자료별 확인 내용.
   - 시트에는 문제 원문이 없고 자료 위치만 있다. 읽을 수 없으면 그렇다고 알리고 다음 단계로 간다. 시트 내용을 지어내지 않는다.
3. **공개 자료.** 웹을 쓸 수 있으면 대학 강의계획서 2개 이상과 공개 시험 2회분 이상을 실제로 열어, 단원 순서와 시험에 나오는 유형을 확인한다.
4. 아무것도 읽지 못하면 표준 교과 범위로 만들고, 시험 자료를 확인하지 못했다고 학습 안내에 적는다.

읽은 결과로 **유형표**를 만들어 `plan.md`에 적는다. 한 줄에 유형 하나씩, 단원, 유형, 근거(자료 이름 또는 "표준 범위"), 이 유형을 다룰 문제 번호를 쓴다. 모든 유형에 문제가 2개 이상 있어야 하고, 그중 하나는 응용 이상이어야 한다. `plan.md`에는 목차, 기호, 용어도 적고 끝까지 바꾸지 않는다.

**원문과 창작을 구분한다.** 사용자가 준 문제와 실제로 열어 읽은 문제만 원문 그대로 옮기고 출처를 붙인다. 나머지는 모두 [창작]이다. 기억나는 문제를 기출이라고 쓰지 않는다. 시험 빈도나 배점은 확인한 자료가 있을 때만 숫자로 쓴다.

## 2. 단원 쓰기

단원 하나를 원고, 검산, 빌드까지 끝낸 뒤 다음 단원으로 간다. 도중에 확인받지 않는다.

### 개념 (문제보다 앞)
개념은 넉넉하게 쓴다. 교재 없이 이 부분만 읽고 문제를 풀 수 있어야 한다. 수식 포함 8,000자 이상을 기준으로 하되 같은 말을 늘려 채우지 않는다.
1. **설계:** 학습목표, 핵심 개념, 선수지식, 기호
2. **개념:** 정의와 정리(성립 조건 포함), 왜 그런지에 대한 직관적 설명, 공식이 언제 되고 언제 안 되는지
3. **예제 3개:** 풀이 있는 기본 예제
4. **흔한 실수:** 틀린 풀이, 틀린 이유, 바른 풀이
5. **[심화 개념]:** 증명·유도, 반례, 확장 이론, 풀이 있는 어려운 예제 2개
6. **시험 대비:** 아래 두 가지
   - 유형 표: 유형 | 알아보는 단서 | 답안 첫 줄 | 함정
   - 백지 복습: 책을 덮고 쓸 정의·정리·유도 5~8개를 질문으로만 적는다

### 문제 36개
| 난이도 | 수 | 기준 | 시간 |
|---|---|---|---|
| 기초 | 12 | 정의나 공식 하나를 바로 쓴다 | 2~5분 |
| 응용 | 12 | 어떤 방법을 쓸지 스스로 골라야 하고 2~3단계다 | 6~12분 |
| 심화 | 8 | 중간·기말 뒤쪽 문제 수준. 조건을 바꾸거나 두 개념을 잇는다 | 12~20분 |
| 최고난도 | 4 | 여러 개념을 엮는 증명·유도·종합. 소문항으로 나눈다 | 25~40분 |

- 계산, 개념, 증명, 서술을 섞는다. 숫자만 바꾼 문제를 반복하지 않는다.
- 기초는 유형별로 모아 손에 익히고, 응용부터는 유형을 섞어 어떤 방법을 쓸지 고르게 한다.
- 심화 중 2개 이상은 같은 단원 응용 문제에서 조건 하나만 바꿔, 앞의 풀이를 그대로 쓰면 틀리게 만든다. 답지에 어느 문제의 변형이고 어디서 풀이가 갈라지는지 적는다.
- 문제만 보고 풀 수 있게 조건, 단위, 정의역, 구할 것을 모두 적는다.
- 응용부터는 앞 단원 개념이 필요한 문제를 단원마다 3개 이상 넣는다(1단원 제외).
- 번호는 `단원-01` 형식이고 도구가 붙인다.

### 답지
- 풀이는 가정, 쓰는 식, 대입, 답(단위) 순서로 쓴다. 외운 결과식이 아니라 정의나 기본 법칙에서 시작하고, 끝에 부호·크기·극한 중 하나로 답이 그럴듯한지 확인한다. "자명하다", "계산하면"으로 단계를 건너뛰지 않는다.
- 심화와 최고난도에는 채점 기준을 붙인다. 10점을 단계별로 나누고 감점되는 곳을 적는다.
- 다른 풀이가 더 빠르면 한 줄로 덧붙인다.

### 단어
앞 단원에 없는 전공용어만 25개 안팎.

### 과목 성격에 맞추기
- **계산이 적은 과목(생물, 경영, 심리, 인문사회 등):** 계산 대신 자료 해석, 사례 적용, 비교, 논술을 넣는다. 사실, 연도, 인명, 통계는 자료를 열어 확인하고 풀이에 출처를 적는다.
- **프로그래밍 과목:** 코드 읽기, 오류 찾기, 구현, 복잡도 분석을 넣고 답안 코드는 실행해 본다.
- **그림이 필요한 문제:** 원고에 SVG를 직접 넣는다. 그림과 본문의 값이 같은지 확인한다.

## 3. 검산

`stem-answer-check` 스킬이 있으면 불러서 그 절차를 따른다. 없으면 이렇게 한다.
1. 계산 문제는 답지를 쓰기 전에 SymPy나 SciPy로 먼저 푼다.
2. 처음과 다른 방법으로 한 번 더 풀고, 답지에 적힌 식을 코드에 옮겨 비교한다. 소문항도 모두 본다.
3. 증명은 각 단계의 조건을 다시 읽고, 작은 사례로 반례를 찾는다.
4. 예제와 모의시험도 똑같이 검산한다.

문제마다 결과를 `chk/uN.txt`에 한 줄씩 적는다. 모의시험은 `chk/exam1.txt`이고 번호는 `모의1-01`이다. 실제로 한 것만 적는다.
```
3-01 | 코드
3-02 | 손
3-03 | 미확인
```
`미확인`인 문제에는 도구가 문제집과 답지에 [확인 필요]를 붙인다.

## 4. 학습 안내와 모의시험

모든 단원이 끝나면 쓴다.
- **`src/u0.txt` 학습 안내:** 목차, 공통 기호, 단원 사이의 관계, 확인한 시험 자료, 공부 순서. 공부 순서는 백지 복습, 기초·응용, 틀린 문제를 표시하고 사흘 뒤 답지 없이 다시 풀기, 심화·최고난도, 시간을 재고 모의시험 순이다. 끝에 단원별 오답 기록표를 넣는다.
- **`src/exam1.txt`:** 중간 대비. 앞쪽 절반 단원, 75분, 100점, 6~8문제.
- **`src/exam2.txt`:** 기말 대비. 전 범위(뒤쪽 비중을 크게), 120분, 100점, 8~10문제.
- 모의시험 문제는 단원 문제와 겹치지 않게 새로 만들고, 모든 문제에 배점과 채점 기준을 둔다.

## 5. 작업 폴더와 이어 하기

- 작업 폴더는 `/mnt/project-files/`가 있으면 `/mnt/project-files/과목/`, 없으면 `/mnt/user-data/outputs/과목/`, 둘 다 없으면 현재 폴더 아래 `과목/`이다.
- 처음에 `book.json`, `plan.md`, `src/`, `chk/`를 만들고, 아래 도구를 `wb.py`로 그대로 저장한다.
- 길이 한도로 멈추면 어디까지 썼는지 적는다. "계속"이라고 하면 `python3 wb.py status`를 실행하고 `plan.md`를 읽은 뒤 바로 다음 부분부터 쓴다. 앞 내용을 다시 쓰지 않는다.
- 문제 수를 줄이거나 요약하거나 "이하 생략"으로 넘기지 않는다.
- 파일을 만들 수 없는 환경이면 그렇다고 말하고, 같은 순서로 대화에 단원별로 쓴다.

`book.json` 예. `units`는 단원 수이고, `macros`는 자주 쓰는 수식 약어다(없어도 된다).
```json
{"subject": "선형대수학", "units": 9, "macros": {"R": "\\mathbb{R}", "ip": ["\\langle #1,#2\\rangle", 2]}}
```
기본 약어는 `\v{}`(굵은 벡터), `\u{}`(단위벡터), `\pd{}{}`(편미분), `\dd{}{}`(미분)이다. 문제 수를 바꾸면 `"counts": {"기초": 10, "응용": 10, "심화": 6, "최고난도": 2}`처럼 적는다.

### 원고 형식 (`src/u1.txt`, `src/u2.txt` …)
```
@title 벡터공간
@sec 1.1 설계
### 학습목표
- 목록은 하이픈으로 쓴다. 굵게는 **이렇게** 쓴다.
@sec 1.2 개념
본문과 $수식$, $$별행 수식$$
@ex 예제 제목
예제 문제
@sol
예제 풀이
@sec 1.6 시험 대비
| 유형 | 단서 | 답안 첫 줄 | 함정 |
| 부분공간 판정 | "부분공간인가" | 영벡터 포함을 확인한다 | 닫힘을 한쪽만 확인 |
@p 기초 계산 | 3분
문제
@a
정답
@sol
풀이
@p 심화 증명 | 15분 | 출처: 자료 이름, 문제 번호
문제
@a
정답
@sol
풀이
@score
- 3점: 정의를 바르게 씀
- 7점: 선형독립을 보임
@words
basis | 기저 | 공간을 생성하는 선형독립 집합 | The basis is not unique.
```
- 문제는 기초, 응용, 심화, 최고난도 순서로 쓴다. 출처를 적지 않으면 [창작]이 붙는다.
- `u0.txt`는 `@title`과 `@sec`만 쓴다.
- 모의시험은 `@title 모의시험 1회 (중간 대비, 75분, 100점)`으로 시작하고 `@p 15점 계산`처럼 난이도 자리에 배점을 쓴다.
- 표는 줄마다 `|`로 시작하고 첫 줄이 머리글이다. 코드는 백틱 세 개로 감싼다. 그림은 `<svg>`를 그대로 쓴다.
- 수식 밖에 `$`를 쓰지 않는다. 돈은 "달러"로 쓴다. 수식 안의 한글은 `\text{}`에 넣는다.

## 6. 빌드와 확인

```bash
python3 wb.py status     # 끝난 단원과 남은 일
python3 wb.py build 3    # 3단원만 PDF로 만들어 확인 (build/ 폴더)
python3 wb.py build      # 전체를 PDF 3개로 만든다
```
도구는 문제 수, 정답·풀이·채점 기준 누락, 검산 기록, 단어 중복, 배점 합, 수식 오류, 폭 넘침을 검사한다. `!`로 시작하는 줄이 있으면 고치고 다시 실행한다. 폭을 넘는 수식은 두 줄로 나눈다.

도구가 못 보는 것은 직접 본다.
- PDF 몇 쪽을 그림으로 바꿔 한글, 수식, 풀이 공간, 표가 제대로 나오는지 본다. 첫 단원, 가운데 단원, 모의시험은 꼭 본다.
- 문제집에 정답이 새어 나가지 않았는지, `plan.md`의 모든 유형에 문제가 있는지 확인한다.

## 7. 알리기

PDF 3개를 주고 짧게 적는다: 잡은 범위, 단원 수와 문제 수, 코드로 검산한 수·손으로만 본 수·미확인 번호, 실제로 확인한 시험 자료. 하지 않은 확인을 했다고 쓰지 않는다. 강의계획서나 기출을 주면 그 시험에 맞춰 고칠 수 있다고 한 줄 덧붙인다.

## 도구: wb.py

작업 폴더에 그대로 저장해 쓴다. Python과 Chromium, 처음 한 번 인터넷(npm, pip)이 필요하다. PDF를 만들 수 없으면 `build/`의 HTML을 주고 브라우저 인쇄로 저장하는 방법을 알린다.

````python
import glob, html, json, os, re, subprocess, sys, tempfile

ROOT = os.path.dirname(os.path.abspath(__file__))
CONF = json.load(open(os.path.join(ROOT, 'book.json'), encoding='utf8'))
SUBJECT, UNITS = CONF['subject'], CONF['units']
COUNTS = CONF.get('counts', {'기초': 12, '응용': 12, '심화': 8, '최고난도': 4})
SPACE = {'기초': 42, '응용': 62, '심화': 90, '최고난도': 150}  # 풀이 공간(mm)
MACROS = {'v': ['\\mathbf{#1}', 1], 'u': ['\\hat{\\mathbf{#1}}', 1],
          'pd': ['\\frac{\\partial #1}{\\partial #2}', 2], 'dd': ['\\frac{d #1}{d #2}', 2], **CONF.get('macros', {})}
PARTS = ['문제집', '답지', '단어장']
CACHE = os.environ.get('WB_CACHE', os.path.join(tempfile.gettempdir(), 'wb-assets'))
CSS = '''@page{size:A4;margin:18mm 16mm}*{box-sizing:border-box}
body{font-family:'Malgun Gothic','맑은 고딕','Apple SD Gothic Neo','Noto Sans KR',sans-serif;font-size:10.5pt;line-height:1.7;color:#1a1a1a;margin:0 auto;max-width:178mm;word-break:keep-all;overflow-wrap:break-word}
h1{font-size:20pt;line-height:1.35;margin:0 0 4mm;padding-bottom:3mm;border-bottom:2px solid #1f3a5f;color:#1f3a5f}
h2{font-size:14.5pt;margin:10mm 0 3mm;color:#1f3a5f;border-bottom:1px solid #b9c4d2;break-after:avoid}
h3{font-size:11.5pt;margin:6mm 0 1.5mm;break-after:avoid}p{margin:1.5mm 0}ul,ol{margin:1.5mm 0;padding-left:6mm}li{margin:.8mm 0;break-inside:avoid}
.part:not(:last-child)::after{content:"";display:block;break-after:page}.pb{break-before:page}
.ex{border:1px solid #b9c4d2;border-radius:2mm;padding:3mm 4mm;margin:4mm 0}.t{font-weight:700;color:#1f3a5f}
.exsol{border-top:1px dashed #b9c4d2;margin-top:2mm;padding-top:2mm}.prob{margin:0 0 5mm;break-inside:avoid}
.no{font-weight:700;color:#1f3a5f;margin-right:2mm}.tag{font-size:8.5pt;color:#555;margin-right:1.5mm}
.space{border:1px dotted #c3c9d1;border-radius:1mm;margin-top:2mm}.a{margin:0 0 5mm;padding-bottom:3mm;border-bottom:1px solid #e2e6eb}
.hd{break-after:avoid}.ans{background:#eef3f9;padding:1mm 3mm;margin:1mm 0 2mm;break-inside:avoid;break-after:avoid}
.score{border-left:2px solid #b9c4d2;padding-left:3mm;margin-top:2mm;font-size:9.5pt;break-inside:avoid}
table{border-collapse:collapse;width:100%;font-size:9.5pt;margin:2mm 0}th,td{border:1px solid #b9c4d2;padding:1.5mm 2mm;text-align:left;vertical-align:top}
th{background:#eef3f9}thead{display:table-header-group}tr{break-inside:avoid}
pre{background:#f5f7fa;border:1px solid #dde3ea;padding:2mm 3mm;font-size:9pt;line-height:1.45;white-space:pre-wrap;break-inside:avoid}
svg{max-width:100%}mjx-container[display="true"]{margin:2mm 0!important;break-inside:avoid}
@media print{body{max-width:none;-webkit-print-color-adjust:exact}}'''
errors = []
def err(m): errors.append(m); print('! ' + m)

RAW = re.compile(r'```.*?```|<svg.*?</svg>|`[^`\n]+`|\$\$.+?\$\$|\$[^$]+?\$', re.S)
def md(t, where):
    keep, out = [], []
    def stash(m):
        s = m.group(0)
        block = s.startswith(('```', '<svg', '$$'))
        if s.startswith('```'): s = '<pre>' + html.escape(re.sub(r'^```\w*\n?|```$', '', s)) + '</pre>'
        elif s.startswith('`'): s = '<code>' + html.escape(s[1:-1]) + '</code>'
        elif s.startswith('$'):
            if re.search('[가-힣]', re.sub(r'\\(text|textbf|mathrm|operatorname)\{[^{}]*\}', '', s)):
                err(f'{where}: 수식 안 한글은 \\text{{}}에 넣기: {s[:50]}')
            s = html.escape(s, quote=False)
        keep.append(s)
        ph = f'\x01{len(keep)-1}\x02'
        return f'\n\x03{ph}\n' if block else ph
    t = html.escape(RAW.sub(stash, t.strip()), quote=False)
    if '$' in t: err(f'{where}: 짝이 맞지 않는 $')
    t = re.sub(r'\*\*(.+?)\*\*', r'<b>\1</b>', t)
    kind, buf = None, []
    def flush():
        nonlocal kind, buf
        if buf and kind == 'p': out.append('<p>' + '<br>'.join(buf) + '</p>')
        elif buf and kind in ('ul', 'ol'): out.append(f'<{kind}>' + ''.join(f'<li>{x}</li>' for x in buf) + f'</{kind}>')
        elif buf:
            rows = [[c.strip() for c in r.strip('|').split('|')] for r in buf if not re.fullmatch(r'[|\s:-]+', r)]
            if len({len(r) for r in rows}) > 1: err(f'{where}: 표의 칸 수가 줄마다 다름')
            cell = lambda r, k: '<tr>' + ''.join(f'<{k}>{c}</{k}>' for c in r) + '</tr>'
            out.append('<table><thead>' + cell(rows[0], 'th') + '</thead><tbody>' + ''.join(cell(r, 'td') for r in rows[1:]) + '</tbody></table>')
        kind, buf = None, []
    for l in t.split('\n'):
        l = l.strip()
        if not l: flush(); continue
        if l[0] == '\x03': flush(); out.append(l[1:]); continue
        if l.startswith('### '): flush(); out.append('<h3>' + l[4:] + '</h3>'); continue
        m = re.match(r'\d+\. ', l)
        k = 'ul' if l.startswith('- ') else 'ol' if m else 'table' if l[0] == '|' else 'p'
        if k != kind: flush(); kind = k
        buf.append(l[2:] if k == 'ul' else l[m.end():] if k == 'ol' else l)
    flush()
    return re.sub('\x01(\\d+)\x02', lambda m: keep[int(m.group(1))], '\n'.join(out))

def parse(f):
    blocks, code = [], False
    for l in open(f, encoding='utf8'):
        m = None if code else re.match(r'@(title|sec|ex|sol|p|a|score|words)\b\s*(.*)', l)
        if l.startswith('```'): code = not code
        if m: blocks.append([m.group(1), m.group(2).strip(), ''])
        elif blocks: blocks[-1][2] += l
    if not blocks or blocks[0][0] != 'title': sys.exit(f'{f}: 첫 줄이 @title 이어야 함')
    return blocks

def checks(name):
    f = os.path.join(ROOT, 'chk', name + '.txt')
    if not os.path.exists(f): return {}
    return dict([x.strip() for x in l.split('|')][:2] for l in open(f, encoding='utf8') if '|' in l)

seen, tally = {}, {'코드': 0, '손': 0, '미확인': []}
def render(name):
    """원고 하나를 (문제집, 답지, 단어장) HTML 조각으로 바꾼다."""
    B = parse(os.path.join(ROOT, 'src', name + '.txt'))
    exam, n = name.startswith('exam'), int(re.sub(r'\D', '', name))
    title = B[0][1] if exam or n == 0 else f'{n}단원 {B[0][1]}'
    w, a, v = [f'<h1>{title}</h1>'], [f'<h1>{title} 답지</h1>'], []
    rec, cnt, level, pn, ex, total = checks(name), {}, None, 0, 0, 0
    i = 1
    while i < len(B):
        k, arg, body = B[i]; i += 1
        extra = {}
        if k in ('ex', 'p'):
            while i < len(B) and B[i][0] in ('a', 'sol', 'score'): extra[B[i][0]] = B[i][2]; i += 1
        if k == 'sec': w.append(f'<h2>{html.escape(arg)}</h2>' + md(body, f'{name} {arg}'))
        elif k == 'ex':
            ex += 1
            if not extra.get('sol', '').strip(): err(f'{name} 예제 {ex}: 풀이 없음')
            w.append(f'<div class="ex"><span class="t">예제 {n}.{ex} {html.escape(arg)}</span>{md(body, f"{name} 예제 {ex}")}'
                     f'<div class="exsol"><span class="t">풀이</span>{md(extra.get("sol", ""), f"{name} 예제 {ex}")}</div></div>')
        elif k == 'p':
            pn += 1
            no = f'모의{n}-{pn:02d}' if exam else f'{n}-{pn:02d}'
            f = [x.strip() for x in arg.split('|')]
            lv, kind = (f[0].split() + [''])[:2]
            if exam:
                if not re.fullmatch(r'\d+점', lv): err(f'{no}: 배점이 없음'); lv = '0점'
                total += int(lv[:-1]); height = 110
            else:
                if lv not in COUNTS: err(f'{no}: 난이도 {lv}')
                elif level and level in COUNTS and list(COUNTS).index(lv) < list(COUNTS).index(level): err(f'{no}: 난이도 순서')
                cnt[lv] = cnt.get(lv, 0) + 1; height = SPACE.get(lv, 62)
            for key, what in (('a', '정답'), ('sol', '풀이')) + ((('score', '채점 기준'),) if exam or lv in ('심화', '최고난도') else ()):
                if not extra.get(key, '').strip(): err(f'{no}: {what} 없음')
            r = rec.get(no)
            if r not in tally: err(f'{no}: 검산 기록 없음'); r = '미확인'
            if r == '미확인': tally[r].append(no)
            else: tally[r] += 1
            src = next((x for x in f[1:] if x.startswith('출처')), '창작')
            tags = [f'[{src}]', kind] + ([lv] if exam else []) + [x for x in f[1:] if x != src] + (['[확인 필요]'] if r == '미확인' else [])
            tags = ''.join(f'<span class="tag">{html.escape(x)}</span>' for x in tags if x)
            if not exam and lv != level:
                w.append(('<div class="pb"></div>' if level is None else '') + f'<h2>{lv} 문제</h2>'); a.append(f'<h2>{lv} 문제</h2>')
            level = lv
            w.append(f'<div class="prob"><span class="no">{no}</span>{tags}{md(body, no)}<div class="space" style="height:{height}mm"></div></div>')
            sc = f'<div class="score"><b>채점 기준</b>{md(extra["score"], no)}</div>' if extra.get('score', '').strip() else ''
            a.append(f'<div class="a"><div class="hd"><span class="no">{no}</span>{tags}</div><div class="ans"><b>정답</b>{md(extra.get("a", ""), no)}</div>{md(extra.get("sol", ""), no)}{sc}</div>')
        elif k == 'words':
            rows = []
            for l in filter(str.strip, body.split('\n')):
                c = [x.strip() for x in l.split('|')]
                if len(c) != 4: err(f'{name} 단어: 칸이 4개가 아님: {l[:40]}'); continue
                if c[0].lower() in seen: err(f'{name} 단어 중복: {c[0]} ({seen[c[0].lower()]})')
                seen[c[0].lower()] = name
                rows.append('<tr>' + ''.join('<td>' + re.sub('</?p>', '', md(x, name + ' 단어')) + '</td>' for x in c) + '</tr>')
            v = [f'<h1>{title} 단어장</h1><table><thead><tr><th style="width:21%">영어</th><th style="width:16%">한국어</th><th style="width:30%">한 줄 뜻</th><th>영어 예문</th></tr></thead><tbody>' + ''.join(rows) + '</tbody></table>']
        else: err(f'{name}: 자리가 맞지 않는 @{k}')
    if exam and total != 100: err(f'{name}: 배점 합 {total}')
    if not exam and n:
        if cnt != COUNTS: err(f'{name}: 문제 수 {cnt}')
        if ex != 5: err(f'{name}: 예제 {ex}개 (5개여야 함)')
        if not v: err(f'{name}: 단어 없음')
    return ['\n'.join(w), '\n'.join(a) if pn else '', '\n'.join(v)]

def assets():
    """수식 도구와 한글 글꼴을 받는다. 실패하면 CDN과 설치된 글꼴을 쓴다."""
    js = os.path.join(CACHE, 'node_modules/mathjax/es5/tex-svg-full.js')
    if not os.path.exists(js):
        os.makedirs(CACHE, exist_ok=True)
        try: subprocess.run(['npm', 'i', '--prefix', CACHE, '--no-audit', '--no-fund', '--silent', 'mathjax@3', '@expo-google-fonts/noto-sans-kr'], check=True)
        except Exception as e: print('npm 설치 실패:', e)
    face = ''
    for w, tail, loc in ((400, '400Regular', 'Malgun Gothic'), (700, '700Bold', 'Malgun Gothic Bold')):
        hit = glob.glob(f'{CACHE}/node_modules/@expo-google-fonts/noto-sans-kr/**/*{tail}.ttf', recursive=True)
        if hit: face += f"@font-face{{font-family:'Malgun Gothic';font-weight:{w};src:local('{loc}'),url('file://{hit[0]}')}}"
    return ('file://' + js if os.path.exists(js) else 'https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg-full.js'), face

def page(title, parts, js, face):
    cfg = json.dumps({'tex': {'inlineMath': [['$', '$']], 'displayMath': [['$$', '$$']], 'macros': MACROS},
                      'svg': {'unknownFamily': "'Malgun Gothic'"}, 'options': {'enableMenu': False}})
    body = '\n'.join(f'<section class="part">{p}</section>' for p in parts if p)
    return (f'<!DOCTYPE html><html lang="ko"><head><meta charset="UTF-8"><title>{title}</title><style>{face}{CSS}</style>'
            f'<script>window.MathJax={cfg}</script><script defer src="{js}"></script></head><body>{body}</body></html>')

def need(mod, pkg=None):
    try: __import__(mod)
    except ImportError:
        cmd = [sys.executable, '-m', 'pip', 'install', '-q', pkg or mod]
        if subprocess.run(cmd).returncode: subprocess.run(cmd + ['--break-system-packages'], check=True)

LOOK = '''() => { const W = document.body.getBoundingClientRect().right + 2;
 const wide = [...document.querySelectorAll('mjx-container,table,pre')].filter(e => (e.querySelector(':scope > svg') || e).getBoundingClientRect().right > W);
 const at = e => { const b = e.closest('.prob,.a'); return (b ? b.querySelector('.no').textContent : e.closest('section').querySelector('h1').textContent) + ': ' + (e.textContent || '').trim().slice(0, 50); };
 return { n: document.querySelectorAll('mjx-container').length, wide: wide.map(at), font: document.fonts.check("12px 'Malgun Gothic'", '가'),
  bad: [...document.querySelectorAll('[data-mjx-error]')].map(e => at(e) + ' ' + e.getAttribute('data-mjx-error'))
  .concat([...document.querySelectorAll('mjx-container [fill="red"], mjx-container [mathcolor="red"]')].map(e => at(e) + ' 없는 명령')) }; }'''

def fix_outline(path):
    """Chromium이 책갈피 제목을 두 번 이어 적는 경우를 고친다."""
    from pypdf import PdfWriter
    from pypdf.generic import NameObject, TextStringObject
    w = PdfWriter(clone_from=path)
    todo = [w._root_object['/Outlines'].get_object().get('/First')] if '/Outlines' in w._root_object else []
    while todo:
        o = todo.pop()
        if o is None: continue
        o = o.get_object(); t = str(o.get('/Title', '')); h = len(t) // 2
        if h > 3 and t[:h] == t[h:]: o[NameObject('/Title')] = TextStringObject(t[:h])
        todo += [o.get('/Next'), o.get('/First')]
    pages = len(w.pages); w.write(path)
    return pages

def build(only):
    have = lambda n: os.path.exists(os.path.join(ROOT, 'src', n + '.txt'))
    units = [f'u{n}' for n in range(1, UNITS + 1)]
    names = [n for n in ['u0'] + units + ['exam1', 'exam2'] if have(n)]
    if not only:
        for n in ['u0'] + units + ['exam1', 'exam2']:
            if n not in names: err(f'{n}: 원고 없음')
    done = {n: render(n) for n in names}  # 단어 중복을 보려고 모두 읽는다
    if only:
        names = [f'u{x}' if x.isdigit() else x for x in only]
        missing = [n for n in names if n not in done]
        if missing: sys.exit('원고 없음: ' + ', '.join(missing))
        out, label = os.path.join(ROOT, 'build'), '_'.join(names)
    else: out, label = ROOT, f'1-{UNITS}단원' if UNITS > 1 else '1단원'
    os.makedirs(os.path.join(ROOT, 'build'), exist_ok=True)
    js, face = assets()
    files = []
    for k, part in enumerate(PARTS):
        if not any(done[n][k] for n in names): continue
        stem = f'{SUBJECT}_{part}_{label}'
        h = os.path.join(ROOT, 'build', stem + '.html')
        open(h, 'w', encoding='utf8').write(page(stem.replace('_', ' '), [done[n][k] for n in names], js, face))
        files.append((part, h, os.path.join(out, stem + '.pdf')))
    need('playwright'); need('pypdf')
    from pathlib import Path
    from playwright.sync_api import sync_playwright
    with sync_playwright() as p:
        exe = next((x for x in ['/opt/pw-browsers/chromium', '/usr/bin/google-chrome', '/usr/bin/chromium'] if os.path.isfile(x)), None)
        if not exe and not os.path.exists(p.chromium.executable_path):
            subprocess.run([sys.executable, '-m', 'playwright', 'install', 'chromium'], check=True)
        b = p.chromium.launch(executable_path=exe)
        for part, h, pdf in files:
            g = b.new_page(viewport={'width': 673, 'height': 986})  # A4 본문 폭 178mm
            g.set_default_timeout(300000)
            g.goto(Path(h).as_uri())
            try: g.wait_for_function('window.MathJax && MathJax.startup && MathJax.startup.promise', timeout=30000)
            except Exception: err('MathJax를 불러오지 못함'); break
            g.evaluate('async () => { await MathJax.startup.promise; await document.fonts.ready; }')
            g.emulate_media(media='print')
            r = g.evaluate(LOOK)
            for x in r['bad']: err(f'{part} 수식 오류 {x}')
            for x in r['wide']: err(f'{part} 폭 넘침 {x}')
            if not r['font']: err('한글 글꼴 없음')
            tmp = os.path.join(tempfile.gettempdir(), 'wb-out.pdf')
            g.pdf(path=tmp, prefer_css_page_size=True, print_background=True, outline=True, tagged=True, display_header_footer=True, header_template='<span></span>',
                  footer_template='<div style="width:100%;text-align:center;font-size:8px;color:#555"><span class="pageNumber"></span> / <span class="totalPages"></span></div>')
            g.close()
            pages = fix_outline(tmp)
            with open(tmp, 'rb') as s, open(pdf, 'wb') as d: d.write(s.read())
            print(f'{pdf}: {pages}쪽, 수식 {r["n"]}개')
        b.close()

def status():
    for n in ['u0'] + [f'u{x}' for x in range(1, UNITS + 1)] + ['exam1', 'exam2']:
        f = os.path.join(ROOT, 'src', n + '.txt')
        if not os.path.exists(f): print(f'{n}: 없음'); continue
        B = parse(f); np = sum(b[0] == 'p' for b in B)
        print(f'{n}: {B[0][1]}, 문제 {np}, 검산 기록 {len(checks(n))}, 단어 {"있음" if any(b[0] == "words" for b in B) else "없음"}')

if __name__ == '__main__':
    cmd, *rest = sys.argv[1:] or ['status']
    if cmd == 'status': status()
    else:
        build(rest)
        print(f'검산: 코드 {tally["코드"]}, 손 {tally["손"]}, 미확인 {len(tally["미확인"])} {" ".join(tally["미확인"][:20])}')
        print('문제 없음' if not errors else f'고칠 것 {len(errors)}개')
        sys.exit(bool(errors))
````

## 참고한 공개 스킬

아래 스킬의 생각을 참고해 새로 썼고 문장과 코드는 옮기지 않았다.
- `universal-exam-cram-coach` (zekainie/universal-examprep-skill, MIT): 조건 하나만 바꾼 변형, 기본 식에서 시작하는 풀이, 채점자처럼 단계별로 점수 매기기
- `practice-problem-sequence-designer` (garethmanning/education-agent-skills): 유형별 연습에서 섞어 풀기로 넘어가는 순서

---
name: "vocab-list-maker"
description: "외국어 단어장 PDF를 만들 때 사용한다. \"일본어 단어장 만들어줘\"처럼 말하면 목표 수준과 현재 수준을 묻고, 현재 수준 다음 급수부터 목표 급수까지의 단어를 검색으로 찾아 모두 싣는다. 뜻과 예문이 든 CSV를 받으면 그대로 옮겨 만든다. 원문·발음·한국어 뜻·예문과 표지, 목차, 통계장을 갖춘다. 영어·중국어·아랍어·힌디어 등과 JLPT, HSK, CEFR 단어 정리에도 쓴다."
---

# 수준별 단어장 PDF 만들기

결과물은 PDF 책 한 권이다. 순서는 언어 표지, 목차와 일러두기, 수준별 본문(낮은 수준부터), 통계와 정보를 담은 뒤표지이다. 언어가 여럿이면 언어마다 한 권씩 만든다.

본문은 왼쪽부터 원문, 발음과 품사, 뜻과 예문 순서의 세 칸이다. 원문 오른쪽을 가리면 원문만 보여야 하므로 원문 칸에 다른 정보를 넣지 않는다.

## 1. 먼저 묻기

단어를 고르기 전에 아래를 한 번에 묻고 답을 기다린다. 선택지를 보여 주는 도구가 있으면 그것을 쓴다. 이미 말한 것은 다시 묻지 않는다.

1. **목표 수준** (그 언어의 급수로 보기를 준다)
2. **현재 수준** (입문 포함)

**현재 수준 바로 다음 급수부터 목표 급수까지, 그 급수의 단어를 전부 싣는다.** 현재 급수와 그 아래는 이미 아는 것으로 보고 뺀다. 예를 들어 현재 N5, 목표 N3이면 N4 전부와 N3 전부를 N4부터 싣는다. 입문이면 가장 낮은 급수부터 싣는다. 현재와 목표가 같으면 그 급수만 싣는다.

분량은 묻지 않는다. 사용자가 일부만, 견본만, 하루 몇 개씩이라고 말했을 때만 그에 맞춘다.

사용자가 단어 목록이나 지문을 주었으면 그 단어를 빠짐없이 쓰고 수준별로 나누기만 한다. 뜻과 예문까지 든 CSV를 주었으면 아래 "CSV를 받았을 때"를 따른다.

## 2. 언어별로 넣을 것

원문, 발음, 품사, 한국어 뜻, 예문, 예문 해석은 모든 단어에 넣는다. `더 알아두기`에는 아래에서 그 단어에 해당하는 것만 1~2개 넣는다.

| 언어 (급수) | 발음 | 더 알아두기 |
|---|---|---|
| 일본어 (JLPT N5→N1) | 히라가나 | 한자음, 자동사·타동사 짝, 함께 쓰는 조사, 활용. 동사 그룹과 い/な형용사는 품사에 적는다 |
| 중국어 (HSK 1→6급, 7-9급) | 병음과 성조 부호 (변조 전) | 번체, 양사, 한자음, 이합사 여부 |
| 영어 (CEFR A1→C2) | IPA, 미국식 | 함께 쓰는 말, 불규칙 변화, 파생어, 반대말 |
| 독일어 (CEFR) | IPA | 복수형, 과거·과거분사, 분리동사, 지배하는 격. 명사는 관사와 함께 싣는다 |
| 프랑스어·스페인어·이탈리아어 (CEFR) | IPA | 불규칙 활용, 여성형·복수형, 함께 쓰는 전치사. 명사는 관사와 함께 싣는다 |
| 러시아어 (TORFL) | 강세 표시한 키릴 문자 | 불완료상·완료상 짝, 복수형. 명사의 성은 품사에 적는다 |
| 베트남어 (CEFR) | IPA, 북부 기준 | 한자어의 한자, 종별사, 남부에서 다른 말 |
| 아랍어 (CEFR) | 로마자 (ḥ, ṣ, ʿ 같은 기호로 소리 구별) | 어근, 복수형(불규칙 복수는 꼭), 동사의 현재형과 동명사, 여성형. 명사의 성과 동사의 형(1형~10형)은 품사에 적는다 |
| 힌디어 (CEFR) | 로마자 (ā, ṭ, ṛ, ĩ 같은 기호로 소리 구별) | 복수형, 형용사의 성·수 변화, 함께 쓰는 후치사, ने를 쓰는지. 명사의 성과 자·타동사는 품사에 적는다 |

- 한국인이 헷갈리기 쉬운 단어는 꼭 짚는다. 예: 일본어 工夫(くふう)는 '공부'가 아니라 '궁리'이다.
- 일본어 N5·N4, 중국어 1·2급, 아랍어와 힌디어 A1·A2는 예문 발음도 넣는다. 그 위 수준은 비워 둔다.
- 아랍어는 현대 표준 아랍어를 기본으로 하고 단어와 예문에 모음 부호를 붙인다. 모음 부호가 없으면 읽는 법을 알 수 없기 때문이다. 이집트 같은 방언을 원하면 방언 이름을 제목에 넣는다.
- 힌디어 단어가 아랍어·페르시아어에서 왔으면 ज़, फ़처럼 점을 빠뜨리지 않는다.
- 표에 없는 언어는 소리 내어 읽는 데 필요한 정보와 틀리지 않고 쓰는 데 필요한 문법 정보를 기준으로 정하고, 급수는 CEFR로 나눈다.
- 태국어, 히브리어, 벵골어처럼 글자가 결합하거나 오른쪽에서 왼쪽으로 쓰는 다른 문자는 아래 스크립트에 글꼴이 없다. 같은 구성으로 다른 방법(예: HTML을 브라우저로 PDF 변환)을 쓰고 글자 모양을 확인한다.

## 3. 단어 목록을 검색해 정하기

단어 목록과 급수별 단어 수는 기억이나 이 문서의 숫자로 정하지 않고 만들 때마다 웹에서 직접 찾는다. 시험 요강과 목록이 바뀌기 때문이다.

1. 시험 이름과 급수, 올해 연도를 넣어 급수별 단어 수와 전체 목록을 검색한다. 시험 주관 기관의 요강이나 단어집을 먼저 찾고(예: HSK 요강, 괴테 인스티투트 Wortliste), 없으면 널리 쓰는 공개 목록을 찾는다.
2. 목록을 실제로 열어 단어를 세고, 다른 자료 한 곳 이상과 급수별 개수를 견준다. 급수별로 새로 나오는 수인지 아래 급수를 더한 누적 수인지 구별한다. 차이가 크면 공식 자료, 최신 자료, 전체를 받을 수 있는 자료 순으로 고르고 이유를 적어 둔다.
3. 고른 목록을 `lists/급수.tsv`에 한 줄에 하나씩 `단어<탭>읽기나 뜻`으로 저장한다. 아래 급수에 이미 나온 단어와 중복은 뺀다. 이 파일이 '전부'의 기준이 된다.
4. 쓰기 전에 급수별 단어 수, 합계, 출처를 한두 문장으로 알리고 바로 시작한다.

전체 목록을 찾을 수 없는 언어나 급수는 구한 자료로 후보 목록을 만들어 `lists/`에 저장하고, 공식 전체 목록이 아니라 추정이라고 밝힌다. 개수를 지어내지 않는다.

작업 폴더에 아래 스크립트를 `vocab_book.py`로 저장한다. 아래 언어는 공개 목록을 바로 받을 수 있다. 검색으로 찾은 개수와 견주어 맞을 때 쓰고, 더 맞는 목록을 찾았으면 그것으로 바꾼다. 겹치는 단어를 빼려면 싣지 않는 아래 급수부터 이어서 적는다.

```bash
pip install reportlab uharfbuzz            # 없을 때만. uharfbuzz는 아랍어와 힌디어에 필요
python vocab_book.py fetch ja N5 N4 N3     # 일본어
python vocab_book.py fetch zh HSK1 HSK2    # 중국어 (HSK7-9는 한 단계). 2026년 요강과 개수가 다르다
python vocab_book.py fetch en A1 A2 B1     # 영어
```

- 공식 목록이 아니면 `level_basis`에 "추정"과 이유를 적는다. JLPT는 공식 단어 목록을 공개하지 않으므로 늘 추정이다. 공식 요강을 그대로 썼으면 요강 이름과 연도를 적는다.

### CSV를 받았을 때

다른 AI나 표에서 만든 CSV는 새로 쓰지 않고 스크립트로 옮긴다. 토큰을 아끼려고 주는 파일이므로 전체를 열어 읽거나 옮겨 적지 않는다.

```bash
python vocab_book.py csv . 받은파일1.csv 받은파일2.csv    # 여러 파일이면 한 번에 모두 적는다
```

- 머리글은 `급수,단어,발음,품사,뜻,예문,예문발음,예문해석,더알아두기`이다. 이름이 다르면 첫 줄만 고친다. 대화에 붙여 넣은 CSV는 파일로 저장해서 쓴다.
- 급수 전체를 실어야 하는데 CSV가 일부일 수 있으면, 위에서 정한 목록을 `lists/`에 먼저 넣고 옮긴다. 목록이 없으면 CSV에 든 단어가 전부가 된다.
- 빈칸이 있거나 칸이 어긋난 단어는 옮기지 않고 `next`에 나온다. 그 단어만 직접 쓴다.
- 옮긴 뒤 급수마다 20개쯤을 여러 곳에서 골라 발음, 뜻, 예문과 해석을 확인한다. 틀린 것이 2개 이상이면 그 급수를 더 넓게 확인하고 알린다. 전달할 때 일부만 확인했다는 점을 밝히고, `sources`에 CSV를 만든 곳을 적는다.

## 4. 빠짐없이 쓰기

수천 개가 될 수 있으므로 나누어 쓴다. 아래를 남은 단어가 0개가 될 때까지 되풀이한다.

```bash
python vocab_book.py next . 40    # 급수별 완료·남은 개수와 다음에 쓸 단어 40개
```

- 보여 준 단어를 모두 `words/`에 쓴다. 어렵거나 덜 쓰인다는 이유로 건너뛰거나 수를 줄이지 않는다.
- 단어는 목록에 적힌 모양 그대로 쓴다. 그래야 끝낸 단어로 센다. 목록의 표기가 틀렸거나 다른 줄과 겹치면 `lists/skip.txt`에 `단어|이유`로 적고, 바른 표기로 싣는다.
- 목록에도 오류가 있다. 읽기나 뜻을 그대로 옮기지 말고 맞는지 확인한다.
- 한 번에 끝내지 못하면 급수별로 몇 개를 마쳤고 몇 개가 남았는지 알리고, 작업 폴더를 보관한다. 사용자가 이어서 하라고 하면 `next`부터 다시 시작한다. 덜 된 책을 완성본이라고 하지 않는다.
- 뜻은 1~2개만 짧게 쓴다. 예문은 그 단어가 들어간 짧고 자연스러운 문장으로 직접 쓰고, 나머지 단어는 그 수준 이하로 쓴다.
- 발음, 성조, 모음 부호, 성, 뜻이 확실하지 않으면 사전을 검색한다. 그래도 불확실하면 `더 알아두기`에 `확인 필요`라고 적는다. 틀린 내용이 그대로 외워지면 고치기 어렵기 때문이다.

`book.json`을 만든다. `levels`는 낮은 수준부터 적는다.

```json
{
  "lang": "ja", "lang_ko": "일본어", "title": "일본어 단어장",
  "exam": "JLPT", "current": "N5", "target": "N3",
  "levels": ["N4", "N3"],
  "level_notes": {"N4": "생활에서 자주 쓰는 기본 단어", "N3": "일상 회화를 넓히는 단어"},
  "day_size": 25,
  "level_basis": "추정 (JLPT는 공식 단어 목록을 공개하지 않음)",
  "sources": "elzup/jlpt-word-list (Jonathan Waller, tanos.co.uk, CC BY)",
  "guide": ["원문 오른쪽을 가리면 원문만 보여서 스스로 시험해 볼 수 있습니다.", "네모 칸은 외운 단어를 표시하는 자리입니다.", "'한자음'은 같은 한자를 한국어로 읽은 소리입니다."]
}
```

- `sources`: 실제로 쓴 목록의 이름과 주소를 적는다. `fetch`로 받았으면 중국어는 `drkameleon/complete-hsk-vocabulary`, 영어는 `CEFR-J Wordlist 1.5 (Yukio Tono, TUFS)`이고 C1·C2를 실었으면 `Octanove Vocabulary Profile (CC BY-SA 4.0)`도 적는다. 출처 표시가 이용 조건이다. 쓰지 않았으면 뺀다.
- `lang`에 ja, zh, en, de, fr, es, it, pt, ru, vi, ar, hi 말고 다른 코드를 쓰면 `native`에 그 언어로 쓴 언어 이름을 넣는다. 번체 중국어는 `zh-Hant`이다.

단어는 40개 안팎씩 `words/N4_01.txt`, `words/N4_02.txt`처럼 `급수_번호.txt`로 저장한다. 한 줄에 한 단어이고, 칸 8개를 `|`로 나눈다. 순서는 단어, 발음, 품사, 뜻, 예문, 예문 발음, 예문 해석, 더 알아두기이다. 비울 칸도 `|`는 남기고, 내용 안에는 `|`를 쓰지 않는다.

```text
踏む|ふむ|동사(1그룹)|밟다|電車で足を踏まれました。|でんしゃで あしを ふまれました。|전철에서 발을 밟혔습니다.|수동형 踏まれる
```

아랍어는 소리 나는 순서대로 그냥 입력한다. 글자를 뒤집거나 이어 쓰는 모양으로 바꾸지 않는다. 스크립트가 처리한다.

파일을 하나 쓸 때마다 다시 읽으며 발음, 문법 정보, 예문과 해석이 맞는지 점검한다.

## 5. PDF 만들기

```bash
python vocab_book.py build . 일본어_단어장_N4-N3.pdf
```

목록의 단어가 하나라도 빠지면 오류가 난다. 중간본이나 견본을 달라고 했을 때만 끝에 `--partial`을 붙인다. 그러면 표지와 뒤표지에 전체 중 일부라고 적힌다.

`오류`는 고쳐서 다시 실행한다. `확인`은 해당 단어를 살펴보고 문제가 없으면 그대로 둔다(활용형 때문에 나올 수 있다). 글꼴은 처음 한 번 npm 저장소에서 받는다. 받을 수 없으면 글자가 깨진 PDF를 주지 말고 네트워크 설정에서 `registry.npmjs.org`를 허용해야 한다고 알린다.

```python
"""단어장 PDF 제작. 사용법:
  python vocab_book.py fetch ja N4 N3        급수별 단어 목록을 lists/에 저장 (ja, zh, en)
  python vocab_book.py csv 작업폴더 파일.csv ...  내용이 든 CSV를 words/와 lists/로 옮김
  python vocab_book.py next 작업폴더 40 [급수]  아직 쓰지 않은 단어를 순서대로 보여 줌
  python vocab_book.py build 작업폴더 출력.pdf [--partial]
"""
import csv, datetime, io, json, re, sys, tarfile, unicodedata, urllib.request
from collections import Counter
from pathlib import Path
from xml.sax.saxutils import escape

RAW = "https://raw.githubusercontent.com/"
COLORS = {"ja": "#A8323E", "zh": "#B4501E", "en": "#24508F", "de": "#3D4451", "fr": "#37408F", "es": "#A66A00",
          "ar": "#1E6B4F", "hi": "#B0561A"}
NATIVE = {"ja": "日本語", "zh": "中文", "en": "English", "de": "Deutsch", "fr": "Français", "es": "Español",
          "it": "Italiano", "pt": "Português", "ru": "Русский", "vi": "Tiếng Việt", "ar": "العربية", "hi": "हिन्दी"}
FIELDS = ["단어", "발음", "품사", "뜻", "예문", "예문 발음", "예문 해석", "더 알아두기"]
RTL = "\u0590-\u08ff\ufb1d-\ufdff\ufe70-\ufefc"  # 아랍 문자처럼 오른쪽에서 왼쪽으로 쓰는 글자
JOINED = re.compile(f"[{RTL}\u0900-\u0dff\u200c\u200d]")  # 이어 쓰거나 결합하는 글자


def get(url):
    return urllib.request.urlopen(url, timeout=120).read()


def fetch(lang, levels):
    Path("lists").mkdir(exist_ok=True)
    cefr, used = {}, set()
    for level in levels:
        if lang == "ja":
            text = get(f"{RAW}elzup/jlpt-word-list/master/src/{level.lower()}.csv").decode("utf-8-sig")
            rows = [(r["expression"], r["reading"], r["meaning"]) for r in csv.DictReader(io.StringIO(text))]
        elif lang == "zh":
            n = re.search(r"\d", level)[0]
            data = json.loads(get(f"{RAW}drkameleon/complete-hsk-vocabulary/main/wordlists/exclusive/new/{n}.json"))
            data.sort(key=lambda w: w["frequency"])
            rows = [(w["simplified"], w["forms"][0]["transcriptions"]["pinyin"],
                     "번체 " + w["forms"][0]["traditional"] + " / 양사 " + ",".join(w["forms"][0].get("classifiers", []))
                     + " / " + "; ".join(w["forms"][0]["meanings"][:2])) for w in data]
        elif lang == "en":
            name = "octanove-vocabulary-profile-c1c2-1.0.csv" if level[0] == "C" else "cefrj-vocabulary-profile-1.5.csv"
            if name not in cefr:
                text = get(f"{RAW}openlanguageprofiles/olp-en-cefrj/master/{name}").decode("utf-8-sig")
                cefr[name] = list(csv.DictReader(io.StringIO(text)))
            rows = [(r["headword"], r["pos"], "") for r in cefr[name] if r["CEFR"] == level]
        else:
            sys.exit("ja, zh, en만 목록을 받을 수 있습니다")
        merged = {}  # 같은 단어는 한 줄로 합치고, 앞 급수에 나온 단어는 뺀다
        for word, *rest in rows:
            word = re.sub(r"\s*[(（].*?[)）]", "", word).strip() or word
            if word not in used:
                merged.setdefault(word, []).append(" / ".join(x for x in rest if x))
        used |= set(merged)
        Path(f"lists/{level}.tsv").write_text("\n".join(w + "\t" + " | ".join(dict.fromkeys(v)) for w, v in merged.items()), encoding="utf-8")
        print(f"lists/{level}.tsv: {len(merged)}개")


def listed(folder, level):
    path = folder / "lists" / f"{level}.tsv"
    if not path.exists():
        return {}
    lines = [x.split("\t") for x in path.read_text(encoding="utf-8").splitlines() if x.strip()]
    return {unicodedata.normalize("NFC", x[0].strip()): " ".join(x[1:]) for x in lines}


def remaining(folder, words):
    """급수별로 목록에는 있지만 아직 쓰지 않은 단어. lists/skip.txt에 적은 단어는 뺀다."""
    path = folder / "lists" / "skip.txt"
    skip = {x.split("|")[0].strip() for x in path.read_text(encoding="utf-8").splitlines()} if path.exists() else set()
    left = {}
    for level, ws in words.items():
        done = {w["단어"] for w in ws} | skip
        left[level] = {k: v for k, v in listed(folder, level).items() if k not in done}
    return left


def import_csv(folder, files):
    """머리글이 급수와 FIELDS인 CSV를 옮긴다. 꼭 필요한 칸이 빈 단어는 목록에만 남겨 next에 나오게 한다."""
    done, wanted, seen, short = {}, {}, set(), 0
    for file in files:
        raw = Path(file).read_bytes()
        try:
            text = raw.decode("utf-8-sig")
        except UnicodeDecodeError:
            text = raw.decode("cp949")
        lines = [x for x in text.splitlines() if not x.startswith("```")]
        for r in csv.DictReader(lines):
            extra = r.pop(None, None)
            r = {re.sub(r"\s", "", k): re.sub(r"\s+", " ", v or "").replace("|", "/").strip() for k, v in r.items()}
            row = [r.get(f.replace(" ", ""), "") for f in FIELDS]
            level, word = r.get("급수", ""), unicodedata.normalize("NFC", row[0])
            if not level or not word or level == "급수":
                continue
            if extra:
                print(f"확인: {file} {word}: 칸이 많아 옮기지 않았습니다. 쉼표가 든 칸에 따옴표가 빠졌는지 보세요")
                row = [word] + [""] * (len(FIELDS) - 1)
            wanted.setdefault(level, {}).setdefault(word, " / ".join(x for x in row[1:4:2] if x))
            if not all(row[i] for i in (0, 1, 2, 3, 4, 6)):
                short += 1
            elif (level, word) not in seen:
                seen.add((level, word))
                done.setdefault(level, []).append("|".join(row))
    for name in ("words", "lists"):
        (folder / name).mkdir(parents=True, exist_ok=True)
    for level, items in wanted.items():
        rows, old = done.get(level, []), listed(folder, level)
        (folder / "words" / f"{level}_csv.txt").write_text("\n".join(rows), encoding="utf-8")
        merged = {**old, **{k: v for k, v in items.items() if k not in old}}
        (folder / "lists" / f"{level}.tsv").write_text("\n".join(f"{k}\t{v}" for k, v in merged.items()), encoding="utf-8")
        print(f"{level}: {len(rows)}개 옮김" + (f", 원래 목록에 없던 단어 {len(merged) - len(old)}개" if old else ""))
    print(f"빈칸이 있거나 칸이 어긋나 다시 쓸 줄 {short}개")


def show_next(folder, count, only=None):
    _, words, errors, _ = load(folder)
    left = remaining(folder, words)
    for e in errors:
        if "단어가 없습니다" not in e:
            print("오류:", e)
    for level, items in left.items():
        print(f"{level}: {len(words[level])}개 완료, {len(items)}개 남음")
    for level, items in left.items():
        if items and only in (None, level):
            print(f"--- {level}")
            print("\n".join(f"{k}\t{v}" for k, v in list(items.items())[:count]))
            return


def load(folder):
    book = json.loads((folder / "book.json").read_text(encoding="utf-8"))
    words = {lv: [] for lv in book["levels"]}
    errors, notes, seen = [], [], {}
    for path in sorted((folder / "words").glob("*.txt")):
        level = path.stem.rsplit("_", 1)[0]
        rows = [x.split("|") for x in path.read_text(encoding="utf-8").splitlines() if x.strip()]
        if level not in words:
            errors.append(f"{path.name}: '{level}'이(가) book.json의 levels에 없습니다")
            continue
        known = listed(folder, level)
        for i, row in enumerate(rows, 1):
            where = f"{path.name} {i}번째"
            if len(row) != len(FIELDS):
                errors.append(f"{where}: 칸이 {len(FIELDS)}개여야 하는데 {len(row)}개입니다")
                continue
            w = dict(zip(FIELDS, (unicodedata.normalize("NFC", str(x)).strip() for x in row)))
            blank = [f for f in FIELDS if not w[f] and f not in ("예문 발음", "더 알아두기")]
            if blank:
                errors.append(f"{where} {w['단어']}: 비어 있는 칸 {', '.join(blank)}")
            key = (w["단어"].casefold(), w["발음"], w["품사"])
            if key in seen:
                errors.append(f"{where}: '{w['단어']}'이(가) {seen[key]}에 이미 있습니다")
            seen[key] = where
            core = re.sub(r"^(der|die|das|el|la|los|las|le|les|l'|un|une|to|il|lo|gli|i)[ ]+|[()~～…]", "", w["단어"].casefold())
            stem = core[:1] if ord(core[:1] or "a") > 0x2E80 else core[:3]
            bare = lambda x: "".join(c for c in x if not unicodedata.category(c).startswith("M"))
            if bare(stem) not in bare(w["예문"].casefold()):
                notes.append(f"{where}: 예문에 '{w['단어']}'이(가) 보이지 않습니다")
            if known and w["단어"] not in known:
                notes.append(f"{where}: '{w['단어']}'은(는) {level} 참고 목록에 없습니다")
            words[level].append(w)
    errors += [f"{lv}: 단어가 없습니다" for lv, ws in words.items() if not ws]
    return book, words, errors, notes


def fonts(lang, cache):
    from reportlab.pdfbase import pdfmetrics
    from reportlab.pdfbase.ttfonts import TTFont
    native = {"ja": "noto-sans-jp", "zh": "noto-sans-sc", "zh-Hant": "noto-sans-tc",
              "ar": "noto-naskh-arabic", "hi": "noto-sans-devanagari"}.get(lang, "noto-sans")
    cache.mkdir(parents=True, exist_ok=True)
    chars = {}
    for alias, pkg in (("N", native), ("K", "noto-sans-kr"), ("L", "noto-sans")):
        files = {"R": cache / f"{pkg}-400.ttf", "B": cache / f"{pkg}-700.ttf"}
        if not all(f.exists() for f in files.values()):
            info = json.loads(get(f"https://registry.npmjs.org/@expo-google-fonts/{pkg}/latest"))
            with tarfile.open(fileobj=io.BytesIO(get(info["dist"]["tarball"]))) as tar:
                for m in tar.getmembers():
                    for style, tail in (("R", "_400Regular.ttf"), ("B", "_700Bold.ttf")):
                        if m.name.endswith(tail):
                            files[style].write_bytes(tar.extractfile(m).read())
        for style, f in files.items():
            font = TTFont(alias + style, str(f))
            pdfmetrics.registerFont(font)
            chars[alias + style] = font.face.charToGlyph
    return chars


def build(folder, out, partial=False):
    from reportlab.graphics.shapes import Drawing, Rect, String
    from reportlab.lib.colors import HexColor, white
    from reportlab.lib.pagesizes import A4
    from reportlab.lib.styles import ParagraphStyle
    from reportlab.lib.units import mm
    from reportlab.pdfbase.ttfonts import shapeStr, uharfbuzz
    from reportlab.platypus import (BaseDocTemplate, Flowable, Frame, KeepTogether, NextPageTemplate, PageBreak, PageTemplate,
                                    Paragraph, Spacer, Table)
    from reportlab.platypus.tableofcontents import TableOfContents

    book, words, errors, notes = load(folder)
    for n in notes:
        print("확인:", n)
    if errors:
        sys.exit("\n".join("오류: " + e for e in errors))
    left = sum(map(len, remaining(folder, words).values()))
    if left and not partial:
        sys.exit(f"오류: 목록의 단어 {left:,}개가 아직 없습니다. next로 이어서 쓰거나, 중간본이면 --partial을 붙이세요")
    lang, W, H = book["lang"], *A4
    chars = fonts(lang, Path.home() / ".cache" / "vocab-fonts")
    accent, ink, soft, line = HexColor(book.get("color") or COLORS.get(lang, "#1F6B63")), HexColor("#1F2328"), HexColor("#5B636E"), HexColor("#D9DDE2")
    missing = set()
    if uharfbuzz is None and lang in ("ar", "hi"):
        sys.exit("오류: pip install uharfbuzz 를 먼저 실행하세요")

    def pick(ch, order, bold):
        for a in order:
            name = a + ("B" if bold else "R")
            if ord(ch) in chars[name] or ch.isspace() or ch in "\u200c\u200d":
                return name
        missing.add(ch)
        return name

    class Joined(Flowable):
        """이어 쓰는 글자와 오른쪽에서 왼쪽으로 쓰는 글자를 모양과 순서에 맞게 그린다."""

        def __init__(self, text, size, color, order, bold, lead, spaceBefore=0, spaceAfter=0, **_):
            super().__init__()
            self.size, self.color, self.lead = size, color, size * lead
            self.spaceBefore, self.spaceAfter = spaceBefore, spaceAfter
            self.rtl = order[0] == "N" and bool(re.match(f"[^\\w]*[{RTL}]", text))
            self.words = []
            for word in text.split():
                runs = []
                for ch in word:
                    joined = bool(JOINED.match(ch)) or bool(runs and runs[-1][1] and unicodedata.combining(ch))
                    name = pick(ch, "N" + order.replace("N", "") if joined else order, bold)
                    kind = (name, joined, bool(re.match(f"[{RTL}]", ch)) or (joined and bool(runs) and runs[-1][2]))
                    if runs and tuple(runs[-1][:3]) == kind:
                        runs[-1][3] += ch
                    else:
                        runs.append([*kind, ch])
                self.words.append(runs)

        def shape(self, name, text):
            s = shapeStr(text, name, self.size, force=True)
            return s, sum(d.x_advance for d in s.__shapeData__) * self.size / 1000

        def arrange(self, words):
            """한 줄을 눈에 보이는 순서의 (글꼴, 글자, 폭)으로 바꾼다."""
            runs = []
            for word in words:
                for i, (name, _, rtl, text) in enumerate(word):
                    gap = " " if runs and i == 0 else ""
                    if runs and runs[-1][0] == name and runs[-1][1] == rtl:
                        runs[-1][2] += gap + text
                    else:
                        if gap:  # 방향이 바뀌는 자리의 빈칸은 문단 방향을 따른다
                            runs.append([runs[-1][0], rtl if runs[-1][1] == rtl else self.rtl, gap])
                        runs.append([name, rtl, text])
            groups = []
            for run in runs:
                if groups and groups[-1][0] == run[1]:
                    groups[-1][1].append(run)
                else:
                    groups.append((run[1], [run]))
            if self.rtl:
                groups.reverse()
            line = [run for rtl, g in groups for run in (reversed(g) if rtl else g)]
            swap = str.maketrans("()[]", ")(][")
            out = []
            for name, rtl, text in line:
                if self.rtl and not rtl and not re.search(r"\w", text):
                    text = text.translate(swap)
                out.append((name, *self.shape(name, text)))
            return out

        def wrap(self, aw, ah):
            self.lines, now = [], []
            for word in self.words:
                if now and sum(w for *_, w in self.arrange(now + [word])) > aw:
                    self.lines.append(self.arrange(now))
                    now = []
                now.append(word)
            self.lines.append(self.arrange(now))
            self.width = max(sum(w for *_, w in line) for line in self.lines)
            self.height = self.lead * len(self.lines)
            return self.width, self.height

        def draw(self):
            for i, line in enumerate(self.lines):
                x = self.width - sum(w for *_, w in line) if self.rtl else 0
                y, k = self.height - self.lead * (i + 0.5) - self.size * 0.33, self.size / 1000
                for name, text, _ in line:
                    tx = self.canv.beginText(x, y)
                    tx.setFillColor(self.color)
                    tx.setFont(name, self.size)
                    for ch, d in zip(str(text), text.__shapeData__):  # 부호 위치가 어긋나지 않게 한 글자씩 놓는다
                        tx.setTextOrigin(x + d.x_offset * k, y + d.y_offset * k)
                        tx.textOut(ch)
                        x += d.x_advance * k
                    self.canv.drawText(tx)

    def mark(text, order="KNL", bold=False):
        """글자마다 그 글자가 들어 있는 글꼴을 골라 깨짐을 막는다."""
        runs = []
        for ch in text:
            name = pick(ch, order, bold)
            if runs and (runs[-1][0] == name or ch.isspace()):
                runs[-1][1] += ch
            else:
                runs.append([name, ch])
        return "".join(f'<font name="{n}">{escape(t)}</font>' for n, t in runs)

    def para(text, size, color=ink, order="KNL", bold=False, lead=1.45, **kw):
        if JOINED.search(text):
            if order[0] == "N" and lang == "ar":
                size, lead = size * 1.2, max(lead, 1.6)
            return Joined(text, size, color, order, bold, lead, **kw)
        if order[0] == "N" and lang[:2] in ("ja", "zh"):
            kw.setdefault("wordWrap", "CJK")
        first = order[0] + ("B" if bold else "R")
        return Paragraph(mark(text, order, bold), ParagraphStyle("p", fontName=first, fontSize=size, leading=size * lead, textColor=color, **kw))

    total = sum(map(len, words.values()))
    day_size = book.get("day_size", 25)
    levels = book["levels"]
    span = levels[0] if len(levels) == 1 else f"{levels[0]} → {levels[-1]}"
    title = book["title"]

    def fill(c, doc):
        c.setFillColor(accent)
        c.rect(0, 0, W, H, stroke=0, fill=1)

    def running(c, doc):
        c.setFillColor(soft)
        c.setFont("KR", 8)
        c.drawString(18 * mm, 10 * mm, f"{title} · {getattr(doc, 'level', '')}".rstrip(" ·"))
        c.drawRightString(W - 18 * mm, 10 * mm, str(doc.page))

    class Doc(BaseDocTemplate):
        def beforeDocument(self):
            self.level = ""

        def afterFlowable(self, f):
            if hasattr(f, "toc"):
                depth, text, key = f.toc
                self.canv.bookmarkPage(key)
                self.canv.addOutlineEntry(text, key, depth, closed=depth == 0)
                self.notify("TOCEntry", (depth, mark(text), self.page, key))
            if hasattr(f, "level"):
                self.level = f.level

    doc = Doc(str(out), pagesize=A4, title=title, author=book.get("author", ""), subject=f"{book['lang_ko']} {span}")
    body = Frame(18 * mm, 18 * mm, W - 36 * mm, H - 34 * mm, 0, 0, 0, 0)
    plain = Frame(24 * mm, 20 * mm, W - 48 * mm, H - 40 * mm, 0, 0, 0, 0)
    doc.addPageTemplates([PageTemplate("cover", [plain], onPage=fill), PageTemplate("body", [body], onPageEnd=running)])
    wide = W - 36 * mm

    # 표지
    native = book.get("native") or NATIVE.get(lang, book["lang_ko"])
    s = [Spacer(1, 52 * mm), para(native, 60 if len(native) < 8 else 44, white, "NKL", True, 1.25), Spacer(1, 6 * mm),
         para(title, 25, white, bold=True), Spacer(1, 4 * mm), para(f"{book['exam']}  {span}", 17, white),
         Spacer(1, 78 * mm), para(f"현재 수준 {book['current']} · 목표 수준 {book['target']}", 12, white),
         para(f"단어 {total:,}개 · 하루 {day_size}개씩" + (f" · 전체 {total + left:,}개 중 일부" if left else ""), 12, white), NextPageTemplate("body"), PageBreak()]

    # 목차와 일러두기
    toc = TableOfContents()
    toc.levelStyles = [ParagraphStyle("t0", fontName="KB", fontSize=12, leading=17, spaceBefore=7, textColor=ink),
                       ParagraphStyle("t1", fontName="KR", fontSize=9.5, leading=14.5, leftIndent=14, textColor=soft)]
    toc.dotsMinLevel = 0
    s += [para("목차", 22, accent, bold=True), Spacer(1, 3 * mm), toc]
    if book.get("guide"):
        s += [KeepTogether([Spacer(1, 9 * mm), para("일러두기", 13, accent, bold=True), Spacer(1, 1.5 * mm)]
                           + [para("· " + g, 9.5, soft, leftIndent=8, firstLineIndent=-8) for g in book["guide"]])]

    # 본문
    latin = "LNK" if lang in ("ar", "hi") else "NLK"

    def entry(no, w):
        word = para(w["단어"], 15 if len(w["단어"]) < 14 else 12, ink, "NKL", True, 1.3)  # 오른쪽을 가리면 원문만 남는다
        sound = [para(w["발음"], 10, accent, latin), para(w["품사"], 8, soft)]
        right = [para(w["뜻"], 11.5, ink, bold=True), para(w["예문"], 10.5, ink, "NKL")]
        if w["예문 발음"]:
            right.append(para(w["예문 발음"], 8, soft, latin))
        right.append(para(w["예문 해석"], 9, soft))
        if w["더 알아두기"]:
            right.append(para(w["더 알아두기"], 8.5, accent, spaceBefore=2))
        box = Drawing(9, 9)
        box.add(Rect(0.5, 0.5, 8, 8, fillColor=None, strokeColor=soft, strokeWidth=0.8))
        return Table([[[box, Spacer(1, 3), para(str(no), 7.5, soft)], word, sound, right]], [10 * mm, 44 * mm, 36 * mm, wide - 90 * mm],
                     style=[("VALIGN", (0, 0), (-1, -1), "TOP"), ("LINEBELOW", (0, 0), (-1, -1), 0.5, line),
                            ("LEFTPADDING", (0, 0), (-1, -1), 0), ("RIGHTPADDING", (0, 0), (-1, -1), 6),
                            ("TOPPADDING", (0, 0), (-1, -1), 6), ("BOTTOMPADDING", (0, 0), (-1, -1), 7)])

    no = day = 0
    for li, level in enumerate(levels):
        ws = words[level]
        band = Table([[para(level, 26, white, bold=True, lead=1.2),
                       [para(book.get("level_notes", {}).get(level, ""), 10, white), para(f"단어 {len(ws)}개", 10, white)]]],
                     [52 * mm, wide - 52 * mm],
                     style=[("BACKGROUND", (0, 0), (-1, -1), accent), ("VALIGN", (0, 0), (-1, -1), "MIDDLE"),
                            ("LEFTPADDING", (0, 0), (-1, -1), 12), ("TOPPADDING", (0, 0), (-1, -1), 12), ("BOTTOMPADDING", (0, 0), (-1, -1), 12)])
        band.toc, band.level = (0, f"{level}  ({len(ws)}개)", f"L{li}"), level
        s += [PageBreak(), band]
        for start in range(0, len(ws), day_size):
            day += 1
            chunk = ws[start:start + day_size]
            head = para(f"Day {day}", 13, accent, bold=True, spaceBefore=12, spaceAfter=3)
            head.toc = (1, f"Day {day}  ·  {no + 1}–{no + len(chunk)}번", f"D{day}")
            for i, w in enumerate(chunk):
                no += 1
                row = entry(no, w)
                s.append(KeepTogether([head, row]) if i == 0 else row)

    # 통계와 정보 (뒤표지)
    pos = Counter(re.split(r"[(,·/ ]", w["품사"])[0] for ws in words.values() for w in ws).most_common(7)
    unsure = sum("확인 필요" in w["더 알아두기"] for ws in words.values() for w in ws)

    def bars(items, width=W - 48 * mm):
        top, d = max(n for _, n in items), Drawing(width, 17 * len(items))
        for i, (name, n) in enumerate(items):
            y, full = 17 * (len(items) - 1 - i) + 4, width - 150
            d.add(String(0, y, name, fontName="KR", fontSize=10, fillColor=white))
            d.add(Rect(75, y - 1, max(full * n / top, 2), 9, fillColor=white, strokeColor=None))
            d.add(String(75 + full * n / top + 6, y, f"{n}개 ({n / total:.0%})", fontName="KR", fontSize=9, fillColor=white))
        return d

    info = [("언어", f"{book['lang_ko']} ({native})"), ("수준", f"현재 {book['current']} / 목표 {book['target']}"),
            ("분량", f"단어 {total:,}개, {day}일 (하루 {day_size}개)" + (f", 전체 {total + left:,}개 중 일부" if left else "")), ("급수 기준", book["level_basis"]),
            ("전체 목록", ", ".join(f"{lv} {len(listed(folder, lv)):,}개" for lv in levels if listed(folder, lv))), ("참고 자료", book.get("sources", "")), ("확인 필요", f"{unsure}개" if unsure else ""),
            ("만든 날", book.get("date") or datetime.date.today().isoformat())]
    s += [NextPageTemplate("cover"), PageBreak(), para("단어장 통계", 24, white, bold=True), Spacer(1, 8 * mm),
          para("수준별 단어", 13, white, bold=True), Spacer(1, 2 * mm), bars([(lv, len(words[lv])) for lv in levels]), Spacer(1, 7 * mm),
          para("품사별 단어", 13, white, bold=True), Spacer(1, 2 * mm), bars(pos), Spacer(1, 10 * mm),
          para("단어장 정보", 13, white, bold=True), Spacer(1, 2 * mm),
          Table([[para(k, 9.5, white, bold=True), para(v, 9.5, white)] for k, v in info if v], [26 * mm, W - 74 * mm],
                style=[("LEFTPADDING", (0, 0), (-1, -1), 0), ("VALIGN", (0, 0), (-1, -1), "TOP"), ("TOPPADDING", (0, 0), (-1, -1), 2), ("BOTTOMPADDING", (0, 0), (-1, -1), 2)])]
    if missing:
        sys.exit("오류: 글꼴에 없는 글자 " + " ".join(sorted(missing)))
    out.parent.mkdir(parents=True, exist_ok=True)
    doc.multiBuild(s)
    print(f"저장: {out} (단어 {total}개, {day}일, {doc.page}쪽)")


if __name__ == "__main__":
    if sys.argv[1] == "fetch":
        fetch(sys.argv[2], sys.argv[3:])
    elif sys.argv[1] == "csv":
        import_csv(Path(sys.argv[2]), sys.argv[3:])
    elif sys.argv[1] == "next":
        show_next(Path(sys.argv[2]), int(sys.argv[3]), *sys.argv[4:5])
    else:
        build(Path(sys.argv[2]), Path(sys.argv[3]), "--partial" in sys.argv)
```

주기 전에 표지, 목차, 수준별 첫 쪽, 마지막 쪽을 그림으로 바꾸어(`pdftoppm -r 60 -png`) 깨진 글자와 잘린 글이 없는지 본다. 아랍어와 힌디어는 `-r 200`으로 한 쪽을 크게 보고 글자가 이어지는지, 모음 부호가 제자리에 있는지, 아랍어가 오른쪽에서 왼쪽으로 읽히는지 확인한다.

## 6. 전달하기

PDF를 첨부하고 수준 범위, 급수별 단어 수, 쪽수, 목록의 출처를 두세 문장으로 알린다. `lists/skip.txt`로 뺀 단어가 있으면 개수와 이유도 알린다. 급수 구분이 추정이면 그 점을, `확인 필요`로 적은 단어가 있으면 어떤 단어인지 함께 알린다. 아랍어와 힌디어 PDF는 보고 인쇄하는 용도이며, 그 글자를 복사하거나 검색하면 제대로 되지 않는다고 알린다. 단어를 답변에 다시 늘어놓지 않는다.

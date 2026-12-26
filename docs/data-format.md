# 데이터 형식 (외울래 등 다른 앱에서 다시 쓰기용)

시안(`index.html`)에 들어 있는 데이터를 그대로 뽑아 `docs/data/`에 JSON으로 두었어요.

## episodes.json — 작품과 화

```json
[{
  "id": "pp", "type": "book", "lang": "en",
  "title": "Pride and Prejudice", "titleKo": "오만과 편견",
  "level": "어려움 · B2",
  "narration": {"source": "LibriVox", "reader": "Elizabeth Klett", "url": "https://…mp3", "license": "public domain"},
  "episodes": [{
    "id": "pp:0", "title": "1화 · 네더필드의 소문",
    "sentences": [{"en": "It is a truth…", "ko": "재산이 넉넉한…"}],
    "teaser": "다음 화 예고. …",
    "quiz": {"type": "predict|quiz", "q": "…", "o": ["…","…","…"], "a": 1},
    "sceneCard": {"key": "pp1", "name": "네더필드 파크"},
    "characterCards": [{"key": "mrsb", "name": "베넷 부인", "desc": "…"}]
  }]
}]
```

- `type`이 `predict`인 퀴즈는 다음 화를 들은 뒤 정답을 공개해요.
- 한국어 작품은 `en`이 `null`이고 `ko`에 본문이 있어요.
- 영어 본문은 기억으로 옮긴 첫머리라 구텐베르크 원문과 대조가 필요해요. 한국어 번역은 시안용으로 새로 쓴 거예요.

## glossary.json — 시안 단어장

`{"단어": "뜻"}` 형태예요. 앱은 원형이 없으면 -s, -es, -ed, -ing, -ly를 떼어 다시 찾아요.

## 내 약점(간격 반복) 기록

브라우저에는 `localStorage`의 `listen.words`에 이렇게 저장돼요.

```json
{
  "peeped": {"m": "슬쩍 들여다보았다", "src": "예문", "box": 1, "due": "2026-12-27", "at": 1798255208823},
  "S|Mr. Bennet made no answer.": {"m": "베넷 씨는 아무 대답도 하지 않았다.", "src": "Mr. Bennet made no answer.", "box": 0, "due": "2026-12-26", "at": 1798255208900, "why": "다시 들은 문장"}
}
```

- 키가 `S|`로 시작하면 문장, 아니면 단어예요.
- `box` 0~5, 다음 복습까지 간격은 `[0, 1, 3, 7, 14, 30]`일. "알았어요"면 한 칸 올리고, "다시 볼래요"면 0으로 내려요.
- 상태 표시: box 0 새로 모음, 1~3 익히는 중, 4 이상 외움.
- 듣기 복습(화면 안 보고)은 box를 3까지만 올려요. "외움"은 탭 복습에서만 돼요.
- 자동으로 모이는 경우: 단어를 눌러 넣기, 문장 드래그 번역, 이전 문장 ▶로 다시 듣기, 속도를 낮춘 문장, 화 끝 단어 확인 오답.

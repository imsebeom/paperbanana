# PaperBanana 스킬 (Claude Code)

PaperBanana를 사용하여 학술 삽화(다이어그램, 플롯)를 자동 생성하는 Claude Code 스킬.

## 기능

- 텍스트 설명 → 논문/PPT 품질의 학술 다이어그램 자동 생성
- 5개 에이전트(Retriever, Planner, Stylist, Visualizer, Critic) 기반 반복 개선
- 한글 라벨 지원

## 설치

### Claude Code 스킬로 설치

```
~/.claude/skills/paperbanana/ 에 SKILL.md를 복사
```

### 의존성

```bash
pip install paperbanana
```

- Gemini API 키 필요 (Google AI Studio에서 발급)
- 환경변수 `GOOGLE_API_KEY` 설정

## 사용법

### Claude Code에서

```
/paperbanana 프레임워크 설명 텍스트
```

### Python API

```python
import asyncio
from paperbanana.core.config import Settings
from paperbanana import PaperBananaPipeline, GenerationInput

settings = Settings(
    image_model="gemini-3.1-flash-image-preview",
    refinement_iterations=2,
    output_dir="output/",
)

pipeline = PaperBananaPipeline(settings=settings)
result = asyncio.run(pipeline.generate(
    GenerationInput(
        source_context="설명 텍스트",
        communicative_intent="캡션. 모든 라벨과 텍스트를 한국어로 작성할 것."
    )
))
```

## 참고

- [PaperBanana 원본](https://github.com/dwzhu-pku/PaperBanana)
- [PaperBanana 커뮤니티](https://github.com/llmsresearch/paperbanana)

## 라이선스

MIT

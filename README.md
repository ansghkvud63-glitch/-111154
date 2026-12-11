# content-reference-agent

유튜브 숏츠·인스타 릴스에서 **구도·연출 레퍼런스**를 찾아주는 Claude Code 에이전트.

## 조건
1. 조회수 1000만 이상
2. 해외 영상 우선
3. 구도·연출 관련 댓글이 있는 영상 우선

## 설치

이 저장소를 받은 뒤, 에이전트 파일을 프로젝트나 사용자 폴더에 복사한다.

```bash
# 한 프로젝트에서만 쓰기
cp .claude/agents/content-reference-scout.md <내 프로젝트>/.claude/agents/

# 모든 프로젝트에서 쓰기
cp .claude/agents/content-reference-scout.md ~/.claude/agents/
```

(선택) 유튜브 조회수·댓글을 정확히 가져오려면 YouTube Data API v3 키를 환경변수로 둔다.

```bash
export YOUTUBE_API_KEY=...   # 저장소에 커밋하지 말 것
```

## 사용

Claude Code에서:

```
content-reference-scout 에이전트로 음식 숏츠 레퍼런스 10개 찾아줘
```

## 한계
- 인스타그램은 공개 API로 남의 릴스 조회수를 가져올 수 없어, 웹 페이지에서 확인되는 것만 넣는다.
- API 키 없이 웹 검색만 쓰면 조회수·댓글 확인이 일부 안 될 수 있으며, 그 경우 "미확인"으로 표시한다.

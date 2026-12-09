# TODO — 기술 기회 분석

> ToBig's 26-7 Conference 프로젝트

<!-- 한 줄 소개를 적어주세요. 예: 특허 데이터와 LLM으로 아직 개발되지 않은 기술 기회를 찾는다 -->

## 팀원

| 이름 | GitHub | 담당 |
|---|---|---|
|  | @ | 팀장 |
|  | @ |  |
|  | @ |  |
|  | @ |  |

## 폴더 구조

```
todo/
├── .github/            # 이슈·PR 템플릿
├── configs/            # 실험 설정 파일
├── data/               # ⚠️ git 제외 — 공유 드라이브로 공유
│   ├── raw/            #   수집 원본 (수정 금지)
│   ├── interim/        #   중간 가공
│   └── processed/      #   분석·모델링 입력
├── docs/               # 협업 가이드, 발표용 그림
├── notebooks/          # 탐색·실험 노트북
├── outputs/            # ⚠️ git 제외 — 실행 결과물
├── scripts/            # 실행 스크립트 (수집, 전처리 등)
├── src/todo/           # 재사용 코드
│   ├── collect.py      #   특허 데이터 수집
│   ├── preprocess.py   #   정제·전처리
│   ├── extract.py      #   LLM 기반 정보 추출
│   └── analysis.py     #   네트워크·기회 분석
├── tests/
├── .env.example        # API 키 양식 (실제 키는 .env 에)
├── CONTRIBUTING.md     # 브랜치·커밋·PR 규칙
└── requirements.txt
```

## 시작하기

```bash
git clone https://github.com/tobigs-26-7-conference/todo.git
cd todo

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # .env 를 열어 API 키 입력
```

## 데이터

`data/` 안의 파일은 git에 올리지 않습니다. 공유 드라이브에서 받아 같은 위치에 두세요.

- 공유 드라이브: <!-- 링크 추가 -->
- 데이터 목록·출처: [`data/README.md`](data/README.md)

## 협업 규칙

- 브랜치·커밋·PR 규칙 → [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Git이 처음이라면 → [`docs/GIT_GUIDE.md`](docs/GIT_GUIDE.md)

## 일정

| 기간 | 목표 |
|---|---|
|  |  |

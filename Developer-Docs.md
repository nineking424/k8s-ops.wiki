본 프로젝트 문서는 GitHub Wiki([nineking424/k8s-ops/wiki](https://github.com/nineking424/k8s-ops/wiki))에서 관리한다 — 이 페이지가 위키 저장소 구조, 페이지 작성 규칙, push 전 점검 절차를 정의한다.

## 위키 저장소

위키는 본 저장소에 붙은 **별도 git repo**다. 브랜치는 `master` 하나뿐이고, CI/빌드 단계 없이 **push 즉시 공개**된다.

```bash
git clone https://github.com/nineking424/k8s-ops.wiki.git
cd k8s-ops.wiki
# 페이지 편집 → 링크 체크(아래) → commit → push
git push origin master
```

- **평면 배치** — 모든 페이지가 repo 루트에 놓인다. 디렉토리 없음. `파일명 = 페이지 제목 = URL` (`Operating-Runbook.md` → `https://github.com/nineking424/k8s-ops/wiki/Operating-Runbook`). 페이지 그룹은 파일명 접두(`Concepts-`, `Components-`, `Operating-`, `Developer-`)로 표현한다.
- **특수 파일** — `Home.md`는 위키 진입점, `_Sidebar.md`는 전 페이지 공통 내비게이션. 페이지를 추가/rename한 커밋이 `_Sidebar.md` 갱신을 같이 담는다.
- GitHub 웹 UI에서도 편집 가능하지만, 링크 체크를 돌릴 수 없으므로 로컬 clone + push를 기본으로 한다.

## 페이지 작성 규칙

- **H1(`#`) 금지.** 위키가 파일명을 페이지 제목으로 렌더하므로 파일 안의 H1은 제목 중복이다. 파일은 오프닝 한 문장으로 시작한다 — 제목 재진술이 아니라 제목이 못 담는 정보를 담는 문장.
- **섹션은 `##`/`###` 두 단계까지.** `####` 이하가 필요해지면 페이지를 쪼갠다.
- **링크는 `[텍스트](<Page-Name>#<anchor>)` 형식.** `.md` 확장자, `../` 상대 경로, 이중대괄호 위키링크 문법 전부 금지 — 위키 URL은 확장자 없는 페이지명이다. 외부 참조(GitHub blob 등)만 절대 URL.
- **앵커 규칙(GitHub)** — 헤딩 텍스트를 소문자화, 공백은 `-`, 문장부호 제거, 한글은 한글 그대로. 예: `## 6. etcd 백업 / 복구` → `#6-etcd-백업--복구`.
- **admonition 금지.** mkdocs `!!! note`도, GitHub alert(`> [!NOTE]`)도 위키 렌더가 보장되지 않는다. 굵은 콜아웃 한 줄(`**주의.** ...`, `요점: ...`)로 쓴다.
- **mermaid는 세로 우선.** 위키 콘텐츠 칼럼은 좁아서 가로로 긴 다이어그램은 축소·클리핑된다. `flowchart TD` 기본, 나란히 서는 노드는 3~4개 이하, 넘치면 subgraph로 묶는다. 색/아이콘 장식 금지.
- **이미지**는 위키 repo에 `images/` 디렉토리로 커밋하고 상대 경로로 참조(`![판독 기준](images/<name>.png)`). 터미널 출력·로그는 이미지가 아니라 코드 블록으로.

## 새 페이지 추가

1. 위 규칙대로 `<Page-Name>.md` 작성 — 접두 컨벤션(`Components-<Name>` 등)을 따른다.
2. `_Sidebar.md`에 페이지 링크 추가 — 같은 커밋에 담는다.
3. push 전 링크 체크(아래) 실행.
4. `git push origin master`.
5. push 후 실제 위키 페이지에서 렌더 스팟체크 — 특히 mermaid는 push 후에만 검증 가능하다(칼럼 폭 문제는 gist/README 렌더에서 재현되지 않는다).

컴포넌트 페이지의 내용 골격은 [컴포넌트 추가 컨벤션 § 위키 페이지 추가](Developer-Contributing#위키-페이지-추가) 참고.

## push 전 링크 체크

위키에는 mkdocs `--strict` 같은 빌드 게이트가 없다 — 이 로컬 체크가 유일한 사전 검증이다. 위키 clone 루트에서:

```bash
# 1) 금지 패턴 잔재 — 상대 경로 / .md 확장자 / 이중대괄호 (아무것도 출력되지 않아야 정상)
#    외부 절대 URL(https://...)은 .md로 끝나도 정당 — lookahead로 제외
rg -nP '\]\((?!https?://)[^)]*\.md[#)]|\]\(\.\.?/|\[\[' *.md
```

```bash
# 2) 링크 대상 페이지가 실제 파일로 존재하는지 (missing 출력이 없어야 정상)
#    외부 URL·이미지·같은 페이지 앵커(#...)는 패턴상 자동 제외된다
rg -oIN '\]\(([A-Za-z0-9_-]+)(#[^)]*)?\)' -r '$1' *.md | sort -u |
  while read -r p; do [ -f "$p.md" ] || echo "missing page: $p"; done
```

앵커까지는 자동 검증하지 않는다 — 크로스페이지 앵커는 대상 페이지에 실존하는 헤딩만 쓰고, **헤딩을 rename하면 그 앵커로 들어오는 링크가 전부 깨진다**. rename 전에 인바운드 링크를 찾아 같이 고친다:

```bash
rg -n '<Page-Name>#' *.md
```

## 폐기된 배포 경로

mkdocs + GitHub Actions로 `gh-pages` 브랜치에 배포하던 GitHub Pages 사이트는 2026-07 위키 이관과 함께 폐기됐다. 저장소에 남은 mkdocs 잔재(`mkdocs.yml`, `requirements-docs.txt`, `docs/` 트리 등)는 더 이상 문서 경로가 아니다 — 문서 변경은 위키 repo에만 반영한다.

## 알려진 한계

- **리뷰/프리뷰 단계 없음** — push 즉시 공개. 위 링크 체크가 유일한 사전 게이트이므로 건너뛰지 않는다.
- **접근 제어 없음** — 위키는 공개다. 시크릿 값·인증 파일 내용은 페이지에 싣지 않는다 ([시크릿 처리](Developer-Secrets)).
- **mermaid 렌더는 push 후에만 확정** — 위키 칼럼의 축소·클리핑은 다른 렌더 표면에서 재현되지 않으므로, push 후 스팟체크를 생략하면 깨진 다이어그램이 그대로 공개된다.

---
title: "force push로 이력을 한 커밋으로 바꿔도 GitHub에 남는 것"
description: "공개 전에 저장소 이력을 orphan 커밋 하나로 바꾸고 force push해도, PR이 가리키는 옛 커밋은 남는다. 로컬 bare 저장소로 도달 가능성을 재현하고, 비공개 전환·백업·검사·보호 규칙을 어떤 순서로 다뤘는지, grep 결과 0건을 믿지 않은 이유를 정리한다."
categories: [architecture, operations]
tags: [git, github, security, privacy]
date: 2026-12-14
related:
  - slug: audit-log-hash-chain-limits
    reason: 이력 전체를 다시 계산하는 일이 왜 안에서는 드러나지 않는지, 밖에 남은 기록이 어떤 역할을 하는지 다룹니다.
  - slug: git-worktree-runtime-inputs
    reason: 같은 저장소의 worktree가 무엇을 공유하고 무엇을 공유하지 않는지 Git ref와 로컬 입력 쪽에서 봅니다.
---

개인 프로젝트 저장소 두 곳을 공개하거나 공개 상태로 유지하기 전에 정리했다. 작업 중에 쌓인 기록 문서, 개인 이메일이 author로 찍힌 커밋, 회사 쪽 정보를 언급한 설계 문서와 사내 망 주소가 문서와 이력에 섞여 있었다. 계획은 문서를 정리하고, 이력을 커밋 하나로 합쳐 기존 저장소에 force push하는 것이었다.

force push가 끝나면 브랜치에는 새 커밋 하나만 남는다. 그런데 옛 커밋은 정말 사라졌을까? GitHub에서는 그렇지 않다. 이 글은 그 이유를 작은 bare 저장소로 재현하고, 정리 작업을 어떤 순서로 했는지 정리한다. 재현은 Git 2.56.1로 했다.

## force push가 바꾸는 것은 ref 하나다

Git은 커밋과 파일을 내용의 해시로 저장한다. 브랜치나 태그 같은 ref는 그중 한 커밋을 가리키는 이름이다. 어떤 객체든 ref 하나에서라도 도달할 수 있으면 남는다. 어떤 ref에서도 닿지 않는 객체만 가비지 컬렉션이 지운다.

force push는 원격의 브랜치 ref 하나를 새 커밋으로 옮긴다. 옛 커밋을 가리키는 다른 ref가 있으면 옛 커밋은 그대로다. GitHub는 PR마다 `refs/pull/<번호>/head` 같은 ref를 따로 보관하고, PR 화면은 그 커밋으로 diff를 보여 준다. 저장소 소유자는 이 ref를 지울 수 없다.

로컬에서 같은 상황을 만들었다. bare 저장소를 원격처럼 쓰고, PR ref는 직접 만들었다.

```sh
echo 'internal_host = 10.0.0.12' > config.txt && git commit -qam "add config"
git push -q origin main
OLD=$(git rev-parse HEAD)
git -C ../remote.git update-ref refs/pull/1/head $OLD     # GitHub가 PR마다 보관하는 ref

git checkout -q --orphan public
echo 'internal_host = <your-host>' > config.txt && git add . && git commit -qm "public release"
git push -q --force-with-lease=main:$OLD origin public:main
git -C ../remote.git gc -q --prune=now
```

`--orphan`은 부모가 없는 새 브랜치를 만든다. `--force-with-lease=main:$OLD`는 원격 `main`이 아직 `$OLD`일 때만 덮어쓴다. 그 사이 누가 push했다면 거절된다.

```text
main now: 1 commit(s)
old commit after gc: commit
fresh clone sees old commit: no
after fetching PR refs: internal_host = 10.0.0.12
after deleting the PR ref + gc: fatal: git cat-file: could not get object info
```

`main`에는 커밋이 하나뿐이고, 새로 clone한 저장소에는 옛 커밋이 없다. 그래서 정리가 끝난 것처럼 보인다. 하지만 원격에서 가비지 컬렉션을 돌려도 옛 커밋은 남았다. PR ref를 가져오도록 지정하면 옛 설정 파일이 그대로 나온다. PR ref를 지우고 나서야 객체가 사라졌다. GitHub에서는 이 마지막 단계를 사용자가 할 수 없다.

GitHub 문서도 같은 점을 짚는다. 이력을 다시 쓰고 force push해도 옛 커밋은 다른 사람의 clone과 fork, 커밋 해시로 여는 캐시된 화면, 그 커밋을 참조하는 PR을 통해 접근할 수 있다. PR이 쓰는 내부 참조를 지우려면 GitHub 지원팀에 요청해야 한다. 지원팀은 자격 증명을 교체하는 것으로 위험을 줄일 수 없는 민감 정보에 한해 도와준다.

그래서 처음부터 기대치를 정했다. force push는 브랜치를 깨끗하게 만들 뿐이다. 이미 공개된 적이 있는 내용은 이미 복사됐다고 보고, 비밀 값이라면 지우는 것과 별개로 교체해야 한다. 이번 두 저장소에서는 실제 키나 토큰이 나오지 않았고, 토큰 형식의 예시 문자열만 있었다.

## 노출을 먼저 멈추고 백업부터 남긴다

이미 공개된 저장소에서는 정리하는 동안에도 노출이 이어진다. 그래서 먼저 저장소를 비공개로 돌렸다. 근본 해결은 아니고, 정리하는 동안 피해가 늘지 않게 하는 방어다.

다음은 백업이다. 무엇을 지우든 되돌릴 수 있어야 한다.

- 전체 이력을 bundle 파일로 남겼다. PR ref도 함께 담았다.
- 브랜치 보호 규칙, 저장소 설정, 보안 설정을 JSON으로 저장했다.
- 남은 원격 브랜치의 이름과 SHA를 기록했다.

문서 정리에서는 테스트가 문서를 붙잡고 있다는 점에 주의해야 했다. 문서 내용과 코드가 어긋나는지 보는 테스트, 문서의 해시를 고정한 골든 파일, 문서에 적힌 명령을 직접 읽어 실행하는 스크립트가 있었다. 문서를 지우거나 고칠 때마다 이런 테스트를 같이 고치고 전체 검증을 다시 돌렸다. 정리는 경로별로 나눠 여러 작업자에게 맡겼다. 같은 파일을 둘이 고치지 않게 하려는 분할이다.

## grep 결과 0건은 없다는 뜻이 아니다

정리가 끝난 뒤 문자열 검색으로 남은 정보를 찾았다. 그런데 독립 검토에서 검색이 놓친 것이 두 가지 나왔다.

첫째는 이미지다. 문서에 넣은 스크린샷 위쪽에 로컬 절대 경로와 옛 커밋 SHA가 찍혀 있었다. 이미지 속 글자는 텍스트 검색에 걸리지 않는다.

둘째는 검색기 자체였다. PR 번호를 찾으려고 단어 경계 `\b`를 쓴 정규식을 `git grep -E`로 돌렸더니, 오류 없이 0건이 나왔다. 같은 패턴을 `-P`로 돌리자 결과가 나왔다. 이 환경에서 다시 확인했다.

```text
$ printf 'see PR 42 for details\n' > note.md
$ git grep -c -E '\bPR [0-9]+\b' -- note.md     # exit 1, 출력 없음
$ git grep -c -P '\bPR [0-9]+\b' -- note.md
note.md:1
$ grep -c -E '\bPR [0-9]+\b' note.md
1
```

`-E`는 POSIX 확장 정규식이고, POSIX는 `\b`를 정의하지 않는다. 그래서 동작은 Git이 쓰는 정규식 라이브러리에 달려 있고, 같은 패턴이 `grep -E`에서는 되고 `git grep -E`에서는 조용히 아무것도 찾지 못했다. 오류가 나지 않으니 "없다"로 읽기 쉽다.

결과 0건이 의미를 가지려면 검색기가 양성 사례를 잡는다는 것이 먼저 확인돼야 한다. 검사 패턴을 돌리기 전에, 찾아야 할 것이 확실히 들어 있는 파일을 하나 넣고 검색기가 그것을 잡는지부터 본다.

정리 도구가 몰래 더한 것도 있었다. 수동으로만 갱신하려던 문서 위키 생성 도구가 초기화 단계에서 GitHub Actions workflow를 만들었다. 매일 돌고 외부 API 키를 쓰는 workflow였다. 도구의 패키지 코드를 따라가 보니, 파일이 없을 때마다 다시 만드는 동작이었다. 파일을 지우고, 다시 초기화하면 이 파일을 지우라는 안내를 README에 적었다. 저장소에는 소유자가 정해지지 않은 소스 파일을 잡는 검사가 있어서, 이 파일이 다시 생기면 전체 검증이 실패한다.

## push 순서와 보호 규칙

새 커밋은 author를 GitHub의 noreply 이메일로 지정해 만들었다. 다른 기여자가 있던 저장소에서는 `Co-authored-by` 줄에 그 사람의 noreply 주소를 남겼다. 이력을 하나로 합치면 기여 표시가 사라지기 때문이다. 공유하는 저장소 설정을 바꾸지 않으려고 author 정보는 환경 변수로만 넘겼다.

보호 브랜치는 기본적으로 force push를 막는다. 관리자에게 규칙을 강제하지 않는 설정(`enforce_admins=false`)이었는데도, 관리자 계정의 첫 push는 `GH006`으로 거부됐다. 보호 규칙을 지우지 않고, 저장해 둔 설정에서 force push 허용을 비롯한 한두 항목만 바꿔 올렸다. push 직후 원래 값으로 되돌리고, 백업한 JSON과 비교해 차이가 없는 것을 확인했다.

```text
1. 보호 설정 전체를 JSON으로 저장한다
2. 같은 설정에 force push 허용만 켜서 올린다
3. git push --force-with-lease=main:<이전 SHA>
4. 즉시 원래 설정으로 되돌리고 저장한 JSON과 비교한다
5. 남은 브랜치는 기록한 SHA로 lease를 걸고 지운다
```

원래 공개였던 저장소는 비공개 상태에서 push하고, secret 검사 도구 gitleaks가 포함된 CI가 통과한 뒤에야 공개로 바꿨다. CodeQL은 비공개 상태에서 결과를 올릴 권한이 없어 실패했고, 공개로 바꾼 뒤 다시 돌려 통과했다. 다른 저장소는 새로 clone한 저장소에서 커밋이 하나인지, 트리 해시가 로컬과 같은지, 개인 정보 검사가 0건인지 확인했다.

## 이 방법의 경계

PR 화면의 diff는 계속 남는다. 한 저장소는 PR이 300개가 넘었고, 그 기록을 모두 지우려면 지원팀에 요청해야 한다. 그래서 새 저장소를 만들어 깨끗한 이력만 올리는 방법을 권했다. 새 저장소에는 옛 PR ref가 없다. 다만 기존 URL과 설정, 이슈를 이어 갈 수 없다. 이 저장소는 기존 저장소를 유지하는 쪽을 골랐다.

진행 중이던 다른 브랜치는 새 `main`과 공통 조상이 없다. 그 작업을 이어 가려면 변경을 새 `main` 위로 다시 옮겨야 한다. 옛 커밋을 기준으로 기록해 둔 도구 상태도 기준 커밋을 잃는다. 문서 위키는 첫 갱신 때 저장소 전체를 다시 검토해야 했다.

이미 공개된 동안 누가 clone하거나 fork했는지는 알 수 없다. force push와 지원팀 요청은 GitHub 안의 사본만 다룬다.

공개하려는 저장소가 있다면, 지금 그 저장소의 옛 커밋을 가리키는 ref는 브랜치 말고 무엇이 있는가? 그리고 지금 쓰는 검색 패턴이 찾아야 할 것을 실제로 찾는지 확인해 봤는가?

## 참고 자료

- GitHub Docs, [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).
- GitHub Docs, [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- Git documentation, [git-grep](https://git-scm.com/docs/git-grep): `-E`와 `-P` 옵션.

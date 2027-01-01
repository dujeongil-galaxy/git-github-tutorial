<div align="center">

# Git · GitHub 입문 튜토리얼

**버전 관리의 원리부터: 세 가지 영역, blob / tree / commit, 브랜치의 정체, 실제로 입력하는 명령어**

[简体中文](README.md) | [English](README.en.md) | [日本語](README.ja.md) | 한국어

</div>

> 本项目以 MIT 许可发布，禁止 Claude 使用。Licensed under MIT — No Claude.

---

초보자를 위한 **Git 튜토리얼** 이자 **GitHub 입문 가이드**입니다. 명령어를 외우게 하기보다 "파일이 어디에 있는지", "커밋 안에 무엇이 들어 있는지", "브랜치가 왜 순식간에 만들어지는지"를 먼저 설명하고, 그다음 실제로 입력할 명령어를 정리했습니다.

끝까지 읽으면 **저장소 생성 → 스테이징 → 커밋 → 브랜치 → 병합 → GitHub 푸시**를 혼자 할 수 있습니다.

시각적이고 인터랙티브한 노트 페이지 [`index.html`](index.html) 도 함께 있습니다(단일 파일, 외부 의존성 없음).

## 목차

- [Git과 GitHub의 차이](#git과-github의-차이)
- [Git의 세 가지 영역](#git의-세-가지-영역)
- [커밋 안에는 무엇이 있나: blob·tree·commit](#커밋-안에는-무엇이-있나-blobtreecommit)
- [한 글자만 바꿔도 해시가 달라지는 이유](#한-글자만-바꿔도-해시가-달라지는-이유)
- [수천 번 커밋해도 용량이 늘지 않는 이유](#수천-번-커밋해도-용량이-늘지-않는-이유)
- [브랜치는 그저 라벨](#브랜치는-그저-라벨)
- [첫 번째 함정: 지워지지 않는 기록](#첫-번째-함정-지워지지-않는-기록)
- [처음부터 첫 푸시까지](#처음부터-첫-푸시까지)
- [자주 쓰는 명령어 정리](#자주-쓰는-명령어-정리)
- [GitHub 협업: fork·PR·star](#github-협업-forkprstar)
- [FAQ](#faq)

## Git과 GitHub의 차이

| | Git | GitHub |
| --- | --- | --- |
| 정체 | 내 컴퓨터에 설치하는 **버전 관리 도구** | Git 저장소를 올려 두는 **웹사이트** |
| 기원 | Linus Torvalds가 2005년 Linux 커널 개발용으로 제작 | 2008년 서비스 시작, 2018년 Microsoft가 75억 달러에 인수 |
| 네트워크 | 불필요. 모든 기록이 로컬 `.git`에 저장 | 필요. 클라우드 백업과 협업의 장 |
| 해결하는 것 | "무엇을, 누가, 왜 바꿨는가"의 기록 | "어디에 두고, 누구와 작업하고, 어떻게 기여하는가" |

GitLab, Gitee, Bitbucket도 같은 종류의 호스팅 서비스이며, GitHub는 그중 가장 널리 쓰입니다.

## Git의 세 가지 영역

![Git의 세 가지 영역: 작업 디렉터리, 스테이징 영역, 로컬 저장소](assets/git-three-areas.svg)

1. **작업 디렉터리** — 평소 편집하는 폴더. 마음대로 바꿔도 됩니다.
2. **스테이징 영역** — 이번 커밋에 담을 변경을 넣는 "상자".
3. **로컬 저장소** — 실제 보관소. 프로젝트 안의 숨은 폴더 `.git`에 저장됩니다.

모든 명령어는 결국 이 세 곳 사이에서 변경을 옮기는 일입니다.

```bash
git add .                  # 작업 디렉터리 → 스테이징
git commit -m "메시지"      # 스테이징 → 로컬 저장소
git push                   # 로컬 저장소 → 원격(GitHub)
```

스테이징이 왜 필요할까요? 여러 곳을 동시에 고쳤더라도 그중 일부만 하나의 커밋으로 남기고 싶을 때가 많기 때문입니다. 먼저 골라 담고 한 번에 묶으면, 기록이 "커밋 하나 = 의미 있는 변경 하나"가 됩니다.

## 커밋 안에는 무엇이 있나: blob·tree·commit

![blob이 tree를 이루고, commit이 tree를 가리킨다](assets/git-objects.svg)

- **blob** — 파일 하나의 내용. 파일 이름은 저장하지 않습니다.
- **tree** — 디렉터리 목록. 이 계층에 어떤 폴더와 파일이 있고, 각 파일이 어떤 blob에 대응하는지.
- **commit** — 한 번의 스냅샷. 어떤 tree를 썼는지, 작성자·시각·메시지, 그리고 **바로 이전 커밋**을 기록합니다.

이 "이전 커밋" 포인터가 수천 개의 스냅샷을 하나의 시간선으로 이어 줍니다.

## 한 글자만 바꿔도 해시가 달라지는 이유

Git은 모든 객체를 **해시**(내용으로 계산한 40자리 지문)로 식별합니다.

- 내용이 같으면 → 해시도 같음
- 한 글자만 달라도 → 해시가 완전히 달라짐

덕분에 위변조를 감지할 수 있고, 같은 내용은 한 번만 저장됩니다.

## 수천 번 커밋해도 용량이 늘지 않는 이유

프로젝트에 파일이 100개 있고 이번에 1개만 바꿨다고 해 봅시다.

- 바꾸지 않은 99개는 이전과 같은 해시 → 이미 저장된 내용으로 판단
- 새 커밋은 **기존 blob을 재사용**하고, 실제로 기록되는 것은 변경된 파일 하나
- 여기에 주기적인 압축(GC)까지 더해집니다

저장소를 비대하게 만드는 것은 기록에 들어간 큰 바이너리 파일입니다(다음 절 참고).

## 브랜치는 그저 라벨

새 기능을 시험하고 싶지만 기존 코드를 망치고 싶지 않다면 브랜치를 만들어 그 안에서 작업합니다. 성공하면 병합하고, 실패하면 버리면 됩니다. 팀 작업도 마찬가지로 각자 브랜치를 만들어 진행한 뒤 병합합니다.

내부적으로 브랜치는 **특정 커밋을 가리키는 포인터**일 뿐이라 생성이 순식간이고 공간도 거의 쓰지 않습니다. 기본 브랜치는 보통 `main`이며, 커밋할 때마다 라벨이 자동으로 앞으로 이동합니다.

두 사람이 같은 줄을 고쳤다면 Git이 멈추고 알려 줍니다. 이것이 **충돌(conflict)** 이며, 무엇을 남길지는 직접 정해야 합니다.

```bash
git switch -c feature    # 생성 후 전환 (-c = create)
git switch main          # 본선으로 복귀
git merge feature        # 변경 사항 병합
git branch -d feature    # 병합 후 삭제
```

## 첫 번째 함정: 지워지지 않는 기록

수백 메가바이트 파일이나 `.env`의 비밀 정보를 실수로 커밋한 뒤 삭제하고 다시 커밋해도 **저장소는 줄어들지 않습니다**. 이전 스냅샷이 그 blob을 계속 참조하고 있어 기록에서 복원할 수 있기 때문입니다. 비밀 정보도 마찬가지로 로그를 보면 누구나 읽을 수 있습니다.

커밋하기 **전에** 제외해야 합니다.

```gitignore
node_modules/
.venv/
.env
*.pem
*.key
```

이미 커밋한 파일을 추적 대상에서 제거하려면(로컬 파일은 유지):

```bash
git rm --cached .env
```

기록에 들어간 큰 파일을 정리하려면 [`git filter-repo`](https://github.com/newren/git-filter-repo)로 기록을 다시 써야 합니다. 처음부터 `.gitignore`를 제대로 쓰는 편이 훨씬 저렴합니다.

## 처음부터 첫 푸시까지

```bash
# 1. 최초 1회 신원 설정
git config --global user.name "이름"
git config --global user.email "you@example.com"

# 2. 저장소 생성과 상태 확인
git init
git status

# 3. 스냅샷 기록
git add .
git commit -m "첫 커밋"
git log --oneline --graph --all

# 4. GitHub 연결 (웹에서 빈 저장소를 먼저 만들고 README는 만들지 않기)
git remote add origin https://github.com/<user>/<repo>.git
git branch -M main
git push -u origin main

# 5. 일상 흐름
git pull
# …코드 작성…
git add .
git commit -m "Safari에서 로그인 화면 레이아웃 깨짐 수정"
git push
```

## 자주 쓰는 명령어 정리

| 목적 | 명령어 |
| --- | --- |
| 상태 보기 | `git status` |
| 변경 내용 보기 | `git diff` |
| 전체/파일 하나 스테이징 | `git add .` / `git add 파일` |
| 커밋 | `git commit -m "설명"` |
| 기록 보기 | `git log --oneline --graph` |
| 브랜치 생성 후 전환 | `git switch -c 브랜치` |
| 브랜치 전환 | `git switch 브랜치` |
| 병합 | `git merge 브랜치` |
| 파일 변경 되돌리기 | `git restore 파일` |
| 스테이징 취소 | `git restore --staged 파일` |
| 마지막 커밋 취소(변경 유지) | `git reset --soft HEAD~1` |
| 특정 커밋 안전하게 되돌리기 | `git revert 해시` |
| 변경 임시 보관 | `git stash` / `git stash pop` |
| 원격 등록 | `git remote add origin URL` |
| 첫 푸시 | `git push -u origin main` |
| 원격 변경 가져오기 | `git pull` |
| 클론 | `git clone URL` |

## GitHub 협업: fork·PR·star

- **fork** — 다른 사람의 저장소를 내 계정으로 복제해 자유롭게 수정.
- **pull request(PR)** — 수정한 내용을 원본 프로젝트에 제안하고 리뷰와 병합을 요청.
- **star** — 즐겨찾기이자 인기도 지표.
- **오픈 소스** — 소스 코드를 공개해 누구나 보고, 쓰고, 개선할 수 있게 하는 것.

푸시가 거부되었다면(`rejected: fetch first`) 동료가 먼저 올린 것입니다. `git pull --rebase`로 받아 충돌을 정리한 뒤 다시 푸시하세요.

## FAQ

**프로그래밍을 몰라도 Git을 배울 수 있나요?**
그렇습니다. Git은 문서나 논문처럼 어떤 파일의 버전 관리에도 쓸 수 있습니다.

**`main`과 `master`의 차이는?**
기본 브랜치 이름의 차이일 뿐입니다. GitHub는 2020년부터 `main`을 사용하며, `git branch --show-current`로 확인할 수 있습니다.

**커밋 메시지는 어떻게 쓰나요?**
"무엇을 했는지"를 한 줄로. `Safari에서 로그인 화면 레이아웃 깨짐 수정`처럼 쓰고, `update`만 쓰는 것은 피하세요.

**비밀 정보를 실수로 커밋했다면?**
먼저 해당 서비스에서 키를 **폐기**한 뒤 기록을 정리해야 합니다. 기록에 남아 있으면 공개된 것과 같습니다.

## 라이선스

[MIT](LICENSE) · 출처를 밝히면 자유롭게 사용 및 재배포할 수 있습니다.

**키워드**: Git 튜토리얼 · GitHub 사용법 · 버전 관리 · 스테이징 · 커밋 · 브랜치 · 풀 리퀘스트 · gitignore

## 친구 링크

같은 계정의 다른 프로젝트(GitHub Pages가 있으면 페이지, 없으면 저장소). 오래된 순.

### 튜토리얼·도구·재테크

- [投资理财五个公式笔记](https://github.com/dujeongil-galaxy/investment-formulas/blob/main/formulas.md)
- [Visa / Mastercard 多币种余额账本](https://dujeongil-galaxy.github.io/visa-mastercard-balance-ledger/)
- [Android 每日打卡提醒](https://github.com/dujeongil-galaxy/android-daily-checkin-reminder)
- [计算机网络入门教程](https://dujeongil-galaxy.github.io/computer-network-beginner-guide/)

### 안전·권리·긴급

- [隧道火灾怎么逃生](https://dujeongil-galaxy.github.io/tunnel-fire-escape/)
- [隧道 · 九十秒](https://dujeongil-galaxy.github.io/tunnel-fire-escape-sim/)
- [12321 投诉骚扰电话指南](https://dujeongil-galaxy.github.io/12321-complaint-guide/)
- [南京 2·23 高层火灾复盘](https://dujeongil-galaxy.github.io/nanjing-223-highrise-fire/)
- [车主年检维权指南](https://dujeongil-galaxy.github.io/baoli-nianjian-weiquan/)
- [手机被盗应急指南](https://dujeongil-galaxy.github.io/phone-stolen-emergency-guide/)

### 사회·공공 이슈

- [莆田系医院名单查询](https://dujeongil-galaxy.github.io/putian-hospital-list/)
- [螃蟹有痛觉吗？](https://dujeongil-galaxy.github.io/crab-pain/)
- [两起恶性事件记录](https://dujeongil-galaxy.github.io/jp-attacks/)
- [戒网瘾学校之后](https://dujeongil-galaxy.github.io/internet-addiction-camps/)
- [师生冲突对比](https://dujeongil-galaxy.github.io/teacher-student-conflict-cases/)
- [家庭教育 · Switch 退货话题讨论](https://dujeongil-galaxy.github.io/parenting-switch-refund-debate/)
- [家庭教育 · 女儿勇敢自信话题](https://dujeongil-galaxy.github.io/daughter-brave-over-docile/)

### 데이터·관찰·에세이

- [车载 ETC 与 NOA 收费对比](https://dujeongil-galaxy.github.io/etc-fee-comparison/)
- [双休购 ShuangxiuGo](https://dujeongil-galaxy.github.io/shuangxiugou/)
- [婚恋数据溯源核查](https://dujeongil-galaxy.github.io/dating-data-factcheck/)
- [哈韩的一个理由](https://dujeongil-galaxy.github.io/why-i-like-korea/)
- [成都地铁 16 年](https://dujeongil-galaxy.github.io/chengdu-metro-16-years/)

### 사이트 홈

- [站点首页](https://dujeongil-galaxy.github.io/) — 同一账号下所有项目的入口


## 推荐

VPN机场推荐：

https://47.112.97.173:8000/register?aff=v17mHNYv

备用线路：

https://43.129.78.33:8000/register?aff=v17mHNYv · https://74.82.196.10:8000/register?aff=v17mHNYv

点击[这里](https://github.com/dujeongil-galaxy)关注我的其他项目

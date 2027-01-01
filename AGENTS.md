# sns-app

## 共通 skill の読み替え

- レビューの手順: `.claude/skills/review-pr/SKILL.md`
- 手元の検査: `task ci:fast`
- macOS では `task ci:fast` の2段が落ちる。`sdk57-candidate` は `/usr/bin/cp` が無く、`d4-runtime` は `/proc/sys/kernel/random/boot_id` が無いためで、`main` でも同じ。`sdk57-candidate` が落ちると `broker-probes` から `g3-trial` までが走らないので、残りの段は `bash .github/ci/run.sh <段の名前>` で1段ずつ流す。この2段が見る所を直す PR は、2段を Linux で流す。GitHub の `gates` が止まっている間は、CI では確かめられない
- macOS に `bwrap` が無いと、`broker-probes` は実行の検査を、`d4-runtime` は型の検査を飛ばすので、見る所を直す PR は `bwrap` が使える Linux でも流し、飛ばしていない事を確かめる
- 教材を直す PR は、受領証の検査を `CI_EVENT_NAME=pull_request CI_PR_BASE_SHA=$(git merge-base origin/main HEAD) bash .github/ci/run.sh material-receipts` で流す
- PR の base: `main`
- `self-review` の投稿: 判定の投稿は `.claude/skills/review-pr/SKILL.md` の「bot のレビューの扱い」に従い、依頼者に許可を聞かずに出す。`self-review` の「頼まれた時だけ投稿する」は、判定の投稿に当てない。指摘の報告は依頼者に渡せば足りる。投稿していなくても、判定と `self-review` の「Ready とマージの前の確かめ」がそろえば Ready に進んでよい
- `self-review` と `pr-self-comment` は、社内の共通の手順の写し。直す時は、写し元も同じ内容に直す

## GitHub Project での作業管理

- この repo のボードの設定は `.github/scrum-board.yml` にある
- 手順は global skill `scrum-board` に従う

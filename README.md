# version-control

# Git バージョン管理 第2回

## 1. コミット履歴

ここに git log --oneline の結果を貼り付ける
3e090ad Add practice report
a65d597 Update profile section
a4d08c5 Initial commit

## 2. 変更内容

ここに git show の結果を貼り付ける
commit a65d5979efbdfcb2ad68bb25a35c9091c7e38db0 (HEAD -> main)
Author: hasegwa2525 <haruto.hasesp0604@gmail.com>
Date:   Fri Nov 20 11:59:56 2026 +0900

    Update profile section

diff --git a/.gitignore b/.gitignore
new file mode 100644
index 0000000..0bef45c
--- /dev/null
+++ b/.gitignore
@@ -0,0 +1 @@
+memo.txt
\ No newline at end of file
diff --git a/Untitled-1.txt b/Untitled-1.txt
PS C:\Users\version-control> 
PS C:\Users\version-control> git show | clip
PS C:\Users\version-control> git log --oneline
a65d597 (HEAD -> main) Update profile section
a4d08c5 (origin/main, origin/HEAD) Initial commit
PS C:\Users\version-control> git add README.md
>> git commit -m "Add practice report"
[main 3e090ad] Add practice report
 1 file changed, 34 insertions(+), 1 deletion(-)
PS C:\Users\version-control> git log --oneline
3e090ad (HEAD -> main) Add practice report
a65d597 Update profile section
a4d08c5 (origin/main, origin/HEAD) Initial commit
PS C:\Users\version-control> git show
commit 3e090ad999d857c54b43852c5f959ee277b4265b (HEAD -> main)
Date:   Fri Nov 20 12:06:23 2026 +0900

    Add practice report

diff --git a/README.md b/README.md
index 11c72e6..006a3f5 100644
--- a/README.md
+++ b/README.md
@@ -1 +1,34 @@
-# version-control
\ No newline at end of file
+# version-control
:
#自己紹介サイト
　学んだこと
    ・gitの基本操作
    ・ブランチ作成
    ・マージ
    ・コンクリ解消





















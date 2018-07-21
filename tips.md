## 既存プロジェクトをローカルレポジトリから追加
1. 既存プロジェクトをローカルで作成し、git init, git add, git commitを実行する
2. git remote -v でリモートレポジトリが紐付いていないか確認する
3. githubでプロジェクトを作成する
4. git remote add origin https://github.com/owner_name/repository.git
   - 複数アカウントを持っている場合以下で修正(.sshに複数設定を持っている場合...後述)
     - git remote set-url origin keyword:owner_name/repository.git
5. git push origin master
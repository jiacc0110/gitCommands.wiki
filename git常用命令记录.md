#克隆分支代码
git clone -b [分支名称] [分支地址]

git add [file1] [file2]

git commit -m [messages]

git push

git cherry-pick [commitId]  把commit合并到其他分支

git checkout [branchName] 切换到branchName

git reset --hard [commitId] 版本恢复到 commitId的版本 不保留历史版本

git revert  版本恢复到commitId的版本 保留历史版本

git push origin release_push_feature 本地分支push到远程
<h1>git与github的基本使用</h1>
<pre>

1.创建项目目录
2.设置用户
  git config --global user.name shuyvmuge
  git config --global user.email 1358644335@qq.com
3.初始化
  git int
4.编辑项目
  添加项目
    git add . (.表示添加所用文件)
  提交
    git commit -m '注释'
5.远程
  创建密钥
    ssh-keygen -t rsa -C "1358644335@qq.com"
  在github上添加公钥
  在github上创建一个git仓库
  关联远程仓库
    git remote add origin git@github.com:shuyvmuge/xxxx.git (git remote rm origin 删除关联库)
    或者
    git remote add origin https://github.com/shuyvmuge/xxxx.git
  推送到远程仓库
    git push -u origin master

其他操作：
1.克隆项目
  git clone https://github.com/shuyvmuge/xxxx.git
2.git log (查看提交历史，以便确定要回退到哪个版本)
3.git reflog (查看命令历史，以便确定要回到未来的哪个版本)
4.版本回退
  git reset --hard HEAD^ (回退到上一个版本)
  git reset --hard HEAD^^ (回退到上上个版本)
  git reset --hard HEAD~10 (回退到上10个版本)
  git reset --hard HEAD id号 (回退到对应id号的版本)
5.git status (查看工作区状态,可以看到是否有文件被修改过)
  git diff (可以查看被修改的内容)
</pre>
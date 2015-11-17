## using git
一. 安装 git
  1. 在 windows 下安装 git  
msysgit 是 windows 版的 Git , 从 http://msysgit.github.io/ 下载，
默认安装即可。安装完后运行家目录下的 Git Bash  
因为 git 是分布式系统，所以先自报家门  
`git config --global user.name "Your Name"`  
`git config --global user.email "email@example.com"`

二. 创建版本库
  1. 创建版本库  
`git init`

三. 时光穿梭机
  1. 添加到暂存区  
`git add filename`
  2. 提交到分支  
`git commit -m "message"`
  3. 查看状态  
`git status`
  4. 查看修改  
`git diff filename`
  5. 查看提交历史  
`git log`
  6. 只显示一行  
`git log --pretty=oneline`
  7. HEAD 指向的就是当前版本(commit)  
  8. 返回历史版本  
`git reset --hard commit_id`
  9. 穿梭前用 git log 查看提交历史，以确定要回退到那个版本  
  10. 要返回未来，用 git reflog 查看历史命令，以确定要回到未来的哪个版本  
  11. 用版本库里的版本替换工作区的版本，无论是修改还是删除  
`git checkout -- file`
  12. 从版本库中删除文件  
`git rm file`

四. 远程仓库
  1. 在 github 网站注册， 需要一点设置  
  1.1> 创建 SSH Key
  在用户主目录下，看看有没有.ssh目录。如果有，再看看这个目录下有没有id_rsa和id_rsa.pub这两个文件。如果已经有了，可直接跳到下一步；如果没有，打开 Shell（Windows下打开Git Bash），创建SSH Key：  
`$ ssh-keygen -t rsa -C "youremail@example.com"`  
  1.2> 登陆GitHub，打开“Account settings”，“SSH Keys”页面,
然后，点“Add SSH Key”，填上任意Title，在Key文本框里粘贴id_rsa.pub文件的内容：  
点“Add Key”，你就应该看到已经添加的Key：  
  2. 添加远程库  
  2.1> 关联本地仓库和远程仓库  
`$ git remote add origin git@github.com:{github_no}/learngit.git`  
添加后，git 默认的远程库的名字是 **origin**  
  2.2> 把本地库的分支推送到远程库 (第一次)  
`git push -u origin master`  
  2.3> 以后每次本地提交后，若要推送到远程库  
`git push origin master`  
  3. 从远程库克隆  
`git clone git@github.com:{github_no}/gitskills.git (SSH 支持的原生 git 协议)`  
或者  
`git clone https://github.com/{github_no}/gitskills.git (https 协议)`

五. 分支管理  
  1. 创建与合并分支  
git 鼓励大量使用分支  
查看分支： `git branch`  
创建分支： `git branch <name>`  
切换分支： `git checkout <name>`  
创建+切换分支： `git checkout -b <name>`  
合并某分支到当前分支： `git merge <name>`  
删除分支： `git branch -d <name>`  
  2. 分支管理策略  
合并分支时，加上 --no-ff 参数禁用 fast forward 模式来进行普通模式合并。合并后的历史有分支，能看出曾经做过合并，且在merge
时会生成一个新的 commit  
`git merge --no-ff -m "message" dev`  
  3. bug 分支  
  3.1> 修复bug时，我们会通过创建新的bug分支进行修复，然后合并，最后删除；  
  3.2> 当手头工作没有完成时，先把工作现场 `git stash` 一下，然后去修复bug；  
  3.3> 修复完成后，回到工作分支时，通过 `git stash list` 查看以前保存起来的工作现场；  
  3.4> 恢复工作现场有两种方式：  
  a. `git stash apply <stash_name>`  
这种方式不会删除该 stash , 需要用 `git stash drop` 来删除  
  b. git stash pop <stash_name> 这种方式恢复的同时会删除该 stash  
  4 feature 分支  
  4.1> 开发新功能时最好新建一个 feature 分支；  
  4.2> 如果要丢弃一个没有被合并过的分支，可以通过 `git branch -D <name>` 强行删除  
  5. 多人协作  
  5.1> 当从远程库克隆时，默认只能克隆 master 分支，为了要在 dev 分支上开发，必须再克隆远程的 dev 分支到本地  
`git checkout -b dev origin/dev`  
  5.2> 从本地推送分支使用  
`git push origin branch-name`  
如果推送失败，先用 git-pull 抓取远程的更新  
  5.3> 若 git-pull 失败，就需要先建立本地分支和远程分支的关联  
`git branch --track/--set-upstream-to branch-name origin/branch-name`  

六 标签管理  
  1. 创建标签  
  1.1> `git tag <name>` 用于创建一个标签，默认是 HEAD  
  1.2> `git -a <tagname> -m "message" <commit>`  
(-annotation 用普通标记取名)
  1.3> `git -s <tagname> -m "message" <commit>`  
(-sign 用 PGP 私钥签名标签)
  1.4> `git tag` 显示所有便签  
  1.5> `git show <tagname>` 可以看到说明文字  
  2. 操作标签  
  2.1> 推送一个标签到远程库  
`git push origin <tagname>`  
  2.2> 推送所有标签到远程库  
`git push origin --tags`  
  2.3> 删除一个本地标签  
`git tag -d <tagname>`  
  2.3> 删除一个远程标签  
`git tag -d <tagname>`  
`git push origin :refs/tags/<tagname>`  

七 配置 git  
  1. 忽略特殊文件  
  创建一个名为 .gitignore 的文件，git 会根据该文件过滤 .gitignore 所在目录及其子目录下的文件。
  1.1> 过滤以 .class 结尾的文件  
*.class  
  1.2> 过滤 bin 目录  
bin/  
  1.3> 过滤根目录下的 bin 目录  
/bin/  
  1.4> 以 ! 开头表示设置哪些文件不被过滤  
!/bin/demo.class  
  2. 配置别名  
  2.1> 在用户家目录下有个 .gitconfig 文件，它是全局配置文件，在其中添加内容配置别名  
`<alias>`  
  `co = checkout`  
  `ci = commit`  
  `br = branch`  
  `st = status`  
  `la = log -1`  
  `lg = log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue <%an>%Creset' --abbrev-commit`  
  2.2> 在 .git/config 中配置的别名是针对该库的  
  2.3> 也有通过命令来配置  
加 --global 全局：  
`git config --global alias.co 'checkout'`  
不加 --global 则针对某库



***  
<span id="aa">aa</span>
# <span id='mybatis'>Mybatis</span>
## <span id='mybatis_1'>1. 什么是 mybatis ？</span>
- mybatis 是持久层框架，它支持定制 sql ， 存储过程和高级映射。它可以使用 **xml 文件**或者**注解**来配置和映射**基本数据类型**，**Map 接口**和 **POJO 对象**。
  
  
## <span id="mybatis_2">2. 几个核心对象的作用域和生命周期</span>

### <span id="mubatis_2.1">2.1 SqlSessionFactoryBuilder</span>
- 它的使命就是仅仅创建 SqlSessionFactory ， 之后可以马上扔掉。  
- 因此，SqlSessionFactoryBuilder 的实例的作用域最好是 **Method Scope** (i.e. 方法的局部变量)。

### <span id="mybatis_2.2">2.2 SqlSessionFactory</span>
- SqlSessionFactory 一旦被创建了，就应该存在于应用执行的整个周期。  
- 所以，它的作用域最好是 **Application Scope**。  
- 比如，可以通过**单实例模式**来实现。 
- Mubatis 有一个工具类 **Resource** ，它用来加载资源，创建 SqlSessionFactory 的示例如下：
```java
String resource = "yourpath/mybatis-config.xml";
InputStream inputStream = Resource.getResourceAsStream(resource);
SqlSessionFactory session = new         SqlSessionFactoryBuilder().build(inputStream);
```

### 2.3 SqlSession  
- SqlSession 是线程不安全的，每一个线程应该拥有自己的一个 SqlSession 实例。
- 因此， SqlSession 的作用域最好是 **Request Scope** ，或者 ** Method Scope** 。  
- 永远不要把 SqlSession 的实例作为静态字段或者类的实例变量。
- 一定记得关闭 session 。
- 下面是它的示意用法：
```java
SqlSession session = sqlSessionFactory.openSession(); 
try { 
  // do work 
} finally { 
  session.close(); 
}
```

### 2.4 Mapper Instances
* Mapper 是用来绑定 Statement 的接口。  
* Mapper 的实例是通过 SqlSession 获取的。  
* 从技术上来说，Mapper 和 SqlSession 可以是一样的作用域，但是在 Request Scope 管理太多的资源是不合适的。  
* 因此， Mapper 的作用域最好是 **Method Scope** 。  
* 另外，跟 SqlSession 不同，Mapper 不需要显式关闭。  
* 下面是它的示意用法：
```java
SqlSession session = sqlSessionFactory.openSession(); 
try { 
  BlogMapper mapper = session.getMapper(BlogMapper.class); 
  // do work 
} finally { 
  session.close(); 
} 
```

[去 aa 处](#aa)
[去 mybatis 处](#mybatis)  
&ensp;abcd  
&emsp;abcd  
&nbsp;<img id="smile" src="https://s.tylingsoft.com/emoji-icons/smile.png" width="18"/>
![bb][#smile]

[title]:https://raw.githubusercontent.com/CSY111/note/master/images/icons/compose.png
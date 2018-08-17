# 算法开发工具
## pycharm 和 anaconda
[pycharm下载](http://www.jetbrains.com/pycharm/)

[Pycharm和Anaconda安装和配置](http://www.cnblogs.com/yuxuefeng/articles/9235431.html)

[pycharm常用快捷键](https://blog.csdn.net/weixin_41059146/article/details/78826163)

[Ubuntu下同时安装Anaconda2与Anaconda3](https://blog.csdn.net/Elevanth/article/details/69948410)

## Xshell
[Xshell下载](https://www.netsarang.com/products/xsh_overview.html)

[Xshell5连接Linux系统](https://blog.csdn.net/u013058618/article/details/57503390)

## Linux vim
[vim配置](https://github.com/findmyway/k-vim)

[vim训练稿](https://blog.csdn.net/wklken/article/details/7533272)

[简明vim练级攻略](https://coolshell.cn/articles/5426.html)

[ vim大冒险](https://vim-adventures.com/)

## git
Git是一个版本控制系统，用于跟踪文件随时间变化状态的一款软件。更具体的说，git是一个分布式的版本控制系统，在git中参与项目的每程序员不仅能拥有文件的当前状态，还能拥有项目的完整历史记录。

### git优点 
 * 如果编译过程中出错，你可以及时回到前一个时间点，以恢复较早的一个版本。
 * 如果你想要了解一天前，一周前、甚至一个月一年前的项目状态，你可以检查项目的先前版本以详细产看当时文件的状态。
 * 通过我们很难记住当时为什么要做出修改，使用git的提交提交信息功能，就很容易对你所做改动的原因进行文档记录，以便将来参考。
 * 因为使用git很容易恢复前一个版本的项目，你可以很有信心做出任何你想要的修改，如果项目修改后不能正常工作，你还可以随时回到较早前的一个版本。
 * 你可以通过创建历史记录的不同分支，来尝试对内容做出不同的更改，或独立构建不同的功能分支。然后你可以将这些不同分支合并到主项目历史记录中(master branch)。
 * 解决冲突：使用git，许多人可以在同一时间对同一个文件进行更改，通常git能够自动合并这些更改。如果不能自动合并，他将向你展示有何冲突，并且将你更易理解这些冲突。
 * 历史记录的独立分支流：在一个项目中不同的人可以在不同的分支工作，这使他们能独立工作在不同的功能上，然后再各自完成后合并这些功能。

[Git本地服务器搭建及使用](http://www.cnblogs.com/linsanshu/p/5512038.html)

[Git和github使用方法](https://blog.csdn.net/shuaishuai3409/article/details/51280658)

[Gitlab的使用（内含Git命令大全）](https://www.jianshu.com/p/038ccb3518f2)
## jupyter
**Jupyter Notebook**是一个Web应用程序，允许您创建和共享包含实时代码，方程，可视化和说明文本的文档。 用途包括：数据清理和转换，数值模拟，统计建模，机器学习等等。

简单的介绍就是：Jupyter Notebook是Ipython的升级版，而Ipython可以说是一个加强版的交互式 Shell，也就是说，它比在terminal里运行python会更方便，界面更友好，功能也更强大。

[jupyter notebook的安装与使用](https://blog.csdn.net/lee_j_r/article/details/52791228)

## brat标注工具
1. 安装
[brat下载](http://brat.nlplab.org)

2. 安装流程
 a.解压后进入文件夹 运行 ./install.sh就自动安装
 b.中间需要初始化管理员账户 密码 和联系邮箱

3. 运行
 `python standalone.py`
 出现Serving brat at http://127.0.0.1:8001

 在浏览器上打开http://127.0.0.1:8001
 登陆初始化设置的账户名和密码

**标注设置**
A.中文标注设置
 brat本身是不支持中文的，如果在配置文件里定义中文会报错，解决办法是修改./server/src/projectconfig.py文件的第163行，加上中文支持即可：
`n  = re.sub(u'[^a-zA-Z\u4e00-\u9fa5<>,0-9_-]', '_', n)`

 需要注释掉前面一行，如果报错，尝试重启brat

B.主要配置文件
[annotation.conf具体定制](http://wetest.qq.com/lab/view/31.html)

 导入数据也比较轻松，直接将包含txt数据集的文件夹放置到安装文件下一个data的目录下，然后使用命令：

 `find 文件夹名称 -name '*.txt'|sed -e 's|\.txt|.ann|g'|xargs touch`
 其意思是对每个txt文件都创建一个空的标引文件.ann，因为BRAT是要求的collection中，每个txt文件是必须有一个对应的.ann文件的，方便放置标引内容

[不错的标注工具BRAT](http://blog.sina.com.cn/s/blog_4c9dc2a10102wy3f.html)

## 精灵标注助手
目前在开发阶段，后期不会开源，会收费

[精灵标注助手](http://jl.shenjian.io/)




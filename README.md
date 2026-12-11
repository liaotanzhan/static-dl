静态下载页 使用说明
==================

一、这些东西在哪

GitHub 账号：liaotanzhan
新仓库：https://github.com/liaotanzhan/static-dl
上线后的网址：https://liaotanzhan.github.io/static-dl/ （要先把 Pages 打开才有，见第四节）

以前的仓库都还在，别删：
chatlink-download   带聊天站安装包的那份下载页
download-page       空模板
chatlink-fallback   掉站时跳过去的兜底页

二、这个仓库现在有什么

只有一个 README.md，就是这份说明。里面没有页面、没有代码、没有模板。你要放什么，自己往里丢。

三、怎么把页面放进去

1. 浏览器打开仓库地址，登录 liaotanzhan。
2. 点 Add file，再点 Upload files。
3. 把你的首页文件和安装包一起拖进去。
4. 首页文件名必须叫 index.html，放在最外层，不能塞进子文件夹，否则打开是 404。
5. 安装包建议放进 downloads 文件夹，页面里就按 downloads/文件名 去引用。
6. 下面写一句这次改了什么，点 Commit changes。

四、怎么打开静态网站

1. 进仓库的 Settings，左边找 Pages。
2. Source 选 Deploy from a branch。
3. Branch 选 main，目录选 / (root)，点 Save。
4. 等一到两分钟，页面顶部会出现 Your site is live at 加一个网址。
5. 这个网址是固定的：https://liaotanzhan.github.io/static-dl/
6. 以后每次改文件，一两分钟内自己更新，不用重新设置。

五、怎么改

改文字、颜色、按钮：点开 index.html，右上角有个铅笔图标，改完往下拉点 Commit changes。
换安装包：点进 downloads 里的旧文件，点右上角删除，再上传新的。文件名尽量保持一样，页面里的链接就不用动。
加一个下载项：先把文件传上去，再打开 index.html，照着现有那几行复制一份，改名字和链接。
改仓库名：Settings 里有 Rename。注意网址会跟着变，旧链接全部失效，之前发出去的要重发。

六、几个坑

文件名大小写要一致。GitHub 认大小写，Windows 不认，差一个字母就是 404。
单个文件超过 100MB 传不上去。安装包太大就放网盘，页面里链接到网盘。
文件名用中文，地址会变成一串 %E4 之类的东西。能改英文就改英文。
改完看不到变化：先按 Ctrl+F5 强制刷新，Pages 有几分钟缓存。
根目录放一个空的 .nojekyll 文件，名字就叫这个。这样以 _ 开头的文件夹不会被吞掉。
仓库设成 Private 之后 Pages 要付费计划才能开。免费只能用公开仓库，别人能看到你的文件和安装包。
国内打开 github.io 有时很慢，能打开但慢属于正常，不是坏了。

七、给别人用

网址直接发 https://liaotanzhan.github.io/static-dl/ ，谁都能开，不用登录。
想让别人也能改：Settings 里找 Collaborators，Add people，输入对方 GitHub 用户名，给 Write 权限。
想关站：Settings 里的 Pages，最下面 Unpublish，站点立刻下线，文件还在。

八、出问题先看这几处

打开是 404：首页文件不叫 index.html，或者被放进了子文件夹。
页面一片空白：index.html 是空的，或者当时没保存成功，看仓库里那个文件多大。
点下载报 404：链接里的路径和实际文件名对不上，注意有没有 downloads/ 这个前缀。
一直转圈打不开：Pages 还在构建，等两分钟再看。
更新了还是旧的：缓存没刷掉，Ctrl+F5，或者换个浏览器开一次。

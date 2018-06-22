## 简介

- 每个项目的沟通流程均在 GitHub 上完成
- 在 GitHub 上通过 issue 创建任务并跟进进展，通过 Git+Markdown 协作翻译，一个项目需要一个翻译+一个校对
- 翻译团队在 Wiki 上维护一些共享的资源文档，比如整理专业术语中英对照词汇表
- 翻译需要有标准的操作流程和翻译模板，建议保留英文原文，然后逐段翻译，一段就是英文中文的对照，方便校对和维护。最后整理出完整的翻译文章，文首或文末保留原作的版权声明。

## 具体流程

- 提交待翻译的文章到 [issues](https://github.com/npc-network/translator-website/issues) 中，状态为：待认领
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjsgdqixdj21lu0hsdk3.jpg)
- 译者在评论区提交评论，认领文章，管理员在 drafts 中创建对应的空文档，并将状态改为：翻译中
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjsgy5bd2j21lo0wun56.jpg)
- 译者点击 GitHub 右上角的 fork 按钮，将当前的代码库 fork 到自己的 GitHub 里
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjshkha8fj21qu0f0n0y.jpg)
- 然后进入到自己的代码库里，打开自己要翻译的 draft 文件
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjtdu1ix8j20lx06oaax.jpg)
- 直接编辑对应的 draft 文件
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjske3jc3j21no136149.jpg)
- 翻译时保留英文，在英文下方添加中文翻译，方便校对
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjslt1pyej21no136dsv.jpg)
- 完成翻译后，提交 [Pull Request](https://github.com/npc-network/translator-website/pulls)，将翻译后的文章提交到官方的代码库中，尚未合并，状态为：审核中
![](http://ww1.sinaimg.cn/large/61d238c7ly1fsjsndfdnij21me1c815d.jpg)
- 由 Reviewer 对翻译内容进行审核，通过审核后，状态改为：待发布
- 网站管理员删除英文原文，并且发布文章到官网，状态改为：已发布，并且关闭 issue ，完成翻译。
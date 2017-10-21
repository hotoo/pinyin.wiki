
* http://www.pinyin.info/rules/index.html
* https://zh.wikipedia.org/wiki/%E6%B1%89%E8%AF%AD%E6%8B%BC%E9%9F%B3
* https://github.com/overtrue/pinyin
  * http://overtrue.me/pinyin/
* http://cc-cedict.org/wiki/

## 分词

* [结巴(Jieba)分词](https://github.com/yanyiwu/nodejieba)
  * https://github.com/yanyiwu/cppjieba
* [盘古分词](http://pangusegment.codeplex.com/)
* [庖丁解牛](https://code.google.com/p/paoding/)
* [我爱自然语言处理](http://www.52nlp.cn/)
  * [中文分词 - 我爱自然语言处理](http://www.52nlp.cn/)
* [fxsjy/jieba](https://github.com/fxsjy/jieba)
* [libmmseg on Node](https://github.com/zzdhidden/mmseg-node)
* [MMSG on Node](https://github.com/mountain/nseg)
* [中文分词技术（中文分词原理）](http://www.cnblogs.com/flish/archive/2011/08/08/2131031.html)
* [中文分词 - SAE](http://sae.sina.com.cn/doc/python/segment.html)
* https://github.com/hightman/scws
  * [SCWS 中文分词](http://www.xunsearch.com/scws/)

----

### SCWS

Hightman开发的一套基于词频词典的机械中文分词引擎，它能将一整段的汉字基本正确的切分成词。采用的是采集的词频词典，并辅以一定的专有名称，人名，地名，数字年代等规则识别来达到基本分词，经小范围测试大概准确率在 90% ~ 95% 之间，已能基本满足一些小型搜索引擎、关键字提取等场合运用。45Kb左右的文本切词时间是0.026秒，大概是1.5MB文本/秒，支持PHP4和PHP 5。

### ICTCLAS

这可是最早的中文开源分词项目之一，ICTCLAS在国内973专家组组织的评测中活动获得了第一名，在第一届国际中文处理研究机构SigHan组织的评测中都获得了多项第一名。ICTCLAS3.0分词速度单机996KB/s，分词精度98.45%，API不超过200KB，各种词典数据压缩后不到3M.ICTCLAS全部采用C/C++编写，支持Linux、FreeBSD及Windows系列操作系统，支持C/C++、C#、Delphi、Java等主流的开发语言。

### HTTPCWS

HTTPCWS 是一款基于HTTP协议的开源中文分词系统，目前仅支持Linux系统。HTTPCWS 使用“ICTCLAS 3.0 2009共享版中文分词算法”的API进行分词处理，得出分词结果。HTTPCWS 将取代之前的 PHPCWS 中文分词扩展。
CC-CEDICT
一个中文词典开源项目，提供一份以汉语拼音为中文辅助的汉英辞典，截至2009年2月8日，已收录82712个单词。其词典可以用于中文分词使用，而且不存在版权问题。Chrome中文版就是使用的这个词典进行中文分词的。

### IK

IKAnalyzer是一个开源的，基于java语言开发的轻量级的中文分词工具包。从2006年12月推出1.0版开始，IKAnalyzer已经推出了3个大版本。最初，它是以开源项目Luence为应用主体的，结合词典分词和文法分析算法的中文分词组件。新版本的IKAnalyzer3.0则发展为面向Java的公用分词组件，独立于Lucene项目，同时提供了对Lucene的默认优化实现。

### Paoding

Paoding（庖丁解牛分词）基于Java的开源中文分词组件，提供lucene和solr 接口，具有极 高效率 和 高扩展性 。引入隐喻，采用完全的面向对象设计，构思先进。　　高效率：在PIII 1G内存个人机器上，1秒 可准确分词 100万 汉字。　　采用基于 不限制个数 的词典文件对文章进行有效切分，使能够将对词汇分类定义。　　能够对未知的词汇进行合理解析　　仅支持Java语言。

### MMSEG4J

MMSEG4J基于Java的开源中文分词组件，提供lucene和solr 接口　　1、mmseg4j 用 Chih-Hao Tsai 的 MMSeg 算法实现的中文分词器，并实现 lucene 的 analyzer 和 solr 的TokenizerFactory 以方便在Lucene和Solr中使用。　　2、MMSeg 算法有两种分词方法：Simple和Complex，都是基于正向最大匹配。Complex 加了四个规则过虑。官方说：词语的正确识别率达到了 98.41%。mmseg4j 已经实现了这两种分词算法。

### 盘古分词

盘古分词是一个基于.net 平台的开源中文分词组件，提供lucene(.net 版本) 和HubbleDotNet的接口　　高效：Core Duo 1.8 GHz 下单线程 分词速度为 390K 字符每秒　　准确：盘古分词采用字典和统计结合的分词算法，分词准确率较高。　　功能：盘古分词提供中文人名识别，简繁混合分词，多元分词，英文词根化，强制一元分词，词频优先分词，停用词过滤，英文专名提取等一系列功能。

## 参考

* [在线汉语字典](http://zi.artx.cn/zi/)
* [汉典网](http://www.zdic.net/)
* [現代漢語語音語料庫](http://mmc.sinica.edu.tw/intro_c_01.html)
* [快典网](http://py.kdd.cc/)
* [将汉字转换成拼音](https://code.google.com/p/chinese-character-2-pinyin/)
* [字符转拼音 javascript pinyin](http://www.cnblogs.com/jinweijie/archive/2008/02/03/1063289.html)
  ([pinyin.rar](http://cid-80b2ed83de3c7c17.skydrive.live.com/self.aspx/Code/pinyin.rar))
* [Javascript Input Method Editors](http://jsime.sourceforge.net/) ([中文](http://leen.name/ime/pinyin.html), [En](http://leen.name/ime/english.html))
* [现在汉语的词汇数量及分布](http://blog.cathayan.org/item/1593)
- 乡音苑 http://phonemica.net/
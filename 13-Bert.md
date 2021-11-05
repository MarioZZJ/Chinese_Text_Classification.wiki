# Bert

## ELMO

使用传统的word embedding的方法，相同的单词都会对应同样的embedding。但我们希望针对不同意思的多义词，可以给出不同的embedding表示。[^15]

<img src="http://ww1.sinaimg.cn/large/b57355e1gy1gm2myt03o2j20qo280u0x.jpg" alt="bert6-9" style="zoom:33%;" />

El-Mo（Embeddings from Language Model）是一个RNN-based的语言模型，其任务是**学习句子中的下一个单词或者前一个单词是什么**。不以embedding查表生成向量，而是以LSTM每次输出的**hidden作为其表示**

它是一个双向的RNN网络，这样**每一个单词都对应两个hidden state**，进行拼接便可以得到单词的Embedding表示。当同一个单词**上下文不一样，得到的embedding就不同。**在ELMO中，一个单词会得到多个embedding，对不同的embedding进行加权求和，可以得到最后的**embedding用于下游任务**。要说明一个这里的embedding个数，图中只画了两层RNN输出的hidden state，其实输入到RNN的原始embedding也是需要的，所以会看到说右下角的图片中，包含了三个embedding。但不同的权重是基于下游任务学习出来的，上图中右下角给了5个不同的任务，其得到的embedding权重各不相同。

## BERT

课程幻灯片内容

<img src="http://ww1.sinaimg.cn/large/b57355e1gy1gm2nscnjqgj20qo5k0u0x.jpg" alt="bert10-19.png" style="zoom:33%;" />

Bert（Bidirectional Encoder Representations from Transformers）

Transformer中的Encoder就是Bert预训练的架构

如果是中文的话，可以把字作为单位，而不是词

![bertmodel.png](http://ww1.sinaimg.cn/large/b57355e1gy1gm2owpq75gj20ch0hemzm.jpg)

### **Bert训练的方法**/预训练模型

1. **Masked LM**

   随机将一些单词变为Mask，让模型结合被覆盖词的左右上下文猜测盖住的地方是什么单词。

   可以看出，BERT 的做法与从左向右语言模型只通过左侧语句预测下一个词的做法相比，遮蔽语言模型能够生成同时融合了左、右上下文的语言表示。这种做法能够使 BERT 学到字词更完整的语义表示。

2. **预测下一个句子**

   将两句话相连，以`[SEP]`分隔。在两句的开头放置一个`[CLS]`标识符。将此组合得到的embedding输入二分类模型(Linear Binary Classifier)，判断两个句子是不是连在一起的。训练数据的构成是由语料库中的句子组成句子对，详细地说，当选择两个相邻句子 A 和 B 组成预训练样本时，有 50% 的几率使句子 A 在句子 B 之前，50% 的几率使句子 B 在句子 A 之前。

实际中，一般同时使用两种方法。

BERT 效果好的原因主要有两点：[^16]

1. 使用的**双向**的 Transformer 结构学习到左、右两侧上下文语境。
2. 使用**完整的文档语料训练**而不是打乱的句子，配合下个句子预测任务，从而学习到了**捕捉很长的连续语句中的信息的能力**。

### Bidirectional的理解

深度双向模型比left-to-right 模型或left-to-right and right-to-left模型的浅层连接更强大。从中可以看出BERT的双向叫深度双向，不同于以往的双向理解，以往的双向是从左到右和从右到左结合，这种虽然看着是双向的，但是两个方向的loss计算相互独立，所以其实还是单向的，只不过简单融合了一下，而bert的双向是要同时看上下文语境的，所有不同。

为了训练一个深度双向表示（deep bidirectional representation），研究团队采用了一种简单的方法，即随机屏蔽（masking）部分输入token，然后只预测那些被屏蔽的token，(**我理解这种情况下，模型如果想预测出这个masked的词，就必须结合上下文来预测，所以就达到了双向目的，有点类似于我们小学时候做的完形填空题目，你要填写对这个词，就必须结合上下文，BERT就是这个思路训练机器的，看来利用小学生的教学方式，有助于训练机器)**。[^17]

### Bert的使用

在ELMO中，训练好的embedding是不会参与下游训练的，下游任务会训练不同embedding对应的权重，但在Bert中，Bert是和下游任务一起训练的：

如果是分类任务，在句子前面加一个标志，将其经过Bert得到的embedding输出到二分类模型中，得到分类结果。二分类模型从头开始学，而Bert在预训练的基础上进行微调（fine-tuning）(Case1)。

单词分类(Case2)

自然语言推理任务，给定一个前提／假设，得到推论是否正确(Case3)

抽取式QA，抽取式的意思是输入一个原文和问题，输出两个整数start和end，代表答案在原文中的起始位置和结束位置，两个位置中间的结果就是答案。把问题 - 分隔符 - 原文输入到BERT中，每一个单词输出一个黄颜色的embedding，这里还需要学习两个（一个橙色一个蓝色）的向量，这两个向量分别与原文中每个单词对应的embedding进行点乘，经过softmax之后得到输出最高的位置。正常情况下start <= end，但如果start > end的话，说明是矛盾的case，此题无解。(Case4)

![dl185](http://ww1.sinaimg.cn/large/b57355e1gy1gm2ojy4zqcj20qo0k078a.jpg)

![dl188](http://ww1.sinaimg.cn/large/b57355e1gy1gm2oocq4crj20qo0k0q4o.jpg)
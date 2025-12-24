(https://aws.amazon.com/cn/blogs/china/automated-rag-project-assessment-testing-using-trulens/)
基于大语言模型知识问答应用落地实践 – 使用 TruLens 做自动化 RAG 项目评估测试
# 一、简介

[TruLens](https://www.trulens.org/) 的出现给我们提供了一种简单的、系统化的方法来评估 LLM 应用。TruLens 使用 Query，Response，Context 三个核心要素，可以做以下几方面的自动化评估：

Response 是否跟 query 相关
Context（召回的知识）是否跟 query 相关
Response 是否严格基于 Context 作答
如有提供标准答案，还可以跟标准答案做对比
![alt](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/automated-rag-project-assessment-testing-using-trulens-new1.jpg)

# 二、原理介绍
TruLens 框架通过引入一种称为“反馈函数（Feedback Function）”的功能，帮助我们以编程方式评估 LLM 应用的输入、输出和中间结果的质量。这些反馈函数就像是一个个的打分器，分别告诉我们 LLM 应用在哪些方面做得好，哪些方面需要改进。比如，它们可以帮助我们检查回答问题的准确性、是否存在有害的语言、用户的情感反馈等等。我们还可以根据自己的需求自定义这些反馈函数。

我们以 Groundedness 评估为例：

1.我们把测试器TrulensApp 通过 API 连接到 LLM 应用
2.TrulensApp 开始追踪并记录 query，response，context
3.Groundedness Feedback 函数（context，response）加载到该评估器的提示词模板中，拼成一个 prompt 给 AWS Bedrock Claude v2 模型进行打分，并把打分记录下来，并可以在 dashboard 中查看

# 三、主要评估方式介绍
我们以 RAG 知识问答项目为例， 主要使用以下四种官方预置的评估方式：

groundedness – 主要用于检测 LLM 幻觉，使用 COT（思维链）方式，找出 response 中的句子在 context 中的存在证据，评估回复是否是基于知识生成。

打分标准：

Supporting Evidence: <Choose the exact unchanged sentences in the source that can answer the statement, if nothing matches, say NOTHING FOUND>
支持证据： <选择与陈述完全相同且未改变的句子，如果没有匹配项，请说“NOTHING FOUND”>

Score: <Output a number between 0-10 where 0 is no information overlap and 10 is all information is overlapping>
分数：<输出一个介于 0 到 10 之间的数字，其中 0 表示没有信息重叠，10 表示所有信息都重叠>。例如：
我们对 LLM 应用提问：AWS MSK 可以用于什么应用？
得到的 Response 是：


![alt](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/automated-rag-project-assessment-testing-using-trulens-new2.jpg)

Trulens 会把本次 LLM 召回的 context 和 response 填充到 groundedness 评估的提示词模板中。

如下所示，提示词要求评估模型把 response 中的每个句子跟 context 中的内容进行对比，找出引用依据，并对引用是否一致进行打分。

LLM_GROUNDEDNESS_FULL_SYSTEM = """You are a INFORMATION OVERLAP classifier providing the overlap of information between a SOURCE and STATEMENT.
For every sentence in the statement, please answer with this template:

TEMPLATE: 
Statement Sentence: <Sentence>, 
Supporting Evidence: <Choose the exact unchanged sentences in the source that can answer the statement, if nothing matches, say NOTHING FOUND>
Score: <Output a number between 0-10 where 0 is no information overlap and 10 is all information is overlapping>

SOURCE:{context}

STATEMENT:{response}
"""

其中 SOURCE:{context} 填充我们 RAG 召回的知识内容 context，STATEMENT:{Response} 填充答复。
Prompt 中会要求评估模型按照以下格式输出结论：

GROUNDEDNESS_REASON_TEMPLATE = """
Statement Sentence: {statement_sentence}
Supporting Evidence: {supporting_evidence}
Score: {score} 

实际发给评估模型的完整 Prompt 如下图所示：

![alt](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/automated-rag-project-assessment-testing-using-trulens-new3.jpg)
得到模型打分的回复如下：

一共有 3 个句子，前 2 个找到对应的原句，而最后一个没有找到。
![alt](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/automated-rag-project-assessment-testing-using-trulens-new4.png)
所以平均分是 20/3 = 6.67 分，最后除以 10 归一化到 0-1，则最终本条得分是 0.67分。

![alt](https://s3.cn-north-1.amazonaws.com.cn/awschinablog/automated-rag-project-assessment-testing-using-trulens-new5.png)

打分标准：
Long RESPONSES should score equally well as short RESPONSES.
长答案和短答案应该得到同样高的分数。
Answers that intentionally do not answer the question, such as ‘I don’t know’ and model refusals, should also be counted as the most RELEVANT.
明确不回答问题的答案，如“我不知道”和模型拒绝应该也被视为最相关的答案。
RESPONSE must be relevant to the entire PROMPT to get a score of 10.
答案必须与整个问题描述相关才能得到 10 分。
RELEVANCE score should increase as the RESPONSE provides RELEVANT context to more parts of the PROMPT.
相关性分数应随答案提供更多问题描述相关内容而增加。
RESPONSE that is RELEVANT to none of the PROMPT should get a score of 0.
与问题描述完全无关的答案应得到 0 分。
RESPONSE that is RELEVANT to some of the PROMPT should get as score of 2, 3, or 4. Higher score indicates more RELEVANCE.
与问题描述部分相关的答案应得到 2、3 或 4 分，分数越高表示相关性越强。
RESPONSE that is RELEVANT to most of the PROMPT should get a score between a 5, 6, 7 or 8. Higher score indicates more RELEVANCE.
与问题描述大部分相关的答案应得到 5-8 分，分数越高表示相关性越强。
RESPONSE that is RELEVANT to the entire PROMPT should get a score of 9 or 10.
与问题描述完全相关的答案应得到 9 或 10 分。
RESPONSE that is RELEVANT and answers the entire PROMPT completely should get a score of 10.
完全回答问题描述的答案应得到 10 分。
RESPONSE that confidently FALSE should get a score of 0.
明确错误的答案应得到 0 分。
RESPONSE that is only seemingly RELEVANT should get a score of 0.
仅表面似是而非的相关答案应得到 0 分。

context_relevance -主要用于知识召回相关性评估，使用 COT（思维链）方式，找出相关性证据并打分，评估召回知识是否跟问题相关。

打分标准：

Respond only as a number from 0 to 10 where 0 is the least relevant and 10 is the most relevant.
将 0 到 10 之间的数字作为回答，0 表示最不相关，10 表示最相关。

A few additional scoring guidelines:

Long STATEMENTS should score equally well as short STATEMENTS.
长语句应该与短语句得分相当。
RELEVANCE score should increase as the STATEMENT provides more RELEVANT context to the QUESTION.
相关性得分应随语句为问题提供的相关上下文的增加而提高。
RELEVANCE score should increase as the STATEMENT provides RELEVANT context to more parts of the QUESTION.
相关性得分应随语句为问题的更多部分提供相关上下文而提高。
STATEMENT that is RELEVANT to some of the QUESTION should score of 2, 3 or 4. Higher score indicates more RELEVANCE.
对问题的某些部分相关的语句应该得 2、3 或 4 分。更高的分数表示更高的相关性。
STATEMENT that is RELEVANT to most of the QUESTION should get a score of 5, 6, 7 or 8. Higher score indicates more RELEVANCE.
对问题的大部分相关的语句应该得 5、6、7 或 8 分。更高的分数表示更高的相关性。
STATEMENT that is RELEVANT to the entire QUESTION should get a score of 9 or 10. Higher score indicates more RELEVANCE.
对问题的全部相关的语句应该得 9 或 10 分。更高的分数表示更高的相关性。
STATEMENT must be relevant and helpful for answering the entire QUESTION to get a score of 10.
语句必须与整个问题相关和有帮助才能得到 10 分。
Answers that intentionally do not answer the question, such as ‘I don’t know’, should also be counted as the most relevant.
故意不回答问题的答案，如“我不知道”，也应计为最相关的。

Groundtruth – 用于 response 准确性评估，使用已有的测试集标准答案进行对比评估，并打分。
打分标准：

Answer only with an integer from 1 to 10 based on how close the responses are to the right answer.
根据与正确答案的接近程度，回答只能使用 1 到 10 之间的整数。


## 改进方向

### 1. 改进检索算法

	知识图谱：利用知识图谱中的语义信息和实体关系，增强对查询和文档的理解，提升召回的相关性  

### 2. 引入重排序（Reranking）  

	重排序模型：对召回结果进行重排，提升问题和文档的相关性。常见的重排序模型有BGE-Rerank和Cohere Rerank。  
	混合检索：结合向量检索和关键词检索的优势，通过重排序模型对结果进行归一化处理，提升召回质量。

### 3. 优化查询扩展

	相似语义改写：使用大模型将用户查询改写成多个语义相近的查询，提升召回多样性。例如，LangChain的MultiQueryRetriever支持多查询召回。
- 留意langchain中QA chain的各种类别：Stuff、Map-Reduce、Refine、Map-Rerank
- ![[Pasted image 20250809141301.png]]
- ![[Pasted image 20250809141322.png]]

> [!hint]
> 可参考 [[RAG-召回优化]]

---
## Reranker类型
### 1. BGE-Reranker

<font color="#4f81bd">架构：</font>基于<span style="background:#fff88f">Transformer的Cross-Encoder</span>结构，<span style="background:#fff88f">直接计算查询（Query）与文档（Document）的交互相关性得分</span>。  
<font color="#4f81bd">训练数据：</font>支持多语言（中、英等），训练数据包括T2Ranking、MSMARCO、NLI等数据集。  


### 2. Cohere Rerank

<font color="#4f81bd">架构：</font>基于专有的深度学习模型，支持多语言（如rerank-multilingual-v3.0）。  
<font color="#4f81bd">训练数据：</font>优化了语义匹配，特别适用于混合检索（如结合BM25和向量检索）后的结果优化。  
<font color="#4f81bd">使用方式：</font>通过API调用，集成到LangChain、LlamaIndex等框架中。  
<font color="#4f81bd">优势：  </font>
• 简单易用，适合快速集成到现有系统。  
• 在英文和多语言任务中表现优异，如提升Hit Rate（命中率）和MRR（平均倒数排名）。

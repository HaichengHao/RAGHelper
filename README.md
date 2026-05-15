## RAGHelper
本项目旨在复现如CherryStudio文件读取作向量数据库并进行RAG对话的功能,使用PGVector结合LangGraph,
构建可以识别文件类型,并自主决定如何读取并写入文件到向量数据库的Agent,结合LangGraph实现可控的图编排,  
并利用Gradio构建Web平台,实现上传,解析,构建向量数据库,使用RedisStackServer+LLM实现RAG多轮对话功能。 

- LangGraph编排: 通过LangGraph构建多Agent框架,实现多智能体协同。
- RAG工作流: 使用向量数据库结合Embedding模型将文档加载并保存为向量数据库,并可以实现RAG会话。
-  多轮对话机制: 使用RedisStackServer实现上下文记忆,可以实现多轮对话不丢失历史记忆。

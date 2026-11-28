# AI 应用工程学习路线

这个仓库记录我学习 AI 应用开发的路线和实践。目标是把 Python、后端开发和检索增强生成（RAG）串起来，做出能运行、能测试的项目。

## 学习路线

1. **Python 与测试**：用小练习理解常用数据结构和函数，再用 pytest 验证行为。
2. **FastAPI 与数据库**：用 FastAPI 和 SQLite 做查询 API，练习表关系、接口设计和回归测试。
3. **Linux 与 Docker**：练习命令行和容器化，为运行和部署项目做准备。
4. **RAG**：从文本切分、向量化和检索做起，串起完整流程，再用检索评估检查效果。

## 仓库里有什么

- **后端练习**：FastAPI 查询示例、SQLite 数据库、测试与 Docker 配置。
- **RAG 实验**：向量检索、端到端流程与检索评估。
- **学习工具**：交互式函数卡、复习页面，以及检查页面和文件引用的脚本。

## 从哪开始

想看后端实践，可以先看 FastAPI 查询示例和测试；想看 AI 应用实践，可以从 RAG 检索实验开始。

在仓库根目录安装依赖并运行使用内存数据库的回归测试：

```bash
python -m pip install -r "我的练习/requirements.txt" pytest httpx2
python -m pytest -q "我的练习/test_api_v2.py"
```

这组测试不会写入仓库里的 `prescriptions.db`。不要直接运行全量测试来验证这一点：旧版 `test_api.py` 会写入示例数据库。

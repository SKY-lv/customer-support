# Customer Support Agent Skill

> AI-powered customer support and ticket management

## 功能

- **智能客服** - 自动回答常见问题
- **工单分类** - 自动归类工单类型和优先级
- **情感分析** - 识别客户情绪，预警升级
- **多语言支持** - 50+语言自动翻译
- **知识库检索** - RAG增强的产品知识问答

## 使用场景

```
用户: 客户问"订单还没到怎么办"
Agent: [调用customer-support skill检索知识库，生成回答]
```

## 工具函数

### `classify_ticket(ticket_content)`

工单分类。

**返回:**
```python
{
    "category": "shipping",
    "sub_category": "delivery_delay",
    "priority": "medium",
    "confidence": 0.92
}
```

### `detect_sentiment(message)`

情感分析。

**返回:**
```python
{
    "sentiment": "negative",
    "emotion": "frustrated",
    "urgency": "high",
    "suggested_action": "escalate"
}
```

### `generate_response(query, context=None)`

生成客服回复。

### `search_knowledge_base(query)`

知识库检索。

## 配置

```json
{
    "response_template": "professional",
    "escalation_rules": {
        "sentiment_threshold": -0.5,
        "keywords": ["退款", "投诉", "律师"]
    },
    "knowledge_base": {
        "type": "rag",
        "embedding_model": "text-embedding-3-small"
    }
}
```

## 示例

```python
# 工单分类
result = classify_ticket("我的包裹已经一周没更新了")
# -> category: shipping, priority: high

# 情感检测
sentiment = detect_sentiment("太气人了！我要投诉！")
# -> sentiment: negative, urgency: critical
```

## 安装

```bash
clawhub install SKY-lv/customer-support
```

## License

MIT

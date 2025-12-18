# Chapter 22: Custom Embeddings

In this chapter, we'll explore custom embedding models for better results.

## Why Custom Embeddings?

- Better language support
- Domain-specific optimization
- Improved accuracy

## Embedding Model Options

### Multilingual Models

```java
// For Korean text
EmbeddingModel model = new BgeSmallZhV15QuantizedEmbeddingModel();
```

### OpenAI Embeddings

```java
EmbeddingModel model = new OpenAiEmbeddingModel(
    "sk-...",
    "text-embedding-3-small"
);
```

## Best Practices

### ✅ Do

- **Choose model for your language**
- **Test accuracy**
- **Consider cost**

### ❌ Don't

- Use English model for other languages
- Ignore accuracy

## Quick Reference

### Custom Model

```java
@Bean
public EmbeddingModel embeddingModel() {
    // Choose based on your needs
    return new AllMiniLmL6V2QuantizedEmbeddingModel();
}
```

## Next Steps

1. **Chapter 23**: Advanced RAG patterns
2. **Chapter 24**: Security

## Key Takeaways

✅ **Language-specific models** = Better accuracy  
✅ **Test before deploying** = Verify improvements  

**Remember:** Right model for your use case!

---

## Navigation

| [← Previous](21-multi-llm-support) | [Home](home) | [Next →](23-advanced-rag-patterns) |
|:---|:---:|---:|
| Chapter 21: Multi-LLM Support | Building Agentic AI Applications with Java | Chapter 23: Advanced RAG Patterns |

# Chapter 21: Multi-LLM Support

In this chapter, we'll learn how to support multiple LLM providers.

## Provider Abstraction

### Use ChatModel Interface

```java
private final ChatModel chatModel;  // Interface, not implementation
```

### Switch Providers

```java
@Bean
public ChatModel chatModel() {
    // Switch by configuration
    String provider = env.getProperty("llm.provider", "gemini");
    
    if ("openai".equals(provider)) {
        return OpenAiChatModel.builder()...build();
    } else if ("ollama".equals(provider)) {
        return OllamaChatModel.builder()...build();
    } else {
        return GoogleAiGeminiChatModel.builder()...build();
    }
}
```

## Configuration

### application.yml

```yaml
llm:
  provider: ${LLM_PROVIDER:gemini}  # gemini, openai, ollama
  gemini:
    api-key: ${GEMINI_API_KEY:}
  openai:
    api-key: ${OPENAI_API_KEY:}
  ollama:
    base-url: ${OLLAMA_BASE_URL:http://localhost:11434}
```

## Best Practices

### ✅ Do

- **Use ChatModel interface**
- **Switch by configuration**
- **Support fallback**

### ❌ Don't

- Hardcode provider
- Use implementation classes

## Quick Reference

### Provider Selection

```java
@Bean
public ChatModel chatModel(@Value("${llm.provider}") String provider) {
    return switch (provider) {
        case "openai" -> createOpenAI();
        case "ollama" -> createOllama();
        default -> createGemini();
    };
}
```

## Next Steps

1. **Chapter 22**: Custom embeddings
2. **Chapter 24**: Security

## Key Takeaways

✅ **Interface abstraction** = Easy provider switching  
✅ **Configuration-driven** = Flexible setup  

**Remember:** Abstraction enables flexibility!

---

## Navigation

| [← Previous](20-deployment) | [Home](home) | [Next →](22-custom-embeddings) |
|:---|:---:|---:|
| Chapter 20: Deployment | Building Agentic AI Applications with Java | Chapter 22: Custom Embeddings |

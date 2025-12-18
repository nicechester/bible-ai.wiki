# Chapter 13: Data Preparation

Preparing your data correctly is crucial for good RAG results. In this chapter, we'll learn how to format and prepare data for embedding and retrieval.

## Data Formatting Principles

### Include Metadata

**Bad:**
```
In the beginning God created the heavens and the earth.
```

**Good:**
```
[ASV] Genesis 1:1 In the beginning God created the heavens and the earth.
```

**Why?**
- Provides context (book, chapter, verse)
- Makes retrieval results more useful
- Helps LLM understand source

### Consistent Formatting

**Bad:**
```
Gen 1:1 In the beginning...
Genesis 1:1 In the beginning...
1:1 In the beginning...
```

**Good:**
```
[ASV] Genesis 1:1 In the beginning...
[ASV] Genesis 1:2 And the earth...
[ASV] Genesis 1:3 And God said...
```

**Why?**
- Consistent format improves retrieval
- Easier to parse results
- Better for LLM understanding

## Loading Data from JSON

### Example: Bible JSON Structure

```json
{
  "version": "ASV",
  "books": [
    {
      "bookName": "Genesis",
      "bookShort": "Gen",
      "chapters": [
        {
          "chapter": 1,
          "verses": [
            {
              "verse": 1,
              "text": "In the beginning God created the heavens and the earth.",
              "title": null
            }
          ]
        }
      ]
    }
  ]
}
```

### Formatting for Embeddings

```java
private void loadBibleJson(String jsonPath, StringBuilder content, String version) {
    JsonNode root = objectMapper.readTree(inputStream);
    JsonNode booksNode = root.get("books");
    
    for (JsonNode bookNode : booksNode) {
        String bookName = bookNode.get("bookName").asText();
        JsonNode chaptersNode = bookNode.get("chapters");
        
        for (JsonNode chapterNode : chaptersNode) {
            int chapterNum = chapterNode.get("chapter").asInt();
            JsonNode versesNode = chapterNode.get("verses");
            
            for (JsonNode verseNode : versesNode) {
                int verseNum = verseNode.get("verse").asInt();
                String text = verseNode.get("text").asText();
                String title = verseNode.has("title") ? verseNode.get("title").asText() : null;
                
                // Format with metadata
                content.append("[").append(version).append("] ")
                    .append(bookName)
                    .append(" ").append(chapterNum).append(":").append(verseNum);
                
                if (title != null && !title.isEmpty()) {
                    content.append(" <").append(title).append(">");
                }
                
                content.append(" ").append(text).append("\n");
            }
        }
    }
}
```

## Chunking Strategy

### Recursive Splitting

```java
Document document = Document.from(content.toString());
List<TextSegment> segments = DocumentSplitters.recursive(
    maxSegmentSize,    // 500 characters
    maxOverlapSize     // 50 characters
).split(document);
```

**Parameters:**
- **maxSegmentSize**: Maximum characters per chunk
- **maxOverlapSize**: Overlap between chunks

**Why overlap?**
- Preserves context at boundaries
- Prevents losing information when splitting

### Chunk Size Guidelines

**Small (200-300 chars):**
- ✅ More precise retrieval
- ❌ May lose context
- ❌ More chunks to search

**Medium (500 chars):**
- ✅ Good balance
- ✅ Preserves context
- ✅ Reasonable precision

**Large (1000+ chars):**
- ✅ Better context
- ❌ Less precise retrieval
- ❌ May include irrelevant info

**Recommended:** 500 characters with 50 overlap

## Data Quality Checks

### Validate Data

```java
private void validateBibleData(JsonNode root) {
    if (!root.has("books")) {
        throw new IllegalArgumentException("Missing 'books' field");
    }
    
    JsonNode booksNode = root.get("books");
    if (!booksNode.isArray()) {
        throw new IllegalArgumentException("'books' must be an array");
    }
    
    // Validate each book
    for (JsonNode bookNode : booksNode) {
        validateBook(bookNode);
    }
}

private void validateBook(JsonNode bookNode) {
    if (!bookNode.has("bookName")) {
        throw new IllegalArgumentException("Book missing 'bookName'");
    }
    // More validation...
}
```

### Handle Missing Data

```java
String text = verseNode.has("text") ? verseNode.get("text").asText() : "";
if (text.isEmpty()) {
    log.warn("Empty verse text: {} {}:{}", bookName, chapterNum, verseNum);
    continue; // Skip empty verses
}
```

## Multi-Source Data

### Combining Multiple Sources

```java
StringBuilder content = new StringBuilder();

// Load Korean Bible
loadBibleJson(krvJsonPath, content, "KRV");

// Load English Bible
loadBibleJson(asvJsonPath, content, "ASV");

// Combine for better embeddings
```

**Benefits:**
- Better semantic search for English queries
- Maintains Korean text for display
- More comprehensive coverage

## Data Preprocessing

### Normalization

```java
private String normalizeText(String text) {
    // Remove extra whitespace
    text = text.replaceAll("\\s+", " ");
    
    // Normalize quotes
    text = text.replace(""", "\"");
    text = text.replace(""", "\"");
    
    return text.trim();
}
```

### Cleaning

```java
private String cleanText(String text) {
    // Remove control characters
    text = text.replaceAll("[\\x00-\\x1F]", "");
    
    // Normalize unicode
    text = Normalizer.normalize(text, Normalizer.Form.NFC);
    
    return text;
}
```

## Best Practices

### ✅ Do

- **Include metadata** in formatted text
- **Use consistent formatting** across all data
- **Validate data** before processing
- **Handle missing data** gracefully
- **Normalize text** for consistency
- **Use appropriate chunk sizes** (500 chars recommended)
- **Add overlap** between chunks (50 chars)

### ❌ Don't

- Skip metadata
- Use inconsistent formats
- Ignore validation
- Process empty data
- Use chunks that are too large or small
- Skip overlap

## Quick Reference

### Data Formatting Template

```java
content.append("[").append(version).append("] ")
    .append(bookName)
    .append(" ").append(chapterNum).append(":").append(verseNum);
if (title != null && !title.isEmpty()) {
    content.append(" <").append(title).append(">");
}
content.append(" ").append(text).append("\n");
```

### Chunking Template

```java
Document document = Document.from(content.toString());
List<TextSegment> segments = DocumentSplitters.recursive(500, 50)
    .split(document);
```

## Next Steps

Now that you can prepare data:

1. **Chapter 8**: Set up embeddings
2. **Chapter 9**: Implement RAG
3. **Chapter 14**: Domain-specific tools

## Key Takeaways

✅ **Include metadata** = Better context for retrieval  
✅ **Consistent formatting** = Improves retrieval accuracy  
✅ **Validate data** = Prevents errors  
✅ **Chunk size** = 500 chars with 50 overlap (recommended)  
✅ **Normalize text** = Consistent processing  
✅ **Handle missing data** = Graceful degradation  

**Remember:** Good data preparation is the foundation of good RAG results!

---

## Navigation

| [← Previous](12-advanced-agent-patterns) | [Home](home) | [Next →](14-domain-specific-tools) |
|:---|:---:|---:|
| Chapter 12: Advanced Agent Patterns | Building Agentic AI Applications with Java | Chapter 14: Domain-Specific Tools |

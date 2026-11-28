# Clubify — AI-Powered Club Discovery Assistant

## 1. Tools and Justification

### 1.1 Programming Language: Java

Java will be used to process the club dataset, apply filtering rules, and calculate recommendation scores. It is a suitable choice because I am familiar with Java and can use it to build the recommendation logic.

### 1.2 AI Service: Anthropic Claude API

Claude will be used to understand natural-language requests and extract user preferences, such as interests, preferred days, location, and skill level. It will convert these requests into structured information that the Java recommendation system can process. This will make the assistant more flexible when handling detailed or vague user requests.

### 1.3 Search and Ranking Method: Rule-Based Filtering and Scoring

The system will use rule-based filtering and scoring to compare user preferences with the information stored in the club dataset. Each club will receive a score based on how closely it matches the user's interests and requirements. Clubs with higher scores will appear first.

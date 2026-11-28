# Clubify — AI-Powered Club Discovery Assistant

## 1. Tools and Justification

### 1.1 Programming Language: Java

Java will be used to process the club dataset, apply filtering rules, and calculate recommendation scores. It is a suitable choice because I am familiar with Java and can use it to build the recommendation logic.

### 1.2 AI Service: Anthropic Claude API

Claude will be used to understand natural-language requests and extract user preferences, such as interests, preferred days, location, and skill level. It will convert these requests into structured information that the Java recommendation system can process. This will make the assistant more flexible when handling detailed or vague user requests.

### 1.3 Search and Ranking Method: Rule-Based Filtering and Scoring

The system will use rule-based filtering and scoring to compare user preferences with the information stored in the club dataset. Each club will receive a score based on how closely it matches the user's interests and requirements. Clubs with higher scores will appear first.

## 2. Recommendation Flow

The recommendation process will follow these steps:

1. **User Request:** The user enters a natural-language request describing the type of club they are looking for.

2. **Request Interpretation:** Claude analyzes the request and extracts relevant preferences, such as interests, preferred days, location, and skill level.

3. **Club Filtering:** Java compares the extracted preferences with the information in the clubs dataset and identifies relevant clubs.

4. **Club Ranking:** The system calculates a match score for each club based on how closely it meets the user's preferences.

5. **Recommendation Results:** The assistant displays the highest-ranked clubs, explains why they were recommended, and identifies any preferences that were not matched.

## 3. How Closest Matches Are Ranked

When no club matches all of the user's preferences, the system will recommend the closest available alternatives instead of returning no results.

Each club will receive a score out of 100 based on the following criteria:

- **Interests (40%):** How closely the club matches the user's interests.
- **Availability (30%):** Whether the club's activity days match the user's available days.
- **Location (20%):** How closely the club matches the user's preferred location.
- **Skill Level (10%):** Whether the club is suitable for the user's experience level.

The percentages add up to 100%, and each criterion contributes to the club's final match score. Clubs with higher scores will appear first.

**Strict Requirements:**

Some preferences may be essential rather than optional. For example, if a user says they are only available on weekends, weekday clubs should be excluded from the main recommendations.

If no clubs meet a strict requirement, the assistant should explain that no exact matches are available. It can then offer the closest alternatives separately, clearly explaining which requirement they do not satisfy.

The assistant should never present a club as a full match if it does not meet an important requirement.

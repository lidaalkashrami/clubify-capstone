Clubify Ai-Powered Club Discovery Assistant

1. Example User Requests

1.1 Simple Requests

These requests are straightforward and specify exactly what the user is looking for.

1. "Find me a yoga place."

2. "Find me a fiction book club."

3. "Find me an AI & Data Study Group."

1.2 Detailed Requests

These requests include multiple preferences or specific requirements, such as location, availability, and skill level.

4. "Find me a padel club that holds its activities in Obhur."

5. "I'm interested in baking, but I'm only available on weekends."

6. "I want to learn chess, but I need coaching because I'm a beginner."

1.3 Vague Requests

These requests are unclear or do not specify an exact club category. The assistant should interpret the user's general interests and recommend relevant clubs.

7. "I want to meet new people and make friends."

8. "I'm looking for something creative to do in my free time."

9. "I want to learn something new and develop my skills."

1.4 Conflicting Requests

These requests contain conflicting preferences or requirements. The assistant should identify the conflict and ask the user for clarification when necessary.

10. "Find me a football club that meets on weekdays, preferably Fridays."

11. "I want to join a chess club that meets on Mondays, but I'm only available on Fridays."

12. "Find me a club that meets in the morning, but I can only attend evening activities."

## 2. Assistant Response Format

### 2.1 Example JSON Response 

```json
{
  "request": "I'm interested in baking, but I'm only available on weekends.",
  "results": [
    {
      "rank": 1,
      "club_id": 34,
      "club_name": "Home Bakers Club",
      "match_explanation": "This club focuses on baking and meets on Saturday, which matches the user's interest and availability.",
      "matched_criteria": [
      "Baking",
      "Weekend availability"
      ],
      "unmatched_criteria": [],
      "missing_information": []
    }
  ]
}
```
### 2.2 Explanation of Response Fields

- **request:** The original request submitted by the user.

- **results:** A list of recommended clubs, ordered from the best match to the closest alternative.

- **rank:** The position of the club in the recommendations.

- **club_id:** The unique ID of the club in the dataset.

- **club_name:** The name of the recommended club.

- **match_explanation:** A short explanation of why the club was recommended.

- **matched_criteria:** The user's preferences that the club satisfies.

- **unmatched_criteria:** The user's preferences that the club does not satisfy.

- **missing_information:** Information that is unavailable in the dataset and could affect the recommendation.

### 2.3 Edge-Case Behavior

**1. Vague Requests**

If the user's request is too vague, the assistant should ask a follow-up question to understand their interests or preferences. If the request is general but understandable, it can recommend relevant clubs.

**2. No Matching Clubs**

If no clubs fully match the user's requirements, the assistant should recommend the closest alternatives and clearly explain what does not match.

**3. Conflicting Requirements**

If the user provides conflicting requirements, the assistant should identify the conflict and ask which preference is more important before making recommendations.

**4. Missing Information**

If a club has missing information, the assistant should not assume or invent details. It should use the available information, mention what is missing, and explain how this may affect the recommendation.

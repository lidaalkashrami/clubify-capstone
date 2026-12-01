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
[
{
  "request": "Find me a baking club that meets on Sundays.",
  "status": "results_found",
  "clarifying_question": null,
  "results": [
    {
      "rank": 1,
      "club_id": 34,
      "club_name": "Home Bakers Club",
      "match_type": "closest",
      "match_explanation": "This club matches your interest in baking, but it meets on Saturday        instead of Sunday.",
      "matched_criteria": [
      "Baking"],
      "unmatched_criteria": ["Sunday availability"],
      "missing_information": []
    }
 ]
},

{
  "request": "Find me a chess club that meets on weekdays, but only on Saturday.",
  "status": "clarification_needed",
  "clarifying_question": "You mentioned weekdays and Saturday. Which availability would you like me to prioritize?",
  "results": []
},

{
  "request": "I want to find something fun.",
  "status": "clarification_needed",
  "clarifying_question": "What kind of activities are you interested in, such as sports, arts, technology, or social activities?",
  "results": []
},

{
  "request": "Find me a skydiving club.",
  "status": "no_matches",
  "clarifying_question": null,
  "results": []
},

{
  "request": "Find me an investing club that meets on Sunday evenings.",
  "status": "results_found",
  "clarifying_question": null,
  "results": [
    {
      "rank": 1,
      "club_id": 28,
      "club_name": "Investing & Personal Finance Circle",
      "match_type": "closest",
      "match_explanation": "This club matches your interest in investing and meets on Sunday,          but its meeting time is not available.",
      "matched_criteria": ["Investing", "Sunday"],
      "unmatched_criteria": [],
      "missing_information": ["Meeting time"]
    }
  ]
}
]
```
### 2.2 Explanation of Response Fields

- **request:** The original request submitted by the user.

- **status:** Indicates the current state of the request. It can be `results_found`, `clarification_needed`, or `no_matches`.

-  **clarifying_question:** Contains a follow-up question when the assistant needs more information. It is `null` when no clarification is needed.

- **results:** A list of recommended clubs, ordered from the best match to the closest alternative.

- **rank:** The position of the club in the recommendations.

- **club_id:** The unique ID of the club in the dataset.

- **club_name:** The name of the recommended club.
  
- **match_type:** Indicates whether a recommended club is an `exact` match or a `closest` alternative.

- **match_explanation:** A short explanation of why the club was recommended.

- **matched_criteria:** The user's preferences that the club satisfies.

- **unmatched_criteria:** The user's preferences that the club does not satisfy.

- **missing_information:** Information that is unavailable in the dataset and could affect the recommendation.

### 2.3 Edge-Case Behavior


**1. Vague Requests**

A request is considered too vague when it does not provide enough information to identify a meaningful club category or user interest.

For example, "I want to find something fun" is too vague because the assistant cannot identify what type of activity the user is interested in.

In this case, the assistant should ask a follow-up question instead of guessing.

However, a request such as "I'm looking for something creative to do" provides a general interest. Claude can interpret this interest and identify potentially relevant categories, such as art or crafts. If the request is still unclear, the assistant can ask the user for clarification.

**2. No Matching Clubs**

If no clubs fully match the user's requirements, the assistant should recommend the closest alternatives and clearly explain what does not match.

**3. Conflicting Requirements**

If the user provides conflicting requirements, the assistant should identify the conflict and ask which preference is more important before making recommendations.

**4. Missing Information**

If a club has missing information, the assistant should not assume or invent details. It should use the available information, mention what is missing, and explain how this may affect the recommendation.

**5. Weekend Definition**

For this project, weekends are defined as Friday and Saturday, based on the weekend days in Saudi Arabia. When a user requests weekend availability, the assistant should consider clubs that meet on either Friday or Saturday.

## 3. Claude-to-Java Input Format

Claude converts the user's natural-language request into structured information that Java can understand and process.

**Example User Request:**

"I'm interested in baking, but I'm only available on weekends."

**Claude's Output to Java:**

```json
{
  "interests": ["baking"],
  "days": ["Friday", "Saturday"],
  "time_of_day": null,
  "location": null,
  "skill_level": null,
  "constraints": {
    "interests": "flexible",
    "days": "strict",
    "time_of_day": "not_specified",
    "location": "not_specified",
    "skill_level": "not_specified"
  }
}
```
### Field Definitions

- **interests:** The activities or topics the user is interested in.

- **days:** The days the user is available.

- **time_of_day:** The user's preferred time, such as morning, afternoon, or evening.

- **location:** The user's preferred area or location.

- **skill_level:** The user's experience level, such as beginner or advanced.

- **constraints:** Defines whether each preference is strict or flexible.

### Constraint Types

- **strict:** Java must follow this requirement when filtering clubs.

- **flexible:** Java can consider alternatives if there is no exact match.

- **not_specified:** The user has not mentioned this preference.

For example, in the baking request, availability is strict because the user said they are only available on weekends. Interest is flexible because the user did not say they would only consider baking clubs.

Java uses the extracted preferences and their constraint types to identify suitable clubs, filter out clubs that do not meet strict requirements, and rank the remaining recommendations.

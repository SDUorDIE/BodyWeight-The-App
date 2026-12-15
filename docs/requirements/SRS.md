# BodyWeight The App

## Software Requirements Specification (SRS)

**Project Name:** BodyWeight The App
**Document Version:** 1.0
**Status:** Initial Draft
**Project Type:** Responsive Web Application

---

# 1. Introduction

## 1.1 Purpose

BodyWeight The App is a fitness application designed to help individuals improve their physical fitness through bodyweight training, calisthenics, nutritional tracking and social accountability.

The application will provide users with exercise demonstrations, personalised workout recommendations, workout tracking, nutrition monitoring and social fitness features.

## 1.2 Project Objectives

The primary objectives are:

- Educate users on bodyweight exercises and calisthenics.
- Provide animated 3D exercise demonstrations.
- Track workouts, repetitions, sets and additional weights.
- Monitor physical measurements and fitness progress.
- Help users achieve their personal fitness goals.
- Track daily calorie and nutritional intake.
- Generate personalised workout recommendations.
- Encourage consistency through social interaction and challenges.

## 1.3 Intended Users

The application targets:

- Beginners interested in bodyweight training.
- Intermediate calisthenics practitioners.
- Advanced athletes.
- Individuals interested in losing body fat.
- Individuals interested in building muscle.
- Individuals interested in maintaining their fitness.
- Individuals who are spending too much money on a gym membership.

---

# 2. Project Scope

The application will consist of the following primary modules:

1. User Authentication and Profiles.
2. Exercise Library.
3. Workout Management.
4. Fitness Goals and Progress Tracking.
5. Nutrition and Calorie Tracking.
6. Personalised Workout Recommendations.
7. Social Fitness and Challenges.
8. Notifications and Accountability.
9. Dashboard and Analytics.

---

# 3. Functional Requirements

## 3.1 User Authentication and Profiles

The system shall:

- Allow users to register using email and password.
- Allow users to authenticate using Google.
- Allow users to recover forgotten passwords.
- Allow users to update their personal information.
- Maintain individual user profiles.

User profiles shall contain:

- Name.
- Age or date of birth.
- Height.
- Current weight.
- Gender (optional).
- Activity level.
- Fitness experience.
- Fitness goals.

## 3.2 Exercise Library

The system shall provide an exercise library containing bodyweight and calisthenics exercises.

Exercise categories shall include:

- Pull exercises.
- Push exercises.
- Core exercises.
- Leg exercises.
- Static holds.
- Advanced calisthenics.

Each exercise shall contain:

- Exercise name.
- Description.
- Difficulty level.
- Targeted muscle groups.
- Required equipment.
- Instructions.
- Animated 3D demonstration.
- Recommended sets and repetitions.
- Exercise progressions.

Users shall be able to search and filter exercises.

## 3.3 Workout Management

The system shall allow users to:

- Create workout routines.
- Start workout sessions.
- Add exercises to sessions.
- Record sets and repetitions.
- Record additional weights.
- Record assisted weights where applicable.
- Track rest periods.
- Record workout duration.
- Save completed workouts.
- View previous workout sessions.

The system shall maintain workout history and personal records.

## 3.4 Fitness Goals

Users shall be able to select and manage fitness goals.

Supported goals shall include:

- Fat loss.
- Muscle building.
- Lean physique.
- Weight maintenance.
- Body recomposition.

The system shall allow users to establish measurable targets.

Examples include:

- Target body weight.
- Target number of pull-ups.
- Target number of push-ups.
- Target muscle-up achievement.
- Weekly workout frequency.

## 3.5 Body Measurement Tracking

The system shall allow users to record:

- Body weight.
- Height.
- Body fat percentage (optional).
- Chest measurements.
- Waist measurements.
- Arm measurements.
- Leg measurements.

The system shall display historical measurements and progress charts.

## 3.6 Nutrition Tracking

The system shall allow users to record daily food consumption.

Food entry methods for the initial release shall include:

- Manual food entry.
- Food database search.
- Ingredient-based meal entry.

Nutritional information shall include:

- Calories.
- Protein.
- Carbohydrates.
- Fats.

Users shall be able to:

- Record breakfast, lunch, dinner and snacks.
- Create meals using individual ingredients.
- Specify food quantities.
- View daily nutritional totals.
- Establish daily nutritional targets.
- Review previous food entries.

Nutritional information shall be treated as an estimate where exact product or ingredient information is unavailable.

## 3.7 Personalised Workout Recommendations

The system shall generate workout recommendations based on:

- User fitness goals.
- Current strength and ability.
- Training experience.
- Available equipment.
- Available training days.
- Previous workout performance.

The system shall recommend suitable exercises and workout routines.

Recommendations should adapt as users improve.

## 3.8 Social Fitness

The system shall allow users to:

- Search for other users.
- Send and accept friend requests.
- Remove friends.
- Share workout achievements.
- Share fitness progress.
- View friends' permitted fitness statistics.
- Compare workout performance.

Users shall have control over which personal fitness information is visible to friends.

## 3.9 Challenges

The application shall support two challenge types:

**Friend-created challenges**

Users shall be able to:

- Create challenges.
- Invite friends.
- Establish challenge objectives.
- Set challenge durations.
- Track participant progress.
- View challenge leaderboards.

**Application-created challenges**

The application shall provide predefined fitness challenges.

Examples include:

- 30-day push-up challenge.
- 100 pull-up challenge.
- Weekly consistency challenge.
- Core strength challenge.
- Muscle-up progression challenge.

## 3.10 Accountability System

The system shall allow users to establish weekly workout commitments.

The application shall:

- Track scheduled workout sessions.
- Identify missed sessions.
- Monitor workout consistency.
- Notify users of missed commitments.
- Support optional accountability notifications to friends.

Users shall control whether accountability information is shared with their friends.

## 3.11 Dashboard and Analytics

The application shall provide a personalised dashboard displaying:

- Current fitness goals.
- Current body weight.
- Workout statistics.
- Weekly workout activity.
- Daily calorie consumption.
- Nutritional progress.
- Exercise progression.
- Challenge participation.
- Personal records.

---

# 4. Non-Functional Requirements

## 4.1 Performance

The application should provide responsive navigation and efficient API communication.

## 4.2 Security

The application shall:

- Protect user authentication credentials.
- Use secure authentication practices.
- Protect personal information.
- Restrict access to private user information.
- Validate user input.
- Use secure API communication.

## 4.3 Usability

The application shall provide an intuitive interface suitable for beginners and experienced athletes.

## 4.4 Compatibility

The application shall support modern desktop and mobile browsers.

## 4.5 Scalability

The application architecture should support additional users, exercises, features and integrations as the project develops.

## 4.6 Maintainability

The application shall use a modular architecture that allows individual components to be maintained and extended independently.

---

# 5. Technology Stack

The proposed technology stack is:

| Component         | Technology            |
| ----------------- | --------------------- |
| Frontend          | React                 |
| Frontend Language | JavaScript initially  |
| Styling           | CSS                   |
| Backend           | ASP.NET Core Web API  |
| Backend Language  | C#                    |
| Database          | Microsoft SQL Server  |
| ORM               | Entity Framework Core |
| Authentication    | ASP.NET Core Identity |
| API Communication | REST                  |
| 3D Demonstrations | Three.js              |
| Version Control   | Git and GitHub        |

---

# 6. Initial Release (MVP)

The first release shall prioritise:

1. User registration and authentication.
2. Personal user profiles.
3. Exercise library.
4. Exercise instructions.
5. Basic 3D exercise demonstrations.
6. Workout session management.
7. Set and repetition tracking.
8. Fitness goal management.
9. Body measurement tracking.
10. Manual nutrition tracking.
11. Basic dashboard.

Social challenges, advanced recommendations and AI-powered nutrition features will be introduced progressively.

---

# 7. Future Enhancements

Potential future enhancements include:

- Barcode food scanning.
- AI-powered food recognition.
- Automated nutritional analysis.
- Advanced 3D exercise animations.
- Exercise form analysis.
- Advanced personalised training programmes.
- Social fitness competitions.
- Mobile application.
- Wearable device integration.
- Advanced fitness analytics.

---

# 8. Project Development Approach

Development shall follow these stages:

1. Requirements documentation.
2. GitHub repository management.
3. Solution and project scaffolding.
4. Database design.
5. Backend development.
6. Frontend development.
7. Integration and testing.

Git shall be used to manage source code and track development progress.

---

# 9. Conclusion

BodyWeight The App aims to provide an integrated fitness platform that combines calisthenics education, workout tracking, nutritional monitoring and social accountability.

The application will encourage users to develop sustainable fitness habits while providing tools to monitor and improve their physical performance.

The system will be developed incrementally, with additional functionality introduced as the project evolves.

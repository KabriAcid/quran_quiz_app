# Firestore Database Schema

## Collections Structure

### 1. Users Collection

```
/users/{userId}/
├── profile/
│   ├── name: string
│   ├── email: string
│   ├── avatar: string (URL)
│   ├── joinDate: timestamp
│   └── preferences: object
├── stats/
│   ├── totalQuizzes: number
│   ├── correctAnswers: number
│   ├── totalAnswers: number
│   ├── currentStreak: number
│   ├── longestStreak: number
│   └── lastActive: timestamp
└── achievements/
    ├── badges: array
    ├── completedQuizzes: array
    └── certificates: array
```

### 2. Quizzes Collection

```
/quizzes/{quizId}/
├── title: string
├── description: string
├── category: string
├── difficulty: "easy" | "medium" | "hard"
├── timeLimit: number (seconds)
├── totalPoints: number
├── isPublished: boolean
├── createdAt: timestamp
├── updatedAt: timestamp
├── stats/
│   ├── totalAttempts: number
│   ├── averageScore: number
│   └── completionRate: number
└── questions: array of objects
    ├── id: string
    ├── question: string
    ├── options: array[4]
    ├── correctAnswer: number (index)
    ├── explanation: string
    ├── points: number
    └── category: string
```

### 3. Categories Collection

```
/categories/{categoryId}/
├── name: string
├── description: string
├── icon: string
├── color: string
├── quizCount: number
├── isActive: boolean
└── order: number
```

### 4. Quiz Results Collection

```
/quizResults/{resultId}/
├── userId: string
├── quizId: string
├── score: number
├── totalPoints: number
├── timeSpent: number
├── completedAt: timestamp
├── answers: array of objects
│   ├── questionId: string
│   ├── selectedAnswer: number
│   ├── isCorrect: boolean
│   └── timeSpent: number
└── metadata/
    ├── deviceType: string
    └── quizVersion: string
```

### 5. Leaderboards Collection

```
/leaderboards/{period}/
├── type: "daily" | "weekly" | "monthly" | "allTime"
├── updatedAt: timestamp
└── rankings: array of objects
    ├── userId: string
    ├── userName: string
    ├── avatar: string
    ├── score: number
    ├── quizzesCompleted: number
    └── rank: number
```

## Security Rules Example

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read/write their own data
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Quizzes are readable by all authenticated users
    match /quizzes/{quizId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && hasAdminRole();
    }

    // Quiz results are private to the user
    match /quizResults/{resultId} {
      allow read, write: if request.auth != null &&
        resource.data.userId == request.auth.uid;
    }

    // Leaderboards are read-only for users
    match /leaderboards/{period} {
      allow read: if request.auth != null;
    }
  }
}
```

## Indexes Needed

- quizzes: category, difficulty, createdAt
- quizResults: userId, completedAt
- leaderboards: rankings.score (descending)

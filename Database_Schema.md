## Schema a entité associatif

```mermaid
erDiagram
    users ||--o{ user_courses : enrolls
    users ||--o{ lesson_progress : tracks
    users ||--o{ exercise_attempts : attempts
    users ||--o{ messages : sends
    users {
        bigint id PK
        string name
        string email UK
        timestamp email_verified_at
        string password
        text two_factor_secret
        text two_factor_recovery_codes
        timestamp two_factor_confirmed_at
        string remember_token
        enum role "student,teacher,admin"
        string native_language
        integer current_streak
        timestamp last_activity_date
        timestamp created_at
        timestamp updated_at
    }

    languages {
        bigint id PK
        string name "English, Spanish, French, etc"
        string code "en, es, fr"
        string flag_icon
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    courses ||--o{ modules : contains
    courses }o--|| languages : teaches
    courses }o--|| users : created_by
    courses {
        bigint id PK
        bigint language_id FK
        bigint teacher_id FK
        string title
        text description
        enum level "beginner,intermediate,advanced"
        string thumbnail
        boolean is_published
        integer order
        timestamp created_at
        timestamp updated_at
    }

    modules ||--o{ lessons : contains
    modules }o--|| courses : belongs_to
    modules {
        bigint id PK
        bigint course_id FK
        string title
        text description
        integer order
        timestamp created_at
        timestamp updated_at
    }

    lessons ||--o{ lesson_contents : has
    lessons ||--o{ exercises : contains
    lessons }o--|| modules : belongs_to
    lessons {
        bigint id PK
        bigint module_id FK
        string title
        text description
        integer order
        integer duration_minutes
        timestamp created_at
        timestamp updated_at
    }

    lesson_contents }o--|| lessons : belongs_to
    lesson_contents {
        bigint id PK
        bigint lesson_id FK
        enum content_type "text,video,audio,image"
        text content "text content or file path"
        integer order
        timestamp created_at
        timestamp updated_at
    }

    exercises ||--o{ questions : contains
    exercises }o--|| lessons : belongs_to
    exercises {
        bigint id PK
        bigint lesson_id FK
        string title
        text instructions
        integer passing_score "minimum score to pass"
        integer order
        timestamp created_at
        timestamp updated_at
    }

    questions ||--o{ question_options : has
    questions }o--|| exercises : belongs_to
    questions {
        bigint id PK
        bigint exercise_id FK
        enum question_type "multiple_choice,fill_in_blank,translation,matching"
        text question_text
        text correct_answer "for fill_in_blank and translation"
        integer points
        integer order
        timestamp created_at
        timestamp updated_at
    }

    question_options }o--|| questions : belongs_to
    question_options {
        bigint id PK
        bigint question_id FK
        text option_text
        boolean is_correct
        integer order
        timestamp created_at
        timestamp updated_at
    }

    user_courses }o--|| users : enrolled_by
    user_courses }o--|| courses : enrollment_in
    user_courses {
        bigint id PK
        bigint user_id FK
        bigint course_id FK
        timestamp enrolled_at
        integer progress_percentage
        timestamp last_accessed_at
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }

    lesson_progress }o--|| users : tracked_by
    lesson_progress }o--|| lessons : progress_in
    lesson_progress {
        bigint id PK
        bigint user_id FK
        bigint lesson_id FK
        boolean is_completed
        timestamp completed_at
        timestamp created_at
        timestamp updated_at
    }

    exercise_attempts }o--|| users : attempted_by
    exercise_attempts }o--|| exercises : attempt_of
    exercise_attempts {
        bigint id PK
        bigint user_id FK
        bigint exercise_id FK
        integer score
        integer max_score
        boolean is_passed
        json answers "stores user answers"
        integer attempt_number
        timestamp created_at
        timestamp updated_at
    }

    conversations ||--o{ messages : contains
    conversations }o--|| users : student_participant
    conversations }o--|| users : teacher_participant
    conversations {
        bigint id PK
        bigint student_id FK
        bigint teacher_id FK
        bigint last_message_id FK
        timestamp last_message_at
        timestamp created_at
        timestamp updated_at
    }

    messages }o--|| conversations : belongs_to
    messages }o--|| users : sent_by
    messages {
        bigint id PK
        bigint conversation_id FK
        bigint sender_id FK
        text message
        boolean is_read
        timestamp read_at
        timestamp created_at
        timestamp updated_at
    }
```
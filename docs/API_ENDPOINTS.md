# Quill.Ai v2 - API Endpoints Documentation

All requests must include a Bearer JWT Token in the `Authorization` header, obtained during user authentication.

---

## 1. Authentication Endpoints (Supabase Auth Middleware)

These are managed by Supabase client-side or proxies through the Node.js backend.

### 1.1. Sign Up
* **URL**: `/api/auth/signup`
* **Method**: `POST`
* **Headers**: `Content-Type: application/json`
* **Body**:
```json
{
  "email": "student@supmti.ma",
  "password": "securepassword123",
  "full_name": "Amjad Sarhiri",
  "university": "SupMTI Meknès",
  "major": "ISII"
}
```
* **Response (201 Created)**:
```json
{
  "user": {
    "id": "e67417db-cb80-4966-8800-474be6bb4c9e",
    "email": "student@supmti.ma",
    "user_metadata": {
      "full_name": "Amjad Sarhiri",
      "university": "SupMTI Meknès",
      "major": "ISII"
    }
  },
  "session": {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "def456..."
  }
}
```

### 1.2. Log In
* **URL**: `/api/auth/login`
* **Method**: `POST`
* **Body**:
```json
{
  "email": "student@supmti.ma",
  "password": "securepassword123"
}
```
* **Response (200 OK)**:
```json
{
  "session": {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "def456..."
  }
}
```

---

## 2. Tasks Endpoints

### 2.1. List Tasks
* **URL**: `/api/tasks`
* **Method**: `GET`
* **Response (200 OK)**:
```json
[
  {
    "id": "2ac1647a-773a-4db3-9877-cd2e0e0a5c4e",
    "title": "Projet de Base de Données NoSQL",
    "description": "Implémentation d'un cluster MongoDB et tests de performance",
    "course_name": "Systèmes Distribués",
    "due_date": "2026-07-15T23:59:59Z",
    "priority": "high",
    "status": "todo",
    "estimated_pomodoros": 4,
    "completed_pomodoros": 1,
    "created_at": "2026-07-03T18:00:00Z"
  }
]
```

### 2.2. Create Task
* **URL**: `/api/tasks`
* **Method**: `POST`
* **Body**:
```json
{
  "title": "Préparation PFE SupMTI",
  "description": "Rédaction du chapitre d'architecture et de sécurité backend",
  "course_name": "PFE",
  "due_date": "2026-07-20T12:00:00Z",
  "priority": "high",
  "estimated_pomodoros": 6
}
```
* **Response (201 Created)**: Returns the newly created task object.

### 2.3. Update Task
* **URL**: `/api/tasks/:id`
* **Method**: `PUT`
* **Body**:
```json
{
  "status": "in_progress",
  "completed_pomodoros": 2
}
```
* **Response (200 OK)**: Returns the updated task object.

### 2.4. Delete Task
* **URL**: `/api/tasks/:id`
* **Method**: `DELETE`
* **Response (204 No Content)**

---

## 3. Pomodoro Sessions Endpoints

### 3.1. Log Pomodoro Session
* **URL**: `/api/pomodoro`
* **Method**: `POST`
* **Body**:
```json
{
  "task_id": "2ac1647a-773a-4db3-9877-cd2e0e0a5c4e",
  "duration_minutes": 25,
  "type": "focus"
}
```
* **Response (201 Created)**:
```json
{
  "id": "ff86fa91-5a49-43c3-b09e-17387cc8bf2c",
  "user_id": "e67417db-cb80-4966-8800-474be6bb4c9e",
  "task_id": "2ac1647a-773a-4db3-9877-cd2e0e0a5c4e",
  "duration_minutes": 25,
  "type": "focus",
  "completed_at": "2026-07-04T00:45:00Z"
}
```

### 3.2. Fetch Daily Stats
* **URL**: `/api/pomodoro/stats`
* **Method**: `GET`
* **Response (200 OK)**:
```json
{
  "total_focus_minutes_today": 75,
  "sessions_completed_today": 3,
  "goal_percentage": 62.5
}
```

---

## 4. Mystro AI (Companion) Endpoints

### 4.1. Send Chat Message
* **URL**: `/api/mystro/chat`
* **Method**: `POST`
* **Body**:
```json
{
  "message": "Mystro, je me sens un peu débordé par mon projet de Réseaux. Comment puis-je le structurer ?"
}
```
* **Response (200 OK)**:
```json
{
  "user_message": {
    "id": "e81d11aa-b772-4d2b-aa90-b9df89ee0df1",
    "sender": "user",
    "content": "Mystro, je me sens un peu débordé par mon projet de Réseaux. Comment puis-je le structurer ?",
    "created_at": "2026-07-04T00:50:00Z"
  },
  "mystro_response": {
    "id": "5cb8db04-a1df-419b-a78d-195f00e99818",
    "sender": "mystro",
    "content": "Je comprends tout à fait, Amjad. Respirons un coup. Pour ton projet de Réseaux (ISII), commençons par isoler la topologie logique de l'infrastructure physique. Quel protocole de routage dynamique dois-tu implémenter en premier ? Prenons 5 minutes pour y réfléchir ensemble.",
    "created_at": "2026-07-04T00:50:02Z"
  }
}
```

### 4.2. Fetch Chat History
* **URL**: `/api/mystro/history`
* **Method**: `GET`
* **Response (200 OK)**: Returns an array of message logs sorted by `created_at` ascending.

---

## 5. AI Notes and Flashcards Generation

### 5.1. Generate Flashcards from text
* **URL**: `/api/ai/flashcards/generate`
* **Method**: `POST`
* **Body**:
```json
{
  "text_content": "Le protocole OSPF (Open Shortest Path First) est un protocole de routage interne à état de liens. Il utilise l'algorithme de Dijkstra pour calculer le chemin le plus court."
}
```
* **Response (200 OK)**:
```json
{
  "flashcards": [
    {
      "question": "Quel algorithme est utilisé par le protocole OSPF pour calculer les chemins les plus courts ?",
      "answer": "L'algorithme de Dijkstra."
    },
    {
      "question": "De quel type de protocole de routage interne s'agit-il pour OSPF ?",
      "answer": "Un protocole de routage à état de liens."
    }
  ]
}
```

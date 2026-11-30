# 🤖 chat-bot

A simple AI chatbot built with **Spring Boot** and **Spring AI**, powered by the [NVIDIA NIM API](https://build.nvidia.com).

## 🛠️ Tech Stack

- Java 21
- Spring Boot 4.2
- Spring AI 2.1 (OpenAI starter, pointed at NVIDIA NIM)
- Model: `nvidia/nemotron-3.5-lightning-30b-a3b`

## ⚙️ Setup

### 1. Get an API key
Create a free key at [build.nvidia.com](https://build.nvidia.com).

### 2. Set the API key (PowerShell)
```powershell
$env:NVIDIA_API_KEY="nvapi-*****"
```

Verify it's set:
```powershell
echo $env:NVIDIA_API_KEY
```

### 3. Run the app
In the **same terminal**:
```powershell
.\mvnw spring-boot:run
```

The app starts at `http://localhost:8080`.

## 🚀 Usage

Open **another terminal** and try:

### Chat (full response)
```powershell
curl.exe -X POST -G "http://localhost:8080/chat" --data-urlencode "message=Hello!"
```

### Stream (word by word)
```powershell
curl.exe -N --get "http://localhost:8080/stream" --data-urlencode "message=Tell me a story about a thirsty crow"
```

## 📡 Endpoints

| Method | Endpoint  | Param     | Description                 |
|--------|-----------|-----------|-----------------------------|
| POST   | `/chat`   | `message` | Returns the full response   |
| GET    | `/stream` | `message` | Streams the response live   |

## ⚠️ Notes

- The key is set only for the current terminal session. Set it again whenever you open a new terminal.
- Never commit your real API key.

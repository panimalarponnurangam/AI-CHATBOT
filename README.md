# AI-CHATBOT
## Introduction
I would like to introduce our AI-powered Enterprise Support Chatbot designed for large public-sector organizations.
It uses Deep Learning and NLP to understand employee queries naturally. It answers multi-domain questions related to 
HR policies, IT support, company services, and internal events.

## procedure
### Step 1: Install Tools

Install these (if not already):

Python

VS Code

### Step 2: Create Folder

Create a folder named:
```
ChatbotProject
```
### Step 3: Create Files

Inside the folder, create:

app.py → chatbot code

templates/index.html → chatbot UI

otp_service.py → email OTP (2-factor login)

### Step 4: Install Packages

Open Terminal/Command Prompt and run:
````
pip install flask transformers torch nltk
````
### Step 5: Add Code

Add code in Folder 

### Step 6: Run Chatbot

In terminal:
```
python app.py
```

It will start the chatbot.

### Step 7: Open in Browser

Open:
```
http://localhost:5000
```

Chatbot appears 

### Step 8: Test It

Test:

HR question

IT support question

Company info...etc

## HTML CODE
````
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Chatbot</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f0f2f5;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.chat-container {
    width: 400px;
    background: white;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.15);
    display: flex;
    flex-direction: column;
}

.chat-header {
    background: #005bbb;
    color: white;
    padding: 15px;
    font-size: 18px;
    font-weight: bold;
    text-align: center;
    border-radius: 10px 10px 0 0;
}

.chat-box {
    height: 400px;
    overflow-y: auto;
    padding: 15px;
    font-size: 14px;
}

.user-msg {
    text-align: right;
    margin-bottom: 10px;
    background: #e1ffc7;
    padding: 8px;
    border-radius: 8px;
    display: inline-block;
}

.bot-msg {
    text-align: left;
    margin-bottom: 10px;
    background: #f1f1f1;
    padding: 8px;
    border-radius: 8px;
    display: inline-block;
}

.input-box {
    display: flex;
    border-top: 1px solid #ccc;
}

input {
    width: 80%;
    padding: 10px;
    border: none;
}

button {
    width: 20%;
    background: #005bbb;
    color: white;
    border: none;
    cursor: pointer;
}
</style>
</head>

<body>
<div class="chat-container">
    <div class="chat-header">Employee AI Assistant 🤖</div>
    <div class="chat-box" id="chatBox"></div>

    <div class="input-box">
        <input type="text" id="userInput" placeholder="Ask HR, IT, policy questions...">
        <button onclick="sendMessage()">Send</button>
    </div>
</div>

<script src="script.js"></script>
</body>
</html>

````
## JAVA SCRIPT CODE
````
// Display message in chat box
function displayMessage(message, sender) {
    const chatBox = document.getElementById("chatBox");
    const msg = document.createElement("div");
    msg.className = sender === "user" ? "user-msg" : "bot-msg";
    msg.textContent = message;
    chatBox.appendChild(msg);
    chatBox.scrollTop = chatBox.scrollHeight;
}

async function sendMessage() {
    const userInput = document.getElementById("userInput");
    const text = userInput.value.trim();
    if (!text) return;

    displayMessage(text, "user");
    userInput.value = "";

    // Placeholder AI reply (we will replace this with real AI next)
    const botReply = await getBotReply(text);
    displayMessage(botReply, "bot");
}

// Temporary response logic
async function getBotReply(userText) {
    userText = userText.toLowerCase();

    if (userText.includes("leave policy")) {
        return "Our HR leave policy allows 30 days annual leave, 12 casual leaves, and medical leave as per rules.";
    }
    else if (userText.includes("holiday") || userText.includes("festival")) {
        return "You can check the official holiday list on the HR portal.";
    }
    else if (userText.includes("wifi issue") || userText.includes("internet")) {
        return "For network issues, raise an IT support ticket through the Helpdesk Portal.";
    }
    else if (userText.includes("salary") || userText.includes("pay slip")) {
        return "Payslips are available on the employee self-service portal at the end of every month.";
    }
    else if (userText.includes("event")) {
        return "Upcoming events details can be viewed on the internal intranet news board.";
    }
    else if (userText.includes("hi") || userText.includes("hello")) {
        return "Hello! How can I assist you today?";
    }
    else if (userText.includes("Why should we hire you") || userText.includes("hire")) {
        return "You should hire me because I am a fast learner, motivated, and committed.I have the technical skills required for this role and the willingness to work hard and grow with your company.";
    }
    else if (userText.includes("What are your salary expectations?") || userText.includes("money")) {
        return "Based on industry standards, I would prefer a competitive package that matches my skills and qualifications.";
    }

    return "Thank you for your query. Our AI module will be updated to answer this soon.";
}

// Send message on Enter key
document.addEventListener("keydown", function (event) {
    if (event.key === "Enter") {
        sendMessage();
    }
});

````

## CSS CODE
````
/* General Styles */
body {
  font-family: Arial, sans-serif;
  background-color: #121212;
  margin: 0;
  padding: 0;
  color: #fff;
}

/* Floating Chat Icon */
#chatbot-icon {
  position: fixed;
  bottom: 20px;
  right: 20px;
  width: 60px;
  height: 60px;
  background-color: #d32f2f;
  color: white;
  font-size: 30px;
  display: flex;
  justify-content: center;
  align-items: center;
  border-radius: 50%;
  box-shadow: 0 0 15px rgba(0, 0, 0, 0.4);
  cursor: pointer;
  transition: transform 0.2s, background-color 0.2s;
}

#chatbot-icon:hover {
  background-color: #b71c1c;
  transform: scale(1.1);
}

/* Chatbot Container */
#chatbot-container {
  position: fixed;
  bottom: 80px;
  right: 20px;
  width: 350px;
  height: 450px;
  background-color: #1f1f1f;
  border-radius: 15px;
  box-shadow: 0 0 20px rgba(0, 0, 0, 0.6);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

/* Hide Chatbot Initially */
.hidden {
  display: none !important;
}

/* Chatbot Header */
#chatbot-header {
  background-color: #d32f2f;
  color: white;
  padding: 15px;
  border-top-left-radius: 15px;
  border-top-right-radius: 15px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 18px;
}

#close-btn {
  background: none;
  border: none;
  color: white;
  font-size: 20px;
  cursor: pointer;
}

/* Chatbot Body */
#chatbot-body {
  flex: 1;
  padding: 10px;
  overflow-y: auto;
}

/* Chatbot Messages */
#chatbot-messages {
  display: flex;
  flex-direction: column;
}

.message {
  margin-bottom: 15px;
  padding: 12px;
  border-radius: 8px;
  max-width: 85%;
}

.message.user {
  background-color: #d32f2f;
  color: white;
  align-self: flex-end;
}

.message.bot {
  background-color: #333;
  color: white;
  align-self: flex-start;
}

/* Input Section */
#chatbot-input-container {
  display: flex;
  padding: 10px;
  border-top: 1px solid #444;
  background-color: #2c2c2c;
}

#chatbot-input {
  flex: 1;
  padding: 10px;
  border: 1px solid #444;
  border-radius: 10px;
  background-color: #333;
  color: white;
}

#send-btn {
  margin-left: 10px;
  padding: 10px 15px;
  background-color: #d32f2f;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 16px;
}

#send-btn:hover {
  background-color: #b71c1c;
}
````

## OUTPUT
<img src="https://github.com/user-attachments/assets/e54f9d8f-36aa-4b6c-9a2c-d0f02bb8cbaa" />


## Result
The AI-based enterprise chatbot was successfully developed to assist employees of a public-sector organization. 
The system understands queries related to HR policies, IT support, and internal office information using Natural Language Processing.

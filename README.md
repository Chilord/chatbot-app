# Simple Real-Time Chat App (Vue + Flask + WebSockets)

This architecture gives you:

* User login (simple username-based auth)
* Individual chats
* Group creation
* Group messaging
* Real-time updates via WebSockets
* Clean structure for extending later
* Minimal dependencies
* Easy local development

Stack:

* Frontend: Vue.js
* Backend: Flask
* WebSockets: Flask-SocketIO
* Database: SQLite

---

# Final App Features

## Authentication

* Enter username
* User auto-created if not existing
* Session-based auth

## Chats

### Direct Messages

* User-to-user conversations
* Persistent history

### Groups

* Create groups
* Add members
* Group message history

## Real-Time Messaging

* Live updates
* Online rooms
* Instant delivery

---

# Project Structure

```txt
chat-app/
│
├── backend/
│   ├── app.py
│   ├── models.py
│   ├── requirements.txt
│   └── chat.db
│
└── frontend/
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── main.js
        ├── App.vue
        ├── api.js
        └── components/
            ├── Login.vue
            ├── Sidebar.vue
            ├── ChatWindow.vue
            └── CreateGroup.vue
```

---

# Backend Setup (Flask)

## Install

```bash
cd backend

python -m venv venv

# Linux/Mac
source venv/bin/activate

# Windows
venv\Scripts\activate

pip install flask flask-sqlalchemy flask-cors flask-socketio eventlet
```

---

# requirements.txt

```txt
flask
flask-sqlalchemy
flask-cors
flask-socketio
eventlet
```

---

# Database Models

## models.py

```python
from flask_sqlalchemy import SQLAlchemy
from datetime import datetime

db = SQLAlchemy()

group_members = db.Table(
    'group_members',
    db.Column('user_id', db.Integer, db.ForeignKey('user.id')),
    db.Column('group_id', db.Integer, db.ForeignKey('group.id'))
)

class User(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(80), unique=True)

class Group(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(120))

    members = db.relationship(
        'User',
        secondary=group_members,
        backref='groups'
    )

class Message(db.Model):
    id = db.Column(db.Integer, primary_key=True)

    sender_id = db.Column(db.Integer, db.ForeignKey('user.id'))
    sender = db.relationship('User')

    content = db.Column(db.Text)

    timestamp = db.Column(
        db.DateTime,
        default=datetime.utcnow
    )

    # direct chat
    receiver_id = db.Column(
        db.Integer,
        db.ForeignKey('user.id'),
        nullable=True
    )

    # group chat
    group_id = db.Column(
        db.Integer,
        db.ForeignKey('group.id'),
        nullable=True
    )
```

---

# Main Flask App

## app.py

```python
from flask import Flask, request, jsonify
from flask_cors import CORS
from flask_socketio import SocketIO, emit, join_room
from models import db, User, Message, Group

app = Flask(__name__)

app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///chat.db'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False

db.init_app(app)

CORS(app)

socketio = SocketIO(
    app,
    cors_allowed_origins="*"
)

with app.app_context():
    db.create_all()

# -------------------
# AUTH
# -------------------

@app.route('/login', methods=['POST'])
def login():
    data = request.json
    username = data['username']

    user = User.query.filter_by(
        username=username
    ).first()

    if not user:
        user = User(username=username)
        db.session.add(user)
        db.session.commit()

    return jsonify({
        'id': user.id,
        'username': user.username
    })

# -------------------
# USERS
# -------------------

@app.route('/users')
def users():
    all_users = User.query.all()

    return jsonify([
        {
            'id': u.id,
            'username': u.username
        }
        for u in all_users
    ])

# -------------------
# DIRECT MESSAGES
# -------------------

@app.route('/messages/<int:user1>/<int:user2>')
def get_messages(user1, user2):

    messages = Message.query.filter(
        (
            (Message.sender_id == user1) &
            (Message.receiver_id == user2)
        ) |
        (
            (Message.sender_id == user2) &
            (Message.receiver_id == user1)
        )
    ).order_by(Message.timestamp).all()

    return jsonify([
        {
            'id': m.id,
            'content': m.content,
            'sender_id': m.sender_id,
            'receiver_id': m.receiver_id,
            'timestamp': m.timestamp.isoformat()
        }
        for m in messages
    ])

# -------------------
# GROUPS
# -------------------

@app.route('/groups', methods=['GET'])
def groups():
    groups = Group.query.all()

    return jsonify([
        {
            'id': g.id,
            'name': g.name,
            'members': [
                {
                    'id': m.id,
                    'username': m.username
                }
                for m in g.members
            ]
        }
        for g in groups
    ])

@app.route('/groups', methods=['POST'])
def create_group():

    data = request.json

    group = Group(
        name=data['name']
    )

    users = User.query.filter(
        User.id.in_(data['member_ids'])
    ).all()

    group.members = users

    db.session.add(group)
    db.session.commit()

    return jsonify({
        'id': group.id,
        'name': group.name
    })

@app.route('/groups/<int:group_id>/messages')
def group_messages(group_id):

    messages = Message.query.filter_by(
        group_id=group_id
    ).order_by(Message.timestamp).all()

    return jsonify([
        {
            'id': m.id,
            'content': m.content,
            'sender_id': m.sender_id,
            'group_id': m.group_id,
            'timestamp': m.timestamp.isoformat()
        }
        for m in messages
    ])

# -------------------
# SOCKET EVENTS
# -------------------

@socketio.on('join')
def on_join(data):

    room = data['room']

    join_room(room)

@socketio.on('direct_message')
def handle_direct_message(data):

    msg = Message(
        sender_id=data['sender_id'],
        receiver_id=data['receiver_id'],
        content=data['content']
    )

    db.session.add(msg)
    db.session.commit()

    room = f"dm_{min(data['sender_id'], data['receiver_id'])}_{max(data['sender_id'], data['receiver_id'])}"

    emit(
        'new_message',
        {
            'id': msg.id,
            'sender_id': msg.sender_id,
            'receiver_id': msg.receiver_id,
            'content': msg.content,
            'timestamp': msg.timestamp.isoformat()
        },
        room=room
    )

@socketio.on('group_message')
def handle_group_message(data):

    msg = Message(
        sender_id=data['sender_id'],
        group_id=data['group_id'],
        content=data['content']
    )

    db.session.add(msg)
    db.session.commit()

    emit(
        'new_group_message',
        {
            'id': msg.id,
            'sender_id': msg.sender_id,
            'group_id': msg.group_id,
            'content': msg.content,
            'timestamp': msg.timestamp.isoformat()
        },
        room=f"group_{data['group_id']}"
    )

if __name__ == '__main__':
    socketio.run(
        app,
        host='0.0.0.0',
        port=5000,
        debug=True
    )
```

---

# Frontend Setup (Vue)

## Create App

```bash
npm create vite@latest frontend -- --template vue

cd frontend

npm install

npm install axios socket.io-client
```

---

# API Utility

## src/api.js

```javascript
import axios from "axios"

export const api = axios.create({
  baseURL: "http://localhost:5000"
})
```

---

# main.js

```javascript
import { createApp } from 'vue'
import App from './App.vue'

createApp(App).mount('#app')
```

---

# App.vue

```vue
<template>
  <div>
    <Login
      v-if="!user"
      @logged-in="setUser"
    />

    <div v-else class="layout">

      <Sidebar
        :user="user"
        @select-chat="selectChat"
      />

      <ChatWindow
        v-if="selectedChat"
        :chat="selectedChat"
        :user="user"
      />
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

import Login from './components/Login.vue'
import Sidebar from './components/Sidebar.vue'
import ChatWindow from './components/ChatWindow.vue'

const user = ref(null)
const selectedChat = ref(null)

function setUser(u) {
  user.value = u
}

function selectChat(chat) {
  selectedChat.value = chat
}
</script>

<style>
body {
  margin: 0;
  font-family: Arial;
}

.layout {
  display: flex;
  height: 100vh;
}
</style>
```

---

# Login Component

## Login.vue

```vue
<template>
  <div class="login">
    <input
      v-model="username"
      placeholder="Username"
    />

    <button @click="login">
      Login
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { api } from '../api'

const emit = defineEmits(['logged-in'])

const username = ref('')

async function login() {

  const res = await api.post('/login', {
    username: username.value
  })

  emit('logged-in', res.data)
}
</script>

<style>
.login {
  display: flex;
  gap: 10px;
  padding: 40px;
}
</style>
```

---

# Sidebar

## Sidebar.vue

```vue
<template>
  <div class="sidebar">

    <h3>Users</h3>

    <div
      v-for="u in users"
      :key="u.id"
      class="item"
      @click="openDM(u)"
    >
      {{ u.username }}
    </div>

    <h3>Groups</h3>

    <div
      v-for="g in groups"
      :key="g.id"
      class="item"
      @click="openGroup(g)"
    >
      {{ g.name }}
    </div>

    <CreateGroup
      :users="users"
      @created="loadGroups"
    />

  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { api } from '../api'

import CreateGroup from './CreateGroup.vue'

const props = defineProps(['user'])

const emit = defineEmits(['select-chat'])

const users = ref([])
const groups = ref([])

async function loadUsers() {
  const res = await api.get('/users')

  users.value = res.data.filter(
    u => u.id !== props.user.id
  )
}

async function loadGroups() {
  const res = await api.get('/groups')
  groups.value = res.data
}

function openDM(user) {
  emit('select-chat', {
    type: 'dm',
    user
  })
}

function openGroup(group) {
  emit('select-chat', {
    type: 'group',
    group
  })
}

onMounted(() => {
  loadUsers()
  loadGroups()
})
</script>

<style>
.sidebar {
  width: 250px;
  border-right: 1px solid #ccc;
  padding: 10px;
}

.item {
  padding: 10px;
  cursor: pointer;
}

.item:hover {
  background: #eee;
}
</style>
```

---

# Create Group Component

## CreateGroup.vue

```vue
<template>
  <div>

    <input
      v-model="name"
      placeholder="Group name"
    />

    <div
      v-for="u in users"
      :key="u.id"
    >
      <label>
        <input
          type="checkbox"
          :value="u.id"
          v-model="selected"
        />

        {{ u.username }}
      </label>
    </div>

    <button @click="create">
      Create Group
    </button>

  </div>
</template>

<script setup>
import { ref } from 'vue'
import { api } from '../api'

const props = defineProps(['users'])

const emit = defineEmits(['created'])

const name = ref('')
const selected = ref([])

async function create() {

  await api.post('/groups', {
    name: name.value,
    member_ids: selected.value
  })

  emit('created')
}
</script>
```

---

# Chat Window

## ChatWindow.vue

```vue
<template>
  <div class="chat">

    <div class="messages">

      <div
        v-for="m in messages"
        :key="m.id"
        class="message"
      >
        <b>
          {{ m.sender_id === user.id ? 'Me' : m.sender_id }}
        </b>

        : {{ m.content }}
      </div>

    </div>

    <div class="bottom">

      <input
        v-model="text"
        @keyup.enter="send"
      />

      <button @click="send">
        Send
      </button>

    </div>

  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { api } from '../api'

import { io } from 'socket.io-client'

const socket = io('http://localhost:5000')

const props = defineProps([
  'chat',
  'user'
])

const messages = ref([])
const text = ref('')

watch(
  () => props.chat,
  async () => {

    messages.value = []

    if (props.chat.type === 'dm') {

      const other = props.chat.user

      const room = `dm_${
        Math.min(props.user.id, other.id)
      }_${
        Math.max(props.user.id, other.id)
      }`

      socket.emit('join', {
        room
      })

      const res = await api.get(
        `/messages/${props.user.id}/${other.id}`
      )

      messages.value = res.data

    } else {

      const group = props.chat.group

      socket.emit('join', {
        room: `group_${group.id}`
      })

      const res = await api.get(
        `/groups/${group.id}/messages`
      )

      messages.value = res.data
    }
  },
  { immediate: true }
)

socket.on('new_message', msg => {
  messages.value.push(msg)
})

socket.on('new_group_message', msg => {
  messages.value.push(msg)
})

function send() {

  if (!text.value) return

  if (props.chat.type === 'dm') {

    socket.emit('direct_message', {
      sender_id: props.user.id,
      receiver_id: props.chat.user.id,
      content: text.value
    })

  } else {

    socket.emit('group_message', {
      sender_id: props.user.id,
      group_id: props.chat.group.id,
      content: text.value
    })
  }

  text.value = ''
}
</script>

<style>
.chat {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.messages {
  flex: 1;
  padding: 10px;
  overflow-y: auto;
}

.bottom {
  display: flex;
  padding: 10px;
  border-top: 1px solid #ccc;
}

.bottom input {
  flex: 1;
}
</style>
```

---

# Running the App

## Start Backend

```bash
cd backend

python app.py
```

Backend runs on:

```txt
http://localhost:5000
```

---

## Start Frontend

```bash
cd frontend

npm run dev
```

Frontend runs on:

```txt
http://localhost:5173
```

---

# How It Works

## Direct Messages

Users join a room:

```txt
dm_1_2
```

Both users share that room.

Messages broadcast to that room.

---

## Group Chats

Groups use rooms like:

```txt
group_5
```

All members receive updates instantly.

---

# Important Improvements You Should Add Later

This version is intentionally simple.

Before production, add:

## Authentication

* JWT auth
* Password hashing
* Sessions

## Security

* Rate limiting
* Input validation
* Permissions

## Scalability

* PostgreSQL
* Redis
* Message queues

## UX

* Typing indicators
* Read receipts
* Online status
* Notifications
* File uploads

---

# Recommended Next Step

Build these in order:

1. Better auth
2. Persistent login
3. User profiles
4. Online presence
5. Typing indicators
6. File uploads
7. Message reactions
8. End-to-end encryption
9. Mobile app
10. Deployment

---

# Deployment

## Backend

Deploy Flask to:

* [Render](https://render.com?utm_source=chatgpt.com)
* [Railway](https://railway.app?utm_source=chatgpt.com)

## Frontend

Deploy Vue app to:

* [Vercel](https://vercel.com?utm_source=chatgpt.com)
* [Netlify](https://www.netlify.com?utm_source=chatgpt.com)

---

# Why This Structure Is Good

This setup is:

* Easy to understand
* Real-time
* Modular
* Expandable
* Production-upgradable
* Minimal but complete

You can now build:

* Slack clone
* WhatsApp clone
* AI assistant chat
* Team collaboration tool
* Community platform
* Customer support system
* Voice/video chat extensions

<template>
  <div id="app-container">
    <!-- SCREEN 1: LOGIN VIEW -->
    <div v-if="!isLoggedIn" class="login-wrapper">
      <div class="login-card">
        <h2>Notes API Login</h2>
        <div class="form-group">
          <label>Username</label>
          <input type="text" v-model="loginForm.username" placeholder="Enter username" />
        </div>
        <div class="form-group">
          <label>Password</label>
          <input type="password" v-model="loginForm.password" placeholder="Enter password" />
        </div>
        <button @click="handleLogin" :disabled="isLoading">
          {{ isLoading ? 'Authenticating...' : 'Login' }}
        </button>
        <p v-if="errorMessage" class="error-text">{{ errorMessage }}</p>
      </div>
    </div>

    <!-- SCREEN 2: WORKSPACE DASHBOARD -->
    <div v-else class="dashboard-wrapper">
      <!-- Top Navigation Header -->
      <header class="app-header">
        <h1>Notes Manager</h1>
        <div class="header-actions">
          <button class="btn-add" @click="prepareNewNote">New Note (+)</button>
          <button class="btn-refresh" @click="fetchNotes">Refresh</button>
        </div>
      </header>

      <!-- Split Layout Body -->
      <main class="workspace">
        <!-- LEFT PANE: MASTER LIST -->
        <section class="master-pane">
          <div v-if="notes.length === 0" class="empty-state">No notes found.</div>
          <div 
            v-for="note in notes" 
            :key="note.id" 
            class="note-item"
            :class="{ active: selectedNote?.id === note.id, completed: note.is_completed }"
            @click="selectNote(note)"
          >
            <div class="note-status-indicator">
              {{ note.is_completed ? '●' : '○' }}
            </div>
            <div class="note-info">
              <strong :class="{ strikethrough: note.is_completed }">{{ note.title || 'Untitled' }}</strong>
              <p>{{ note.content }}</p>
            </div>
          </div>
        </section>

        <!-- RIGHT PANE: DETAIL WORKSPACE EDITOR -->
        <section class="detail-pane">
          <div v-if="!selectedNote" class="empty-state">
            Select a note from the left list or click "New Note" to create one.
          </div>
          <div v-else class="editor-container">
            <div class="editor-header">
              <!-- Inline Checkbox to toggle completion state -->
              <input 
                type="checkbox" 
                v-if="selectedNote.id !== 'NEW'"
                v-model="selectedNote.is_completed" 
                @change="toggleCompletion"
              />
              <input 
                type="text" 
                v-model="editorForm.title" 
                placeholder="Note Title" 
                class="title-input"
              />
              <button class="btn-save" @click="saveNote" :disabled="isSaving">
                {{ isSaving ? 'Saving...' : 'Save' }}
              </button>
              <button 
                v-if="selectedNote.id !== 'NEW'" 
                class="btn-delete" 
                @click="deleteNote"
              >
                Delete
              </button>
            </div>
            <textarea 
              v-model="editorForm.content" 
              placeholder="Start writing your content here..." 
              class="content-textarea"
            ></textarea>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'

// Configure API network configuration
const API_BASE = 'http://localhost:8002'
let jwtToken = null

// App Global States
const isLoggedIn = ref(false)
const isLoading = ref(false)
const isSaving = ref(false)
const errorMessage = ref('')
const notes = ref([])
const selectedNote = ref(null)

// Form States
const loginForm = reactive({ username: '', password: '' })
const editorForm = reactive({ title: '', content: '' })

// 1. Authenticate and cache JWT
async function handleLogin() {
  if (!loginForm.username || !loginForm.password) {
    errorMessage.value = 'Fields cannot be blank.'
    return
  }
  try {
    isLoading.value = true
    errorMessage.value = ''
    const response = await axios.post(`${API_BASE}/login`, loginForm)
    
    // Extract token matching Go response keys
    jwtToken = response.data.token || response.data.access_token || response.data.jwt
    isLoggedIn.value = true
    
    // Automatically load notes once verified
    await fetchNotes()
  } catch (err) {
    errorMessage.value = 'Authentication failed. Verify credentials.'
  } finally {
    isLoading.value = false
  }
}

// 2. Fetch User Notes Array
async function fetchNotes() {
  try {
    const response = await axios.get(`${API_BASE}/notes`, {
      headers: { Authorization: `Bearer ${jwtToken}` }
    })
    // Accept enveloped objects or raw lists safely
    const data = response.data
    notes.value = Array.isArray(data) ? data : (data.notes || data.data || [])
  } catch (err) {
    console.error('Error fetching data rows:', err)
  }
}

// 3. Selection Handlers
function selectNote(note) {
  selectedNote.value = note
  editorForm.title = note.title || ''
  editorForm.content = note.content || ''
}

function prepareNewNote() {
  selectedNote.value = { id: 'NEW', is_completed: false }
  editorForm.title = ''
  editorForm.content = ''
}

// 4. Mutation Save Handler (POST / PATCH)
async function saveNote() {
  if (!editorForm.title.trim()) {
    alert('Title is required')
    return
  }
  try {
    isSaving.value = true
    const isNew = selectedNote.value.id === 'NEW'
    
    if (isNew) {
      await axios.post(`${API_BASE}/notes`, editorForm, {
        headers: { Authorization: `Bearer ${jwtToken}` }
      })
    } else {
      await axios.patch(`${API_BASE}/notes/${selectedNote.value.id}`, editorForm, {
        headers: { Authorization: `Bearer ${jwtToken}` }
      })
    }
    
    selectedNote.value = null
    await fetchNotes()
  } catch (err) {
    alert('Error saving note data.')
  } finally {
    isSaving.value = false
  }
}

// 5. Toggle Completed Flag (PATCH)
async function toggleCompletion() {
  try {
    await axios.patch(`${API_BASE}/notes/${selectedNote.value.id}`, {
      is_completed: selectedNote.value.is_completed
    }, {
      headers: { Authorization: `Bearer ${jwtToken}` }
    })
    await fetchNotes()
  } catch (err) {
    alert('Failed to modify task state.')
  }
}

// 6. Destruction Handler (DELETE)
async function deleteNote() {
  if (!confirm('Permanently delete this record?')) return
  try {
    await axios.delete(`${API_BASE}/notes/${selectedNote.value.id}`, {
      headers: { Authorization: `Bearer ${jwtToken}` }
    })
    selectedNote.value = null
    await fetchNotes()
  } catch (err) {
    alert('Deletion execution failed.')
  }
}
</script>

<style>
/* Reset and core frame container configurations */
body, html { margin: 0; padding: 0; font-family: sans-serif; background: #f5f5f5; height: 100%; }
#app-container { height: 100vh; display: flex; }

/* Login Box Styles */
.login-wrapper { display: flex; width: 100%; justify-content: center; align-items: center; }
.login-card { background: white; padding: 40px; border-radius: 8px; box-shadow: 0 4px 12px rgba(0,0,0,0.1); width: 320px; }
.form-group { margin-bottom: 20px; display: flex; flex-direction: column; }
.form-group label { font-weight: bold; margin-bottom: 6px; font-size: 14px; }
.form-group input { padding: 10px; border: 1px solid #ccc; border-radius: 4px; font-size: 16px; }
button { padding: 12px; background: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; font-size: 16px; }
button:disabled { background: #cccccc; cursor: not-allowed; }
.error-text { color: red; text-align: center; margin-top: 15px; }

/* Dashboard Core Layout Frame */
.dashboard-wrapper { display: flex; flex-direction: column; width: 100%; height: 100%; }
.app-header { background: #e3f2fd; padding: 15px 24px; display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #bbdefb; }
.app-header h1 { margin: 0; font-size: 24px; color: #0d47a1; }
.header-actions button { margin-left: 10px; padding: 8px 16px; font-size: 14px; }
.btn-add { background: #28a745; }

/* Split Workspace layout mechanics */
.workspace { display: flex; flex: 1; overflow: hidden; }
.master-pane { flex: 1; background: white; border-right: 1px solid #e0e0e0; overflow-y: auto; }
.detail-pane { flex: 2; background: #fafafa; overflow: hidden; display: flex; flex-direction: column; }
.empty-state { display: flex; height: 100%; justify-content: center; align-items: center; color: #777; font-style: italic; }

/* List Row styling definitions */
.note-item { display: flex; padding: 16px; border-bottom: 1px solid #f0f0f0; cursor: pointer; transition: background 0.2s; }
.note-item:hover { background: #f8f9fa; }
.note-item.active { background: #e3f2fd; }
.note-status-indicator { margin-right: 12px; color: #007bff; font-size: 18px; }
.note-item.completed .note-status-indicator { color: #28a745; }
.note-info strong { display: block; font-size: 16px; }
.note-info p { margin: 4px 0 0; color: #666; font-size: 14px; white-space: nowrap; overflow: hidden; text-transform: none; text-overflow: ellipsis; max-width: 250px; }
.strikethrough { text-decoration: line-through; color: #888; }

/* Editor canvas area */
.editor-container { padding: 24px; display: flex; flex-direction: column; height: 100%; box-sizing: border-box; }
.editor-header { display: flex; align-items: center; margin-bottom: 20px; gap: 12px; }
.title-input { flex: 1; padding: 10px; font-size: 20px; font-weight: bold; border: none; border-bottom: 2px solid #ccc; background: transparent; }
.title-input:focus { outline: none; border-bottom-color: #007bff; }
.btn-save { background: #007bff; padding: 10px 20px; }
.btn-delete { background: #dc3545; padding: 10px 20px; }
.content-textarea { flex: 1; padding: 15px; border: 1px solid #ccc; border-radius: 4px; font-size: 16px; resize: none; font-family: inherit; }
</style>
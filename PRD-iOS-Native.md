# Product Requirements Document (PRD)
# Tilly iOS Native App

**Version:** 1.0
**Date:** 2026-01-02
**Author:** Product Team
**Status:** Draft

---

## 📋 Executive Summary

### Project Overview
Sviluppo di un'applicazione iOS nativa (iOS 18+) che replica tutte le funzionalità dell'attuale Progressive Web App "Tilly" - un relationship journal e personal CRM per mantenere connessioni significative con le persone importanti nella vita dell'utente.

### Key Changes from Web Version
- ❌ **No Authentication System**: rimozione completa di Clerk e sistema di login
- ❌ **No External Sync**: rimozione Jazz sync server
- ❌ **No Backend Services**: nessun server Hono/Astro
- ✅ **Local-Only Storage**: tutti i dati salvati localmente con SwiftData
- ✅ **AI API Integration**: mantenimento completo dell'integrazione Google Gemini API
- ✅ **Optional iCloud Sync**: possibilità di backup/sync via iCloud (opzionale, nativo Apple)

### Success Criteria
- App funzionante al 100% offline (eccetto AI features)
- Parità funzionale con la versione web per tutte le core features
- Performance native (avvio < 1s, UI fluida 60fps)
- Storage locale affidabile con SwiftData
- AI Assistant completamente funzionale con tool calling

---

## 🎯 Product Goals & Objectives

### Primary Goals
1. **Feature Parity**: replicare il 100% delle funzionalità core della versione web
2. **Native Experience**: sfruttare le capacità native iOS 18 (SwiftUI, SwiftData, Widgets)
3. **Offline-First**: funzionamento completo senza connessione (eccetto AI)
4. **Privacy-First**: tutti i dati salvati localmente sul device
5. **Zero Setup**: nessun account, nessun login, apri e usa

### Secondary Goals
- Widget iOS per quick access
- Shortcuts app integration
- Share extension per salvare note da altre app
- Export/Import dati per portabilità
- iCloud sync opzionale per backup automatico

### Non-Goals (Out of Scope)
- Multi-user collaboration/sharing
- Web companion app
- Android version
- Custom AI model training
- Social features

---

## 👥 User Personas

### Primary Persona: "Thoughtful Connector"
**Name:** Sarah, 32
**Occupation:** Product Manager
**Tech Savviness:** High
**Goals:**
- Mantenere relazioni significative nonostante lavoro intenso
- Ricordare dettagli importanti di conversazioni passate
- Ricevere promemoria per ricontattare persone
- Usare AI per automatizzare journaling

**Pain Points:**
- Dimentica di contattare amici/famiglia
- Perde traccia di conversazioni importanti
- Troppo occupata per journaling manuale
- Non vuole condividere dati personali con servizi cloud

---

## 🔑 Core Features & Requirements

### 1. PEOPLE MANAGEMENT

#### 1.1 Person Entity
**Description:** Gestione completa dei contatti personali

**User Stories:**
- Come utente, voglio creare una nuova persona con nome e foto
- Come utente, voglio organizzare le persone in liste/gruppi (es. #famiglia, #lavoro)
- Come utente, voglio vedere un summary AI-generato per ogni persona
- Come utente, voglio cercare persone per nome o tag
- Come utente, voglio eliminare persone (soft delete con possibilità di recovery)

**Acceptance Criteria:**
- [ ] Creazione persona con: nome (required), avatar (optional), summary (optional)
- [ ] Support per immagini avatar da camera o photo library
- [ ] Sistema di tagging con # (es. #famiglia, #amici, #lavoro)
- [ ] Ricerca full-text per nome e tags
- [ ] Lista persone con scroll infinito (performance con 1000+ persone)
- [ ] Ordinamento: alfabetico, data ultima modifica, data creazione
- [ ] Filtro per tags/liste
- [ ] Soft delete: persone eliminate vanno in lista "Inactive"
- [ ] Recovery da inactive list entro 30 giorni
- [ ] Permanent delete dopo 30 giorni (con conferma)

**Technical Specs:**
```swift
@Model
class Person {
    @Attribute(.unique) var id: UUID
    var name: String
    var summary: String?
    var avatarImageData: Data?
    var tags: [String] // Array di stringhe per liste/gruppi
    var createdAt: Date
    var updatedAt: Date
    var isInactive: Bool
    var inactiveSince: Date?

    @Relationship(deleteRule: .cascade, inverse: \Note.person)
    var notes: [Note]

    @Relationship(deleteRule: .cascade, inverse: \Reminder.person)
    var reminders: [Reminder]
}
```

**UI Components:**
- Person List View (main screen)
- Person Detail View
- Person Form (create/edit)
- Avatar Picker
- Tag Selector
- Search Bar with filters
- Inactive List View

---

#### 1.2 Person List View
**Description:** Schermata principale con lista di tutte le persone

**Acceptance Criteria:**
- [ ] Lista scrollabile con lazy loading
- [ ] Card per ogni persona mostra: avatar, nome, ultimo note/reminder
- [ ] Search bar sticky in cima
- [ ] Filter button per tags
- [ ] "+" button per creare nuova persona
- [ ] Swipe actions: edit, delete, add note, add reminder
- [ ] Pull-to-refresh (se necessario)
- [ ] Empty state se nessuna persona
- [ ] Navigation to person detail on tap

**Design Specs:**
- Card height: 72pt
- Avatar: 48x48pt circle
- Typography: name (headline), preview (subheadline)
- Spacing: 12pt between cards
- Swipe actions icons: pencil, trash, note.text, bell

---

#### 1.3 Person Detail View
**Description:** Vista dettagliata di una persona con tutte le sue note e reminder

**Acceptance Criteria:**
- [ ] Header con avatar grande, nome, summary
- [ ] Edit button in navigation bar
- [ ] Segmented control: Notes / Reminders
- [ ] Lista note ordinate per data (pinned in cima)
- [ ] Lista reminder ordinate per schedule
- [ ] "Add Note" e "Add Reminder" floating action buttons
- [ ] Empty state per notes e reminders
- [ ] Back navigation to person list

---

### 2. NOTES SYSTEM

#### 2.1 Note Entity
**Description:** Sistema di note markdown per ogni persona

**User Stories:**
- Come utente, voglio creare note per documentare interazioni
- Come utente, voglio scrivere note in markdown
- Come utente, voglio aggiungere immagini alle note
- Come utente, voglio pinnare note importanti
- Come utente, voglio cercare dentro le note
- Come utente, voglio eliminare note

**Acceptance Criteria:**
- [ ] Creazione nota con markdown support
- [ ] Support per immagini inline (da camera o library)
- [ ] Pin/unpin functionality
- [ ] Note pinned mostrate per prime
- [ ] Timestamp automatico (createdAt, updatedAt)
- [ ] Ricerca full-text dentro content
- [ ] Soft delete con recovery
- [ ] Character counter (opzionale)
- [ ] Markdown preview mode

**Technical Specs:**
```swift
@Model
class Note {
    @Attribute(.unique) var id: UUID
    var content: String // Markdown text
    var isPinned: Bool
    var createdAt: Date
    var updatedAt: Date
    var isInactive: Bool

    @Relationship var person: Person?
    @Relationship(deleteRule: .cascade) var images: [NoteImage]
}

@Model
class NoteImage {
    @Attribute(.unique) var id: UUID
    var imageData: Data
    var order: Int
    var createdAt: Date

    @Relationship var note: Note?
}
```

**UI Components:**
- Note List Item (in person detail)
- Note Editor View
- Markdown Renderer
- Image Picker & Gallery
- Pin Button

---

#### 2.2 Note Editor
**Description:** Editor per creare/modificare note con markdown

**Acceptance Criteria:**
- [ ] TextField multiline con markdown syntax highlighting (optional)
- [ ] Toolbar con markdown shortcuts (bold, italic, list, etc)
- [ ] Image picker button (camera/library)
- [ ] Image gallery preview inline
- [ ] Character count display
- [ ] Save button (auto-save ogni 3s opzionale)
- [ ] Cancel button con conferma se unsaved changes
- [ ] Pin toggle in navigation bar
- [ ] Delete button (solo in edit mode)

---

### 3. REMINDERS SYSTEM

#### 3.1 Reminder Entity
**Description:** Sistema di promemoria ricorrenti con notifiche locali

**User Stories:**
- Come utente, voglio creare reminder per ricontattare persone
- Come utente, voglio schedule ricorrenti (daily, weekly, monthly, yearly)
- Come utente, voglio ricevere notifiche push al momento giusto
- Come utente, voglio marcare reminder come completati
- Come utente, voglio vedere storico dei reminder completati

**Acceptance Criteria:**
- [ ] Creazione reminder con: testo, schedule, next date
- [ ] Schedule types: daily, weekly, biweekly, monthly, yearly, custom
- [ ] Local notifications al momento schedulato
- [ ] Mark as complete functionality
- [ ] Auto-schedule next occurrence dopo completion
- [ ] Reminder list ordinata per next date
- [ ] Filtri: active, completed, all
- [ ] Badge count per overdue reminders
- [ ] Snooze functionality (rimanda di 1 ora, 1 giorno, 1 settimana)

**Technical Specs:**
```swift
@Model
class Reminder {
    @Attribute(.unique) var id: UUID
    var text: String
    var schedule: ReminderSchedule // enum
    var nextDate: Date
    var lastCompletedAt: Date?
    var isActive: Bool
    var createdAt: Date
    var updatedAt: Date
    var isInactive: Bool

    @Relationship var person: Person?
    @Relationship(deleteRule: .cascade) var completionHistory: [ReminderCompletion]
}

enum ReminderSchedule: Codable {
    case daily
    case weekly
    case biweekly
    case monthly
    case quarterly
    case yearly
    case custom(days: Int)
}

@Model
class ReminderCompletion {
    @Attribute(.unique) var id: UUID
    var completedAt: Date
    var scheduledFor: Date

    @Relationship var reminder: Reminder?
}
```

**UI Components:**
- Reminder List View
- Reminder Form (create/edit)
- Schedule Picker
- Completion Button
- History View

---

#### 3.2 Local Notifications
**Description:** Sistema di notifiche push locali

**Acceptance Criteria:**
- [ ] Request notification permissions on first app launch
- [ ] Schedule local notification per ogni reminder
- [ ] Notification content: person name + reminder text
- [ ] Tap notification apre app su person detail
- [ ] Badge count per overdue reminders
- [ ] Settings per disable notifications
- [ ] Custom notification time (default: 9:00 AM)
- [ ] Timezone handling corretto

---

### 4. AI ASSISTANT (TILLY CHAT)

#### 4.1 Chat Interface
**Description:** Interfaccia conversazionale con AI per gestire persone/note/reminder

**User Stories:**
- Come utente, voglio chattare con Tilly per aggiungere note velocemente
- Come utente, voglio chiedere a Tilly di creare reminder per me
- Come utente, voglio che Tilly mi suggerisca azioni basate sul contesto
- Come utente, voglio vedere lo storico della chat
- Come utente, voglio cancellare la chat history

**Acceptance Criteria:**
- [ ] Chat UI con message bubbles (user/assistant)
- [ ] Input field con auto-grow
- [ ] Send button (disabled se empty)
- [ ] Streaming responses (typewriter effect)
- [ ] Loading indicator durante AI response
- [ ] Error handling con retry
- [ ] Scroll to bottom su new message
- [ ] Message timestamps
- [ ] Clear chat button (con conferma)
- [ ] Offline state indicator

**Technical Specs:**
```swift
@Model
class ChatMessage {
    @Attribute(.unique) var id: UUID
    var role: MessageRole // enum: user, assistant, tool
    var content: String
    var timestamp: Date
    var toolCalls: [ToolCall]? // For AI tool execution
    var isError: Bool
}

enum MessageRole: String, Codable {
    case user
    case assistant
    case tool
}

struct ToolCall: Codable {
    let id: String
    let name: String
    let arguments: String
}
```

**UI Components:**
- Chat View
- Message Bubble
- Input Field
- Send Button
- Loading Indicator
- Error Banner

---

#### 4.2 Google Gemini Integration
**Description:** Integrazione con Google Gemini API per AI capabilities

**Acceptance Criteria:**
- [ ] API key configuration (stored in UserDefaults o Keychain)
- [ ] POST request to Gemini API con streaming
- [ ] Support per tool calling (function calling)
- [ ] Context window management (max 10 messages)
- [ ] Token counting e cost estimation
- [ ] Error handling per rate limits, network errors
- [ ] Retry logic con exponential backoff
- [ ] Timeout handling (30s max)

**API Configuration:**
```swift
struct GeminiConfig {
    static let baseURL = "https://generativelanguage.googleapis.com/v1beta"
    static let model = "gemini-2.0-flash-exp" // o gemini-1.5-pro
    static let maxTokens = 2048
    static let temperature = 0.7
}
```

**Tools Available:**
1. `listPeople` - Get all people with optional filter
2. `getPersonDetails` - Get specific person with notes/reminders
3. `createPerson` - Create new person
4. `updatePerson` - Update person details
5. `deletePerson` - Soft delete person
6. `listNotes` - Get notes for a person
7. `createNote` - Add note to person
8. `updateNote` - Edit existing note
9. `deleteNote` - Soft delete note
10. `listReminders` - Get reminders for a person
11. `createReminder` - Add reminder to person
12. `updateReminder` - Edit existing reminder
13. `deleteReminder` - Soft delete reminder
14. `completeReminder` - Mark reminder as complete

---

#### 4.3 Tool Execution Engine
**Description:** Sistema per eseguire tool calls richiesti dall'AI

**Acceptance Criteria:**
- [ ] Parse tool calls da Gemini response
- [ ] Execute tools against SwiftData context
- [ ] Return tool results to AI
- [ ] Handle errors in tool execution
- [ ] Atomic transactions (rollback on error)
- [ ] Logging per debugging
- [ ] Support per multiple tool calls in parallelo

**Implementation Pattern:**
```swift
class AIToolExecutor {
    let modelContext: ModelContext

    func execute(toolCall: ToolCall) async throws -> String {
        switch toolCall.name {
        case "createPerson":
            return try await createPerson(arguments: toolCall.arguments)
        case "listNotes":
            return try await listNotes(arguments: toolCall.arguments)
        // ... altri tools
        default:
            throw ToolError.unknownTool
        }
    }

    private func createPerson(arguments: String) async throws -> String {
        let args = try JSONDecoder().decode(CreatePersonArgs.self, from: arguments.data(using: .utf8)!)
        let person = Person(name: args.name, summary: args.summary)
        modelContext.insert(person)
        try modelContext.save()
        return "Person created with ID: \(person.id)"
    }
}
```

---

### 5. SEARCH & FILTERING

#### 5.1 Global Search
**Description:** Ricerca full-text attraverso persone, note, reminder

**Acceptance Criteria:**
- [ ] Search bar globale (accessibile da tab bar o swipe down)
- [ ] Ricerca simultanea in: person names, note content, reminder text, tags
- [ ] Risultati raggruppati per tipo (People, Notes, Reminders)
- [ ] Highlighting dei termini cercati
- [ ] Recent searches (stored locally)
- [ ] Clear recent searches
- [ ] Debounced search (300ms)
- [ ] Empty state se no results
- [ ] Tap result naviga al dettaglio

---

#### 5.2 Tag System
**Description:** Sistema di tagging per organizzare persone

**Acceptance Criteria:**
- [ ] Tags iniziano con # (es. #famiglia)
- [ ] Auto-completion durante typing
- [ ] Tag picker mostra tags esistenti
- [ ] Create new tag on-the-fly
- [ ] Filter people by tag
- [ ] Tag color coding (auto-assigned o custom)
- [ ] Tag management view (rename, delete, merge)
- [ ] Show tag count (numero persone per tag)

---

### 6. DATA MANAGEMENT

#### 6.1 Export Data
**Description:** Export completo dei dati in JSON

**Acceptance Criteria:**
- [ ] Export button in Settings
- [ ] Generate JSON file con tutti i dati:
  - People (con avatar as base64)
  - Notes (con images as base64)
  - Reminders (con completion history)
  - Chat messages
  - Tags
  - App settings
- [ ] Share sheet per salvare file
- [ ] File naming: `tilly-export-YYYY-MM-DD.json`
- [ ] Progress indicator se dataset grande
- [ ] Success/error toast

**JSON Schema:**
```json
{
  "version": "1.0",
  "exportedAt": "ISO8601 timestamp",
  "people": [
    {
      "id": "UUID",
      "name": "string",
      "summary": "string?",
      "avatar": "base64?",
      "tags": ["string"],
      "createdAt": "ISO8601",
      "notes": [...],
      "reminders": [...]
    }
  ],
  "chatMessages": [...],
  "settings": {...}
}
```

---

#### 6.2 Import Data
**Description:** Import dati da file JSON (restore da backup)

**Acceptance Criteria:**
- [ ] Import button in Settings
- [ ] File picker per selezionare JSON
- [ ] Validate JSON schema
- [ ] Import strategy options:
  - Merge (keep existing + add new)
  - Replace (delete all + import)
- [ ] Confirmation dialog prima di import
- [ ] Progress indicator
- [ ] Error handling con detailed message
- [ ] Success message con count importati
- [ ] Rollback su errore (transaction)

---

#### 6.3 iCloud Backup (Optional)
**Description:** Backup automatico su iCloud Drive

**Acceptance Criteria:**
- [ ] Enable/disable toggle in Settings
- [ ] Auto-backup ogni 24h se enabled
- [ ] Manual backup button
- [ ] Backup to iCloud Drive: `Tilly/Backups/`
- [ ] Keep last 7 backups (auto-delete older)
- [ ] Restore from backup picker
- [ ] Show backup dates e sizes
- [ ] Sync status indicator

---

### 7. SETTINGS & PREFERENCES

#### 7.1 App Settings
**Description:** Schermata impostazioni app

**Sections:**

**General:**
- [ ] Default notification time picker
- [ ] Default reminder schedule
- [ ] Language (future: EN/DE)

**Data:**
- [ ] Export data button
- [ ] Import data button
- [ ] Clear all data (con conferma tripla)
- [ ] iCloud backup toggle

**AI:**
- [ ] Google Gemini API key field
- [ ] Model selector (flash/pro)
- [ ] Clear chat history button
- [ ] Enable/disable AI assistant

**Notifications:**
- [ ] Enable/disable toggle
- [ ] Notification time picker
- [ ] Badge count toggle
- [ ] Sound/vibration settings

**About:**
- [ ] App version
- [ ] Credits
- [ ] Privacy policy link
- [ ] Open source licenses

---

### 8. ADDITIONAL FEATURES

#### 8.1 Widgets (iOS 18)
**Description:** Widget per quick access

**Widget Types:**
- [ ] **Small Widget**: prossimo reminder + countdown
- [ ] **Medium Widget**: lista 3 prossimi reminder
- [ ] **Large Widget**: lista 6 prossimi reminder + quick add button

**Acceptance Criteria:**
- [ ] Deep link al person detail on tap
- [ ] Auto-refresh ogni ora
- [ ] Placeholder se nessun reminder
- [ ] Dark mode support

---

#### 8.2 Shortcuts Integration
**Description:** Support per Shortcuts app

**Actions Available:**
- [ ] "Add Note to Person" - input: person name, note text
- [ ] "Create Reminder" - input: person name, reminder text, schedule
- [ ] "Get Person Details" - input: person name, output: summary
- [ ] "List People in Tag" - input: tag name, output: person list

---

#### 8.3 Share Extension
**Description:** Salvare note da altre app

**Acceptance Criteria:**
- [ ] Share extension target in project
- [ ] Accept text, images, URLs
- [ ] Person picker (select da lista esistenti)
- [ ] Create note con shared content
- [ ] Success feedback
- [ ] Open main app button

---

### 9. ONBOARDING & FIRST RUN

#### 9.1 Welcome Screen
**Description:** Onboarding al primo lancio

**Acceptance Criteria:**
- [ ] 3-4 slides spiegando features principali:
  1. Welcome to Tilly - personal relationship journal
  2. Keep notes about people you care about
  3. Set reminders to stay in touch
  4. AI assistant helps you manage relationships
- [ ] Skip button (va direttamente a app)
- [ ] Next/Done buttons
- [ ] Show only on first launch (flag in UserDefaults)

---

#### 9.2 Permissions Request
**Description:** Request permessi necessari

**Acceptance Criteria:**
- [ ] Notifications permission con rationale
- [ ] Photo library permission (quando necessario)
- [ ] Camera permission (quando necessario)
- [ ] Graceful degradation se denied

---

### 10. UI/UX SPECIFICATIONS

#### 10.1 Design System

**Color Palette:**
```swift
// Light Mode
- Primary: #007AFF (iOS blue)
- Secondary: #5856D6 (purple)
- Background: #FFFFFF
- SecondaryBackground: #F2F2F7
- Text: #000000
- SecondaryText: #8E8E93
- Destructive: #FF3B30

// Dark Mode
- Primary: #0A84FF
- Secondary: #5E5CE6
- Background: #000000
- SecondaryBackground: #1C1C1E
- Text: #FFFFFF
- SecondaryText: #8E8E93
- Destructive: #FF453A
```

**Typography:**
- Large Title: SF Pro Display 34pt Bold
- Title 1: SF Pro Display 28pt Regular
- Title 2: SF Pro Display 22pt Regular
- Headline: SF Pro Text 17pt Semibold
- Body: SF Pro Text 17pt Regular
- Callout: SF Pro Text 16pt Regular
- Subheadline: SF Pro Text 15pt Regular
- Footnote: SF Pro Text 13pt Regular
- Caption: SF Pro Text 12pt Regular

**Spacing:**
- XS: 4pt
- S: 8pt
- M: 12pt
- L: 16pt
- XL: 24pt
- XXL: 32pt

**Corner Radius:**
- Small: 8pt
- Medium: 12pt
- Large: 16pt
- Circle: 50%

---

#### 10.2 Navigation Structure

```
TabView
├── People (SF Symbol: person.2)
│   ├── Person List
│   ├── Person Detail
│   │   ├── Notes Tab
│   │   └── Reminders Tab
│   ├── Add/Edit Person
│   ├── Add/Edit Note
│   └── Add/Edit Reminder
│
├── Notes (SF Symbol: note.text)
│   ├── All Notes List (across all people)
│   └── Note Detail
│
├── Reminders (SF Symbol: bell)
│   ├── All Reminders List
│   └── Reminder Detail
│
├── Assistant (SF Symbol: sparkles)
│   └── Chat View
│
└── Settings (SF Symbol: gear)
    ├── General Settings
    ├── Data Management
    ├── AI Settings
    ├── Notifications
    └── About
```

---

#### 10.3 Animations & Interactions

**List Animations:**
- Insert/delete: spring animation (duration: 0.3s)
- Reorder: smooth drag & drop
- Pull-to-refresh: standard iOS behavior

**Navigation:**
- Push/pop: standard slide transition
- Modal: sheet presentation (medium detent default)
- Full screen: slide up from bottom

**Micro-interactions:**
- Button tap: scale(0.95) + haptic feedback
- Swipe actions: reveal with spring
- Toggle switches: smooth animation
- Checkboxes: checkmark animation

**Haptic Feedback:**
- Success: notification(.success)
- Error: notification(.error)
- Selection: selection()
- Impact: impact(.light) on button tap

---

### 11. ERROR HANDLING & EDGE CASES

#### 11.1 Error States

**Network Errors (AI only):**
- No internet → show offline banner
- API timeout → retry button
- Rate limit → inform user, suggest retry later
- Invalid API key → navigate to settings

**Data Errors:**
- SwiftData save failure → rollback + error alert
- Import invalid JSON → detailed error message
- Export failure → retry button
- iCloud sync conflict → conflict resolution UI

**Permission Errors:**
- Notifications denied → link to Settings
- Photo library denied → link to Settings
- Camera denied → link to Settings

---

#### 11.2 Empty States

**People List Empty:**
- Illustration + "No people yet"
- "Add your first person to get started" button

**Notes Empty:**
- "No notes yet"
- "Tap + to add your first note"

**Reminders Empty:**
- "No reminders set"
- "Create a reminder to stay in touch"

**Chat Empty:**
- Welcome message da Tilly
- Suggested prompts buttons

**Search No Results:**
- "No results for '{query}'"
- "Try a different search term"

---

### 12. PERFORMANCE REQUIREMENTS

**App Launch:**
- Cold start: < 2 seconds
- Warm start: < 0.5 seconds

**UI Rendering:**
- ScrollView: 60fps (smooth scrolling)
- Animations: 60fps
- List with 1000+ items: lazy loading, no lag

**Data Operations:**
- Create person/note/reminder: < 100ms
- Load person detail: < 200ms
- Search: < 300ms (debounced)
- Export data: < 5s per 1000 items

**Memory:**
- Idle: < 50MB
- Active usage: < 150MB
- No memory leaks

**Battery:**
- Background refresh: < 5% drain per day
- Normal usage: < 10% per hour

---

### 13. TESTING REQUIREMENTS

#### 13.1 Unit Tests

**Models:**
- [ ] Person CRUD operations
- [ ] Note CRUD operations
- [ ] Reminder CRUD operations
- [ ] Reminder scheduling logic
- [ ] Tag parsing and validation

**Utilities:**
- [ ] Date formatting
- [ ] Markdown parsing
- [ ] JSON export/import
- [ ] Search algorithm

**AI:**
- [ ] Tool call parsing
- [ ] Tool execution
- [ ] Error handling

---

#### 13.2 UI Tests

**Critical Flows:**
- [ ] Create person → add note → add reminder → complete flow
- [ ] Search person → edit → save
- [ ] Chat with AI → create person via tool → verify in list
- [ ] Export data → delete all → import → verify data restored
- [ ] Set reminder → receive notification → mark complete

---

#### 13.3 Manual Testing Checklist

**Device Testing:**
- [ ] iPhone SE (small screen)
- [ ] iPhone 15 Pro (standard)
- [ ] iPhone 15 Pro Max (large screen)
- [ ] iPad (if supporting)

**OS Testing:**
- [ ] iOS 18.0
- [ ] iOS 18.1+

**Scenarios:**
- [ ] Offline usage (airplane mode)
- [ ] Low storage warning
- [ ] Notifications when app closed/background/foreground
- [ ] Import large dataset (1000+ people)
- [ ] Rapid API calls (rate limiting)
- [ ] Dark mode switching
- [ ] Accessibility (VoiceOver, Dynamic Type)

---

## 🏗️ Technical Architecture

### Tech Stack

**Language:** Swift 6.0
**Framework:** SwiftUI (iOS 18+)
**Data:** SwiftData + iCloud (optional)
**Networking:** URLSession + async/await
**AI:** Google Gemini API (REST)
**Notifications:** UserNotifications framework
**Storage:** SwiftData (backed by SQLite)

---

### Project Structure

```
TillyiOS/
├── App/
│   ├── TillyApp.swift              # App entry point
│   ├── ContentView.swift           # Root tab view
│   └── AppState.swift              # App-level state
│
├── Models/
│   ├── Person.swift                # SwiftData model
│   ├── Note.swift                  # SwiftData model
│   ├── Reminder.swift              # SwiftData model
│   ├── ChatMessage.swift           # SwiftData model
│   └── ModelContainer+Shared.swift # Shared container
│
├── Views/
│   ├── People/
│   │   ├── PersonListView.swift
│   │   ├── PersonDetailView.swift
│   │   ├── PersonFormView.swift
│   │   └── Components/
│   ├── Notes/
│   │   ├── NoteListView.swift
│   │   ├── NoteEditorView.swift
│   │   └── Components/
│   ├── Reminders/
│   │   ├── ReminderListView.swift
│   │   ├── ReminderFormView.swift
│   │   └── Components/
│   ├── Assistant/
│   │   ├── ChatView.swift
│   │   ├── MessageBubble.swift
│   │   └── Components/
│   ├── Settings/
│   │   ├── SettingsView.swift
│   │   └── Sections/
│   └── Onboarding/
│       └── WelcomeView.swift
│
├── Services/
│   ├── AI/
│   │   ├── GeminiService.swift     # API client
│   │   ├── AIToolExecutor.swift    # Tool execution
│   │   └── Models/                 # Request/response models
│   ├── Notifications/
│   │   ├── NotificationManager.swift
│   │   └── ReminderScheduler.swift
│   ├── DataManager/
│   │   ├── ExportService.swift
│   │   ├── ImportService.swift
│   │   └── iCloudSyncService.swift
│   └── Search/
│       └── SearchService.swift
│
├── Utilities/
│   ├── Extensions/
│   │   ├── Date+Extensions.swift
│   │   ├── String+Extensions.swift
│   │   └── View+Extensions.swift
│   ├── Helpers/
│   │   ├── MarkdownRenderer.swift
│   │   ├── ImageProcessor.swift
│   │   └── HapticManager.swift
│   └── Constants/
│       ├── AppConstants.swift
│       └── ColorPalette.swift
│
├── Resources/
│   ├── Assets.xcassets
│   ├── Localizable.strings         # i18n (future)
│   └── Info.plist
│
└── Tests/
    ├── UnitTests/
    └── UITests/
```

---

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────┐
│                       SwiftUI Views                      │
│  (PersonListView, NoteEditor, ChatView, etc.)           │
└────────────────┬────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────┐
│                    @Environment(\.modelContext)          │
│                      SwiftData Context                   │
└────────┬───────────────────────────┬────────────────────┘
         │                           │
         │ Local Operations          │ AI Operations
         │                           │
         ▼                           ▼
┌──────────────────────┐    ┌─────────────────────────────┐
│   SwiftData Store    │    │      GeminiService          │
│   (SQLite backend)   │    │   (URLSession + async)      │
└──────────────────────┘    └──────────┬──────────────────┘
         │                              │
         │                              ▼
         │                     ┌──────────────────────────┐
         │                     │   AIToolExecutor         │
         │                     │  (reads/writes SwiftData)│
         │                     └──────────────────────────┘
         │                              │
         ▼                              ▼
┌─────────────────────────────────────────────────────────┐
│            iCloud Sync (optional)                        │
│         CloudKit Container: iCloud.com.tilly            │
└─────────────────────────────────────────────────────────┘
```

---

### AI Integration Architecture

```
User Message
    │
    ├─▶ Save to SwiftData (ChatMessage)
    │
    └─▶ GeminiService.streamChat()
            │
            ├─▶ Build context from recent messages
            ├─▶ Add tool definitions (function calling)
            ├─▶ POST to Gemini API
            │
            ├─▶ Stream response chunks
            │   └─▶ Update UI in real-time
            │
            ├─▶ If tool calls detected:
            │   │
            │   └─▶ AIToolExecutor.execute()
            │       │
            │       ├─▶ Parse tool arguments
            │       ├─▶ Execute against SwiftData
            │       ├─▶ Return result to Gemini
            │       └─▶ Continue generation
            │
            └─▶ Save assistant message to SwiftData
```

---

## 📅 Development Roadmap

### Phase 1: Project Setup & Core Models (Week 1)

**Tasks:**
- [ ] 1.1: Create new Xcode project (iOS 18, SwiftUI, SwiftData)
- [ ] 1.2: Setup project structure (folders, groups)
- [ ] 1.3: Create SwiftData models (Person, Note, Reminder)
- [ ] 1.4: Setup ModelContainer with iCloud config
- [ ] 1.5: Create basic TabView navigation
- [ ] 1.6: Setup color palette and design tokens
- [ ] 1.7: Create reusable UI components library

**Deliverables:**
- Xcode project building successfully
- All models defined with relationships
- Basic navigation structure in place

**Acceptance Criteria:**
- App launches on simulator
- Can navigate between tabs
- Models compile without errors

---

### Phase 2: People Management (Week 2)

**Tasks:**
- [ ] 2.1: PersonListView - display people from SwiftData
- [ ] 2.2: PersonListItem component with avatar, name, preview
- [ ] 2.3: PersonFormView - create/edit person
- [ ] 2.4: Avatar picker (camera/photo library)
- [ ] 2.5: Tag input component with autocomplete
- [ ] 2.6: Search bar with filtering
- [ ] 2.7: Swipe actions (edit, delete)
- [ ] 2.8: PersonDetailView with header
- [ ] 2.9: Soft delete to inactive list
- [ ] 2.10: Empty states

**Deliverables:**
- Complete people CRUD
- Search and filtering working
- Professional UI matching design specs

**Acceptance Criteria:**
- Can create person with name, avatar, tags
- Can edit/delete person
- Search returns correct results
- UI matches design system

---

### Phase 3: Notes System (Week 3)

**Tasks:**
- [ ] 3.1: Note model with images relationship
- [ ] 3.2: NoteListView in PersonDetail (segmented control)
- [ ] 3.3: NoteEditorView with multiline TextField
- [ ] 3.4: Markdown rendering (use library or custom)
- [ ] 3.5: Image picker integration
- [ ] 3.6: Image gallery display in notes
- [ ] 3.7: Pin/unpin functionality
- [ ] 3.8: Note search within person
- [ ] 3.9: Note CRUD operations
- [ ] 3.10: Auto-save draft notes

**Deliverables:**
- Complete notes system
- Markdown support
- Image attachments working

**Acceptance Criteria:**
- Can create/edit/delete notes
- Markdown renders correctly
- Images save and display properly
- Pinned notes show first

---

### Phase 4: Reminders & Notifications (Week 4)

**Tasks:**
- [ ] 4.1: Reminder model with schedule enum
- [ ] 4.2: ReminderListView in PersonDetail
- [ ] 4.3: ReminderFormView with schedule picker
- [ ] 4.4: NotificationManager service
- [ ] 4.5: Schedule local notifications
- [ ] 4.6: Permission request flow
- [ ] 4.7: Mark as complete functionality
- [ ] 4.8: Auto-reschedule next occurrence
- [ ] 4.9: ReminderCompletion history
- [ ] 4.10: Badge count for overdue
- [ ] 4.11: Notification tap deep linking
- [ ] 4.12: Settings for notification time

**Deliverables:**
- Complete reminder system
- Local notifications working
- Completion tracking functional

**Acceptance Criteria:**
- Can create/edit/delete reminders
- Notifications fire at correct time
- Complete reminder reschedules correctly
- Badge count updates

---

### Phase 5: AI Assistant - Basic Chat (Week 5)

**Tasks:**
- [ ] 5.1: ChatMessage model
- [ ] 5.2: ChatView UI with message list
- [ ] 5.3: MessageBubble component (user/assistant)
- [ ] 5.4: Input field with send button
- [ ] 5.5: GeminiService basic setup
- [ ] 5.6: API key configuration in Settings
- [ ] 5.7: Send message to Gemini API
- [ ] 5.8: Receive and display response
- [ ] 5.9: Error handling (network, API errors)
- [ ] 5.10: Loading states

**Deliverables:**
- Basic chat interface
- Can send/receive messages from Gemini
- Error handling in place

**Acceptance Criteria:**
- Chat UI matches design
- Messages send and receive correctly
- Errors display user-friendly messages
- API key configuration works

---

### Phase 6: AI Assistant - Streaming & Tools (Week 6)

**Tasks:**
- [ ] 6.1: Implement streaming response (SSE or chunked)
- [ ] 6.2: Typewriter effect for assistant messages
- [ ] 6.3: Define tool schemas (function calling)
- [ ] 6.4: AIToolExecutor service
- [ ] 6.5: Implement listPeople tool
- [ ] 6.6: Implement getPersonDetails tool
- [ ] 6.7: Implement createPerson tool
- [ ] 6.8: Implement updatePerson tool
- [ ] 6.9: Implement deletePerson tool
- [ ] 6.10: Implement note tools (list, create, update, delete)
- [ ] 6.11: Implement reminder tools (list, create, update, delete)
- [ ] 6.12: Tool execution error handling
- [ ] 6.13: Context building (include user data in prompts)

**Deliverables:**
- Streaming responses working
- All tools implemented and tested
- AI can read/write app data

**Acceptance Criteria:**
- Streaming shows progressive response
- AI correctly calls tools
- Tool execution updates SwiftData
- Changes reflect in UI immediately

---

### Phase 7: Search & Filtering (Week 7)

**Tasks:**
- [ ] 7.1: SearchService with full-text search
- [ ] 7.2: Global search view
- [ ] 7.3: Search across people/notes/reminders
- [ ] 7.4: Result grouping by type
- [ ] 7.5: Search highlighting
- [ ] 7.6: Recent searches storage
- [ ] 7.7: Tag filter UI
- [ ] 7.8: Tag management view
- [ ] 7.9: Tag color assignment
- [ ] 7.10: Multi-tag filtering

**Deliverables:**
- Global search working
- Tag system complete
- Fast search performance

**Acceptance Criteria:**
- Search returns relevant results in <300ms
- Highlighting works correctly
- Tag filtering accurate
- Can manage tags (rename, delete)

---

### Phase 8: Data Import/Export (Week 8)

**Tasks:**
- [ ] 8.1: Define JSON export schema
- [ ] 8.2: ExportService implementation
- [ ] 8.3: Export all data to JSON
- [ ] 8.4: Avatar and images to base64
- [ ] 8.5: Share sheet integration
- [ ] 8.6: ImportService implementation
- [ ] 8.7: JSON validation
- [ ] 8.8: Import strategies (merge/replace)
- [ ] 8.9: Progress indicators
- [ ] 8.10: Error handling with rollback

**Deliverables:**
- Export/import fully functional
- Data portability guaranteed
- Error handling robust

**Acceptance Criteria:**
- Exported JSON is valid and complete
- Import correctly restores all data
- Large datasets handled efficiently
- Errors don't corrupt data

---

### Phase 9: Settings & Configuration (Week 9)

**Tasks:**
- [ ] 9.1: SettingsView UI
- [ ] 9.2: General settings section
- [ ] 9.3: Notification settings section
- [ ] 9.4: AI settings section (API key, model)
- [ ] 9.5: Data management section
- [ ] 9.6: About section (version, credits)
- [ ] 9.7: UserDefaults storage for settings
- [ ] 9.8: Clear all data functionality
- [ ] 9.9: Clear chat history
- [ ] 9.10: App version display

**Deliverables:**
- Complete settings screen
- All preferences persisted
- Destructive actions have confirmations

**Acceptance Criteria:**
- Settings persist across launches
- All toggles/pickers functional
- Clear data removes everything

---

### Phase 10: Onboarding & Polish (Week 10)

**Tasks:**
- [ ] 10.1: Welcome screen UI (3-4 slides)
- [ ] 10.2: Onboarding content and copy
- [ ] 10.3: First launch detection
- [ ] 10.4: Permission requests with rationale
- [ ] 10.5: Empty state illustrations
- [ ] 10.6: Error state illustrations
- [ ] 10.7: Haptic feedback throughout app
- [ ] 10.8: Animations polish
- [ ] 10.9: Dark mode verification
- [ ] 10.10: Accessibility audit (VoiceOver, Dynamic Type)

**Deliverables:**
- Polished onboarding flow
- All empty/error states complete
- Accessibility compliant

**Acceptance Criteria:**
- Onboarding only shows once
- All screens have empty states
- VoiceOver works correctly
- Dynamic Type scales properly

---

### Phase 11: Advanced Features - Widgets (Week 11)

**Tasks:**
- [ ] 11.1: Create widget extension target
- [ ] 11.2: Small widget (next reminder)
- [ ] 11.3: Medium widget (3 reminders)
- [ ] 11.4: Large widget (6 reminders)
- [ ] 11.5: Widget deep linking
- [ ] 11.6: Widget configuration
- [ ] 11.7: Timeline provider
- [ ] 11.8: Placeholder view
- [ ] 11.9: Dark mode for widgets

**Deliverables:**
- All 3 widget sizes working
- Deep linking functional
- Auto-refresh configured

**Acceptance Criteria:**
- Widgets display correct data
- Tapping opens relevant screen
- Updates when data changes

---

### Phase 12: Advanced Features - Shortcuts & Share (Week 12)

**Tasks:**
- [ ] 12.1: App Intents for Shortcuts
- [ ] 12.2: "Add Note" shortcut
- [ ] 12.3: "Create Reminder" shortcut
- [ ] 12.4: "Get Person Details" shortcut
- [ ] 12.5: Share extension target
- [ ] 12.6: Share extension UI
- [ ] 12.7: Handle text/images/URLs
- [ ] 12.8: Person picker in share extension
- [ ] 12.9: Save shared content as note

**Deliverables:**
- Shortcuts working in Shortcuts app
- Share extension functional

**Acceptance Criteria:**
- Shortcuts execute correctly
- Share extension accepts content
- Saved notes appear in app

---

### Phase 13: iCloud Sync (Optional - Week 13)

**Tasks:**
- [ ] 13.1: Enable iCloud capability
- [ ] 13.2: Configure CloudKit container
- [ ] 13.3: SwiftData + iCloud sync setup
- [ ] 13.4: Conflict resolution strategy
- [ ] 13.5: Sync status indicator
- [ ] 13.6: Manual sync trigger
- [ ] 13.7: iCloud backup service
- [ ] 13.8: Restore from backup UI
- [ ] 13.9: Backup management (list, delete)

**Deliverables:**
- iCloud sync working across devices
- Backup/restore functional

**Acceptance Criteria:**
- Changes sync within 30s
- No data loss on conflicts
- Restore correctly rebuilds data

---

### Phase 14: Testing & Bug Fixes (Week 14)

**Tasks:**
- [ ] 14.1: Write unit tests for models
- [ ] 14.2: Write unit tests for services
- [ ] 14.3: Write UI tests for critical flows
- [ ] 14.4: Test on multiple devices (SE, Pro, Max)
- [ ] 14.5: Test on iOS 18.0 and latest
- [ ] 14.6: Memory leak testing (Instruments)
- [ ] 14.7: Performance profiling
- [ ] 14.8: Offline mode testing
- [ ] 14.9: Large dataset testing (1000+ people)
- [ ] 14.10: Bug fixes from testing

**Deliverables:**
- Test coverage >70%
- All critical bugs fixed
- Performance meets requirements

**Acceptance Criteria:**
- All tests passing
- No crashes on supported devices
- Performance benchmarks met

---

### Phase 15: App Store Preparation (Week 15)

**Tasks:**
- [ ] 15.1: App icon design (all sizes)
- [ ] 15.2: Screenshots for App Store (all devices)
- [ ] 15.3: App Store description copy
- [ ] 15.4: Keywords research
- [ ] 15.5: Privacy policy page
- [ ] 15.6: Support URL/email
- [ ] 15.7: App Store Connect setup
- [ ] 15.8: TestFlight beta build
- [ ] 15.9: Beta testing with 10-20 users
- [ ] 15.10: Address beta feedback
- [ ] 15.11: Final build and submit for review

**Deliverables:**
- App submitted to App Store
- All store materials ready
- Beta testing complete

**Acceptance Criteria:**
- App passes App Store review
- No critical bugs from beta testers
- All metadata approved

---

## 📊 Success Metrics (Post-Launch)

**Engagement:**
- Daily Active Users (DAU)
- Average session length
- Notes created per user per week
- Reminders completed per week

**Quality:**
- Crash-free rate >99.5%
- Average App Store rating >4.5
- Retention rate (D7, D30)

**AI Usage:**
- % of users enabling AI
- Average messages per conversation
- Tool call success rate
- AI-generated notes vs manual

---

## 🔒 Privacy & Security

**Data Storage:**
- All data stored locally on device
- No server-side storage (except Google Gemini API calls)
- No user accounts, no authentication
- No analytics or tracking

**Permissions:**
- Notifications: only for reminders
- Photos: only when user adds avatar/images
- Camera: only when user takes photo
- iCloud: only if user enables backup

**API Security:**
- API key stored in Keychain (encrypted)
- HTTPS only for Gemini API
- No user data sent to Gemini (only chat context)

**Privacy Policy:**
- Clear explanation of local storage
- Google Gemini API usage disclosure
- No data sharing with third parties
- User controls all data (export/delete)

---

## 📚 Appendix

### A. Dependencies

**Swift Packages:**
- None required for MVP (all native frameworks)

**Optional:**
- Markdown rendering library (e.g., `swift-markdown`)
- Image compression library

### B. API Reference

**Google Gemini API:**
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash-exp:generateContent`
- Authentication: API Key in query param
- Rate Limits: 60 requests/minute (free tier)
- Cost: ~$0.001 per 1K tokens

### C. Glossary

- **Person**: main entity representing someone in user's life
- **Note**: text entry (markdown) associated with a person
- **Reminder**: scheduled notification to contact a person
- **Tag**: hashtag-based grouping (e.g., #family)
- **Tool**: AI function that can read/write app data
- **Soft Delete**: marking as inactive instead of permanent deletion
- **SwiftData**: Apple's declarative data framework (successor to Core Data)

### D. References

- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [SwiftData Documentation](https://developer.apple.com/documentation/swiftdata)
- [Google Gemini API Docs](https://ai.google.dev/docs)
- [iOS 18 Release Notes](https://developer.apple.com/documentation/ios-release-notes)

---

## ✅ PRD Sign-Off

**Product Owner:** _______________
**Engineering Lead:** _______________
**Design Lead:** _______________
**Date:** _______________

---

**END OF PRD**

*This document is a living document and will be updated as requirements evolve during development.*

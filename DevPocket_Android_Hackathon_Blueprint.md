# DevPocket --- Android Hackathon Blueprint

**Version:** 1.0.0\
**Prepared for:** Appwrite Databases Hackathon\
**Target platform:** Native Android\
**Deadline:** 31 October 2026 (confirm current event timezone and
dashboard deadline before submission)

## 1. Project summary

**DevPocket** is a native Android knowledge notebook for developers. It
helps users capture and retrieve programming knowledge: Kotlin snippets,
Android notes, architecture explanations, and fixes for errors.

### Problem

Useful developer knowledge becomes scattered across notes, browser tabs,
chat history, and code snippets. Keyword-only search often fails when a
user remembers the problem but not the exact wording.

### Solution

Provide a polished, offline-tolerant-feeling (but online-backed in MVP)
notes experience with categories, tags, favourites, and fast text
search. The planned differentiator is semantic search: search by meaning
rather than exact words.

### Hackathon strategy

Build a fully working, polished MVP first. Appwrite database usage must
be real and central to the product. Do not sacrifice reliability for
extra features.

## 2. Product scope

### MVP --- required

1.  Home screen with recent notes and note count.
2.  Browse notes, filter by category, and search title/body/tags by
    keyword.
3.  Create, edit, and delete a note.
4.  Note details screen with readable code/text formatting.
5.  Categories: Kotlin, Android, Architecture, Debugging, Tools, Other.
6.  Tags and favourite/bookmark toggle.
7.  Loading, empty, success, and error states.
8.  Appwrite-backed persistence; a note remains after app restart and
    can be retrieved on another install after authentication.
9.  README, app screenshots, and a short demo recording.

### Stretch goal --- only after MVP is stable

Semantic search using Appwrite VectorsDB through a secure server-side
Appwrite Function. The Android app must never contain an Appwrite server
API key. The function should generate embeddings and perform vector
search using server-side credentials. If this cannot be completed and
tested by the internal cutoff, ship keyword search and document semantic
search as a future enhancement rather than shipping a broken feature.

### Explicitly out of scope

-   Public social feed or following users.
-   Chatbot or generative AI assistant.
-   Payments, subscriptions, or analytics SDKs.
-   Multi-device real-time collaboration.
-   Complex markdown editor, file uploads, or code execution.
-   Any feature that delays the core MVP.

## 3. Target user and main user journey

**Target user:** Android/Kotlin developers who want a reliable personal
library of things they have learned.

**Primary journey** 1. Open app and sign in / create account. 2. See
notes or a helpful empty state with "Create your first note". 3. Tap Add
Note. 4. Enter title, content, category, and optional tags. 5. Save; app
validates the form and persists the note in Appwrite. 6. Search or
filter to find the note later. 7. Open, edit, favourite, or delete the
note.

## 4. Technology decisions

-   **Language:** Kotlin.
-   **UI:** Jetpack Compose with Material 3.
-   **Architecture:** MVVM with UI → ViewModel → Repository → Appwrite
    data source.
-   **Async:** Kotlin Coroutines and StateFlow.
-   **Navigation:** Navigation Compose.
-   **Backend:** Appwrite Cloud.
-   **Database for MVP:** Appwrite TablesDB (required hackathon database
    type).
-   **Authentication:** Appwrite Account email/password, unless a
    simpler auth path is explicitly validated.
-   **Minimum Android SDK:** 24 or higher, consistent with the Appwrite
    Android SDK quick start.
-   **Build:** Gradle Kotlin DSL.
-   **Testing:** unit tests for validation/view-model logic where
    practical; manual end-to-end test on emulator/device.
-   **Version control:** public GitHub repository for submission.

Use current stable dependency versions that are mutually compatible at
implementation time. Do not blindly copy old versions from blog posts.
Follow official Appwrite Android documentation and check the actual SDK
APIs available in the selected version.

## 5. Appwrite setup and database schema

The owner must create an Appwrite Cloud project and add an Android
platform with the exact Android application ID. Configure endpoint and
project ID using a local configuration file or Gradle properties; do not
commit private credentials.

### TablesDB table: `notes`

Recommended fields: - `ownerId` --- string, required; Appwrite user
ID. - `title` --- string, required, max 120 characters. - `content` ---
string, required; set a reasonable max length appropriate to Appwrite
limits. - `category` --- string, required. - `tags` --- JSON/string
representation supported by the chosen schema; choose one consistent
representation. - `isFavorite` --- boolean, required, default false. -
`createdAt` --- datetime/string, required. - `updatedAt` ---
datetime/string, required.

Use Appwrite row permissions or an equivalent documented access-control
approach so users can only read, update, and delete their own notes. Do
not rely only on filtering `ownerId` in the client as a security
boundary. Verify the exact permissions APIs and TablesDB schema for the
chosen Android SDK version.

### Security requirements

-   Never embed a server API key in the Android application.
-   Never make a server API key available in GitHub, screenshots,
    README, or logs.
-   Use client SDK authentication and least-privilege row permissions
    for MVP.
-   Validate input in the UI and at the trusted backend boundary where
    applicable.
-   Add `.env`, `local.properties`, and other local secret/config files
    to `.gitignore` when appropriate.
-   If any secret is exposed, revoke/rotate it immediately.

## 6. Architecture and suggested package layout

Adapt to the actual generated Android project; avoid unnecessary
abstractions.

``` text
app/src/main/java/<package>/
  app/
    DevPocketApp.kt
    navigation/
      AppNavHost.kt
  core/
    result/
    ui/
    validation/
  data/
    appwrite/
      AppwriteClient.kt
      AppwriteAuthDataSource.kt
      AppwriteNotesDataSource.kt
    model/
      Note.kt
    repository/
      AuthRepositoryImpl.kt
      NotesRepositoryImpl.kt
  domain/
    model/
    repository/
      AuthRepository.kt
      NotesRepository.kt
    usecase/                 # only if it improves clarity
  feature/
    auth/
      LoginScreen.kt
      RegisterScreen.kt
      AuthViewModel.kt
    home/
      HomeScreen.kt
      HomeViewModel.kt
    notes/
      NoteEditorScreen.kt
      NoteEditorViewModel.kt
      NoteDetailScreen.kt
    search/
      SearchScreen.kt        # may be combined with Home in MVP
  MainActivity.kt
```

Keep UI composables free of direct Appwrite calls. ViewModels expose
immutable UI state and send events to repositories. Use dependency
injection only if it is quick and helps; do not introduce a large
framework just for ceremony.

## 7. Screens and UX requirements

### A. Authentication

-   Login and registration forms.
-   Email/password validation.
-   Show progress while request is running.
-   Human-readable error messages.
-   Session persists appropriately; logout is available in
    settings/profile.
-   Do not log passwords or tokens.

### B. Home / Library

-   App name and concise subtitle.
-   Search field at top.
-   Category filter chips.
-   Recent/all notes list with title, category, updated date, and
    favourite state.
-   Floating or prominent "Add note" action.
-   Empty state with clear CTA.
-   Error state with Retry.

### C. Create/Edit Note

-   Title, content, category selector, tags input, favourite toggle if
    appropriate.
-   Required-field validation.
-   Save disabled or progress shown during submission.
-   Prevent accidental double submission.
-   Return to detail/list after successful save.

### D. Note Detail

-   Clear title/category/tags.
-   Comfortable typography and scroll behavior.
-   Content preserves line breaks and code snippets.
-   Edit, favourite, and delete actions.
-   Confirm before destructive delete.

### E. Search

-   Keyword search across title/content/tags.
-   Clear search action.
-   Empty results state.
-   If semantic search is added, clearly label it and show useful result
    context; never pretend keyword search is semantic search.

### Design direction

-   Modern developer-tool aesthetic, dark theme first with Material 3;
    light theme is optional if time permits.
-   Strong typographic hierarchy, consistent spacing, accessible
    contrast, touch targets, and restrained accent color.
-   No placeholder buttons that do nothing.
-   Avoid a generic dashboard full of meaningless statistics. Prioritize
    library and note retrieval.

## 8. Domain model and behavior

``` kotlin
data class Note(
    val id: String,
    val ownerId: String,
    val title: String,
    val content: String,
    val category: NoteCategory,
    val tags: List<String>,
    val isFavorite: Boolean,
    val createdAt: String,
    val updatedAt: String
)
```

This is a conceptual model. Adjust serialization and field types to the
actual TablesDB SDK APIs.

Validation: - Trim title and reject blank title. - Reject blank content
for MVP unless a deliberate product decision allows it. - Limit title
length. - Normalize tags, remove duplicates, and trim whitespace. -
Handle network failure without silently losing the user's input. - Show
a clear error and allow retry. - Keep timestamps consistent; use server
timestamps if supported, otherwise document the chosen approach.

## 9. Repository contracts

Implement equivalent interfaces and adapt signatures to the codebase:

``` kotlin
interface NotesRepository {
    suspend fun listNotes(): Result<List<Note>>
    suspend fun getNote(id: String): Result<Note>
    suspend fun createNote(input: NoteInput): Result<Note>
    suspend fun updateNote(id: String, input: NoteInput): Result<Note>
    suspend fun deleteNote(id: String): Result<Unit>
    suspend fun searchNotes(query: String): Result<List<Note>>
    suspend fun setFavorite(id: String, isFavorite: Boolean): Result<Unit>
}
```

Avoid swallowing exceptions. Map expected Appwrite/network errors into
user-safe UI messages while preserving diagnostic details in development
logs without leaking secrets.

## 10. Semantic search design (stretch goal)

Only start after the MVP passes all acceptance checks.

Preferred secure flow: 1. Android sends the signed-in user's query to an
Appwrite Function. 2. The function verifies the caller/session and
scopes results to that user. 3. The function generates query embeddings
using Appwrite's supported embedding capability. 4. It searches Appwrite
VectorsDB and returns matching note IDs plus safe metadata. 5. Android
displays results and opens the corresponding notes from TablesDB. 6. On
create/update/delete, the vector index must be updated consistently; if
time is short, use an explicit "Index note for semantic search" or batch
indexing flow rather than a fragile partial sync.

The Appwrite server API key must remain in the function's server-side
environment, never in Android. Confirm current Functions runtime,
embedding API, VectorsDB SDK support, quotas, and cost before
implementation. If the secure end-to-end path cannot be completed by the
internal cutoff, omit this stretch goal from the submitted build. Do not
use fake vectors or label keyword matching as semantic search.

## 11. Definition of done / acceptance criteria

The MVP is done only when: - \[ \] App builds successfully from a clean
checkout using documented steps. - \[ \] User can register, log in, and
log out. - \[ \] A signed-in user can create, read, update, and delete
notes. - \[ \] Notes persist in Appwrite after app restart. - \[ \] User
A cannot access or modify User B's notes; verify using two test
accounts. - \[ \] Keyword search and category filters work together. -
\[ \] Empty, loading, error, and no-results states are implemented. - \[
\] No dead buttons or placeholder screens remain in the submission
path. - \[ \] No secrets or API keys are committed. - \[ \] README
includes setup, architecture, database usage, features, screenshots, and
known limitations. - \[ \] Public repository is ready and a 2--3 minute
demo video is recorded. - \[ \] Submission is completed through the
official hackathon dashboard before the deadline in Pacific Time.

## 12. Implementation sequence for Codex

Work in small, verifiable phases. After each phase, run the relevant
Gradle build/tests and summarize changed files, commands run, and
remaining issues.

### Phase 0 --- inspect and plan

-   Inspect repository and environment before modifying files.
-   Confirm Android Studio/Gradle/JDK setup and application ID.
-   Produce a concise implementation plan.
-   Do not overwrite existing work without checking it first.

### Phase 1 --- scaffold

-   Create/verify Android Kotlin + Compose + Material 3 project.
-   Add navigation, theme, app name, and placeholder screen flow.
-   Ensure clean build.

### Phase 2 --- domain and UI

-   Implement Note model, validation, home/library, editor, detail,
    search and states.
-   Use a temporary in-memory repository only while developing UI;
    replace it before claiming MVP complete.
-   Ensure core flows are testable.

### Phase 3 --- Appwrite integration

-   Add official Android SDK at a compatible stable version.
-   Configure endpoint/project ID safely.
-   Implement auth, TablesDB data source, repository and row
    permissions.
-   Test CRUD with a real Appwrite project.
-   Verify isolation between two accounts.

### Phase 4 --- polish and reliability

-   Add progress/error/retry/empty states.
-   Test network failures, invalid input, duplicate taps, and
    destructive actions.
-   Fix visual issues and accessibility basics.
-   Run clean build and tests.

### Phase 5 --- optional semantic search

-   First prove the secure Function → embeddings → VectorsDB → Android
    result flow with a minimal spike.
-   Continue only if it works and sufficient time remains.
-   Otherwise preserve a polished keyword-search MVP.

### Phase 6 --- submission

-   Write README and setup instructions.
-   Add screenshots and architecture/database explanation.
-   Record a 2--3 minute demo.
-   Verify public GitHub access and submit through the official
    dashboard.

## 13. Suggested time plan

Because the deadline is close, use relative phases rather than spending
too long planning: - Day 1: create Appwrite project, scaffold app,
confirm SDK and database integration. - Days 2--4: auth, notes CRUD,
library, details and editor. - Days 5--6: search, categories,
favourites, error states and visual polish. - Day 7: security tests,
README, screenshots and demo. - Final day: bug fixes and submission
buffer.

Do not start the semantic-search stretch goal until the end-to-end MVP
is stable. Reserve the final day for submission, not major features.

## 14. Instructions for the Codex agent

You are implementing DevPocket, a new native Android app for the
Appwrite Databases Hackathon. Follow this document as the product
specification.

Rules: 1. Inspect the current repository and environment before editing.
2. Ask for missing non-secret configuration values when needed; never
invent an Appwrite endpoint, project ID, or package name. 3. Use the
official Appwrite Android SDK and verify APIs against current official
documentation rather than guessing method names. 4. Never put a server
API key in Android code or source control. 5. Keep scope focused on the
MVP and the deadline. 6. Implement one phase at a time; build/test after
each phase and fix failures before moving on. 7. Do not claim a feature
works until it has been run and verified. 8. Do not silently substitute
fake or local-only persistence for Appwrite persistence in the final
MVP. 9. Do not add unnecessary dependencies or architecture layers. 10.
At the end, report: implemented features, build/test results, manual
steps the owner must perform, known limitations, and exact next action.

## 15. Official references

-   Hackathon home and submission requirements:
    https://hackathon.appwrite.io/
-   Hackathon rules: https://hackathon.appwrite.io/rules
-   Appwrite Android quick start:
    https://appwrite.io/docs/quick-starts/android
-   Appwrite Databases overview:
    https://appwrite.io/docs/products/databases
-   Appwrite VectorsDB:
    https://appwrite.io/docs/products/databases/vectorsdb
-   VectorsDB quick start:
    https://appwrite.io/docs/products/databases/vectorsdb/quick-start

**Important:** Verify current hackathon requirements, SDK version,
Appwrite pricing/quotas, and the submission deadline directly on the
official pages before final submission.

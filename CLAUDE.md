# CLAUDE.md - AI Assistant Developer Guide

**Project:** Journal with Gemini
**Last Updated:** November 16, 2025
**Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Architecture & Design Patterns](#architecture--design-patterns)
4. [Development Workflows](#development-workflows)
5. [Key Conventions](#key-conventions)
6. [Common Tasks](#common-tasks)
7. [Testing Guidelines](#testing-guidelines)
8. [API Integration Patterns](#api-integration-patterns)
9. [Security Considerations](#security-considerations)
10. [Troubleshooting Guide](#troubleshooting-guide)

---

## Project Overview

### What This Project Is
An educational Angular 17 demo application that integrates Google's Gemini API to enable natural language Q&A about journal entries.

### What This Project Is NOT
- A production-ready application (security limitations acknowledged)
- A full-featured journal/diary application
- A multi-user system with authentication

### Tech Stack
- **Framework:** Angular 17.3.0 (standalone components)
- **Language:** TypeScript 5.4.2 (strict mode)
- **AI Integration:** Google Generative AI SDK 0.8.0
- **Build Tool:** Angular CLI 17.3.6
- **Package Manager:** npm
- **Runtime:** Node.js 20

### Key Dependencies
```json
{
  "@angular/core": "^17.3.0",
  "@google/generative-ai": "^0.8.0",
  "rxjs": "~7.8.0",
  "zone.js": "~0.14.3"
}
```

---

## Codebase Structure

### Directory Layout

```
Journal-with-Gemini/
│
├── .idx/                          # Google IDX configuration
│   └── dev.nix                    # Cloud development environment setup
│
├── src/                           # Source code root
│   ├── app/                       # Application components and logic
│   │   ├── app.component.ts       # Root component - API key input & journal selection
│   │   ├── app.config.ts          # Application-level configuration
│   │   ├── journal.component.ts   # Main journal view - Q&A interface
│   │   ├── entry.component.ts     # Reusable journal entry display component
│   │   └── journal-entries.ts     # Injectable service - journal data provider
│   │
│   ├── index.html                 # HTML entry point
│   ├── main.ts                    # Application bootstrap
│   ├── styles.css                 # Global styles (currently empty)
│   └── assets/                    # Static assets directory
│
├── angular.json                   # Angular CLI configuration
├── package.json                   # Dependencies and npm scripts
├── tsconfig.json                  # Base TypeScript configuration
├── tsconfig.app.json              # App-specific TypeScript config
├── tsconfig.spec.json             # Test-specific TypeScript config
├── README.md                      # User-facing documentation
├── UPDATES.md                     # Status report (generated)
└── LICENSE                        # Apache 2.0 license

Total: ~725 lines of code
```

### Component Hierarchy

```
AppComponent (Root)
├── Displays API key input form
├── Manages journal selection state
└── Conditionally renders:
    └── JournalComponent
        ├── Manages question input
        ├── Calls Gemini API
        ├── Displays AI responses
        └── Renders list of:
            └── EntryComponent (multiple instances)
                └── Displays individual journal entry
```

### Data Flow

```
User enters API key → AppComponent stores in Signal
                              ↓
User selects journal → AppComponent updates Signal
                              ↓
JournalComponent receives API key + journal selection
                              ↓
User asks question → JournalComponent
                              ↓
Build prompt with context → Send to Gemini API
                              ↓
Receive AI response → Display to user
```

---

## Architecture & Design Patterns

### 1. Standalone Components Architecture

**This project uses Angular 17's standalone components** (no NgModules).

**Pattern:**
```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-example',
  standalone: true,  // ← Key feature
  imports: [CommonModule, OtherComponents],
  template: `...`
})
export class ExampleComponent {}
```

**Why:**
- Simpler dependency management
- Smaller bundle sizes
- Modern Angular best practice
- Easier to understand for newcomers

**When working with this codebase:**
- ✅ Always use `standalone: true`
- ✅ Explicitly import all dependencies in component
- ✅ Use `importProvidersFrom()` in app.config.ts if needed
- ❌ Don't create NgModules

### 2. Signal-Based State Management

**Angular Signals** are used for reactive state.

**Example from app.component.ts:**
```typescript
apiKey = signal('');           // Reactive state
journal = signal('short');     // Reactive state

// Update state
this.apiKey.set(newValue);

// Read state
const currentKey = this.apiKey();
```

**When working with state:**
- ✅ Use signals for component state
- ✅ Use `signal()` for writable state
- ✅ Use `computed()` for derived state
- ✅ Update with `.set()` or `.update()`
- ❌ Don't use old RxJS `BehaviorSubject` for local state

### 3. Inline Templates and Styles

**All components use inline templates and styles.**

**Pattern:**
```typescript
@Component({
  selector: 'app-example',
  standalone: true,
  template: `
    <div class="container">
      <!-- HTML here -->
    </div>
  `,
  styles: `
    .container {
      /* CSS here */
    }
  `
})
```

**Why:**
- Keeps component code together
- No separate .html/.css files to manage
- Faster to navigate in small demo project

**When adding new components:**
- ✅ Use inline templates for <50 lines of HTML
- ✅ Use inline styles for component-specific CSS
- ⚠️ Consider separate files if template >100 lines
- ✅ Use template strings (backticks) for multi-line

### 4. Injectable Services

**Pattern:**
```typescript
@Injectable({
  providedIn: 'root'  // ← Singleton across app
})
export class JournalEntries {
  // Service logic
}
```

**Current service:**
- `JournalEntries` - Provides hardcoded journal data

**When creating new services:**
- ✅ Use `providedIn: 'root'` for singletons
- ✅ Keep data access logic in services
- ✅ Make services injectable
- ❌ Don't put business logic in components

### 5. Component Communication

**Pattern: Parent → Child (Input)**
```typescript
// Parent passes data to child
<app-entry [entry]="entryData"></app-entry>

// Child receives data
@Component({ ... })
export class EntryComponent {
  @Input({ required: true }) entry!: Entry;
}
```

**Pattern: Child → Parent (Output)**
```typescript
// Child emits events
@Output() eventName = new EventEmitter<Type>();
this.eventName.emit(value);

// Parent handles events
<app-child (eventName)="handleEvent($event)"></app-child>
```

**Current usage:**
- AppComponent → JournalComponent (via signals)
- JournalComponent → EntryComponent (via @Input)

---

## Development Workflows

### Initial Setup

```bash
# 1. Clone repository (if needed)
git clone <repository-url>
cd Journal-with-Gemini

# 2. Install dependencies
npm install

# 3. Start development server
npm start
# or
ng serve

# 4. Open browser
# Navigate to http://localhost:4200/
```

### Development Server

**Command:** `npm start` or `ng serve`

**Features:**
- Hot module replacement (automatic reload)
- Listens on http://localhost:4200
- Watches for file changes
- Shows compilation errors in terminal and browser

**Options:**
```bash
ng serve --open           # Auto-open browser
ng serve --port 4300      # Custom port
ng serve --host 0.0.0.0   # Allow external connections
```

### Building for Production

```bash
# Production build
npm run build

# Output location
dist/gemini-test/

# Build with watch mode (development)
npm run watch
```

**Build configuration (angular.json):**
- **Development:** No optimization, source maps enabled
- **Production:** Optimized, minified, output hashing

**Build budgets:**
- Initial bundle: 500kb warning, 1mb error
- Component styles: 2kb warning, 4kb error

### Testing

```bash
# Run tests
npm test

# Note: Currently no tests exist!
# Test infrastructure is configured but unused
```

**Testing setup:**
- Test runner: Karma
- Test framework: Jasmine
- Coverage: karma-coverage (configured but no tests)

### Git Workflow

**Current branch strategy:**
```bash
# Feature branches use pattern: claude/<description>-<session-id>
git checkout -b claude/feature-name-sessionId

# Commit messages should be clear and descriptive
git commit -m "feat: add new feature"
git commit -m "fix: resolve bug in component"
git commit -m "docs: update documentation"

# Push with upstream tracking
git push -u origin branch-name
```

**Commit message conventions:**
- `feat:` - New feature
- `fix:` - Bug fix
- `docs:` - Documentation only
- `refactor:` - Code refactoring
- `test:` - Adding tests
- `chore:` - Maintenance tasks

### Google IDX Workflow

**Google IDX is a cloud-based development environment.**

**Configuration:** `.idx/dev.nix`

**Features:**
- Auto-installs Node.js 20
- Runs `npm install` on workspace creation
- Auto-configures dev server preview
- Angular extension pre-installed

**Usage:**
1. Click "Open in IDX" button in README
2. Workspace provisions automatically
3. Dev server starts on dynamic port
4. Preview available immediately

---

## Key Conventions

### 1. File Naming

**Components:**
- Pattern: `[name].component.ts`
- Examples: `app.component.ts`, `journal.component.ts`
- Selector: `app-[name]`

**Services:**
- Pattern: `[name].ts` (no .service suffix in this project)
- Example: `journal-entries.ts`
- Class name: PascalCase

**Config files:**
- Pattern: `[name].config.ts`
- Example: `app.config.ts`

### 2. TypeScript Conventions

**Strict mode is ENABLED** - All code must comply.

**Type annotations:**
```typescript
// ✅ Good - explicit types
function processEntry(entry: Entry): string {
  return entry.text;
}

// ❌ Bad - implicit any
function processEntry(entry) {
  return entry.text;
}
```

**Interfaces for data structures:**
```typescript
interface Entry {
  date: string;
  text: string;
}
```

**Signals for state:**
```typescript
// ✅ Good - signals with types
apiKey = signal<string>('');
journal = signal<'short' | 'long'>('short');

// ❌ Bad - untyped signals
apiKey = signal('');  // Type inferred, but less explicit
```

**Input validation:**
```typescript
// ✅ Good - required inputs with type assertion
@Input({ required: true }) entry!: Entry;

// ❌ Bad - optional without default
@Input() entry?: Entry;
```

### 3. HTML Template Conventions

**Control flow (Angular 17):**
```typescript
// ✅ Good - new @if/@for syntax
@if (condition) {
  <div>Content</div>
}

@for (item of items; track item.id) {
  <app-entry [entry]="item" />
}

// ❌ Avoid - old *ngIf/*ngFor (still works but not preferred)
<div *ngIf="condition">Content</div>
<div *ngFor="let item of items">...</div>
```

**Event handling:**
```typescript
// ✅ Good - clear method names
<button (click)="handleSubmit()">Submit</button>
<input (keydown.enter)="handleEnterKey($event)">

// ❌ Avoid - inline logic
<button (click)="apiKey.set(input.value)">Submit</button>
```

**Class binding:**
```typescript
// ✅ Good - semantic class names
<div class="journal-entry">...</div>
<button class="submit-button">...</button>

// ❌ Avoid - presentational names
<div class="blue-box">...</div>
```

### 4. CSS Conventions

**Component-scoped styles:**
```typescript
styles: `
  /* Component root */
  :host {
    display: block;
  }

  /* Class-based styling */
  .container {
    max-width: 800px;
    margin: 0 auto;
  }

  /* State classes */
  .loading {
    opacity: 0.5;
  }
`
```

**Naming:**
- Use kebab-case for class names
- Use semantic names (what it is, not how it looks)
- Keep specificity low

### 5. Error Handling Conventions

**Current pattern in journal.component.ts:**
```typescript
try {
  const result = await model.generateContent(prompt);
  const response = await result.response;
  this.answer.set(response.text());
} catch (e: any) {
  if (e.message?.includes('API_KEY_INVALID')) {
    this.answer.set('[Error -1: Invalid API key]');
  } else {
    this.answer.set('[Error -2: ' + e.message + ']');
  }
}
```

**When adding error handling:**
- ✅ Use try/catch for async operations
- ✅ Check specific error conditions first
- ✅ Provide user-friendly error messages
- ✅ Log errors for debugging
- ⚠️ Current error codes (-1, -2) should be improved

### 6. API Integration Conventions

**Current Gemini API pattern:**
```typescript
// 1. Import SDK
import { GoogleGenerativeAI } from '@google/generative-ai';

// 2. Initialize with API key
const genAI = new GoogleGenerativeAI(apiKey);
const model = genAI.getGenerativeModel({ model: 'gemini-pro' });

// 3. Build context-aware prompt
const prompt = `
  Today is ${date}.

  Here are journal entries:
  ${entries}

  User question: ${question}
`;

// 4. Generate response
const result = await model.generateContent(prompt);
const text = await result.response.text();
```

**Best practices:**
- ✅ Include current date for temporal context
- ✅ Provide all relevant context in prompt
- ✅ Give clear instructions to the model
- ✅ Handle API errors gracefully
- ⚠️ Consider rate limiting (not implemented)

---

## Common Tasks

### Task 1: Add a New Component

```bash
# Generate component using Angular CLI
ng generate component components/my-component --standalone

# Or manually create my-component.component.ts:
```

```typescript
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';

@Component({
  selector: 'app-my-component',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div class="my-component">
      <!-- Your template here -->
    </div>
  `,
  styles: `
    .my-component {
      /* Your styles here */
    }
  `
})
export class MyComponentComponent {
  // Component logic here
}
```

**Then import in parent component:**
```typescript
import { MyComponentComponent } from './my-component.component';

@Component({
  imports: [MyComponentComponent, ...],  // Add here
  template: `<app-my-component></app-my-component>`
})
```

### Task 2: Add a New Service

```typescript
// Create my-service.ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'  // Singleton
})
export class MyService {
  // Service logic

  getData() {
    return [];
  }
}
```

**Use in component:**
```typescript
import { MyService } from './my-service';

export class MyComponent {
  constructor(private myService: MyService) {}

  ngOnInit() {
    const data = this.myService.getData();
  }
}
```

### Task 3: Add a New Journal Entry

**Location:** `src/app/journal-entries.ts`

```typescript
const shortJournal: Entry[] = [
  // Existing entries...
  {
    date: 'November 16, 2024',
    text: 'New entry text here.'
  }
];
```

**Entry format:**
- `date`: String in format "Month Day, Year"
- `text`: String with journal content

### Task 4: Modify Gemini Prompt

**Location:** `src/app/journal.component.ts`, method `handleQuestion()`

```typescript
const prompt = `
  Today is ${new Date().toLocaleDateString()}.

  Here are my journal entries:
  ${this.entries().map(e => `${e.date}: ${e.text}`).join('\n\n')}

  Based on these entries, please answer this question:
  ${question}

  [Add your custom instructions here]
`;
```

**Tips:**
- Include current date for temporal awareness
- Provide clear instructions
- Specify desired response format
- Set length expectations
- Tell model to pay attention to dates

### Task 5: Update Gemini Model

**Current:** `gemini-pro`
**Recommended:** `gemini-1.5-flash` (faster, newer)

**Location:** `src/app/journal.component.ts`

```typescript
// Change this line:
const model = genAI.getGenerativeModel({ model: 'gemini-pro' });

// To:
const model = genAI.getGenerativeModel({ model: 'gemini-1.5-flash' });
```

**Available models:**
- `gemini-1.5-flash` - Fast, efficient, good for simple tasks
- `gemini-1.5-pro` - More capable, slower, better reasoning
- `gemini-pro` - Older model (currently used)

### Task 6: Add Input Validation

```typescript
// Example: Validate API key format
handleApiKeySubmit() {
  const key = this.apiKey();

  // Validate format (Google API keys are typically 39 chars)
  if (key.length < 30) {
    alert('API key appears invalid. Please check and try again.');
    return;
  }

  // Proceed with submission
}

// Example: Validate question length
async handleQuestion(event: Event) {
  const question = this.question();

  if (question.length === 0) {
    return; // Don't submit empty questions
  }

  if (question.length > 1000) {
    this.answer.set('Question too long. Please keep under 1000 characters.');
    return;
  }

  // Proceed with API call
}
```

### Task 7: Add Loading States

```typescript
// Add loading signal
isLoading = signal(false);

async handleQuestion(event: Event) {
  this.isLoading.set(true);  // Start loading

  try {
    // API call
    const result = await model.generateContent(prompt);
    // ...
  } finally {
    this.isLoading.set(false);  // End loading
  }
}
```

**In template:**
```typescript
template: `
  @if (isLoading()) {
    <div class="loading">Loading...</div>
  }

  <button [disabled]="isLoading()">Submit</button>
`
```

### Task 8: Add Environment Variables

**Create environment files:**
```typescript
// src/environments/environment.ts
export const environment = {
  production: false,
  geminiApiUrl: 'https://api.gemini.google.com',
  maxQuestionLength: 1000
};

// src/environments/environment.prod.ts
export const environment = {
  production: true,
  geminiApiUrl: 'https://api.gemini.google.com',
  maxQuestionLength: 1000
};
```

**Use in component:**
```typescript
import { environment } from '../environments/environment';

if (question.length > environment.maxQuestionLength) {
  // Handle error
}
```

**Update angular.json:**
```json
"configurations": {
  "production": {
    "fileReplacements": [{
      "replace": "src/environments/environment.ts",
      "with": "src/environments/environment.prod.ts"
    }]
  }
}
```

---

## Testing Guidelines

### Current State
⚠️ **No tests currently exist** - Test infrastructure is configured but unused.

### Test Structure (When Implementing)

```typescript
// journal.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { JournalComponent } from './journal.component';

describe('JournalComponent', () => {
  let component: JournalComponent;
  let fixture: ComponentFixture<JournalComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      imports: [JournalComponent]  // Standalone component
    }).compileComponents();

    fixture = TestBed.createComponent(JournalComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should display journal entries', () => {
    // Test logic
  });

  it('should handle question submission', async () => {
    // Test logic
  });
});
```

### Test Categories Needed

**1. Component Tests**
- [ ] AppComponent - API key input and journal selection
- [ ] JournalComponent - Q&A interface and API calls
- [ ] EntryComponent - Entry display

**2. Service Tests**
- [ ] JournalEntries - Data retrieval

**3. Integration Tests**
- [ ] API key flow (input → storage → usage)
- [ ] Question flow (input → API → display)
- [ ] Journal switching

**4. E2E Tests**
- [ ] Complete user journey
- [ ] Error handling flows

### Testing Best Practices

```typescript
// ✅ Good - Test behavior, not implementation
it('should display error when API key is invalid', () => {
  component.apiKey.set('invalid-key');
  // Assert error message shown
});

// ❌ Bad - Testing internal implementation
it('should call handleQuestion method', () => {
  spyOn(component, 'handleQuestion');
  // Testing method call instead of behavior
});

// ✅ Good - Mock external dependencies
it('should call Gemini API with correct prompt', async () => {
  const mockGenAI = jasmine.createSpyObj('GoogleGenerativeAI', ['getGenerativeModel']);
  // Test with mock
});

// ✅ Good - Test edge cases
it('should handle empty question input', () => {
  component.question.set('');
  // Assert no API call made
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage
ng test --code-coverage

# Run tests in headless mode (CI)
ng test --browsers=ChromeHeadless --watch=false
```

---

## API Integration Patterns

### Gemini API Integration

**Current implementation location:** `src/app/journal.component.ts`

### Pattern 1: Basic API Call

```typescript
import { GoogleGenerativeAI } from '@google/generative-ai';

// Initialize
const genAI = new GoogleGenerativeAI(apiKey);
const model = genAI.getGenerativeModel({ model: 'gemini-pro' });

// Generate content
const result = await model.generateContent(prompt);
const response = await result.response;
const text = response.text();
```

### Pattern 2: Streaming Responses (Not Implemented)

```typescript
// For better UX, stream responses
const result = await model.generateContentStream(prompt);

for await (const chunk of result.stream) {
  const chunkText = chunk.text();
  this.answer.update(current => current + chunkText);
}
```

### Pattern 3: Conversation Context (Not Implemented)

```typescript
// For multi-turn conversations
const chat = model.startChat({
  history: [
    { role: 'user', parts: 'Previous question' },
    { role: 'model', parts: 'Previous answer' }
  ]
});

const result = await chat.sendMessage('Follow-up question');
```

### Prompt Engineering Best Practices

**Current effective pattern:**
```typescript
const prompt = `
  [1. Provide temporal context]
  Today is ${currentDate}.

  [2. Provide all relevant data]
  Here are my journal entries:
  ${formattedEntries}

  [3. Give specific instructions]
  Based on these entries, please answer this question.
  Pay close attention to dates.
  If the question asks about a specific time period, focus on entries from that period.

  [4. Specify response format/length]
  ${scopeInstructions}

  [5. User's actual question]
  Question: ${question}
`;
```

**Tips:**
- ✅ Include current date for temporal awareness
- ✅ Provide complete context upfront
- ✅ Give clear, specific instructions
- ✅ Specify desired response format
- ✅ Handle dates explicitly
- ❌ Don't assume model knows current date
- ❌ Don't use vague instructions

### Error Handling Patterns

```typescript
try {
  const result = await model.generateContent(prompt);
  const response = await result.response;
  return response.text();
} catch (e: any) {
  // Check for specific error types
  if (e.message?.includes('API_KEY_INVALID')) {
    return 'Invalid API key. Please check your key and try again.';
  }

  if (e.message?.includes('RATE_LIMIT')) {
    return 'Rate limit exceeded. Please wait a moment and try again.';
  }

  if (e.message?.includes('SAFETY')) {
    return 'Response blocked by safety filters.';
  }

  // Generic fallback
  console.error('Gemini API error:', e);
  return `Error: ${e.message || 'Unknown error occurred'}`;
}
```

---

## Security Considerations

### Current Security Issues

#### 🔴 CRITICAL: API Key in Frontend

**Problem:**
```typescript
// API key is stored in browser memory
apiKey = signal('');

// Used directly in frontend code
const genAI = new GoogleGenerativeAI(this.apiKey());
```

**Why this is bad:**
- API key visible in browser DevTools
- Key exposed in network requests
- Anyone can extract and misuse the key
- Violates Google's API key security best practices

**Status:** ⚠️ Acknowledged in README as demo limitation

**Production solution required:**
```
Frontend → Backend API → Gemini API
              ↑
         Store API key here (server-side)
```

#### 🟡 MEDIUM: No Input Validation

**Current state:**
- No validation on API key format
- No validation on question length
- No sanitization of user input

**Recommendations:**
```typescript
// Validate API key format
function isValidApiKey(key: string): boolean {
  return key.length >= 30 && /^[A-Za-z0-9_-]+$/.test(key);
}

// Validate question length
const MAX_QUESTION_LENGTH = 1000;
if (question.length > MAX_QUESTION_LENGTH) {
  throw new Error('Question too long');
}

// Sanitize input (if displaying user content)
import { DomSanitizer } from '@angular/platform-browser';
```

#### 🟡 MEDIUM: No Rate Limiting

**Current state:**
- Users can spam API requests
- No throttling or debouncing
- Could lead to quota exhaustion

**Recommendations:**
```typescript
// Debounce user input
import { debounceTime } from 'rxjs/operators';

// Limit requests per time period
private requestCount = 0;
private readonly MAX_REQUESTS_PER_MINUTE = 10;
```

### Security Best Practices for AI Assistants

**When working with this codebase:**

1. **Never commit real API keys**
   ```bash
   # Check before committing
   git diff | grep -i "api.key"
   ```

2. **Validate all user inputs**
   ```typescript
   if (!isValid(input)) {
     throw new Error('Invalid input');
   }
   ```

3. **Sanitize AI responses before displaying**
   ```typescript
   // If displaying as HTML
   sanitizedResponse = this.sanitizer.sanitize(
     SecurityContext.HTML,
     response
   );
   ```

4. **Log security-relevant events**
   ```typescript
   console.warn('Failed API key attempt:', keyPrefix);
   ```

5. **Don't expose internal errors to users**
   ```typescript
   // ✅ Good
   this.error.set('An error occurred. Please try again.');

   // ❌ Bad
   this.error.set(e.stack); // Exposes internal details
   ```

---

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue 1: "API key invalid" Error

**Symptoms:**
- Error message: "[Error -1: Invalid API key]"
- Occurs immediately after asking question

**Causes:**
1. API key not entered correctly
2. API key expired or revoked
3. API key doesn't have Gemini API access

**Solutions:**
```bash
# 1. Verify API key at:
https://aistudio.google.com/app/apikey

# 2. Check API key has correct permissions
# 3. Generate new API key if needed
# 4. Ensure no extra spaces when copying
```

**Code location:** `src/app/journal.component.ts:52`

#### Issue 2: Build Errors After Dependency Update

**Symptoms:**
- `ng serve` fails
- TypeScript compilation errors
- Module not found errors

**Solutions:**
```bash
# 1. Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# 2. Clear Angular cache
rm -rf .angular

# 3. Check Angular version compatibility
ng version

# 4. Update Angular CLI globally
npm install -g @angular/cli@latest
```

#### Issue 3: Components Not Rendering

**Symptoms:**
- Blank page
- Component not visible
- No console errors

**Checklist:**
```typescript
// ✅ Component is standalone
@Component({
  standalone: true,  // Check this
  // ...
})

// ✅ Component is imported in parent
@Component({
  imports: [MyComponent],  // Check this
  // ...
})

// ✅ Selector matches template
selector: 'app-my-component'  // Should match
template: `<app-my-component></app-my-component>`  // this

// ✅ Component is bootstrapped (for root component)
// In main.ts:
bootstrapApplication(AppComponent, ...)
```

#### Issue 4: Signal Not Updating UI

**Symptoms:**
- Signal value changes but UI doesn't update
- Data is correct in console but wrong in view

**Solutions:**
```typescript
// ✅ Good - Use .set() or .update()
this.answer.set(newValue);
this.answer.update(old => old + ' more text');

// ❌ Bad - Direct mutation (doesn't trigger updates)
this.answer = newValue;  // Won't work with signals

// ✅ Good - Read signal with ()
{{ answer() }}

// ❌ Bad - Read without ()
{{ answer }}  // Won't work
```

#### Issue 5: CORS Errors with Gemini API

**Symptoms:**
- Browser console shows CORS error
- Network tab shows preflight request failed

**Cause:**
- Google's Gemini SDK handles CORS correctly
- Likely caused by proxy or network configuration

**Solutions:**
```bash
# 1. Check you're using the official SDK
npm list @google/generative-ai

# 2. Ensure no proxy interfering
# Check browser network settings

# 3. Try different network
# Corporate networks may block API calls
```

#### Issue 6: Tests Won't Run

**Symptoms:**
- `npm test` fails
- Karma errors

**Solutions:**
```bash
# 1. Install test dependencies
npm install --save-dev @angular-devkit/build-angular karma karma-jasmine

# 2. Check Chrome is installed (Karma uses Chrome)
which google-chrome

# 3. Use headless mode if no display
ng test --browsers=ChromeHeadless

# 4. Check test configuration
cat angular.json | grep -A 20 "test"
```

#### Issue 7: TypeScript Strict Mode Errors

**Symptoms:**
- Build fails with type errors
- "Object is possibly undefined"
- "Type 'X' is not assignable to type 'Y'"

**Solutions:**
```typescript
// Use non-null assertion (if you're certain)
const value = this.apiKey()!;

// Use optional chaining
const text = entry?.text;

// Use type guards
if (typeof value === 'string') {
  // TypeScript knows value is string here
}

// Use type assertions (last resort)
const value = unknownValue as string;
```

#### Issue 8: Production Build Size Too Large

**Symptoms:**
- Build warning: "budgets"
- Slow page load

**Solutions:**
```bash
# 1. Analyze bundle
npm run build -- --stats-json
npx webpack-bundle-analyzer dist/gemini-test/stats.json

# 2. Enable lazy loading (for larger apps)
# 3. Check for duplicate dependencies
npm dedupe

# 4. Adjust budgets in angular.json if necessary
```

### Debug Commands

```bash
# Check Angular version
ng version

# Verify dependencies
npm list

# Check for outdated packages
npm outdated

# Verify TypeScript configuration
npx tsc --showConfig

# Check bundle size
npm run build -- --stats-json

# Run with verbose logging
ng serve --verbose
```

### Logging Best Practices

```typescript
// Development logging
if (!environment.production) {
  console.log('Debug info:', data);
}

// Error logging (always log errors)
console.error('Error occurred:', error);

// Warning logging
console.warn('Deprecated feature used');

// Group related logs
console.group('API Call');
console.log('Prompt:', prompt);
console.log('Response:', response);
console.groupEnd();
```

---

## Additional Resources

### Official Documentation
- **Angular:** https://angular.dev
- **Gemini API:** https://ai.google.dev/gemini-api/docs
- **TypeScript:** https://www.typescriptlang.org/docs/

### Project-Specific Files
- **README.md** - Setup and basic usage
- **UPDATES.md** - Detailed status report (generated)
- **angular.json** - Build configuration
- **package.json** - Dependencies and scripts

### Getting Help
- **GitHub Issues:** File issues in repository
- **Stack Overflow:** Tag with `angular` and `gemini-api`
- **Angular Discord:** https://discord.gg/angular

---

## Quick Reference

### Essential Commands
```bash
npm install          # Install dependencies
npm start            # Start dev server
npm run build        # Production build
npm test             # Run tests (none exist currently)
ng generate component <name> --standalone  # Create component
```

### Key Files to Know
- `src/app/journal.component.ts` - Main AI integration logic
- `src/app/journal-entries.ts` - Sample journal data
- `src/app/app.component.ts` - Application entry point
- `angular.json` - Build and test configuration
- `package.json` - Dependencies and scripts

### Common Patterns
```typescript
// Create signal
myState = signal<Type>(initialValue);

// Update signal
this.myState.set(newValue);
this.myState.update(old => transform(old));

// Read signal in template
{{ myState() }}

// Create component
@Component({
  standalone: true,
  selector: 'app-name',
  template: `...`,
  styles: `...`
})

// Inject service
constructor(private service: MyService) {}
```

---

## Appendix: Code Examples

### Complete Component Template

```typescript
import { Component, signal } from '@angular/core';
import { CommonModule } from '@angular/common';

interface DataModel {
  id: number;
  name: string;
}

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [CommonModule],
  template: `
    <div class="container">
      <h1>{{ title }}</h1>

      @if (isLoading()) {
        <div class="loading">Loading...</div>
      } @else {
        <ul>
          @for (item of items(); track item.id) {
            <li>{{ item.name }}</li>
          } @empty {
            <li>No items found</li>
          }
        </ul>
      }

      <button (click)="handleClick()">Click Me</button>
    </div>
  `,
  styles: `
    .container {
      padding: 20px;
    }

    .loading {
      color: #666;
      font-style: italic;
    }

    button {
      padding: 10px 20px;
      background: #007bff;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }

    button:hover {
      background: #0056b3;
    }
  `
})
export class ExampleComponent {
  // State
  title = 'Example Component';
  items = signal<DataModel[]>([]);
  isLoading = signal(false);

  // Lifecycle
  ngOnInit() {
    this.loadItems();
  }

  // Methods
  async loadItems() {
    this.isLoading.set(true);

    try {
      // Simulate API call
      const data = await this.fetchData();
      this.items.set(data);
    } catch (error) {
      console.error('Failed to load items:', error);
    } finally {
      this.isLoading.set(false);
    }
  }

  handleClick() {
    console.log('Button clicked!');
  }

  private async fetchData(): Promise<DataModel[]> {
    // Fetch logic here
    return [];
  }
}
```

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025
**Maintained By:** AI Development Team

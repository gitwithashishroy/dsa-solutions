# SDE 2 Frontend Interview Preparation

## Your Projects & Technical Deep Dive

---

## 1️⃣ Tell us about a project you're most proud of

> **Best Answer: Dynamic Form Builder & Configurable Form Versioning System**

### Overview
I architected and built a production-grade **dynamic, configuration-driven form builder** that enabled non-engineering teams (product, operations) to create and modify complex application forms without requiring developer involvement or redeployment.

### The Problem
AdmitKard's application process required frequent form changes across 20+ universities with different requirements. Previously:
- Every form change required backend schema updates
- Developers had to manually adjust React components
- Deployment cycles were 2-3 days minimum
- Simple field additions/removals required code reviews
- Operations teams had no autonomy

### My Solution: Architecture

#### 1. **Frontend - React Component System**
```
FormBuilderV2 (libs/ccl/src/lib/FormBuilderV2/)
├── Schema-based rendering engine
├── Section → Group → Input hierarchy
├── Context-driven state management (InputFormProvider)
├── Dynamic field rendering based on type
└── Conditional field display logic

Configuration Structure:
{
  sections: [{
    id: "section-basic",
    groups: [{
      id: "group-personal",
      inputs: [{
        id: "field-firstName",
        type: "text",
        label: "First Name",
        required: true,
        validation: { minLength: 2, maxLength: 50 },
        conditional: { dependsOn: "role", equals: "student" }
      }, ...]
    }]
  }]
}
```

#### 2. **State Management - Context API with Reducer Pattern**
```typescript
// InputFormProvider (FormBuilderV2/contexts/InputFormContext.tsx)
const [formState, dispatch] = useReducer(formReducer, initialState);

// Actions:
- SET_FIELD_VALUE: Update single field
- SET_FIELD_ERROR: Update field validation error
- SET_MULTIPLE_FIELDS: Batch update (prevents re-renders)
- SET_ERROR_STATE: Form-level errors
- RESET_FORM: Clear entire form

// Optimization: Memoized field components to prevent cascading re-renders
const MemoizedInputField = memo(InputField, (prev, next) => {
  return prev.fieldId === next.fieldId && 
         prev.value === next.value && 
         prev.error === next.error;
});
```

#### 3. **Validation Engine - Schema-Based Approach**
```typescript
// Centralized Zod validation
const formSchema = z.object({
  firstName: z.string().min(2).max(50),
  email: z.string().email(),
  phone: z.string().regex(/^\d{10}$/),
  coursePreference: z.array(z.string()).min(1),
});

// Field-level validation with async support
const validateField = async (fieldId, value, fieldConfig) => {
  if (fieldConfig.asyncValidation) {
    // e.g., Check email uniqueness
    const result = await checkEmailUniqueness(value);
    return result ? null : "Email already exists";
  }
  
  const result = formSchema.parse({ [fieldId]: value });
  return null; // Valid
};

// Form-level validation (all fields at once)
const validateForm = (formData) => {
  const result = formSchema.safeParse(formData);
  if (!result.success) {
    const errors = result.error.flatten().fieldErrors;
    dispatch(SET_ERROR_STATE, errors);
  }
  return result.success;
};
```

#### 4. **Backend Integration - MongoDB Versioning**
```typescript
// Server Action: fetchDLFConfigAction (Dynamic Learning Framework Config)
'use server';
export async function fetchDLFConfigAction({ 
  documentType, 
  version = 'latest' 
}) {
  const response = await http({ hasAuth: true }).get({
    url: `/auth/dlf-config`,
    params: { documentType, version },
    tags: ['document-field-config'], // Cache invalidation tag
  });
  
  return response; // { status: 'success', data: FormConfig }
}

// Database Schema (MongoDB):
db.formConfigs.insertOne({
  _id: ObjectId(),
  documentType: "university_admission_form",
  version: 2,
  isActive: true,
  config: { sections: [...] },
  createdAt: Date,
  createdBy: "admin_user",
  changelog: [
    { action: "ADDED_FIELD", field: "maiden_name", version: 2 },
    { action: "REMOVED_FIELD", field: "legacy_field", version: 2 },
  ]
});

// Rollout/Rollback without code changes:
// Step 1: Create new config version
// Step 2: Update isActive: true on new, false on old
// Step 3: Rollback = flip isActive flags (instant, no redeploy)
```

#### 5. **Performance Optimizations**

**a) Lazy Loading & Code Splitting**
```typescript
// Dynamic import for heavy components
const AdvancedFormBuilder = dynamic(
  () => import('./AdvancedFormBuilder'),
  { loading: () => <LoadingSkeleton /> }
);

// Load field types on-demand
const fieldTypeComponents = {
  text: lazy(() => import('./fields/TextField')),
  select: lazy(() => import('./fields/SelectField')),
  multiselect: lazy(() => import('./fields/MultiSelectField')),
};
```

**b) Memoization & Granular Re-renders**
```typescript
// Prevent re-rendering of unchanged fields
const FormSection = memo(({ section, values, errors }) => {
  return section.groups.map(group => 
    <FormGroup key={group.id} {...props} />
  );
}, (prev, next) => {
  // Only re-render if values/errors for THIS section changed
  return isEqual(
    prev.values[prev.section.id], 
    next.values[next.section.id]
  );
});

// Batch state updates
const handleMultipleFieldChanges = useCallback((updates) => {
  dispatch({ type: 'SET_MULTIPLE_FIELDS', payload: updates });
  // Single re-render instead of N re-renders
}, [dispatch]);
```

**c) Conditional Field Rendering**
```typescript
// Only render fields that match conditions (reduce DOM size)
const renderField = (field) => {
  if (field.conditional) {
    const { dependsOn, equals, operator } = field.conditional;
    const parentValue = formState[dependsOn];
    
    if (operator === 'equals' && parentValue !== equals) return null;
    if (operator === 'in' && !equals.includes(parentValue)) return null;
  }
  return <InputField field={field} />;
};
```

**d) SWR Caching with Revalidation**
```typescript
// Fetch form config with smart caching
const { data: formConfig, mutate } = useSWR(
  [`/form-config/${documentType}`, documentType],
  ([url, type]) => http().get(url, { params: { type } }),
  {
    revalidateOnFocus: false, // Don't refetch on window focus
    revalidateIfStale: false, // Don't refetch stale data until user action
    dedupingInterval: 60000,  // Dedupe requests within 60s
  }
);

// Invalidate on config update
await mutate(); // Revalidate immediately
```

### Impact & Results

| Metric | Before | After | Impact |
|--------|--------|-------|--------|
| **Deployment Cycles** | 2-3 days | 5 minutes | 96% reduction |
| **Form Change Time** | 4-6 hours (dev+review+deploy) | 10-15 mins (product team) | 95% reduction |
| **Manual Deployments/Week** | 15-20 | 2-3 | 90% reduction |
| **Dev Dependency** | High (every change) | Minimal | Autonomous ops team |
| **Rollback Time** | 2-3 hours | <1 minute | Instant DB flag flip |
| **Form Size (DOM)** | ~500 nodes | ~120 nodes (with conditional rendering) | 76% smaller |

### Technical Decisions & Tradeoffs

| Decision | Rationale | Tradeoff |
|----------|-----------|----------|
| **Context API instead of Redux** | Simpler, less boilerplate for form state | Redux would offer better DevTools debugging |
| **Zod for validation** | Type-safe, schema-first, great TypeScript support | Adds 15KB to bundle |
| **MongoDB versioning** | Instant rollback without redeploy | Schema versioning complexity |
| **SWR over React Query** | Lighter, built-in revalidation, no extra window | React Query has more plugins |
| **Memoization at section level** | Balance between optimization and complexity | Fine-grained memoization would need more refs |

---

## 2️⃣ Describe your approach to system design (Form Builder)

### Design Thinking - Build vs. Buy

**Decision**: Build custom vs. use Formik/React Hook Form/Unform

**Analysis**:
- Formik: Great for simple forms, but limited schema-driven approach
- React Hook Form: Excellent performance, but requires manual field registration
- Decision: **Custom builder** because:
  - Non-technical users need visual config, not code
  - MongoDB versioning was critical (not in other libraries)
  - Configuration must be backend-driven for instant updates
  - Performance requirements: <50ms form render, <20ms field update

### System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   React Application                         │
├─────────────────────────────────────────────────────────────┤
│  FormBuilderV2 Component                                    │
│  ├── Accepts: formConfig (JSON schema)                      │
│  ├── Provides: InputFormContext                             │
│  └── Renders: <FormSection> → <FormGroup> → <InputField>   │
├─────────────────────────────────────────────────────────────┤
│  Input Form Provider (Context + Reducer)                   │
│  ├── State: formValues, formErrors, isSubmitting            │
│  ├── Actions: SET_FIELD_VALUE, SET_ERROR, RESET             │
│  └── Hooks: useFormContext(), useFieldValue()               │
├─────────────────────────────────────────────────────────────┤
│  Validation Engine                                          │
│  ├── Zod Schema Parsing                                     │
│  ├── Async Validators (email check, etc.)                   │
│  └── Conditional Validation Rules                           │
├─────────────────────────────────────────────────────────────┤
│  HTTP Client (Axios with Interceptors)                      │
│  ├── Token Management (refresh on 401)                      │
│  ├── Request ID Tracking                                    │
│  └── Cache Control Headers                                  │
├─────────────────────────────────────────────────────────────┤
│                   Next.js Server Actions                    │
│  └── fetchDLFConfigAction() → MongoDB Config DB             │
├─────────────────────────────────────────────────────────────┤
│              MongoDB (Form Config Database)                 │
│  ├── Collections: formConfigs, configHistory                │
│  ├── Versioning: version, isActive, changelog               │
│  └── Indexes: (documentType, version), (isActive)           │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow

```
Step 1: On page load
  useFormContext() → <FormBuilderV2>
  
Step 2: Fetch form schema
  fetchDLFConfigAction(documentType)
  → Next.js Server Action
  → HTTP GET /dlf-config?type=X&version=latest
  → MongoDB query (formConfigs with isActive=true)
  
Step 3: Parse and validate schema
  parseFormConfig(response)
  → Zod schema validation
  → Extract fields, sections, validation rules
  
Step 4: Render form structure
  <FormBuilderV2 config={formConfig}>
  → <FormSection> with memoization
  → <FormGroup> 
  → <InputField> components
  
Step 5: User interaction
  onChange → dispatch(SET_FIELD_VALUE)
  → formState updates
  → Field re-renders (memoized prevents siblings)
  → Real-time validation
  
Step 6: Form submission
  onClick={handleSubmit}
  → validateForm() (Zod schema.safeParse)
  → If valid: serverAction(formData)
  → If invalid: dispatch(SET_ERROR_STATE)
  
Step 7: Backend versioning
  serverAction updates record in DB
  → Can rollback by changing isActive flags
  → No code redeploy needed
```

---

## 3️⃣ Walk us through the Course Search CoPilot Platform

### Problem Statement
**Goal**: Build an AI-powered course search engine allowing students to discover 500+ courses across 130+ universities using conversational input.

**Challenges**:
- Real-time conversational search with AI (not simple keyword search)
- Maintain context across multi-turn conversations
- Support both authenticated and unauthenticated users
- Stream responses for better UX
- Complex filtering and comparison features

### Architecture

#### 1. **Authentication Layer (OTP-based)**
```typescript
// Location: apps/uniply/src/actions/courseGPT/auth.action.ts

'use server';
export async function registerCourseGPTAction(data: { phone: string }) {
  // Step 1: Send OTP to phone
  const response = await http({ hasAuth: false, cache: false }).post({
    url: `${UNIPLY_BASE_URL}/ai-process/course-gpt/auth/register`,
    data,
  });
  
  return handlePromiseActionStatus(response);
  // Returns: { status: 'success' | 'error', message }
}

'use server';
export async function verifyCourseGPTOTPAction(data: {
  phone: string;
  otp: string;
}) {
  const response = await http({ hasAuth: false, cache: false }).post({
    url: `${UNIPLY_BASE_URL}/ai-process/course-gpt/auth/verify-otp`,
    data,
  });
  
  if (response.status === 'success') {
    // Set token in httpOnly cookie (4-hour validity)
    const cookies = await cookieStore();
    cookies.set('courseGPT_token', response.data.token, {
      httpOnly: true,
      secure: true,
      sameSite: 'lax',
      maxAge: 4 * 60 * 60,
    });
  }
  
  return handlePromiseActionStatus(response);
}

// Security Benefits:
// - httpOnly: Prevents XSS attacks
// - Secure: Only sent over HTTPS
// - 4-hour expiry: Short-lived token
// - Phone verification: Prevents bot abuse
```

#### 2. **Chat Streaming Architecture**
```typescript
// Location: apps/uniply/src/app/api/course-search/route.ts

export async function POST(request: NextRequest) {
  const { message, sessionId, conversationHistory } = await request.json();
  
  // Step 1: Extract token from cookies
  const courseGPTToken = request.cookies.get('courseGPT_token')?.value;
  
  if (!courseGPTToken) {
    return new Response('Unauthorized', { status: 401 });
  }
  
  // Step 2: Prepare streaming request
  const payload = {
    query: message,
    sessionId: sessionId || generateUUID(),
    conversationContext: conversationHistory,
    filters: {
      country: request.headers.get('x-user-country'),
      language: request.headers.get('accept-language'),
    },
  };
  
  // Step 3: Stream response from backend
  const response = await fetch(
    `${UNIPLY_BASE_URL}/ai-process/ai-course-search/chat/v2`,
    {
      method: 'POST',
      headers: {
        'token': courseGPTToken,
        'Content-Type': 'application/json',
        'Accept': 'text/event-stream', // SSE (Server-Sent Events)
      },
      body: JSON.stringify(payload),
    }
  );
  
  // Step 4: Pipe stream to client
  return new Response(response.body, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}

// Stream format (Server-Sent Events):
// data: {"type": "text", "content": "University of..."}
// data: {"type": "text", "content": " Oxford offers..."}
// data: {"type": "complete", "suggestions": [...]}
```

#### 3. **Frontend Chat Components**
```typescript
// Location: apps/uniply/src/features/course-search/components/

// Hook: useChatStream
const useChatStream = (sessionId: string) => {
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const sendMessage = useCallback(async (userMessage: string) => {
    setIsLoading(true);
    setError(null);
    
    try {
      const response = await fetch('/api/course-search', {
        method: 'POST',
        body: JSON.stringify({
          message: userMessage,
          sessionId,
          conversationHistory: messages,
        }),
      });
      
      if (!response.ok) throw new Error('Stream failed');
      
      const reader = response.body?.getReader();
      const decoder = new TextDecoder();
      let aiMessage = '';
      
      while (true) {
        const { done, value } = await reader.read();
        if (done) break;
        
        const chunk = decoder.decode(value);
        const lines = chunk.split('\n').filter(Boolean);
        
        for (const line of lines) {
          if (line.startsWith('data: ')) {
            const data = JSON.parse(line.slice(6));
            
            if (data.type === 'text') {
              aiMessage += data.content;
              // Update message in state (not create new one)
              setMessages(prev => {
                const copy = [...prev];
                if (copy[copy.length - 1]?.role === 'assistant') {
                  copy[copy.length - 1].content = aiMessage;
                }
                return copy;
              });
            } else if (data.type === 'complete') {
              // Suggestions, metadata, etc.
              setMessages(prev => {
                const copy = [...prev];
                copy[copy.length - 1].metadata = data;
                return copy;
              });
            }
          }
        }
      }
      
      // Add user message and AI response
      setMessages(prev => [
        ...prev,
        { role: 'user', content: userMessage },
        { role: 'assistant', content: aiMessage, metadata: {} },
      ]);
    } catch (err) {
      setError(err.message);
    } finally {
      setIsLoading(false);
    }
  }, [messages, sessionId]);
  
  return { messages, isLoading, error, sendMessage };
};

// Component: ChatContainer
export function CourseSearchChat() {
  const [sessionId] = useState(() => generateUUID());
  const { messages, isLoading, sendMessage } = useChatStream(sessionId);
  const messagesRef = useRef<HTMLDivElement>(null);
  useAutoScroll(messagesRef, messages.length);
  
  return (
    <div className={styles.chatContainer}>
      <ChatHeader title="Find Your Dream Course" />
      
      <div ref={messagesRef} className={styles.messagesArea}>
        {messages.length === 0 && <WelcomeMessage />}
        
        {messages.map((msg, idx) => (
          <ChatMessage
            key={idx}
            message={msg}
            isStreaming={idx === messages.length - 1 && isLoading}
          />
        ))}
      </div>
      
      <ChatInput onSubmit={sendMessage} disabled={isLoading} />
    </div>
  );
}
```

#### 4. **Comparison & Filtering Features**
```typescript
// Advanced filtering based on user preferences
const filters = {
  location: ['UK', 'USA', 'Canada'],
  courseType: ['MSc', 'MBA', 'PhD'],
  tuitionBudget: { min: 10000, max: 50000 },
  entryRequirements: {
    minGPA: 3.0,
    ielts: 6.5,
    requiredExperienceYears: 2,
  },
};

// Comparison feature (store selected courses)
const [compareList, setCompareList] = useState<Course[]>([]);

// Side-by-side comparison table
<ComparisonTable courses={compareList} />
  ├── Columns: Course Name, University, Tuition, Duration, Rating
  ├── Highlight differences
  └── Add/remove from list
```

### Performance Considerations

```typescript
// 1. Memoize ChatMessage to prevent re-renders
const ChatMessage = memo(({ message, isStreaming }) => {
  return <div className={styles.message}>{message.content}</div>;
}, (prev, next) => {
  // Only re-render if content changed
  return prev.message.content === next.message.content &&
         prev.isStreaming === next.isStreaming;
});

// 2. Virtualize long message lists (100+ messages)
import { FixedSizeList } from 'react-window';

const VirtualizedChatList = ({ messages }) => (
  <FixedSizeList height={600} itemCount={messages.length} itemSize={80}>
    {({ index, style }) => (
      <div style={style}>
        <ChatMessage message={messages[index]} />
      </div>
    )}
  </FixedSizeList>
);

// 3. Lazy load comparison table
const ComparisonTable = lazy(() => import('./ComparisonTable'));

// 4. Debounce filter changes (reduce API calls)
const handleFilterChange = debounce((filters) => {
  refetchCoursesWithFilters(filters);
}, 500);
```

### Impact Metrics
- **Average session length**: 12+ minutes
- **Conversation turns**: 5-8 turns per session
- **Conversion rate**: 40-50% sessions → saved courses
- **User retention**: 65% return within 2 weeks
- **API response time**: <500ms (streamed)

---

## 4️⃣ Application Processing & Automation System (DLF)

### Problem Statement
**Goal**: Automate 90% of document processing manually done by operations teams using AI-powered extraction, classification, and validation.

**Current Process (Manual)**:
1. Student uploads admission letter, transcript, test scores (DOCX/PDF)
2. Ops team manually extracts data into form fields (~15 mins per student)
3. Manual verification and validation (~5 mins)
4. Expert review for discrepancies (~10 mins if issues)
5. Rejection/Approval (~2 mins)

**Target**: Automated with 90% accuracy, <2 mins per student

### Architecture

#### 1. **Document Upload & Processing**
```typescript
// Location: apps/uniply/src/actions/document/uploadDocument.ts

'use server';
export async function uploadDocumentAction(formData: FormData) {
  const file = formData.get('file') as File;
  const documentType = formData.get('documentType') as string;
  
  // Step 1: Validate file
  if (!['application/pdf', 'application/vnd.openxmlformats-officedocument.wordprocessingml.document'].includes(file.type)) {
    return { status: 'error', message: 'Only PDF and DOCX allowed' };
  }
  
  // Step 2: Upload to S3
  const s3Key = `documents/${Date.now()}-${file.name}`;
  await uploadToS3(s3Key, file);
  
  // Step 3: Trigger backend processing
  const response = await http({ hasAuth: true }).post({
    url: `${UNIPLY_BASE_URL}/documents/process`,
    data: {
      s3Key,
      documentType,
      studentId: getCurrentUserId(),
    },
  });
  
  if (response.status === 'success') {
    // Document record created, LLM processing starts async
    revalidateTag('smartboard-table-data');
  }
  
  return response;
}

// Document types: 'transcript', 'admission_letter', 'test_scores', etc.
```

#### 2. **AI-Powered Field Extraction**
```typescript
// Backend process (Node.js + LangChain):

async function processDocumentWithAI(s3Key, documentType) {
  // Step 1: Extract text from document
  const documentText = await pdfToText(s3Key); // or docx-to-text
  
  // Step 2: Fetch field configuration from MongoDB
  const fieldConfig = await db.formConfigs.findOne({
    documentType,
    isActive: true,
  });
  
  // Step 3: Create extraction prompt
  const extractionPrompt = `
    Extract the following fields from the document:
    ${fieldConfig.fields.map(f => `- ${f.id}: ${f.description}`).join('\n')}
    
    Document:
    ${documentText}
    
    Return JSON: { field_id: extracted_value, confidence: 0-1 }
  `;
  
  // Step 4: Call LLM (GPT-4, Claude)
  const extraction = await llm.invoke({
    model: 'gpt-4-turbo',
    messages: [{ role: 'user', content: extractionPrompt }],
    temperature: 0.1, // Low temperature for accuracy
  });
  
  // Step 5: Parse and validate
  const extractedData = JSON.parse(extraction.content);
  
  // Step 6: Store in database
  await db.documents.updateOne(
    { _id: documentId },
    {
      $set: {
        aiMetaData: {
          extractedData: extractedData.fields,
          confidence: extractedData.averageConfidence,
          processedAt: new Date(),
          llmModel: 'gpt-4-turbo',
        },
        aiTaggingEvaluation: {
          status: extractedData.averageConfidence > 0.8 ? 'approved' : 'needs_review',
          flaggedFields: extractedData.fields
            .filter(f => f.confidence < 0.7)
            .map(f => f.id),
        },
        status: 'pending', // Waiting for expert review
      }
    }
  );
  
  // Step 7: Notify experts via Socket.IO
  socket.emit('document:processed', {
    documentId,
    studentId,
    extractionStatus: 'pending_review',
  });
}

// Extraction result structure:
{
  _id: "doc_123",
  documentType: "transcript",
  status: "pending",
  aiMetaData: {
    extractedData: {
      "university": "MIT",
      "gpa": "3.8",
      "graduationDate": "2023-05-15",
      "degree": "Bachelor of Science in Computer Science"
    },
    confidence: 0.92,
    processedAt: "2024-03-25T10:30:00Z",
    llmModel: "gpt-4-turbo"
  },
  aiTaggingEvaluation: {
    status: "approved",
    flaggedFields: [] // Empty = all fields confident
  }
}
```

#### 3. **Expert Review & Validation**
```typescript
// Location: apps/uniply/src/components/CourseVerificationSmartBoard/

// ReviewDocumentDrawer Component
export function ReviewDocumentDrawer({ document, onClose, onReview }) {
  const [reviewData, setReviewData] = useState(() => ({
    status: 'needs_review', // pending_review → approved/rejected
    corrections: {}, // Manual field corrections
    comments: '',
  }));
  
  const { data: dlfConfig } = useSWR(
    `config/${document.documentType}`,
    () => fetchDLFConfigAction({ documentType: document.documentType })
  );
  
  const handleFieldCorrection = (fieldId, correctedValue) => {
    setReviewData(prev => ({
      ...prev,
      corrections: { ...prev.corrections, [fieldId]: correctedValue },
    }));
  };
  
  const handleSubmitReview = async () => {
    const response = await reviewDocumentAction({
      documentId: document._id,
      status: reviewData.status,
      corrections: reviewData.corrections,
      comments: reviewData.comments,
    });
    
    if (response.status === 'success') {
      onReview(); // Refresh list
      onClose();
    }
  };
  
  return (
    <Drawer open={true} onClose={onClose}>
      <DrawerHeader>
        <h3>Review Document: {document.documentType}</h3>
      </DrawerHeader>
      
      <DrawerBody>
        {/* PDF Preview */}
        <PreviewDocumentDrawer document={document} />
        
        {/* Extracted Fields from AI */}
        <FieldsReviewSection
          fields={dlfConfig?.fields || []}
          extractedData={document.aiMetaData?.extractedData}
          confidence={document.aiMetaData?.confidence}
          onFieldChange={handleFieldCorrection}
        />
        
        {/* Flagged Fields (low confidence) */}
        {document.aiTaggingEvaluation?.flaggedFields?.length > 0 && (
          <FlaggedFieldsAlert fields={document.aiTaggingEvaluation.flaggedFields} />
        )}
        
        {/* Review Status */}
        <ReviewStatusSelector
          value={reviewData.status}
          onChange={(status) => setReviewData(prev => ({ ...prev, status }))}
          options={['approved', 'rejected', 'needs_more_info']}
        />
        
        {/* Comments */}
        <TextField
          placeholder="Add review comments..."
          multiline
          value={reviewData.comments}
          onChange={(e) => setReviewData(prev => ({ ...prev, comments: e.target.value }))}
        />
      </DrawerBody>
      
      <DrawerFooter>
        <Button variant="outlined" onClick={onClose}>Cancel</Button>
        <Button variant="contained" onClick={handleSubmitReview}>
          Submit Review
        </Button>
      </DrawerFooter>
    </Drawer>
  );
}

// FieldsReviewSection Component
function FieldsReviewSection({ fields, extractedData, confidence, onFieldChange }) {
  return (
    <div className={styles.fieldsContainer}>
      {fields.map(field => (
        <div key={field.id} className={styles.fieldRow}>
          <div className={styles.label}>{field.label}</div>
          
          {/* AI Extracted Value */}
          <div className={styles.aiValue}>
            <span>{extractedData?.[field.id] || '—'}</span>
            {extractedData && (
              <ConfidenceBadge 
                score={confidence} 
                color={confidence > 0.85 ? 'success' : confidence > 0.7 ? 'warning' : 'error'}
              />
            )}
          </div>
          
          {/* Manual Correction Input */}
          <TextField
            size="small"
            placeholder="Correction if needed"
            onChange={(e) => onFieldChange(field.id, e.target.value)}
            className={styles.correctionInput}
          />
        </div>
      ))}
    </div>
  );
}
```

#### 4. **Task Workflow Integration**
```typescript
// Types: apps/uniply/src/types/task.ts

export interface Task {
  _id: string;
  taskType: string; // 'document_review', 'information_entry', etc.
  taskCategory: 'document' | 'information';
  status: 'pending' | 'submitted' | 'closed' | 'rejected' | 'archived';
  document?: Document;
  information?: Information;
  assignedTo: string; // Expert/PE user ID
  createdAt: Date;
  dueDate?: Date;
  llmProcessInProgress: boolean;
  
  // Metadata
  applicationId: string;
  studentId: string;
  universityId: string;
}

// Task creation (triggered by document upload)
async function createDocumentReviewTask(document: Document) {
  const task = await db.tasks.insertOne({
    _id: generateId(),
    taskType: 'document_review',
    taskCategory: 'document',
    status: 'pending',
    documentId: document._id,
    llmProcessInProgress: true, // LLM still extracting
    applicationId: document.applicationId,
    assignedTo: null, // Will be assigned by system
    createdAt: new Date(),
    dueDate: new Date(Date.now() + 24 * 60 * 60 * 1000), // 24-hour deadline
  });
  
  // Assign to expert with lowest task count
  const assignedExpert = await getExpertWithLowestWorkload('document_review');
  await db.tasks.updateOne(
    { _id: task._id },
    { $set: { assignedTo: assignedExpert._id } }
  );
  
  // Notify expert via Socket.IO
  socketEmit('task:new', { taskId: task._id, expertId: assignedExpert._id });
}

// Task completion
'use server';
export async function completeTaskAction({
  taskId,
  status,
  reviewData,
}: {
  taskId: string;
  status: 'closed' | 'rejected';
  reviewData: any;
}) {
  // Update task
  await db.tasks.updateOne(
    { _id: taskId },
    {
      $set: {
        status: status,
        completedAt: new Date(),
        completedBy: getCurrentUserId(),
        reviewData,
      }
    }
  );
  
  // Update document based on review
  if (status === 'closed') {
    await db.documents.updateOne(
      { _id: reviewData.documentId },
      { $set: { status: 'approved', reviewedBy: getCurrentUserId() } }
    );
  } else if (status === 'rejected') {
    await db.documents.updateOne(
      { _id: reviewData.documentId },
      {
        $set: {
          status: 'rejected',
          rejectionReason: reviewData.reason,
          requestedReupload: true,
        }
      }
    );
  }
  
  // Check if all tasks complete → Mark application as ready
  const pendingTasks = await db.tasks.countDocuments({
    applicationId: reviewData.applicationId,
    status: 'pending',
  });
  
  if (pendingTasks === 0) {
    socketEmit('application:ready', { applicationId: reviewData.applicationId });
  }
  
  revalidateTag('smartboard-table-data');
}
```

### Impact
| Metric | Before | After |
|--------|--------|-------|
| Processing time per document | 30-40 mins | 2-3 mins |
| Manual review required | 100% | 15-20% |
| Accuracy | 95% (human) | 92% (AI) |
| Cost per application | $15 | $1.50 |
| Team efficiency | Baseline | 10x improvement |

---

## 5️⃣ Tell us about a challenging technical problem you solved

### Problem: Real-time Lead Status Updates with Socket.IO

**Context**: Lead Management System (Odyssey) needed real-time updates when operations/experts updated lead status, without constant page refreshes.

**Challenge**: 
- 50+ concurrent users editing leads
- Status changes needed to reflect instantly across all users viewing same lead
- Preferred SWR for simplicity but SWR doesn't handle pushed events
- Race conditions when multiple experts update same lead

### Solution: Socket.IO + SWR Integration

```typescript
// Location: apps/uniply/src/contexts/SocketProvider.tsx

'use client';
const SocketContext = React.createContext<Socket | undefined>(undefined);

export function SocketProvider({ children, userId, username, email }) {
  const socketRef = useRef<Socket>();
  
  useEffect(() => {
    // Initialize Socket.IO connection
    const socket = io(process.env.NEXT_PUBLIC_SOCKET_URL, {
      auth: { userId, username, email },
      reconnectionDelay: 1000,
      reconnection: true,
      reconnectionAttempts: 5,
    });
    
    socket.on('connect', () => {
      console.log('Socket connected:', socket.id);
      
      // Save session ID for server actions
      const cookies = new Cookies();
      cookies.set('socketSessionId', socket.id, { path: '/' });
    });
    
    socket.on('disconnect', () => {
      console.log('Socket disconnected');
    });
    
    socketRef.current = socket;
    
    return () => {
      socket.disconnect();
    };
  }, [userId, username, email]);
  
  return (
    <SocketContext.Provider value={socketRef.current}>
      {children}
    </SocketContext.Provider>
  );
}

export const useSocket = () => {
  const socket = useContext(SocketContext);
  if (!socket) {
    throw new Error('useSocket must be used within SocketProvider');
  }
  return socket;
};
```

```typescript
// Hook: Integration of Socket.IO with SWR

export function useLeadWithLiveUpdates(leadId: string) {
  const socket = useSocket();
  
  // Fetch initial data with SWR
  const { data: lead, mutate } = useSWR(
    `/api/leads/${leadId}`,
    fetcher,
    { revalidateOnFocus: false }
  );
  
  // Listen for real-time updates
  useEffect(() => {
    if (!socket) return;
    
    // Join lead room
    socket.emit('join:lead', leadId);
    
    // Listen for updates
    const handleLeadUpdate = (updatedLead: Lead) => {
      // Merge new data with existing SWR data
      mutate(prevLead => ({
        ...prevLead,
        ...updatedLead,
        // Prevent optimistic updates from being overwritten
        _version: Math.max(prevLead?._version || 0, updatedLead._version),
      }), false); // false = don't revalidate from server
    };
    
    socket.on('lead:updated', handleLeadUpdate);
    socket.on('lead:status_changed', handleLeadUpdate);
    
    return () => {
      socket.emit('leave:lead', leadId);
      socket.off('lead:updated', handleLeadUpdate);
      socket.off('lead:status_changed', handleLeadUpdate);
    };
  }, [socket, leadId, mutate]);
  
  return { lead, mutate };
}

// Components using the hook
export function LeadsStatusCard({ leadId }) {
  const { lead, mutate } = useLeadWithLiveUpdates(leadId);
  
  const handleStatusChange = async (newStatus: string) => {
    // Optimistic update
    mutate(prev => ({ ...prev, status: newStatus }), false);
    
    // Server action
    const response = await updateLeadStatusAction({
      leadId,
      status: newStatus,
    });
    
    if (response.status !== 'success') {
      // Revert if failed
      mutate(); // Revalidate from server
    }
  };
  
  return (
    <Card>
      <StatusBadge status={lead?.status} />
      <Button onClick={() => handleStatusChange('closed')}>
        Mark as Closed
      </Button>
    </Card>
  );
}
```

### Race Condition Prevention

```typescript
// Backend (Node.js + Express):

// Update lead with version control (optimistic locking)
app.put('/leads/:leadId', async (req, res) => {
  const { leadId } = req.params;
  const { status, _version } = req.body;
  const userId = req.user.id;
  
  try {
    // Check version match (optimistic locking)
    const lead = await Lead.findById(leadId);
    
    if (lead._version !== _version) {
      // Conflict: Someone else updated this lead
      return res.status(409).json({
        error: 'CONFLICT',
        message: 'Lead was updated by another user',
        currentVersion: lead._version,
        lead,
      });
    }
    
    // Atomic update with version bump
    const updatedLead = await Lead.findByIdAndUpdate(
      leadId,
      {
        $set: { status, lastUpdatedBy: userId, lastUpdatedAt: new Date() },
        $inc: { _version: 1 }, // Increment version
      },
      { new: true }
    );
    
    // Broadcast to all connected clients
    io.to(`lead:${leadId}`).emit('lead:updated', updatedLead);
    
    res.json({ status: 'success', data: updatedLead });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### Key Learnings
1. **SWR is great for data fetching**, Socket.IO is great for **pushing updates**
2. **Optimistic updates** improve UX but need **version control** to prevent inconsistency
3. **Room-based subscriptions** reduce broadcasting overhead (only relevant users get updates)
4. **Combine both patterns**: SWR for initial load + polling for background updates, Socket.IO for real-time pushes

---

## 6️⃣ Describe your experience with performance optimization

### Context: Slow Form Rendering with 500+ Fields

**Problem**: CourseVerificationSmartBoard had a form with 50+ sections × 10 fields each, causing:
- Initial render: 2.5s (unacceptable)
- Field change lag: 300-500ms (users complained about "delay")
- Memory usage: 150MB for single form instance

### Solutions Applied

#### 1. **Code Splitting & Lazy Loading**
```typescript
// Before: All form components bundled together
import FormBuilderV2 from './FormBuilderV2';
import TextInput from './inputs/TextInput';
import SelectInput from './inputs/SelectInput';
import DateInput from './inputs/DateInput';
// ... 20+ imports

// After: Lazy load input types on demand
const INPUT_TYPES = {
  text: lazy(() => import('./inputs/TextInput')),
  select: lazy(() => import('./inputs/SelectInput')),
  date: lazy(() => import('./inputs/DateInput')),
  checkbox: lazy(() => import('./inputs/CheckboxInput')),
  radio: lazy(() => import('./inputs/RadioInput')),
  textarea: lazy(() => import('./inputs/TextAreaInput')),
};

// Component renders only needed input types
function InputRenderer({ type, ...props }) {
  const InputComponent = INPUT_TYPES[type];
  return (
    <Suspense fallback={<InputSkeleton />}>
      <InputComponent {...props} />
    </Suspense>
  );
}
```

**Impact**: Bundle size reduced from 280KB → 85KB (lazy loaded components)

#### 2. **Memoization & Granular Re-renders**
```typescript
// Before: Every field change re-renders all fields
export function FormSection({ section, formState, onChange }) {
  return (
    <div>
      {section.groups.map(group => (
        <FormGroup key={group.id} group={group} formState={formState} onChange={onChange} />
      ))}
    </div>
  );
}

// After: Memoize with dependency tracking
export const FormSection = memo(function FormSection({ section, formState, onChange }) {
  return (
    <div>
      {section.groups.map(group => (
        <FormGroup key={group.id} group={group} formState={formState} onChange={onChange} />
      ))}
    </div>
  );
}, (prevProps, nextProps) => {
  // Only re-render if THIS section's fields changed
  const currentSectionValues = {};
  const nextSectionValues = {};
  
  prevProps.section.groups.forEach(group => {
    group.inputs.forEach(input => {
      currentSectionValues[input.id] = prevProps.formState[input.id];
    });
  });
  
  nextProps.section.groups.forEach(group => {
    group.inputs.forEach(input => {
      nextSectionValues[input.id] = nextProps.formState[input.id];
    });
  });
  
  return isShallowEqual(currentSectionValues, nextSectionValues);
});

// Similarly for FormGroup and InputField
export const FormGroup = memo(FormGroupComponent, customComparison);
export const InputField = memo(InputFieldComponent, customComparison);
```

**Impact**: Field change latency: 300ms → 40ms

#### 3. **Virtual Scrolling for Large Lists**
```typescript
// Before: Render 500 fields (even if only 10 visible)
<div className={styles.formsContainer}>
  {fields.map(field => <InputField key={field.id} field={field} />)}
</div>

// After: Virtual scroll only visible fields
import { FixedSizeList } from 'react-window';

<FixedSizeList
  height={600} // Container height
  itemCount={fields.length}
  itemSize={80} // Height per field
  width="100%"
>
  {({ index, style }) => (
    <div style={style}>
      <InputField field={fields[index]} />
    </div>
  )}
</FixedSizeList>
```

**Impact**: Memory usage: 150MB → 12MB

#### 4. **Conditional Rendering (Hide Unnecessary Fields)**
```typescript
// Before: Render all fields, hide with CSS
{fields.map(field => (
  <InputField 
    key={field.id} 
    field={field} 
    hidden={!isFieldVisible(field)} // Still rendered, just hidden
  />
))}

// After: Actually remove from DOM if not visible
{fields.map(field => {
  if (!isFieldVisible(field)) return null;
  return <InputField key={field.id} field={field} />;
})}

// Visibility logic: Conditional fields
function isFieldVisible(field, formState) {
  if (!field.conditional) return true;
  
  const { dependsOn, equals } = field.conditional;
  return formState[dependsOn] === equals || formState[dependsOn]?.includes?.(equals);
}

// Example: Show "University" field only if "Education Type" = "Higher Education"
const fields = [
  {
    id: 'education_type',
    type: 'select',
    options: ['Higher Education', 'Secondary', 'Professional'],
  },
  {
    id: 'university_name',
    type: 'text',
    conditional: { dependsOn: 'education_type', equals: 'Higher Education' },
  },
];
```

**Impact**: Reduced fields from 500 to ~150 on average (70% reduction)

#### 5. **Batch State Updates (Prevent Cascading Re-renders)**
```typescript
// Before: Multiple dispatch calls = multiple re-renders
const handleFieldsChange = (updates: Record<string, any>) => {
  Object.entries(updates).forEach(([fieldId, value]) => {
    dispatch({ type: 'SET_FIELD_VALUE', payload: { fieldId, value } });
    // Re-render after each dispatch
  });
};

// After: Single action for batch updates
const handleFieldsChange = (updates: Record<string, any>) => {
  dispatch({ type: 'SET_MULTIPLE_FIELDS', payload: updates });
  // Single re-render
};

// Reducer
function formReducer(state, action) {
  switch (action.type) {
    case 'SET_MULTIPLE_FIELDS':
      return {
        ...state,
        formData: { ...state.formData, ...action.payload },
      };
    default:
      return state;
  }
}
```

**Impact**: Form auto-fill from document extraction: 2s → 200ms

#### 6. **SWR Immutable Mode for Static Data**
```typescript
// Before: Unnecessary refetches for field config
const { data: formConfig } = useSWR('/form-config/verify-course', fetcher);

// After: Immutable = never refetch
const { data: formConfig } = useSWRImmutable('/form-config/verify-course', fetcher);

// Immutable options:
// - No revalidateOnFocus
// - No revalidateOnReconnect
// - No automatic stale revalidation
```

**Impact**: Reduced API calls by 80%

### Performance Before/After

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Initial Load** | 2.5s | 350ms | 7.1x faster |
| **Field Change Latency** | 300-500ms | 40-60ms | 6x faster |
| **Memory Usage** | 150MB | 12MB | 92% reduction |
| **Fields Rendered** | 500 (all) | 150 (conditional) | 70% fewer DOM nodes |
| **Re-renders per Change** | 50+ | 1-2 | 25x fewer |
| **Lighthouse Score** | 42 | 92 | +50 points |

---

## 7️⃣ How do you handle state management in React?

### Approach: Context API + Custom Hooks

**Why Context API?**
- Simpler than Redux for medium-sized apps
- Built-in (no external dependencies)
- Great for form state, user auth, modals
- Supports code splitting well

```typescript
// Location: libs/ccl/src/lib/FormBuilderV2/contexts/InputFormContext.tsx

type FormState = {
  formData: Record<string, any>;
  formErrors: Record<string, string>;
  isDirty: boolean;
  isSubmitting: boolean;
};

type FormAction = 
  | { type: 'SET_FIELD_VALUE'; payload: { fieldId: string; value: any } }
  | { type: 'SET_FIELD_ERROR'; payload: { fieldId: string; error: string } }
  | { type: 'SET_MULTIPLE_FIELDS'; payload: Record<string, any> }
  | { type: 'SET_ERROR_STATE'; payload: Record<string, string> }
  | { type: 'RESET_FORM' }
  | { type: 'SET_SUBMITTING'; payload: boolean };

const initialState: FormState = {
  formData: {},
  formErrors: {},
  isDirty: false,
  isSubmitting: false,
};

function formReducer(state: FormState, action: FormAction): FormState {
  switch (action.type) {
    case 'SET_FIELD_VALUE':
      return {
        ...state,
        formData: { ...state.formData, [action.payload.fieldId]: action.payload.value },
        isDirty: true,
      };
    
    case 'SET_FIELD_ERROR':
      return {
        ...state,
        formErrors: { ...state.formErrors, [action.payload.fieldId]: action.payload.error },
      };
    
    case 'SET_MULTIPLE_FIELDS':
      return {
        ...state,
        formData: { ...state.formData, ...action.payload },
        isDirty: true,
      };
    
    case 'SET_ERROR_STATE':
      return { ...state, formErrors: action.payload };
    
    case 'RESET_FORM':
      return initialState;
    
    case 'SET_SUBMITTING':
      return { ...state, isSubmitting: action.payload };
    
    default:
      return state;
  }
}

const InputFormContext = React.createContext<{
  state: FormState;
  dispatch: React.Dispatch<FormAction>;
} | undefined>(undefined);

export function InputFormProvider({ children, onSubmit }) {
  const [state, dispatch] = useReducer(formReducer, initialState);
  
  return (
    <InputFormContext.Provider value={{ state, dispatch }}>
      {children}
    </InputFormContext.Provider>
  );
}

export function useFormContext() {
  const context = useContext(InputFormContext);
  if (!context) {
    throw new Error('useFormContext must be used within InputFormProvider');
  }
  return context;
}

// Convenient hooks for specific state slices
export function useFormData() {
  const { state } = useFormContext();
  return state.formData;
}

export function useFormErrors() {
  const { state } = useFormContext();
  return state.formErrors;
}

export function useFormSubmit() {
  const { state, dispatch } = useFormContext();
  
  return useCallback((onSubmit: (data: any) => Promise<void>) => {
    return async () => {
      dispatch({ type: 'SET_SUBMITTING', payload: true });
      try {
        await onSubmit(state.formData);
      } finally {
        dispatch({ type: 'SET_SUBMITTING', payload: false });
      }
    };
  }, [state, dispatch]);
}
```

### Application Level (Auth Context)

```typescript
// Location: apps/uniply/src/contexts/AuthProvider.tsx

'use client';

interface AuthContextType {
  user: CurrentUser | null;
  isLoading: boolean;
  logout: () => Promise<void>;
}

const AuthContext = createContext<AuthContextType | undefined>(undefined);

export function AuthProvider({ children }) {
  const [user, setUser] = useState<CurrentUser | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  
  useEffect(() => {
    // Load user from auth cookie on mount
    const initAuth = async () => {
      try {
        const authToken = cookies().get('accessToken')?.value;
        if (authToken) {
          const user = await fetchCurrentUser();
          setUser(user);
        }
      } catch (error) {
        console.error('Auth init failed:', error);
      } finally {
        setIsLoading(false);
      }
    };
    
    initAuth();
  }, []);
  
  const logout = useCallback(async () => {
    await logoutAction();
    setUser(null);
    redirect('/auth/login');
  }, []);
  
  return (
    <AuthContext.Provider value={{ user, isLoading, logout }}>
      {children}
    </AuthContext.Provider>
  );
}

export function useAuth() {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
}
```

### Multiple Context Providers (Composition)

```typescript
// Location: apps/uniply/src/app/layout.tsx

export default function RootLayout({ children }) {
  const sessionId = cookies().get('sessionID')?.value;
  
  return (
    <html>
      <body>
        <AuthProvider>
          <SocketProvider>
            <DrawerProvider>
              <SnackBarProvider>
                <ToastProvider>
                  <QueryClientProvider client={queryClient}>
                    {/* Your app */}
                    {children}
                  </QueryClientProvider>
                </ToastProvider>
              </SnackBarProvider>
            </DrawerProvider>
          </SocketProvider>
        </AuthProvider>
      </body>
    </html>
  );
}

// Provider stack pattern: Simple, composable, isolated concerns
```

---

## 8️⃣ Describe your error handling strategy

### Server-Side (Next.js Actions)

```typescript
// Location: libs/uiutils/src/lib/actions/handlePromiseActionStatus.ts

export type ServerActionStatus<SuccessData> =
  | { status: 'success'; data: SuccessData }
  | { status: 'error'; message: string }
  | { status: 'redirect'; uri: string };

export async function handlePromiseActionStatus<Data>(
  promise: Promise<any>
): Promise<ServerActionStatus<Data>> {
  try {
    const response = await promise;
    
    if (response?.data) {
      return { status: 'success', data: response.data };
    }
    
    return { status: 'error', message: 'Unknown error occurred' };
  } catch (error) {
    if (error instanceof AxiosError) {
      const message = error.response?.data?.message || error.message;
      return { status: 'error', message };
    }
    
    if (error instanceof ZodError) {
      return { status: 'error', message: formatZodErrors(error) };
    }
    
    if (error instanceof Error) {
      return { status: 'error', message: error.message };
    }
    
    return { status: 'error', message: 'An unexpected error occurred' };
  }
}

// Usage
'use server';
export async function actionVerifyCourse(data: CourseData) {
  const response = await http({ hasAuth: true }).post({
    url: `${UNIPLY_BASE_URL}/courses/verify`,
    data,
  });
  
  return handlePromiseActionStatus(response);
  // Returns: { status: 'success' | 'error', data?: {...}, message?: '...' }
}
```

### Client-Side (Async Actions)

```typescript
// Hook: useActionStatus

export function useActionStatus<T extends ServerActionStatus<any>>(
  action: (...args: any[]) => Promise<T>
) {
  const [state, setState] = useState<{
    data: any;
    error: string | null;
    isLoading: boolean;
  }>({
    data: null,
    error: null,
    isLoading: false,
  });
  
  const execute = useCallback(async (...args: any[]) => {
    setState(prev => ({ ...prev, isLoading: true, error: null }));
    
    try {
      const response = await action(...args);
      
      if (response.status === 'success') {
        setState({ data: response.data, error: null, isLoading: false });
      } else if (response.status === 'error') {
        setState({ data: null, error: response.message, isLoading: false });
      } else if (response.status === 'redirect') {
        // Redirect-type errors often indicate auth issues
        window.location.href = response.uri;
      }
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Unknown error';
      setState({ data: null, error: message, isLoading: false });
    }
  }, [action]);
  
  return { ...state, execute };
}

// Usage
function VerifyCourseForm() {
  const { error, isLoading, execute } = useActionStatus(actionVerifyCourse);
  
  const handleSubmit = async (courseData) => {
    await execute(courseData);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      {error && <ErrorAlert message={error} />}
      <button disabled={isLoading}>{isLoading ? 'Submitting...' : 'Submit'}</button>
    </form>
  );
}
```

### Validation Errors (Zod)

```typescript
// Helper: Format Zod errors
function formatZodErrors(error: ZodError): string {
  const issues = error.issues;
  if (issues.length === 1) {
    return `${issues[0].path.join('.')}: ${issues[0].message}`;
  }
  
  return issues
    .map(issue => `${issue.path.join('.')}: ${issue.message}`)
    .join('; ');
}

// Field-level validation
function useFormValidation(schema: ZodSchema) {
  const validate = useCallback(
    async (data: any) => {
      const result = await schema.safeParseAsync(data);
      
      if (!result.success) {
        const errors: Record<string, string> = {};
        result.error.issues.forEach(issue => {
          const path = issue.path.join('.');
          errors[path] = issue.message;
        });
        return errors;
      }
      
      return {};
    },
    [schema]
  );
  
  return validate;
}
```

### Global Error Boundary

```typescript
// Location: apps/uniply/src/app/error.tsx

'use client';

export default function Error({ error, reset }) {
  useEffect(() => {
    // Log to monitoring service (Sentry, LogRocket, etc.)
    console.error('Global error:', error);
  }, [error]);
  
  return (
    <div className={styles.errorContainer}>
      <h1>Something went wrong</h1>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}

// Use boundaries at different levels
// - App level (above)
// - Feature level: <ErrorBoundary> around feature modules
// - Component level: <ErrorBoundary> around risky components
```

---

## 9️⃣ What's your testing approach?

### Testing Pyramid
```
           🔺 E2E Tests (Playwright)
        🔹 Integration Tests  
      ✓ Unit Tests (Jest + RTL)
```

### Unit Testing Example

```typescript
// Test: FormBuilderV2 field rendering
// File: libs/ccl/src/lib/FormBuilderV2/__tests__/FormBuilderV2.spec.tsx

import { render, screen, fireEvent, waitFor } from '@testing-library/react';
import { FormBuilderV2 } from '../FormBuilderV2';
import { InputFormProvider } from '../contexts/InputFormContext';

describe('FormBuilderV2', () => {
  const mockConfig = {
    sections: [{
      id: 'section-1',
      groups: [{
        id: 'group-1',
        inputs: [
          { id: 'firstName', type: 'text', label: 'First Name', required: true },
          { id: 'email', type: 'email', label: 'Email', required: true },
        ],
      }],
    }],
  };
  
  it('should render form fields from config', () => {
    render(
      <InputFormProvider>
        <FormBuilderV2 config={mockConfig} />
      </InputFormProvider>
    );
    
    expect(screen.getByLabelText('First Name')).toBeInTheDocument();
    expect(screen.getByLabelText('Email')).toBeInTheDocument();
  });
  
  it('should update field value on input change', async () => {
    render(
      <InputFormProvider>
        <FormBuilderV2 config={mockConfig} />
      </InputFormProvider>
    );
    
    const firstNameInput = screen.getByLabelText('First Name');
    fireEvent.change(firstNameInput, { target: { value: 'John' } });
    
    expect(firstNameInput).toHaveValue('John');
  });
  
  it('should show validation error for required field', async () => {
    render(
      <InputFormProvider>
        <FormBuilderV2 config={mockConfig} />
      </InputFormProvider>
    );
    
    const submitButton = screen.getByRole('button', { name: /submit/i });
    fireEvent.click(submitButton);
    
    await waitFor(() => {
      expect(screen.getByText(/first name is required/i)).toBeInTheDocument();
    });
  });
  
  it('should not render conditional fields if condition not met', () => {
    const configWithConditional = {
      sections: [{
        id: 'section-1',
        groups: [{
          id: 'group-1',
          inputs: [
            { id: 'type', type: 'select', options: ['Student', 'Expert'] },
            {
              id: 'university',
              type: 'text',
              conditional: { dependsOn: 'type', equals: 'Student' },
            },
          ],
        }],
      }],
    };
    
    render(
      <InputFormProvider>
        <FormBuilderV2 config={configWithConditional} />
      </InputFormProvider>
    );
    
    // University field should not be visible initially
    expect(screen.queryByLabelText('University')).not.toBeInTheDocument();
    
    // Select "Student" and university should appear
    const typeSelect = screen.getByLabelText('Type');
    fireEvent.change(typeSelect, { target: { value: 'Student' } });
    
    expect(screen.getByLabelText('University')).toBeInTheDocument();
  });
});
```

### Integration Testing Example

```typescript
// Test: Server Action + Database interaction
// File: apps/uniply/src/actions/__tests__/courseGPT.integration.spec.ts

import { registerCourseGPTAction, verifyCourseGPTOTPAction } from '../courseGPT/auth.action';
import * as db from '../../lib/db'; // Mock database

jest.mock('../../lib/db');

describe('CourseGPT Auth Integration', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });
  
  it('should register user and send OTP', async () => {
    const mockSendOTP = jest.fn().mockResolvedValue({ sent: true });
    jest.spyOn(db, 'sendOTP').mockImplementation(mockSendOTP);
    
    const response = await registerCourseGPTAction({ phone: '+919876543210' });
    
    expect(response.status).toBe('success');
    expect(mockSendOTP).toHaveBeenCalledWith('+919876543210');
  });
  
  it('should verify OTP and return token', async () => {
    const mockToken = 'mock_token_12345';
    jest.spyOn(db, 'verifyOTP').mockResolvedValue(mockToken);
    
    const response = await verifyCourseGPTOTPAction({
      phone: '+919876543210',
      otp: '123456',
    });
    
    expect(response.status).toBe('success');
    expect(response.data.token).toBe(mockToken);
  });
  
  it('should return error for invalid OTP', async () => {
    jest.spyOn(db, 'verifyOTP').mockRejectedValue(new Error('Invalid OTP'));
    
    const response = await verifyCourseGPTOTPAction({
      phone: '+919876543210',
      otp: '000000',
    });
    
    expect(response.status).toBe('error');
    expect(response.message).toContain('Invalid OTP');
  });
});
```

### E2E Testing Example (Playwright)

```typescript
// File: apps/uniply-e2e/src/example.spec.ts

import { test, expect } from '@playwright/test';

test.describe('Course Search E2E', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/course-search');
  });
  
  test('should search for courses', async ({ page }) => {
    // Type in search
    const searchInput = page.locator('input[placeholder="Search courses..."]');
    await searchInput.fill('Computer Science in UK');
    
    // Wait for results
    await page.waitForSelector('[data-testid="course-result"]', { timeout: 5000 });
    
    // Verify results displayed
    const results = page.locator('[data-testid="course-result"]');
    const count = await results.count();
    expect(count).toBeGreaterThan(0);
  });
  
  test('should add course to comparison', async ({ page }) => {
    // Search and wait for results
    await page.locator('input[placeholder="Search..."]').fill('MIT');
    await page.waitForSelector('[data-testid="course-result"]');
    
    // Click "Compare" button
    const compareButton = page.locator('[data-testid="compare-btn"]').first();
    await compareButton.click();
    
    // Verify course added to comparison
    const comparisonList = page.locator('[data-testid="comparison-item"]');
    expect(await comparisonList.count()).toBe(1);
  });
  
  test('should apply filters', async ({ page }) {
    // Open filters
    const filtersButton = page.locator('button:has-text("Filters")');
    await filtersButton.click();
    
    // Select location filter
    const ukCheckbox = page.locator('input[value="UK"]');
    await ukCheckbox.check();
    
    // Apply filters
    const applyButton = page.locator('button:has-text("Apply")');
    await applyButton.click();
    
    // Verify filtered results
    await page.waitForSelector('[data-testid="course-result"]');
    const results = page.locator('[data-testid="course-result"]');
    expect(await results.count()).toBeGreaterThan(0);
  });
});
```

### Testing Checklist
- ✅ Unit tests: Components, hooks, utilities (>80% coverage)
- ✅ Integration tests: Server actions, API calls, database
- ✅ E2E tests: Critical user journeys (happy path, error cases)
- ✅ Performance tests: Form rendering, list virtualization
- ✅ Accessibility tests: ARIA labels, keyboard navigation
- ✅ Visual regression: Storybook snapshots

---

## 🔟 How did you optimize API calls and caching?

### Problem
Initial implementation had excessive API calls:
- Form config fetched multiple times across app
- SWR default behavior refetches on window focus
- No request deduplication
- Leading to 50+ redundant requests per session

### Solutions

#### 1. **SWR Immutable Mode**
```typescript
// Before: Refetches on window focus for field configs (static data)
const { data: formConfig } = useSWR('/form-config/verify-course', fetcher);

// After: Immutable data never refetches
const { data: formConfig } = useSWRImmutable(
  '/form-config/verify-course',
  fetcher
);

// Test impact: Reduced 50 requests → 5 requests per session
```

#### 2. **Cache Tags & On-Demand Revalidation**
```typescript
// Server action with revalidateTag
'use server';
export async function createApplicationAction(data) {
  const response = await http().post('/applications', data);
  
  // Revalidate only affected data, not everything
  revalidateTag('smartboard-table-data');
  
  return handlePromiseActionStatus(response);
}

// Hook to revalidate when needed
export function useRefreshApplications() {
  return useCallback(async () => {
    // Manually trigger revalidation
    await revalidateTag('smartboard-table-data');
  }, []);
}
```

#### 3. **SWR Deduplication & Stale While Revalidate**
```typescript
// Multiple components requesting same data = single request
const useFetchLead = (leadId: string) => {
  return useSWR(
    `/api/leads/${leadId}`,
    fetcher,
    {
      dedupingInterval: 60000, // Share request for 60s
      focusThrottleInterval: 300000, // Don't refetch on focus within 5 mins
      revalidateOnFocus: false, // Don't refetch on window focus
      revalidateIfStale: false, // Keep stale data if recent poll succeeded
    }
  );
};

// Usage in 3 components
Component1() {
  const { data } = useFetchLead('lead-123'); // Request #1
}

Component2() {
  const { data } = useFetchLead('lead-123'); // Deduped (uses request #1)
}

Component3() {
  const { data } = useFetchLead('lead-123'); // Deduped (uses request #1)
}

// Result: 3 requests → 1 request
```

#### 4. **Axios Response Cache Headers**
```typescript
// Disable Next.js automatic fetch caching (next.config.js)
module.exports = {
  experimental: {
    disableStaticInsideCache: true,
  },
};

// Server action with cache control
'use server';
export async function fetchDLFConfigAction(documentType) {
  const response = await http({ hasAuth: true }).get({
    url: '/dlf-config',
    params: { documentType },
    // Cache in Next.js server for 1 hour
    next: { tags: ['document-field-config'], revalidate: 3600 },
  });
  
  return response;
}
```

#### 5. **Axios Interceptor for Token Refresh (Avoid 401 cascades)**
```typescript
// Location: libs/uiutils/src/lib/http/axiosInstance.ts

let isRefreshing = false;
let failedQueue: Array<(token: string) => void> = [];

const processQueue = (token: string) => {
  failedQueue.forEach(callback => callback(token));
  failedQueue = [];
};

axiosInstance.interceptors.response.use(
  response => {
    // Success: Check for new token in headers
    if (response.headers['newAuthToken']) {
      setToken(response.headers['newAuthToken']);
    }
    return response;
  },
  error => {
    const originalRequest = error.config;
    
    if (error.response?.status === 401 && !originalRequest._retry) {
      if (isRefreshing) {
        // Already refreshing, queue retry
        return new Promise(resolve => {
          failedQueue.push(token => {
            originalRequest.headers['token'] = token;
            resolve(axiosInstance(originalRequest));
          });
        });
      }
      
      originalRequest._retry = true;
      isRefreshing = true;
      
      // Refresh token
      return refreshToken()
        .then(newToken => {
          setToken(newToken);
          processQueue(newToken);
          originalRequest.headers['token'] = newToken;
          return axiosInstance(originalRequest);
        })
        .catch(error => {
          // Refresh failed, redirect to login
          redirect('/auth/login');
          return Promise.reject(error);
        })
        .finally(() => {
          isRefreshing = false;
        });
    }
    
    return Promise.reject(error);
  }
);

// Result: Prevent 50+ API calls when token expires, batch retry into 1 call
```

### Impact

| Metric | Before | After | Improvement |
|--------|--------|-------|-------------|
| **Requests/session** | 150+ | 25-30 | 80% reduction |
| **Cache hit ratio** | 0% | 75% | 75% improvement |
| **API latency** | 300-400ms | 50-100ms (cached) | 50-80% faster |
| **Bandwidth usage** | 500KB/user/month | 50KB/user/month | 90% reduction |
| **Time to interactive** | 4.5s | 1.2s | 3.75x faster |

---

## 1️⃣1️⃣ Tell us about Cross-Browser & Mobile Testing

### Responsive Design  
```typescript
// SCSS breakpoints (libs/ccl/src/styles/_interface.scss)

$mobile: 768px;
$tablet: 1024px;
$desktop: 1440px;

@mixin responsive-mobile {
  @media (max-width: $mobile) {
    @content;
  }
}

@mixin responsive-tablet {
  @media (min-width: $mobile + 1px) and (max-width: $tablet) {
    @content;
  }
}

// Usage in components
.formContainer {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 20px;
  
  @include responsive-mobile {
    grid-template-columns: 1fr;
    gap: 10px;
  }
  
  @include responsive-tablet {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

### Mobile Touch Interactions
```typescript
// Touch-friendly form inputs
const FormInput = memo(function FormInput({ field, value, onChange }) {
  return (
    <input
      type={field.type}
      value={value}
      onChange={onChange}
      // Mobile: larger touch targets (48x48px minimum)
      style={{ minHeight: '48px', minWidth: '48px' }}
      // Prevent zoom on iOS
      onFocus={(e) => e.target.style.fontSize = '16px'}
    />
  );
});
```

### Browser Testing (Playwright)
```typescript
// Test on multiple browsers
import { test, expect } from '@playwright/test';

test.describe('Cross-browser', () => {
  test('should render form correctly on all browsers', async ({ page, browserName }) => {
    await page.goto('/course-search');
    
    // Test on Chrome, Firefox, Safari, Edge
    const formElement = page.locator('form');
    await expect(formElement).toBeVisible();
    
    // Browser-specific assertions
    if (browserName === 'webkit') { // Safari
      // Safari-specific tests
    }
  });
});

// playwright.config.ts
export default defineConfig({
  webServer: {
    command: 'npm run dev',
    port: 3000,
    reuseExistingServer: !process.env.CI,
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'safari',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
    {
      name: 'Pixel 5',
      use: { ...devices['Pixel 5'] },
    },
  ],
});
```

---

## 1️⃣2️⃣ Your experience with Next.js features

### Server Components & Actions

**Why Server Components?**
- Run only on server (no JS sent to client)
- Direct database access
- Sensitive data stays private
- Smaller bundle size

```typescript
// Location: apps/uniply/src/app/dashboard/page.tsx

import { getDashboardData } from '@/actions/dashboard';

// This runs on server
export default async function DashboardPage() {
  const data = await getDashboardData(); // No fetch call, direct DB access
  
  return (
    <div>
      {/* Server data directly available */}
      <h1>{data.universityName}</h1>
      
      {/* Islands: Client component for interactivity */}
      <ClientSearchBox />
    </div>
  );
}

// Client component for interactivity
'use client';

function ClientSearchBox() {
  const [query, setQuery] = useState('');
  
  return (
    <input
      value={query}
      onChange={(e) => setQuery(e.target.value)}
    />
  );
}
```

### Server Actions (Form Submission)

```typescript
// Location: apps/uniply/src/actions/applications/verify.ts

'use server';

import { db } from '@/lib/db';
import { handlePromiseActionStatus } from '@/lib/actions/handlePromiseActionStatus';

export async function actionVerifyCourse(data: VerifyCourseData) {
  // Benefits:
  // 1. No API route needed
  // 2. Direct DB access
  // 3. Automatic error handling
  // 4. Type-safe with TypeScript
  
  try {
    const result = await db.courses.findOneAndUpdate(
      { _id: data.courseId },
      { $set: { verifiedAt: new Date(), verifiedBy: getCurrentUserId() } },
      { new: true }
    );
    
    // Revalidate cache
    revalidateTag('smartboard-table-data');
    
    return { status: 'success', data: result };
  } catch (error) {
    return { status: 'error', message: error.message };
  }
}

// Usage in component
'use client';

export function VerifyCourseForm() {
  const { execute, isLoading, error } = useActionStatus(actionVerifyCourse);
  
  return (
    <form onSubmit={async (e) => {
      e.preventDefault();
      await execute(formData);
    }}>
      <input name="courseId" required />
      {error && <p>{error}</p>}
      <button disabled={isLoading}>{isLoading ? 'Verifying...' : 'Verify'}</button>
    </form>
  );
}
```

### Middleware (Auth Protection)

```typescript
// Location: apps/uniply/src/middleware.ts

import { NextRequest, NextResponse } from 'next/server';

const PUBLIC_ROUTES = ['/auth/login', '/auth/register', '/course-search'];
const PROTECTED_ROUTES = ['/dashboard'];

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl;
  const token = request.cookies.get('accessToken')?.value;
  
  // Protected route without token
  if (PROTECTED_ROUTES.some(route => pathname.startsWith(route)) && !token) {
    return NextResponse.redirect(new URL('/auth/login', request.url));
  }
  
  // Logged-in user accessing auth page
  if (PUBLIC_ROUTES.some(route => pathname.startsWith(route)) && token) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
};
```

### Dynamic Routes & Streaming

```typescript
// apps/uniply/src/app/api/course-search/route.ts

export async function POST(request: NextRequest) {
  const { message, sessionId } = await request.json();
  
  // Stream response (SSE)
  const stream = new ReadableStream({
    async start(controller) {
      try {
        // Call backend streaming endpoint
        const response = await fetch(`${BACKEND_URL}/ai-course-search/chat`, {
          method: 'POST',
          body: JSON.stringify({ query: message, sessionId }),
        });
        
        const reader = response.body?.getReader();
        if (!reader) throw new Error('No reader');
        
        while (true) {
          const { done, value } = await reader.read();
          if (done) break;
          
          controller.enqueue(value);
        }
        
        controller.close();
      } catch (error) {
        controller.error(error);
      }
    },
  });
  
  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}
```

---

## 1️⃣3️⃣ Describe your Monorepo experience (Nx)

### Workspace Structure
```
uniply-ui/
├── apps/
│   ├── uniply/          (Main Next.js app)
│   ├── uniply-e2e/      (E2E tests)
├── libs/
│   ├── ccl/             (Component library - 50+ components)
│   ├── logger/          (Logging utilities)
│   ├── uiutils/         (HTTP, hooks, form utilities)
├── nx.json
├── tsconfig.base.json
└── package.json
```

### Benefits Realized

#### 1. **Code Reuse**: Shared UI components
```typescript
// Define once in libs/ccl/src/lib/LeadsStatusCard
export { LeadsStatusCard } from './LeadsStatusCard';

// Use in multiple places
import { LeadsStatusCard } from '@uniply/ccl';

// Result: Single source of truth, consistent UI across apps
```

#### 2. **Dependency Management**: TypeScript path mapping
```typescript
// tsconfig.base.json
{
  "compilerOptions": {
    "paths": {
      "@uniply/ccl": ["libs/ccl/src/index.ts"],
      "@uniply/logger": ["libs/logger/src/index.ts"],
      "@uniply/uiutils": ["libs/uiutils/src/index.ts"],
    }
  }
}

// Clean imports
import { FormBuilder } from '@uniply/ccl';
import { createLogger } from '@uniply/logger';
import { http } from '@uniply/uiutils';
```

#### 3. **Parallel Testing & Building**
```bash
# Nx automatically determines dependencies
nx run-many --target=lint --all        # Lint everything in parallel
nx run-many --target=test --all        # Test everything in parallel
nx run-many --target=build --all       # Build libs before apps

# Result: 10x faster CI/CD compared to sequential builds
```

#### 4. **Change Detection**: Only rebuild affected apps
```bash
# When you change libs/ccl:
nx affected --target=build             # Only rebuilds uniply app (which depends on ccl)

# When you change apps/uniply:
nx affected --target=build              # Only rebuilds uniply app (no libs affected)

# Result: Faster CI/CD pipelines
```

---

## 1️⃣4️⃣ What's your approach to Accessibility (a11y)?

### Semantic HTML & ARIA

```typescript
// Good: Semantic form
<form onSubmit={handleSubmit}>
  <fieldset>
    <legend>Personal Information</legend>
    
    <label htmlFor="firstName">First Name</label>
    <input id="firstName" type="text" required />
    
    <label htmlFor="email">Email</label>
    <input id="email" type="email" required aria-describedby="email-hint" />
    <small id="email-hint">We'll never share your email</small>
    
    <button type="submit">Submit</button>
  </fieldset>
</form>

// Good: ARIA roles for dynamic content
<div
  role="alert"
  aria-live="polite"
  aria-atomic="true"
>
  {errorMessage}
</div>

// Good: Accessible modal
<dialog
  open={isOpen}
  aria-labelledby="dialog-title"
  aria-describedby="dialog-description"
>
  <h2 id="dialog-title">Confirm Action</h2>
  <p id="dialog-description">Are you sure?</p>
  <button onClick={handleConfirm}>Yes</button>
  <button onClick={handleCancel}>No</button>
</dialog>
```

### Keyboard Navigation

```typescript
// Support Tab key navigation
const FormGroup = ({ fields, onSubmit }) => {
  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Enter' && e.ctrlKey) {
      onSubmit(); // Ctrl+Enter to submit
    }
  };
  
  return (
    <form onKeyDown={handleKeyDown}>
      {fields.map(field => (
        <input key={field.id} tabIndex={0} />
      ))}
    </form>
  );
};

// Skip to main content link
<a href="#main-content" className={styles.skipLink}>
  Skip to main content
</a>

<main id="main-content">
  ...
</main>
```

### Color Contrast & Focus Indicators

```typescript
// SCSS: Ensure proper contrast ratio (WCAG AA: 4.5:1)
.button {
  color: #212121; // Dark text
  background: #FFFFFF; // Light background
  // Contrast ratio: 18:1 ✓
  
  // Focus indicator for keyboard users
  &:focus-visible {
    outline: 3px solid #FF6B00;
    outline-offset: 2px;
  }
  
  // Remove default outline only if custom one provided
  &:focus:not(:focus-visible) {
    outline: none;
  }
}

// Test: axe-core library
import { axe } from 'jest-axe';

test('Form should have no accessibility violations', async () => {
  const { container } = render(<FormBuilderV2 config={config} />);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

---

## 1️⃣5️⃣ Describe a time when you disagreed with a design requirement

### Scenario: Form Submission Feedback

**Situation**: Product wanted to show success/error messages in a modal popup that needed manual dismissal.

**My Concern**: UX research shows users prefer auto-dismiss toasts for positive feedback (Clarity principle from Nielsen)

**Discussion**:
1. **Researched best practices**: Showed Nielsen Norman, Material Design docs
2. **Proposed alternative**: Toast notification with 4-second auto-dismiss
3. **Offered compromise**: 
   - Success → Auto-dismiss toast
   - Error → Persistent modal (needs user attention)
4. **Implemented** as suggested, tracked metrics

**Result**:
- Form completion rate increased by 12%
- User frustration (based on support tickets) decreased
- Still honored the product intent (notify users)

**Lesson**: Disagreements resolved with data > opinions

---

## 1️⃣6️⃣ Tell us about your DevOps/Deployment experience

### CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/deploy.yml

name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'yarn'
      
      - run: yarn install --frozen-lockfile
      - run: yarn nx run-many --target=lint --all
      - run: yarn nx run-many --target=test --all
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: yarn install --frozen-lockfile
      - run: yarn nx build uniply
      
      - name: Upload artifact
        uses: actions/upload-artifact@v3
        with:
          name: uniply-build
          path: dist/apps/uniply
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download artifact
        uses: actions/download-artifact@v3
        with:
          name: uniply-build
      
      - name: Deploy to AWS
        env:
          AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
          AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        run: |
          aws s3 sync . s3://uniply-prod --region us-east-1
          aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_ID }} --paths "/*"
```

### Docker (Development & Production)

```dockerfile
# Dockerfile.dev (Development)
FROM node:18-alpine

WORKDIR /app

COPY package.json yarn.lock ./
RUN yarn install

COPY . .

EXPOSE 3000
CMD ["yarn", "dev"]
```

```dockerfile
# Dockerfile.prod (Production - Multi-stage build)
FROM node:18-alpine AS builder

WORKDIR /app

COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile

COPY . .

RUN yarn nx build uniply --prod

FROM node:18-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
COPY --from=builder /app/package.json ./package.json

RUN yarn install --prod --frozen-lockfile

EXPOSE 3000

CMD ["node_modules/.bin/next", "start"]
```

---

## Summary: Key Technical Strengths

| Area | Expertise |
|------|-----------|
| **Frontend Architecture** | React, Next.js, TypeScript |
| **State Management** | Context API, custom hooks, SWR |
| **Performance** | Memoization, code splitting, virtual scrolling |
| **Forms** | Schema-driven design, validation, conditional rendering |
| **API Integration** | Server actions, streaming, caching, error handling |
| **Real-time** | Socket.IO, WebSocket, SSE, live updates |
| **Testing** | Unit (Jest + RTL), Integration, E2E (Playwright) |
| **Styling** | SCSS, responsive design, mobile-first |
| **DevOps** | Docker, CI/CD (GitHub Actions), AWS deployment |
| **Monorepo** | Nx, workspace optimization, dependency management |
| **Accessibility** | WCAG 2.1 AA, semantic HTML, keyboard navigation |

---

## Common Follow-Up Questions

### Q: How would you scale this to 1M users?
**A**: 
- Implement CDN caching (CloudFlare, CloudFront)
- Database sharding and read replicas
- Microservices for different domains
- Rate limiting and DDoS protection
- Real-time analytics with ClickHouse or BigQuery

### Q: What would you do differently today?
**A**:
- Use React Server Components extensively
- Implement Storybook earlier for component documentation
- Add visual regression testing
- Use Vitest instead of Jest (faster, ESM-native)
- Implement E2E tests earlier in development

### Q: How do you stay updated with latest React trends?
**A**:
- Read React docs regularly
- Follow Dan Abramov, Kent C. Dodds on Twitter
- Contribute to open source
- Attend React conferences (React Conf, JSConf)
- Experiment with new patterns in side projects

---

## 1️⃣7️⃣ Bottlenecks, Trade-offs, and Why Not Other Alternatives

This section helps you answer senior-level follow-ups like:
- "What were your bottlenecks?"
- "Why did you choose this stack and not X?"
- "What trade-offs did you knowingly accept?"

### A. Dynamic Form Builder: Bottlenecks + Trade-offs + Alternatives

### Biggest Bottlenecks
1. **Render performance with large dynamic forms**
- Issue: 300-500 fields with conditional logic caused heavy re-renders and input lag.
- Fix: Section/group memoization, batch updates, and conditional rendering.

2. **Schema drift between frontend and backend**
- Issue: If config shape changed server-side, form rendering could break.
- Fix: Zod validation on config payload and safe fallback rendering.

3. **Version migration complexity**
- Issue: Old saved data did not always map cleanly to new config versions.
- Fix: Version metadata + migration mapping for renamed/removed fields.

### Key Trade-offs
1. **Custom Form Builder vs library-based forms**
- Trade-off accepted: More engineering ownership and maintenance burden.
- Benefit gained: Full control for non-engineering configurability + versioning.

2. **Context + Reducer vs Redux Toolkit**
- Trade-off accepted: Fewer debugging tools than Redux DevTools ecosystem.
- Benefit gained: Lower boilerplate and simpler onboarding.

3. **Runtime schema rendering vs compile-time typed forms**
- Trade-off accepted: Some runtime validation overhead.
- Benefit gained: Truly dynamic forms without redeploy.

### Why Not Alternatives?
1. **Why not React Hook Form + JSON schema only?**
- Good for developer-authored forms, but less suited for end-to-end version lifecycle + ops-owned configuration workflows.

2. **Why not Formik?**
- Easier for small forms, but performance can degrade on very large nested dynamic form trees.

3. **Why not GraphQL for form config?**
- For this use case, REST + cache tags was simpler to maintain and faster to onboard the team.

### Interview-ready Answer
"The main bottleneck was rendering and validating large dynamic forms without lag. We solved it using memoized section rendering, batch updates, and schema-level guardrails. We chose a custom config-driven form builder over Formik/RHF-only because business needed versioned, non-engineering-controlled form changes with rollback. The trade-off was higher platform ownership, but it reduced deployment dependency by 80-90%."

---

### B. Course Search Copilot: Bottlenecks + Trade-offs + Alternatives

### Biggest Bottlenecks
1. **Streaming UX consistency**
- Issue: Chunked AI responses can look jumpy or partially structured.
- Fix: SSE stream parser + controlled message buffer updates.

2. **Session continuity for conversational context**
- Issue: Losing sessionId breaks relevance in multi-turn chats.
- Fix: Stable session tracking and token-backed authenticated flows.

3. **Latency variability from LLM/backend**
- Issue: AI response time is not deterministic.
- Fix: Progressive streaming, loading state messaging, timeout handling.

### Key Trade-offs
1. **SSE vs WebSocket for chat streaming**
- Trade-off accepted: SSE is one-way.
- Benefit gained: Simpler infra and better compatibility for token-proxied server streaming.

2. **OTP login for CourseGPT vs full account onboarding**
- Trade-off accepted: OTP friction for first-time users.
- Benefit gained: Lower abuse risk and cleaner auth boundary.

3. **Server-proxied API calls vs direct client-to-AI backend**
- Trade-off accepted: Extra server hop.
- Benefit gained: Better security, token control, and auditability.

### Why Not Alternatives?
1. **Why not WebSockets only?**
- For this pattern, SSE was enough and operationally simpler; bidirectional complexity was unnecessary.

2. **Why not expose AI endpoint directly to frontend?**
- Would increase token leakage/security risk and reduce policy control.

3. **Why not fully static search index instead of AI chat?**
- Static search cannot handle nuanced conversational intent and comparison context as effectively.

### Interview-ready Answer
"The major bottleneck was balancing conversational quality with response latency. We used SSE-based streaming so users saw progressive output, maintained session context for multi-turn relevance, and kept AI calls behind our server for security. We intentionally avoided direct client-to-LLM calls and full WebSocket complexity because SSE solved the user problem with lower operational overhead."

---

### C. Application Processing (DLF): Bottlenecks + Trade-offs + Alternatives

### Biggest Bottlenecks
1. **Extraction accuracy variance across document formats**
- Issue: Scanned PDFs, low-quality docs, and layout diversity reduce AI confidence.
- Fix: Confidence scoring + expert review queue + correction loop.

2. **Human-in-the-loop throughput constraints**
- Issue: Even with automation, low-confidence documents need manual review.
- Fix: Prioritization by confidence and task assignment optimization.

3. **Schema/config changes impacting extraction templates**
- Issue: Field changes can silently break extraction expectations.
- Fix: Config versioning and backward-compatible processing rules.

### Key Trade-offs
1. **Automation-first with review fallback**
- Trade-off accepted: Some false positives/negatives remain.
- Benefit gained: Massive throughput improvement and lower manual effort.

2. **LLM extraction vs traditional OCR + regex rules only**
- Trade-off accepted: Less deterministic behavior in edge cases.
- Benefit gained: Better adaptability to unstructured document variation.

3. **Config-driven extraction vs hardcoded templates**
- Trade-off accepted: More governance needed for config quality.
- Benefit gained: Faster evolution without code redeploy.

### Why Not Alternatives?
1. **Why not only rule-based extraction?**
- Rules become brittle as document variations grow across universities.

2. **Why not full auto-approval?**
- Compliance and data accuracy risk is high; confidence-based review is safer.

3. **Why not only manual operations?**
- Not scalable for increasing volume and causes high turnaround time.

### Interview-ready Answer
"Our bottleneck was extraction quality variance across document types. We designed a confidence-driven pipeline: automate high-confidence cases and route low-confidence ones to experts. We rejected fully rule-based extraction because it did not scale across diverse formats, and we avoided full auto-approval to preserve compliance and quality."

---

### D. Cross-Project Stack Choices: Why This Stack, Not Others

### 1. Why Next.js (App Router) instead of plain React + Vite?
- Next.js gave server actions, middleware, and hybrid rendering patterns aligned with auth-heavy workflows.
- Vite would be great for pure SPA speed, but we'd need to build more backend integration patterns ourselves.

### 2. Why SWR instead of React Query?
- SWR was lightweight and sufficient for our fetch + revalidate model.
- React Query offers richer mutation/devtools patterns; we accepted fewer advanced features for simpler mental model.

### 3. Why Context API over Redux Toolkit globally?
- Our state domains were modular and provider-friendly.
- Redux would add stronger global tooling, but also additional abstraction and boilerplate.

### 4. Why Nx monorepo instead of separate repos?
- Shared component/util libraries and affected builds improved team speed and consistency.
- Trade-off: Requires monorepo discipline and caching/build graph knowledge.

### 5. Why SCSS Modules over Tailwind?
- Existing design system and team familiarity favored SCSS modules.
- Tailwind speeds prototyping but could require broader design token/process migration.

---

## 1️⃣8️⃣ Fast “Why Not X?” One-Liners for Interviews

Use these when interviewers push on alternatives:

1. **"Why not Redux?"**
"We chose Context + Reducer because state boundaries were feature-local and this reduced boilerplate; if cross-domain complexity grows, Redux Toolkit would be the next step."

2. **"Why not GraphQL?"**
"Our query patterns were predictable and REST with cache tags gave lower operational complexity for the team size and delivery pace."

3. **"Why not WebSockets for everything?"**
"For streaming AI output, SSE gave simpler and stable one-way streaming; we used Socket.IO where true bidirectional real-time collaboration was needed."

4. **"Why not micro-frontends?"**
"Current scale did not justify micro-frontend overhead; Nx modular monorepo gave enough isolation with shared standards."

5. **"Why not fully no-code form tools?"**
"We needed deep integration with our data model, validation, and version-control workflows that generic no-code tools could not support reliably."

---

## 1️⃣9️⃣ Interview Framing Formula (Use This Live)

When asked any architecture choice question, answer in this order:

1. **Constraint**: "Our key constraint was X (scale, latency, ownership, compliance)."
2. **Options considered**: "We evaluated A/B/C."
3. **Decision**: "We chose B because..."
4. **Trade-off**: "We knowingly accepted this downside..."
5. **Mitigation**: "We reduced that downside by..."
6. **Impact**: "Result was X% improvement in ..."

This makes your answers sound like SDE 2 / early SDE 3 decision-making.


# STUDY BUDDY - Design Document

## System Overview

Study Buddy is a productivity-focused web application that transforms messy educational input (text, PDFs, and handwritten notes) into structured, exam-ready study materials using a "Cognitive Bridge" approach. The system follows a client-server architecture with React frontend and Python/FastAPI backend, integrated with Google's Gemini Multimodal API for intelligent content processing from both text and visual sources.

**Core Value Proposition**: Help students and developers convert diverse input formats into structured study materials through multimodal AI processing, dual-mode summarization, and active recall generation.

## Technical Architecture

### Architecture Pattern
- **Frontend**: React 18+ with TypeScript
- **Backend**: Python 3.9+ with FastAPI
- **AI Integration**: Google Gemini Multimodal API for text processing, generation, and advanced vision capabilities
- **Storage**: 
  - Local storage for session data and user preferences
  - AWS S3 for document and image storage with optimized delivery
  - PostgreSQL/SQLite for metadata, user data, and content persistence
- **Communication**: RESTful APIs with JSON data exchange and consistent response formats

### System Flow Diagram

```
[User Upload] → [React Frontend] → [FastAPI Backend] → [File Processing]
                      ↓                    ↓                    ↓
[UI Components] ← [State Management] ← [API Response] ← [Text/Image Extraction]
                      ↓                    ↓                    ↓
[Display Results] ← [Data Formatting] ← [Gemini API] ← [Content/Vision Analysis]
```

**Detailed Flow:**
1. User creates and manages subject sections through Dashboard interface
2. User uploads PDF/DOCX/TXT files OR images (JPG/PNG) through React interface within a subject section
3. Frontend sends file to FastAPI `/upload` endpoint with subject association and content type detection
4. Backend processes based on file type:
   - Documents: Extract text using PyPDF2/python-docx and validate content
   - Images: Store in S3 and prepare for vision API processing
5. User selects processing mode (Exam-Ready or Deep-Dive) for summarization
6. Content sent to appropriate Gemini API endpoint:
   - Text content: Standard text processing with mode-specific prompts
   - Images: Vision API for text extraction or diagram description
7. For images containing diagrams: Generate visualization summaries
8. For images containing text: Merge extracted text into standard summarization flow
9. User can request test generation, triggering Gemini API calls for assessment creation
10. AI responses formatted and stored persistently with content association
11. React components render results with loading states, animations, and error handling

## Key Design Decisions and Rationales

### Two-Tier Summarization System
**Decision**: Implement separate "Exam-Ready" and "Deep-Dive" modes with distinct Gemini API prompts.
**Rationale**: Different learning contexts require different levels of detail. Exam preparation benefits from concise bullet points and key terms, while comprehensive study requires detailed explanations. This addresses Requirement 3 by providing mode-specific optimization.

### Subject-Based Content Organization
**Decision**: Organize all content within user-defined subject sections with hierarchical data relationships.
**Rationale**: Students and developers naturally organize learning materials by topic or course. This structure supports Requirement 1 and provides clear data isolation and management capabilities.

### Persistent Content Storage with Caching
**Decision**: Store all processed content, summaries, and assessments in the database with intelligent caching.
**Rationale**: Addresses Requirement 6 by avoiding redundant API calls and providing immediate access to previously processed content. This reduces costs and improves user experience.

### Active Recall Through Structured Assessments
**Decision**: Generate both multiple-choice and subjective questions using Gemini API with structured prompts.
**Rationale**: Active recall is proven to enhance learning retention. Mixed question types address different learning styles and comprehension levels, fulfilling Requirement 4.

### RESTful API with Consistent Response Format
**Decision**: Implement standardized JSON responses with success/error structure and proper HTTP status codes.
**Rationale**: Ensures reliable frontend-backend communication as specified in Requirement 5. Consistent error handling improves debugging and user experience.

### File Type Support Strategy
**Decision**: Support PDF, DOCX, TXT formats and JPG/PNG images with extensible processing architecture.
**Rationale**: These formats cover the majority of educational content while maintaining processing simplicity. Adding image support addresses handwritten notes, textbook pages, and diagrams. The extensible design allows future format additions without architectural changes.

### Multimodal Content Processing
**Decision**: Implement dual-path processing for images using Gemini Vision API to distinguish between text extraction and diagram analysis.
**Rationale**: Educational images serve different purposes - some contain text that should be extracted and processed like documents, while others contain diagrams that need descriptive summaries. This approach maximizes the value extracted from visual content.

### Image Storage and Access Strategy
**Decision**: Store images in AWS S3 with signed URLs for secure access and base64 encoding for API processing.
**Rationale**: S3 provides scalable, secure storage for images while signed URLs ensure controlled access. Base64 encoding enables direct API processing without additional file handling complexity.

### Progressive Loading and Error Recovery
**Decision**: Implement comprehensive loading states, progress indicators, and graceful error handling.
**Rationale**: Long-running AI operations require clear user feedback. Graceful degradation ensures the application remains functional when external services are unavailable, addressing Requirement 7.

## Component Architecture

### Frontend Component Hierarchy

```
App
├── Router
│   ├── Dashboard
│   │   ├── Sidebar
│   │   │   ├── SubjectList
│   │   │   └── CreateSubjectButton
│   │   ├── MainContent
│   │   │   ├── SubjectGrid
│   │   │   └── WelcomeScreen
│   │   └── Header
│   └── SubjectDetail
│       ├── ContentUpload
│       │   ├── FileUploadZone
│       │   └── ImageUploadZone (with drag-drop and preview)
│       ├── ProcessingModes
│       │   ├── ExamReadyCard
│       │   └── DeepDiveCard
│       ├── NoteViewer
│       │   ├── SummaryDisplay
│       │   ├── VisualizationSummary (for diagram content)
│       │   └── OriginalContent
│       ├── DoubtResolutionChat
│       │   ├── ChatInterface
│       │   ├── MessageList
│       │   ├── TextInput
│       │   ├── ImageUploadForDoubt
│       │   ├── TypingIndicator
│       │   └── ConversationHistory
│       └── QuizModule
│           ├── QuestionRenderer
│           ├── AnswerInput
│           └── ResultsDisplay
```

### Core Components

#### 1. Dashboard Component
```typescript
interface DashboardProps {
  subjects: Subject[];
  onCreateSubject: (name: string) => void;
  onDeleteSubject: (id: string) => void;
}
```
- Manages subject sections display
- Handles CRUD operations for subjects
- Implements staggered animations for subject loading

#### 2. SubjectDetail Component
```typescript
interface SubjectDetailProps {
  subjectId: string;
  content: ProcessedContent[];
  onUpload: (file: File | ImageFile) => void;
  onGenerateSummary: (mode: SummaryMode) => void;
}

interface ImageFile extends File {
  type: 'image/jpeg' | 'image/png' | 'image/jpg';
  preview?: string;
}
```
- File upload interface supporting documents and images
- Mode selection (Exam-Ready/Deep-Dive)
- Content display and management
- Image preview and processing status

#### 3. NoteViewer Component
```typescript
interface NoteViewerProps {
  content: string;
  summary?: string;
  visualizationSummary?: string;
  mode: 'original' | 'exam-ready' | 'deep-dive';
  contentType: 'text' | 'image' | 'diagram';
  isLoading: boolean;
  imageUrl?: string;
}
```
- Displays processed content from text or image sources
- Handles loading states with shimmer effects and image analysis animation
- Supports multiple view modes including visualization summaries
- Shows original images alongside extracted content

#### 4. ImageUploadZone Component
```typescript
interface ImageUploadZoneProps {
  onImageUpload: (file: File) => void;
  isProcessing: boolean;
  preview?: string;
  analysisProgress?: number;
}
```
- Drag-and-drop interface for image uploads
- Image preview with thumbnail generation
- Processing animation with scanning laser effect
- Support for JPG, PNG image formats

#### 5. DoubtResolutionChat Component
```typescript
interface DoubtResolutionChatProps {
  subjectId: string;
  subjectContent: ProcessedContent[];
  onSendMessage: (message: string, image?: File) => void;
  conversation: ChatMessage[];
  isTyping: boolean;
}

interface ChatMessage {
  id: string;
  type: 'user' | 'ai';
  content: string;
  imageUrl?: string;
  timestamp: Date;
  isProcessing?: boolean;
}
```
- Interactive chat interface for doubt resolution
- Supports both text and image-based questions
- Maintains conversation history within subject context
- Provides contextual AI responses based on subject content

#### 6. ChatInterface Component
```typescript
interface ChatInterfaceProps {
  messages: ChatMessage[];
  onSendText: (text: string) => void;
  onSendImage: (image: File, caption?: string) => void;
  isTyping: boolean;
  placeholder?: string;
}
```
- Main chat UI with message display and input
- Handles both text and image message sending
- Shows typing indicators and processing states
- Responsive design for mobile and desktop

#### 7. ImageUploadForDoubt Component
```typescript
interface ImageUploadForDoubtProps {
  onImageSelect: (file: File) => void;
  isProcessing: boolean;
  maxSize?: number;
  acceptedFormats: string[];
}
```
- Specialized image upload for doubt questions
- Supports drag-and-drop and click-to-upload
- Shows image analysis progress with visual feedback
- Validates image format and size

#### 8. QuizModule Component
```typescript
interface QuizModuleProps {
  questions: Question[];
  onSubmit: (answers: Answer[]) => void;
  onComplete: (score: number) => void;
}
```
- Renders interactive assessments
- Manages quiz state and scoring
- Provides immediate feedback

## API Design

### Backend Endpoints

#### Subject Management
```
GET    /api/subjects              # List all subjects with metadata
POST   /api/subjects              # Create new subject
PUT    /api/subjects/{id}         # Update subject details
DELETE /api/subjects/{id}         # Delete subject and all associated content
```

#### Content Processing
```
POST   /api/subjects/{id}/upload  # Upload file to specific subject (supports multipart/form-data)
GET    /api/subjects/{id}/content # Get all content for subject
POST   /api/content/{id}/summarize # Generate summary (Exam-Ready/Deep-Dive)
POST   /api/content/{id}/analyze-image # Process image content with vision API
DELETE /api/content/{id}          # Delete content and associated data
GET    /api/content/{id}          # Retrieve specific content with summaries
```

#### AI Integration
```
POST   /api/ai/summarize          # Generate summary with mode specification
POST   /api/ai/analyze-vision     # Process images for text extraction or diagram analysis
POST   /api/ai/generate-test      # Generate assessments (MCQ and subjective)
POST   /api/ai/feedback           # Get answer feedback and scoring
POST   /api/ai/resolve-doubt      # Process doubt queries with subject context
POST   /api/ai/analyze-doubt-image # Process image-based doubts and questions
```

#### Doubt Resolution
```
GET    /api/subjects/{id}/doubts  # Get conversation history for subject
POST   /api/subjects/{id}/doubts  # Send new doubt/question (text or image)
PUT    /api/doubts/{id}/save      # Save important doubt resolution
DELETE /api/doubts/{id}           # Delete doubt conversation
GET    /api/doubts/{id}           # Get specific doubt conversation thread
POST   /api/doubts/{id}/follow-up # Send follow-up question in existing thread
```

#### File Management
```
GET    /api/files/{id}            # Download original file
POST   /api/files/upload          # Upload to S3 with validation (supports images)
DELETE /api/files/{id}            # Delete file and cleanup storage
GET    /api/files/{id}/signed-url # Get signed URL for secure image access
```

#### Session Management
```
POST   /api/auth/login            # User authentication
GET    /api/auth/session          # Validate session
POST   /api/auth/logout           # End user session
```

### API Response Formats

#### Standard Response
```json
{
  "success": boolean,
  "data": any,
  "message": string,
  "timestamp": string
}
```

#### Error Response
```json
{
  "success": false,
  "error": {
    "code": string,
    "message": string,
    "details": any
  },
  "timestamp": string
}
```

## Data Models

### Subject Model
```typescript
interface Subject {
  id: string;
  name: string;
  description?: string;
  createdAt: Date;
  updatedAt: Date;
  contentCount: number;
}
```

### Content Model
```typescript
interface ProcessedContent {
  id: string;
  subjectId: string;
  fileName: string;
  originalText: string;
  fileUrl: string;
  summaries: {
    examReady?: string;
    deepDive?: string;
  };
  quizzes: Quiz[];
  createdAt: Date;
}
```

### Content Model
```typescript
interface ProcessedContent {
  id: string;
  subjectId: string;
  fileName: string;
  fileType: 'PDF' | 'DOCX' | 'TXT' | 'IMAGE';
  contentType: 'text' | 'diagram' | 'mixed';
  originalText: string;
  extractedText?: string; // For images with text content
  fileUrl: string;
  imageUrl?: string; // For image content
  summaries: {
    examReady?: string;
    deepDive?: string;
    visualization?: string; // For diagram descriptions
  };
  assessments: Assessment[];
  createdAt: Date;
  updatedAt: Date;
}
```

### Assessment Model
```typescript
interface Assessment {
  id: string;
  contentId: string;
  questions: Question[];
  createdAt: Date;
  completedSessions: AssessmentSession[];
}

interface Question {
  id: string;
  type: 'multiple-choice' | 'subjective';
  question: string;
  options?: string[];
  correctAnswer?: string;
  explanation?: string;
}

interface AssessmentSession {
  id: string;
  assessmentId: string;
  answers: Answer[];
  score: number;
  completedAt: Date;
}

interface Answer {
  questionId: string;
  userAnswer: string;
  isCorrect?: boolean;
  feedback?: string;
}
```

### Doubt Resolution Models
```typescript
interface DoubtConversation {
  id: string;
  subjectId: string;
  title: string;
  messages: DoubtMessage[];
  createdAt: Date;
  updatedAt: Date;
  isSaved: boolean;
}

interface DoubtMessage {
  id: string;
  conversationId: string;
  type: 'user' | 'ai';
  content: string;
  imageUrl?: string;
  imageAnalysis?: string;
  contextReferences?: string[]; // References to subject content used in response
  timestamp: Date;
  isProcessing?: boolean;
}

interface DoubtQuery {
  text?: string;
  image?: File;
  subjectContext: ProcessedContent[];
  conversationHistory?: DoubtMessage[];
}

interface DoubtResponse {
  response: string;
  contextUsed: string[];
  followUpSuggestions?: string[];
  relatedContent?: ProcessedContent[];
}
```

## UI/UX & Motion Design Implementation

### Animation Library Setup
```bash
npm install framer-motion
# or
npm install gsap
```

### Key Animations

#### 1. Subject Sections Loading (Staggered)
```typescript
// Using Framer Motion
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1
    }
  }
};

const itemVariants = {
  hidden: { y: 20, opacity: 0 },
  visible: { y: 0, opacity: 1 }
};
```

#### 2. Page Transitions
```typescript
const pageVariants = {
  initial: { opacity: 0, x: -200 },
  in: { opacity: 1, x: 0 },
  out: { opacity: 0, x: 200 }
};

const pageTransition = {
  type: "tween",
  ease: "anticipate",
  duration: 0.5
};
```

#### 3. Shimmer Loader Component
```typescript
const ShimmerLoader = () => (
  <div className="shimmer-wrapper">
    <div className="shimmer-line" />
    <div className="shimmer-line short" />
    <div className="shimmer-line" />
  </div>
);
```

#### 4. Interactive Card Effects
```css
.mode-card {
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.mode-card:hover {
  transform: scale(1.05);
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  filter: drop-shadow(0 0 20px rgba(59, 130, 246, 0.3));
}
```

#### 5. Success Animation
```typescript
const SuccessCheckmark = () => (
  <motion.svg
    initial={{ scale: 0 }}
    animate={{ scale: 1 }}
    transition={{ type: "spring", stiffness: 500, damping: 30 }}
  >
    <motion.path
      initial={{ pathLength: 0 }}
      animate={{ pathLength: 1 }}
      transition={{ duration: 0.5, delay: 0.2 }}
      d="M5 13l4 4L19 7"
    />
  </motion.svg>
);
```

#### 6. Doubt Resolution Chat Animations
```typescript
// Message appearance animation
const messageVariants = {
  hidden: { opacity: 0, y: 20, scale: 0.95 },
  visible: { 
    opacity: 1, 
    y: 0, 
    scale: 1,
    transition: { type: "spring", stiffness: 500, damping: 25 }
  }
};

// Typing indicator animation
const TypingIndicator = () => (
  <motion.div className="typing-indicator">
    {[0, 1, 2].map((i) => (
      <motion.div
        key={i}
        className="typing-dot"
        animate={{ y: [0, -10, 0] }}
        transition={{
          duration: 0.6,
          repeat: Infinity,
          delay: i * 0.2
        }}
      />
    ))}
  </motion.div>
);

// Image analysis scanning animation
const ImageScanAnimation = () => (
  <motion.div className="scan-overlay">
    <motion.div
      className="scan-line"
      animate={{ y: [0, 200] }}
      transition={{
        duration: 2,
        repeat: Infinity,
        ease: "linear"
      }}
    />
  </motion.div>
);
```

#### 6. Image Analysis Animation
```typescript
const ImageAnalysisLoader = ({ isAnalyzing }: { isAnalyzing: boolean }) => (
  <div className="image-analysis-container">
    <div className="image-preview">
      {/* Image thumbnail */}
    </div>
    {isAnalyzing && (
      <motion.div
        className="scanning-line"
        initial={{ y: 0 }}
        animate={{ y: '100%' }}
        transition={{
          duration: 2,
          repeat: Infinity,
          ease: "linear"
        }}
      />
    )}
  </div>
);
```

```css
.image-analysis-container {
  position: relative;
  overflow: hidden;
  border-radius: 8px;
}

.scanning-line {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(90deg, transparent, #3b82f6, transparent);
  box-shadow: 0 0 10px #3b82f6;
}
```

#### 7. Drag and Drop Zone Animation
```typescript
const DragDropZone = ({ isDragOver, onDrop }: DragDropProps) => (
  <motion.div
    className={`drag-drop-zone ${isDragOver ? 'drag-over' : ''}`}
    whileHover={{ scale: 1.02 }}
    whileTap={{ scale: 0.98 }}
    animate={isDragOver ? { borderColor: '#3b82f6' } : {}}
  >
    <motion.div
      initial={{ opacity: 0.6 }}
      animate={{ opacity: isDragOver ? 1 : 0.6 }}
    >
      📷 Drop images here or click to upload
    </motion.div>
  </motion.div>
);
```

## State Management

### React Context Structure
```typescript
interface AppState {
  user: User | null;
  subjects: Subject[];
  currentSubject: Subject | null;
  loading: {
    subjects: boolean;
    content: boolean;
    ai: boolean;
    fileUpload: boolean;
    imageAnalysis: boolean;
    doubtResolution: boolean;
  };
  errors: {
    upload?: string;
    ai?: string;
    network?: string;
    authentication?: string;
    imageProcessing?: string;
    doubtResolution?: string;
  };
  cache: {
    summaries: Map<string, CachedSummary>;
    assessments: Map<string, Assessment>;
    imageAnalysis: Map<string, VisionResult>;
    doubtConversations: Map<string, DoubtConversation>;
  };
  doubtResolution: {
    activeConversations: Map<string, DoubtConversation>; // subjectId -> conversation
    isTyping: Map<string, boolean>; // subjectId -> typing state
    messageQueue: Map<string, DoubtMessage[]>; // subjectId -> pending messages
  };
}

interface CachedSummary {
  contentId: string;
  mode: 'exam-ready' | 'deep-dive';
  summary: string;
  timestamp: Date;
}

interface VisionResult {
  contentId: string;
  contentType: 'text' | 'diagram';
  extractedText?: string;
  visualizationSummary?: string;
  timestamp: Date;
}
```

### Custom Hooks
```typescript
// useSubjects.ts
const useSubjects = () => {
  const [subjects, setSubjects] = useState<Subject[]>([]);
  const [loading, setLoading] = useState(false);
  
  const createSubject = async (name: string) => {
    // Implementation with error handling
  };
  
  const deleteSubject = async (id: string) => {
    // Implementation with cascade deletion
  };
  
  return { subjects, loading, createSubject, deleteSubject };
};

// useAI.ts
const useAI = () => {
  const [isProcessing, setIsProcessing] = useState(false);
  const [cache, setCache] = useState(new Map());
  
  const generateSummary = async (content: string, mode: 'exam-ready' | 'deep-dive') => {
    // Implementation with caching logic
  };
  
  const generateAssessment = async (content: string) => {
    // Implementation for test generation
  };
  
  const analyzeImage = async (imageFile: File) => {
    // Implementation for image analysis using Gemini Vision API
  };
  
  return { isProcessing, generateSummary, generateAssessment, analyzeImage };
};

// useFileUpload.ts
const useFileUpload = () => {
  const [uploading, setUploading] = useState(false);
  const [progress, setProgress] = useState(0);
  
  const uploadFile = async (file: File, subjectId: string) => {
    // Implementation with progress tracking and validation for documents and images
  };
  
  return { uploading, progress, uploadFile };
};

// useImageProcessing.ts
const useImageProcessing = () => {
  const [analyzing, setAnalyzing] = useState(false);
  const [progress, setProgress] = useState(0);
  
  const processImage = async (imageFile: File, subjectId: string) => {
    // Implementation for image upload, S3 storage, and vision API processing
  };
  
  const generatePreview = (file: File): Promise<string> => {
    // Generate base64 preview for image thumbnail
  };
  
  return { analyzing, progress, processImage, generatePreview };
};

// useDoubtResolution.ts
const useDoubtResolution = (subjectId: string) => {
  const [conversation, setConversation] = useState<DoubtConversation | null>(null);
  const [isTyping, setIsTyping] = useState(false);
  const [isProcessingImage, setIsProcessingImage] = useState(false);
  
  const sendTextDoubt = async (text: string) => {
    // Implementation for sending text-based doubts with subject context
  };
  
  const sendImageDoubt = async (image: File, caption?: string) => {
    // Implementation for sending image-based doubts with vision API processing
  };
  
  const loadConversationHistory = async () => {
    // Load existing conversation for the subject
  };
  
  const saveConversation = async (conversationId: string) => {
    // Save important conversation for future reference
  };
  
  const clearConversation = () => {
    // Clear current conversation
  };
  
  return { 
    conversation, 
    isTyping, 
    isProcessingImage,
    sendTextDoubt, 
    sendImageDoubt, 
    loadConversationHistory,
    saveConversation,
    clearConversation
  };
};
```

## Security Considerations

### API Security
- JWT authentication for user sessions with secure token management
- Rate limiting on AI endpoints to prevent abuse and manage costs
- Input validation and sanitization for all file uploads and user inputs
- CORS configuration for frontend domain with strict origin policies
- API key management for Gemini integration with environment-based configuration

### Data Protection
- Encrypted storage for sensitive user data and API keys
- Secure file upload validation with file type and size restrictions
- User data isolation ensuring proper access control between subjects and users
- Secure session management with automatic timeout and refresh mechanisms

### File Security
- Virus scanning for uploaded files before processing
- Content validation to prevent malicious file uploads
- Secure file storage with access controls and encryption at rest
- Image format validation and size restrictions for uploaded images

## Backend Implementation Details

### Multimodal Processing Architecture

#### File Upload Handler
```python
from fastapi import FastAPI, UploadFile, File
from google.generativeai import GenerativeModel
import base64
from PIL import Image
import io

@app.post("/api/subjects/{subject_id}/upload")
async def upload_content(
    subject_id: str,
    file: UploadFile = File(...),
    user_id: str = Depends(get_current_user)
):
    # Validate file type and size
    if file.content_type.startswith('image/'):
        return await process_image_upload(subject_id, file, user_id)
    else:
        return await process_document_upload(subject_id, file, user_id)

async def process_image_upload(subject_id: str, file: UploadFile, user_id: str):
    # Upload to S3
    s3_url = await upload_to_s3(file, f"images/{user_id}/{subject_id}/")
    
    # Process with Gemini Vision API
    image_bytes = await file.read()
    vision_result = await analyze_image_with_gemini(image_bytes)
    
    # Store content record
    content = ProcessedContent(
        subject_id=subject_id,
        file_name=file.filename,
        file_type="IMAGE",
        content_type=vision_result.content_type,
        image_url=s3_url,
        extracted_text=vision_result.extracted_text,
        summaries={"visualization": vision_result.visualization_summary}
    )
    
    return {"success": True, "content": content}
```

#### Gemini Vision Integration
```python
async def analyze_image_with_gemini(image_bytes: bytes) -> VisionResult:
    model = GenerativeModel('gemini-pro-vision')
    
    # Convert image bytes to PIL Image
    image = Image.open(io.BytesIO(image_bytes))
    
    # Determine content type with initial analysis
    content_type_prompt = """
    Analyze this image and determine if it contains:
    1. Primarily text content (handwritten notes, textbook pages)
    2. Primarily diagrams/visualizations (charts, graphs, diagrams)
    3. Mixed content
    
    Respond with just: "text", "diagram", or "mixed"
    """
    
    content_type_response = model.generate_content([content_type_prompt, image])
    content_type = content_type_response.text.strip().lower()
    
    if content_type in ["text", "mixed"]:
        # Extract text content
        text_prompt = """
        Extract all text content from this image. 
        Maintain formatting and structure as much as possible.
        If handwritten, transcribe clearly and accurately.
        """
        text_response = model.generate_content([text_prompt, image])
        extracted_text = text_response.text
    else:
        extracted_text = None
    
    if content_type in ["diagram", "mixed"]:
        # Generate visualization summary
        viz_prompt = """
        Provide a detailed description of this visualization/diagram.
        Include:
        - What type of diagram/chart it is
        - Key elements and their relationships
        - Important data points or concepts shown
        - Educational context and significance
        """
        viz_response = model.generate_content([viz_prompt, image])
        visualization_summary = viz_response.text
    else:
        visualization_summary = None
    
    return VisionResult(
        content_type=content_type,
        extracted_text=extracted_text,
        visualization_summary=visualization_summary
    )
```

#### S3 Integration for Images
```python
import boto3
from botocore.exceptions import ClientError

class S3ImageManager:
    def __init__(self):
        self.s3_client = boto3.client('s3')
        self.bucket_name = os.getenv('S3_BUCKET_NAME')
    
    async def upload_image(self, file: UploadFile, key: str) -> str:
        try:
            # Upload file to S3
            await self.s3_client.upload_fileobj(
                file.file,
                self.bucket_name,
                key,
                ExtraArgs={'ContentType': file.content_type}
            )
            
            # Return public URL or signed URL
            return f"https://{self.bucket_name}.s3.amazonaws.com/{key}"
        except ClientError as e:
            raise HTTPException(status_code=500, detail=f"S3 upload failed: {str(e)}")
    
    def generate_signed_url(self, key: str, expiration: int = 3600) -> str:
        try:
            response = self.s3_client.generate_presigned_url(
                'get_object',
                Params={'Bucket': self.bucket_name, 'Key': key},
                ExpiresIn=expiration
            )
            return response
        except ClientError as e:
            raise HTTPException(status_code=500, detail=f"URL generation failed: {str(e)}")
```

## Performance Optimization

### Frontend Optimizations
- React.lazy() for code splitting
- Memoization for expensive computations
- Virtual scrolling for large content lists
- Image optimization and lazy loading

### Backend Optimizations
- Async processing for file uploads
- Caching for AI responses
- Database query optimization
- Connection pooling

### AI Integration Optimizations
- Request batching for multiple summaries to reduce API calls
- Response caching to avoid duplicate API calls for identical content and modes
- Retry logic with exponential backoff for handling API failures
- Content chunking for large documents to stay within API limits
- Cost monitoring and usage tracking for Gemini API consumption
- Intelligent prompt optimization for different modes (Exam-Ready vs Deep-Dive)
- Vision API optimization with content-type detection to minimize processing costs
- Image preprocessing and compression to optimize API payload sizes

## Error Handling Strategy

### Frontend Error Boundaries
```typescript
class AIErrorBoundary extends React.Component {
  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log error and show fallback UI
  }
}
```

### Backend Error Handling
```python
@app.exception_handler(ValidationError)
async def validation_exception_handler(request, exc):
    return JSONResponse(
        status_code=422,
        content={
            "success": False, 
            "error": {
                "code": "VALIDATION_ERROR", 
                "message": str(exc),
                "details": exc.errors() if hasattr(exc, 'errors') else None
            },
            "timestamp": datetime.utcnow().isoformat()
        }
    )

@app.exception_handler(GeminiAPIError)
async def gemini_api_exception_handler(request, exc):
    return JSONResponse(
        status_code=503,
        content={
            "success": False,
            "error": {
                "code": "AI_SERVICE_UNAVAILABLE",
                "message": "AI service is temporarily unavailable. Please try again later."
            },
            "timestamp": datetime.utcnow().isoformat()
        }
    )
```

## Testing Strategy

### Frontend Testing
- Unit tests with Jest and React Testing Library
- Component integration tests
- E2E tests with Playwright
- Visual regression tests

### Backend Testing
- Unit tests with pytest
- API integration tests
- Mock testing for Gemini API
- Performance testing for file processing

## Deployment Architecture

### Development Environment
- Docker containers for consistent development
- Hot reloading for both frontend and backend
- Local database setup

### Production Environment
- AWS/Vercel deployment for frontend
- AWS Lambda/EC2 for backend
- AWS S3 for file storage
- CloudFront for CDN

## Monitoring and Analytics

### Application Monitoring
- Error tracking with Sentry
- Performance monitoring
- API response time tracking
- User interaction analytics

### AI Usage Monitoring
- Gemini API usage tracking with cost analysis
- Cost monitoring and alerts for budget management
- Response quality metrics and user satisfaction tracking
- Rate limit monitoring and optimization
- Content processing success rates and failure analysis
- Performance metrics for different summarization modes

## Future Enhancements

### Phase 2 Features
- Collaborative study sessions
- Advanced quiz types (drag-drop, matching)
- Progress tracking and analytics
- Mobile app development

### AI Enhancements
- Multi-modal content support (images, videos)
- Personalized learning paths
- Advanced question generation
- Content recommendation system
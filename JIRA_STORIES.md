# GZA AI Document Generator (GADG) - User Stories

**Project:** GZA AI Document Generator (GADG) - MVP
**Version:** 1.0
**Date:** November 2025

---

## Story 1: Setup Development Infrastructure and Deployment
- **As a** developer
- **I want to** provision cloud resources, configure development environment, and setup automated deployment
- **So that** the application has a complete foundation from development to production

**Acceptance Criteria:**
- Cloud project is created with necessary APIs enabled (database, storage, task queue)
- Database instance is provisioned and accessible
- Object storage bucket is configured
- Application runs in a container
- CI/CD pipeline builds and deploys container automatically
- Environment variables are managed securely
- Health checks are configured
- Development environment can connect to all services

**Estimated Story Points:** 13

---

## Story 2: Integrate AI Services (Files, Vector Stores, Responses API)
- **As a** developer
- **I want to** integrate with the AI provider's complete API suite
- **So that** the application can upload documents, perform vector search, and generate content

**Acceptance Criteria:**
- API credentials are configured securely
- File upload to vector store is functional
- Vector store creation and management works
- Responses API integration for content generation works
- Error handling for API failures is implemented
- File IDs are tracked and associated with database records

**Estimated Story Points:** 8

---

## Story 3: Building-block Data Layer and PPTX Upload
- **As a** user
- **I want to** upload PowerPoint files that are stored with proper metadata
- **So that** I can create a library of reusable presentation modules

**Acceptance Criteria:**
- Database schema supports BuildingBlock, Placeholder, and ReferenceFile entities
- Relationships between entities are properly defined
- File upload accepts .pptx files only
- Files are stored in object storage with size limits enforced
- Upload progress is indicated to user
- Files can be retrieved and downloaded
- Timestamps (created_at, updated_at) are tracked

**Estimated Story Points:** 8

---

## Story 4: Placeholder Detection and Configuration
- **As a** user
- **I want to** automatically detect placeholders in my PowerPoint and configure each one
- **So that** I can specify which placeholders are manual vs AI-generated

**Acceptance Criteria:**
- System detects all `{{placeholder_name}}` patterns in uploaded slides
- Detected placeholders are extracted and listed
- Duplicate placeholders are identified (same placeholder used multiple times)
- For each placeholder, user can select: Manual or AI
- For AI placeholders, user can enter a prompt
- Form validates that all placeholders are configured
- Changes are saved to database

**Estimated Story Points:** 13

---

## Story 5: Building-block Management UI (List, Create, Edit)
- **As a** user
- **I want to** view, create, and edit building-blocks with full configuration
- **So that** I can manage my content library effectively

**Acceptance Criteria:**
- List view displays: title, category, number of placeholders, created date
- List can be filtered by category and sorted by title or date
- "Add Building-block" button navigates to create form
- Create/Edit form includes: title, category, description fields
- Detected placeholders are listed in a table
- User can upload multiple reference documents (PDF, DOCX, TXT)
- Reference files are uploaded to AI provider's vector store
- Upload status is visible to user
- Files can be removed from building-block

**Estimated Story Points:** 13

---

## Story 6: Presentation Data Layer and Creation Form
- **As a** user
- **I want to** create a new presentation by providing context and uploading documents
- **So that** AI can generate audience-appropriate content

**Acceptance Criteria:**
- Database schema supports Presentation, ContextDocument, ManualInput, GeneratedFile entities
- Relationships to BuildingBlock are properly defined
- Status field supports: draft, generating, completed, error
- Form includes: title, description, target audience fields
- User can upload optional context documents (PDF, DOCX, TXT)
- Context documents are uploaded to AI provider's vector store
- Context document references are stored with presentation

**Estimated Story Points:** 8

---

## Story 7: Building-block Selection and Manual Placeholder Input
- **As a** user
- **I want to** select building-blocks and fill in manual placeholders
- **So that** I can assemble and customize my presentation

**Acceptance Criteria:**
- All available building-blocks are displayed (title, category)
- User can select multiple building-blocks via checkboxes
- Selection is saved with presentation
- Form dynamically shows only manual placeholders from selected building-blocks
- Each placeholder displays: name, building-block source, input field
- Form validates required fields
- Input values are saved with presentation
- User can proceed to generate presentation

**Estimated Story Points:** 8

---

## Story 8: PPTX Merge and Placeholder Replacement Engine
- **As a** system
- **I need to** merge building-block slides and fill all placeholders
- **So that** a complete presentation file is created

**Acceptance Criteria:**
- Slides from all selected building-blocks are merged in order
- Original formatting and layouts are preserved
- Manual placeholder values are inserted into presentation slides
- AI-generated content is inserted into presentation slides
- Merged file is created and stored
- Placeholders not found show clear error message

**Estimated Story Points:** 13

---

## Story 9: AI Content Generation with Context
- **As a** system
- **I need to** generate AI content using vector search on both building-block and presentation documents
- **So that** placeholder content is factual and audience-appropriate

**Acceptance Criteria:**
- AI queries use building-block reference documents for factual content
- AI queries use presentation context documents for audience adaptation
- AI respects the prompt specified for each placeholder
- Target audience context influences tone and style
- Generated content is appropriate length for slides
- Errors in AI generation are logged and reported
- Fallback behavior defined for generation failures

**Estimated Story Points:** 13

---

## Story 10: Asynchronous Generation and Status Tracking
- **As a** system
- **I need to** generate presentations in the background with status updates
- **So that** users don't experience timeouts and can track progress

**Acceptance Criteria:**
- Generation task is queued when user clicks "Generate"
- User sees confirmation that generation has started
- Presentation status updates: draft → generating → completed
- User can navigate away and return later
- Generating presentations show status in list view
- Errors update status to "error" with descriptive message
- Generated .pptx file is available for download

**Estimated Story Points:** 8

---

## Story 11: Presentation List, Download, and Regeneration
- **As a** user
- **I want to** view all presentations, download completed ones, and edit/regenerate existing presentations
- **So that** I can access and refine my generated materials

**Acceptance Criteria:**
- List displays: title, target audience, status, created date
- Completed presentations show "Download" button
- Download delivers .pptx file
- Failed presentations show error message
- User can access edit view from presentation list
- Edit view pre-fills all previous selections and inputs
- User can modify any aspect (building-blocks, placeholders, context)
- Regeneration queues new generation task
- Original presentation is preserved until new one completes

**Estimated Story Points:** 8

---

## Story 12: Authentication
- **As a** user
- **I want** secure login and session management
- **So that** only I can access my building-blocks and presentations

**Acceptance Criteria:**
- Login/logout functionality works
- Passwords are hashed and stored securely
- Sessions are managed properly
- Users can only access their own data

**Estimated Story Points:** 5

---

## Story 13: Error Handling and UI Polish
- **As a** user
- **I want** clear error messages and responsive UI interactions
- **So that** the application is user-friendly and provides good feedback

**Acceptance Criteria:**
- Form submissions show loading indicators
- File uploads show progress
- Dynamic form updates work without page reload
- Form validation shows specific field errors
- File upload errors explain what's wrong (size, type, etc.)
- AI generation failures show helpful messages
- Error messages display inline
- Success messages confirm actions
- 404 and 500 error pages are user-friendly

**Estimated Story Points:** 8

---

## Summary

**Total Stories:** 13
**Total Story Points:** 134
**Estimated Timeline:** 8-10 weeks for solo developer (assuming 2-week sprints, ~13-17 points per sprint)

---

## Implementation Order Recommendation

**Sprint 1 (Weeks 1-2):** Story 1, Story 2
**Sprint 2 (Weeks 3-4):** Story 3, Story 4, Story 12
**Sprint 3 (Weeks 5-6):** Story 5, Story 6
**Sprint 4 (Weeks 7-8):** Story 7, Story 8, Story 9
**Sprint 5 (Weeks 9-10):** Story 10, Story 11, Story 13

---

## Notes

- Total 13 stories with 134 story points
- Stories represent logical "vertical slices" of functionality
- Each story delivers tangible value when completed
- Authentication moved to Sprint 2 for early security setup
- Testing/Documentation removed - should be integrated into each story's Definition of Done

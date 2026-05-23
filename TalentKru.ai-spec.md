**TalentKru.ai – Functional & Technical Requirements Specification**

**1. Purpose and Scope**

TalentKru.ai (also referred to as TalentKru) is a hiring enablement platform that streamlines candidate screening, interviewing, and hiring decisions using AI-assisted workflows, structured data collection, and rich interview analytics.

The system aims to:

* Improve signal quality beyond AI-generated, keyword-stuffed resumes by collecting structured, self-reported experience and skills, and by standardizing interview feedback.
* Provide recruiters, hiring managers, and HR with explainable, data-driven recommendations, dashboards, interview analytics, and interviewer leaderboards.
* Maintain strong privacy, auditability, and compliance around candidate data, interview journeys, and hiring outcomes.
* Support multi-tenancy so multiple client organizations can be onboarded, each with white-label branding and organization-specific configuration.
* Support multi-language UI where labels are populated from language bundles rather than hardcoded.

The scope of this document covers:

* Functional requirements for all user roles and candidate-facing flows.
* Data model and entity relationships.
* Workflow logic for questionnaires, interview journeys, AI-based matching, and interview analytics.
* Non-functional requirements and constraints for the Python FastAPI backend, React Native UI, and agentic capabilities built on Google ADT and SKILLs.

---

**2. System Context and Actors**

**2.1 Core Technology Stack**

* Backend: Python FastAPI REST API.
* Frontend: React Native mobile/web app for recruiters, hiring managers, interviewers, HR, and administrators.
* Candidate Portal: React Native web/mobile (or RN Web) front-end for candidate questionnaires and availability/schedule dashboard.
* Agentic Layer: Google ADT (Agent Developer Tools) and SKILLs for orchestrating:
  * Resume ingestion and parsing.
  * Semantic skill extraction and candidate/profile embedding.
  * AI-driven matching, scoring, and explanation generation.
  * Dynamic questionnaire selection and follow-up question generation (future capability).
  * AI-assisted behavioral interview feedback summarization from pasted transcripts.
* Storage:
  * Relational database (e.g., PostgreSQL) with pgvector or equivalent for semantic search.
  * Object storage (e.g., S3) for raw resumes and other documents.
  * Supports horizontal sharding at the organization level for multi-tenancy.
* Email Infrastructure: SMTP or transactional email provider (e.g., SES, SendGrid) invoked from backend or NotificationAgent.
* Configuration: .env file in project root containing keys and feature flags.

**2.2 User Roles and Actors**

* **Candidate**
  * Receives a unique URL to access the candidate portal (questionnaires, availability, schedule).
  * Authenticates by entering their registered email.
  * Fills out, saves drafts, and submits questionnaires.
  * Inputs and updates availability for recruiter screen, manager screen, and loop interviews.
  * Views the status of each application (APPLIED, IN_PROGRESS, COMPLETE) and the interview schedule once confirmed.

* **Recruiter**
  * Uploads resumes and initiates candidate entries.
  * Creates job requisition records linked to external HR system IDs.
  * Searches candidate database and associates candidates with requisitions.
  * Uses AI suggestions to identify suitable candidates.
  * Coordinates early-stage scheduling (e.g., recruiter screens) using candidate availability data.

* **Hiring Manager**
  * Reviews candidates associated with requisitions they own (and sub-teams recursively).
  * Triggers and reviews AI-based candidate matches.
  * Schedules and manages ManagerScreen and LoopInterview stages.
  * Submits manager interview feedback and decides next steps for candidates.

* **Committee Member**
  * Views interviewer feedback for positions associated with the hiring committee they are part of.
  * May include the Hiring Manager by default, based on organization-level configuration.
  * Adds confidential notes visible only to other committee members.
  * Recommends hiring decisions based on feedback.

* **HR Manager**
  * Views hiring and interview status for the departments they are responsible for.
  * Participates in the hiring committee.
  * Updates interview journey status after decisions are made (e.g., OfferExtended, OfferAccepted, Rejected).
  * Oversees onboarding milestones and ensures interviewers are credited appropriately.

* **Interviewer**
  * Defines their interview roles and types (e.g., technical, behavioral, system design, panel).
  * Sets preferences: Availability windows (weekdays & time), maximum interviews per day, maximum interviews per week.
  * Views open interview slots based on candidate availability and signs up for interviews, or is directly invited to specific InterviewSlots.
  * Receives interview invitations and can Accept or Decline each invitation.
  * Has their responses (Accepted/Declined) and attendance (Attended/NoShow) captured for reporting and leaderboards.
  * Views their upcoming interview schedule and past interviews.
  * Submits structured feedback after interviews, including behavioral interviews.
  * Optionally pastes transcription text from Google Meet or Zoom into the feedback form to generate an AI-assisted behavioral feedback draft.
  * Receives notifications when a candidate they interviewed is hired (OfferAccepted/JoinedCompany) and when the candidate’s start date is reached.

* **Administrator**
  * Manages users, roles, and access within the organization.
  * Configures domains, skill taxonomies, and questionnaires.
  * Manages organization-level settings (branding, white-labeling, email templates, feature flags).
  * Generates and exports reports (candidate funnel, interviewer leaderboards, questionnaire completion, etc.).

* **Super Administrator**
  * Has administrator privileges across all organizations.
  * Manages system-level settings (multi-tenant configuration, global feature flags, AI provider configuration).
  * Creates, activates, and deactivates client organizations; sends invitations to client administrators.
  * Manages base role & privilege templates used when onboarding new client organizations.

* **System / AI Agents**
  * ResumeIngestionAgent.
  * MatchingAgent.
  * QuestionnaireOrchestratorAgent.
  * NotificationAgent (for email and in-app notification workflows).
  * BehavioralFeedbackAgent (for generating behavioral interview feedback drafts from transcripts).

---

**3. High-Level Architecture**

**3.1 Logical Components**

* **API Gateway / Backend (FastAPI)**
  * Auth & RBAC module.
  * User & Role Management.
  * Candidate Management.
  * Resume Ingestion & Parsing Orchestration.
  * Job Requisition & Interview Journey Management.
  * InterviewSlot, scheduling, and interviewer response tracking.
  * Questionnaire & Response Management.
  * Candidate Portal & Availability Management.
  * Domain/Skill Taxonomy Management.
  * AI Matching & Scoring Endpoints.
  * Reporting Endpoints (funnel, questionnaires, interviewer leaderboards).

* **Agentic Orchestration Layer (Google ADT & SKILLs)**
  * Provides long-running, multi-step workflows with tool-using agents.
  * Implements skills for parsing, embedding, semantic search, explanation generation, and behavioral feedback summarization.

* **Frontends (React Native)**
  * Internal app for recruiters, hiring managers, interviewers, HR, and admins.
  * Candidate-facing portal for questionnaires, availability, and status views.

* **Data Layer**
  * Relational database with pgvector or equivalent for embeddings.
  * Object storage for resumes and artifacts.

**3.2 Deployment and Integration Constraints**

* All backend services are built as FastAPI applications behind a common API gateway or load balancer.
* Authentication integrates with corporate identity (e.g., SSO/OAuth2) for internal users; candidates use token link + email verification.
* .env configuration controls:
  * Storage backend (S3 vs filesystem) for resume files.
  * Encryption keys for sensitive join tables.
  * Flags for including full questionnaire responses in emails.
  * AI provider endpoints, model names, and vector index configuration.

---

**4. Functional Requirements – User and Role Management**

**4.1 User Entity and Roles**

Each user has:

* UserID (PK, UUID or numeric).
* Email (unique, required).
* GivenName, LastName.
* Status (Active, Inactive, Locked, etc.).
* ManagerUserID (FK to User for org hierarchy).
* OrganizationID (for multi-tenancy).
* Audit fields: CreatedAt, UpdatedAt, DeletedAt, CreatedBy, UpdatedBy, DeletedBy.

Roles:

* Administrator.
* Recruiter.
* HiringManager.
* CommitteeMember.
* HRManager.
* Interviewer.
* SuperAdministrator.

Users and roles are linked via a many-to-many UserRole table.

**4.2 Administrator Capabilities**

Admins can:

* Create, update, deactivate users within their organization.
* Link each user to a manager to establish the org tree.
* Assign and revoke one or more roles per user.
* Configure branding and white-labeling settings (company name, logo, terms & conditions, etc.).
* Generate reports (candidate status, journey funnels, requisition pipeline, questionnaire completion, interviewer leaderboards, etc.).

Admin UI:

* User list with filters (role, status, manager, department).
* Detail view showing assigned roles, manager chain, last login, and audit trail.

Super Admin UI:

* System-level settings and configuration.
* Create new client organizations and send invitation emails to client administrators.
* Apply predefined role & privilege templates to new organizations.
* Activate/deactivate client organizations.

**4.3 Authorization Model**

* RBAC enforced at API level (FastAPI dependencies/middleware).
* Only Administrators manage users and roles for their organization.
* Only Recruiters create candidates and job requisitions.
* Only Hiring Managers and Recruiters move InterviewJourneys forward in designated stages.
* Candidate portal endpoints restricted to anonymous token + email-based sessions.
* Hiring Managers or Recruiters can invite new Interviewers via email to join the system.

---

**5. Functional Requirements – Candidate and Resume Management**

**5.1 Candidate Entity**

Core fields:

* CandidateID (PK).
* OrganizationID (FK).
* FirstName, LastName.
* PreferredName (optional).
* Email (unique per organization; used for portal auth).
* PrimaryPhone, AlternatePhone.
* Country, State.
* GlobalStatus: Active (default), Interviewing, Expired, Ineligible, Deleted.
* Audit fields.

Business rules:

* New candidate defaults to Active.
* If candidate has at least one active InterviewJourney (non-terminal), GlobalStatus is Interviewing.
* A daily job sets Expired when no active InterviewJourney and no profile updates for 90 days.
* Ineligible is manually set with a required IneligibilityReason.
* Deleted is logical deletion; record retained for audit but hidden from default search and matching.

**5.2 Resume Ingestion Workflow**

Trigger: Recruiter uploads a candidate’s resume (PDF or DOC/DOCX) and provides a JobRequisitionID.

Workflow:

1. Recruiter selects file and enters/selects JobRequisitionID via UI.
2. FastAPI validates file and stores it in S3 or filesystem.
3. A Resume record is persisted:
   * ResumeID (PK).
   * CandidateID (optional initially).
   * StorageLocation, MimeType, FileName, UploadedByUserID, timestamps.
4. Backend invokes ResumeIngestionAgent via Google ADT:
   * Agent downloads file, parses content (name, email, phone, location, job history).
   * Writes structured fields and ResumeTextSegments to DB for embedding.
5. Backend displays parsed data in an editable form.
6. Recruiter confirms:
   * If candidate with same email exists, recruiter can link to existing candidate or explicitly create a duplicate.
   * Candidate and CandidateJobHistory records are created/updated.
7. CandidateRequisitionLink associates the candidate with the specified JobRequisition.

**5.3 Resume Update and Versioning**

* Recruiters can upload new resume versions for the same candidate and edit internal structured fields.
* System maintains:
  * Multiple Resume records per candidate with timestamps and IsPrimary flag.
  * Edit audit trail on candidate fields and job history.

**5.4 Candidate Search**

* Search supports:
  * Case-insensitive search on partial first name, last name, or email.
  * Filter by GlobalStatus and attributes (location, domain, skills).
  * Optional full-text search across resume text embeddings.

**5.5 Interviewer Role Model**

* Interviewers are Users with the Interviewer role.
* Key settings:
  * Interview types they are willing to conduct (technical, behavioral, design, panel).
  * Availability windows (day-of-week/time ranges) by timezone.
  * MaxInterviewsPerDay, MaxInterviewsPerWeek.
* Availability is taken into account when offering InterviewSlots for sign-up or when auto-scheduling.

**5.6 Super Administrator Roles**

* Super Administrators:
  * Manage organizations, default configurations, and system-wide limits.
  * Configure AI providers, vector DB connections, and global feature flags.
  * Access cross-org reporting for internal platform operations (not client data, unless explicitly allowed with separate role).

---

**6. Functional Requirements – Interview Journey and Stages**

**6.1 InterviewJourney Entity**

Represents the lifecycle of a candidate for a specific JobRequisition.

Fields:

* InterviewJourneyID (PK).
* JourneyPublicID (10-character random alphanumeric string, non-guessable).
* CandidateID (FK).
* JobRequisitionID (FK).
* CurrentStage (enum).
* CurrentStageStatus (sub-status).
* OverallStatus (mirror or high-level status).
* OfferDecision fields (e.g., OfferExtendedAt, OfferAcceptedAt).
* StartDate (candidate’s confirmed start date, optional).
* Audit fields.

Stage values (examples):

* Sourced.
* RecruiterScreen.
* ManagerScreen (sub-status: Scheduled, InProgress, Complete).
* LoopInterview (with multiple child InterviewSlots; sub-status on each slot).
* PanelReview (Scheduled, InProgress, Complete).
* Rejected.
* OfferPending.
* OfferExtended.
* OfferDeclined.
* OfferAccepted.
* Withdrawn.

**6.2 Stage Transitions and Audit Trail**

* Every stage or sub-status change creates an InterviewJourneyStageHistory record:
  * StageHistoryID (PK).
  * InterviewJourneyID (FK).
  * FromStage, ToStage.
  * FromStatus, ToStatus.
  * ChangedByUserID.
  * ChangedAt.
  * Comments/justification (optional).

* Only authorized roles perform transitions:
  * Recruiter: early-stage transitions and some transitions to Rejected.
  * Hiring Manager: ManagerScreen, LoopInterview, PanelReview, OfferPending, OfferExtended, Rejected.
  * HR Manager: OfferAccepted, Withdrawn, OfferDeclined, and onboarding-related updates.

**6.3 Manager and Loop Interviews**

For stages that involve discrete interviews (ManagerScreen, LoopInterview, PanelReview):

* **InterviewSlot** entity:
  * InterviewSlotID (PK).
  * InterviewJourneyID (FK).
  * Type (Manager, Technical, Behavioral, Panel, etc.).
  * ScheduledStart, ScheduledEnd.
  * Timezone.
  * Status (Scheduled, InProgress, Complete, Cancelled).
  * InvitationStatus (Pending, Accepted, Declined).
  * AttendanceStatus (Unknown, Attended, NoShow).
  * InterviewerUserID.
  * FeedbackID (FK to feedback entity).
  * CreatedByUserID, audit fields.

* Business rules:
  * Only interviewers who have not exceeded MaxInterviewsPerDay/Week may be assigned or allowed to sign up for new slots.
  * InvitationStatus must be updated when an interviewer accepts or declines.
  * AttendanceStatus is captured post-interview (Attended/NoShow), either automatically via calendar integration or manually by recruiter/hiring manager.

**6.4 AI-Assisted Behavioral Interview Feedback**

* For behavioral interview types:
  * Interviewer can paste transcript text from Zoom/Google Meet into a transcription input field.
  * BehavioralFeedbackAgent:
    * Summarizes key behavioral signals (STAR, competencies).
    * Proposes a structured draft feedback (ratings + narrative notes).
  * Draft feedback is stored as a BehavioralFeedbackDraft linked to the InterviewSlot.
  * Interviewer can edit, refine, and then submit final feedback.
  * Once submitted, feedback becomes read-only; the transcript text is stored or discarded according to data retention policy.

**6.5 Candidate Global Status Synchronization**

* When an InterviewJourney is created and in active stages, Candidate.GlobalStatus is set to Interviewing.
* When all journeys for a candidate are in terminal states (Rejected, OfferDeclined, OfferAccepted, Withdrawn), Candidate.GlobalStatus may revert to Active or Expired based on recency.

**6.6 Candidate–Journey Link Privacy**

* CandidateJourneyLink maps Candidate to InterviewJourney:
  * CandidateJourneyLinkID (PK).
  * CandidateID (FK).
  * InterviewJourneyID (FK).
* When an InterviewJourney reaches OfferExtended (or higher), join values must be encrypted using an encryption key from .env.
* Encryption strategy:
  * Encrypt CandidateID and/or InterviewJourneyID or store an encrypted blob of the pairing.
  * Application uses the key from .env to decrypt for authorized audits.

---

**7. Functional Requirements – Job Requisitions**

**7.1 JobRequisition Entity**

Fields:

* JobRequisitionID (PK).
* ExternalRequisitionID (HR system ID).
* OrganizationID (FK).
* Title, Department, Location.
* HiringManagerUserID (FK).
* Status (Open, OnHold, Closed, Cancelled).
* Description (rich text/markdown).
* Domain and Skill requirements (see Section 8).
* Audit fields.

Features:

* Recruiters create JobRequisitions referencing external HR IDs.
* Hiring Managers view requisitions they own and those in reporting subtree.
* Hiring Managers can search for unassigned candidates and attach them to open requisitions.

**7.2 Hiring Manager Dashboard**

* Shows:
  * Candidates associated with their requisitions, especially those in ManagerScreen or requiring review.
  * Candidates with STATUS: HIRING_MGR_REVIEW surfaced prominently.
* For each candidate/requisition:
  * MatchScore (from AI engine).
  * Current stage and next actions (e.g., LOOP_INTERVIEW, REJECT, ON_HOLD).
* May include aggregated interview stats (e.g., number of completed interviews, no-show counts).

---

**8. Functional Requirements – Domain & Skillset Architecture**

(Keep as in original, with minor language tightening)

* Domain, Skill, CandidateSkill, RequisitionRequiredSkill entities as previously defined.
* Standardized proficiency scale (1–5) used for both CandidateSkill and RequisitionRequiredSkill.
* AI matching interprets these values to compute skill fit.

---

**9. Functional Requirements – AI-Driven Candidate Matching**

(As previously defined, referencing MatchingAgent, CandidateRequisitionMatch, MatchScore, and explanation generation. No major changes other than naming the product TalentKru.ai.)

---

**10. Functional Requirements – Questionnaire & Candidate Portal**

**10.1 Questionnaire Entity and Design**

(As previously defined: Questionnaire, Question, question types, metadata, etc.)

**10.2 Many-to-Many Requisition Mapping**

(As previously defined: JobRequisitionQuestionnaire bridge, IsRequired, Priority/Order.)

**10.3 Candidate Questionnaire Responses – Global Ledger**

(As previously defined: CandidateQuestionnaireResponse, CandidateQuestionnaireAnswer, with status transitions Incomplete → Draft → Submitted.)

**10.4 Candidate Portal Unique URL**

* System generates a unique portal token per candidate:
  * CandidatePortalTokenID (PK).
  * CandidateID (FK).
  * Token (random, URL-safe string).
  * ExpiresAt, IsActive, audit fields.

* Authentication:
  * Candidate clicks URL with token.
  * Backend validates token (existence, active, not expired).
  * Candidate enters email, which must match Candidate.Email.
  * On match, session is established (JWT or server-side session).

* Security:
  * Tokens must be non-guessable and long enough to resist brute-force attacks.
  * Portal routes must not leak patterns that enable token enumeration.

**10.5 Dynamic Dashboard View – Questionnaires**

* After authentication, landing page:
  1. Resolves active Job Requisitions via CandidateRequisitionLink and InterviewJourney.
  2. Derives required Questionnaires from JobRequisitionQuestionnaire.
  3. For each Questionnaire, joins with CandidateQuestionnaireResponse to derive status (Submitted, Draft, Incomplete).
* UI:
  * Lists questionnaires with status badges.
  * Allows editing Draft/Incomplete; Submitted are read-only.

**10.6 Draft and Submission Behavior**

* Draft: candidate can save partial progress; autosave recommended.
* Submit: candidate confirms submission; responses become read-only.

**10.7 Confirmation Email**

* After submission, NotificationAgent sends confirmation email.
* Config flag determines whether full responses are included.

**10.8 Candidate Availability & Interview Schedule Dashboard**

* The candidate portal must expose an “Availability & Schedule” section.
* Availability:
  * Candidate can provide availability slots for:
    * RecruiterScreen.
    * ManagerScreen.
    * LoopInterview.
  * Availability is captured as time ranges (date, start time, end time, timezone) and tagged by interview type.
  * Candidate can update or revoke future availability slots.
* Scheduling:
  * Once an interview is scheduled, the candidate’s dashboard shows:
    * Date/time, duration, and timezone.
    * Interview type (RecruiterScreen, ManagerScreen, LoopInterview).
    * Interviewer name(s).
    * Status (Scheduled, Completed, Cancelled).
  * Candidate can see upcoming and past interviews per requisition.
* Business rules:
  * Scheduling logic should respect both candidate availability and interviewer constraints (MaxInterviewsPerDay/Week).
  * When schedules change (time updated, interview cancelled), the dashboard must reflect changes in near real-time.

---

**11. Additional Functional Requirements – Role-Specific Flows**

**11.1 Hiring Manager Flows**

(As previously defined: search candidates, associate unassigned candidates, view dashboards, schedule ManagerScreen, move candidates to LoopInterview/Rejected/OnHold, submit feedback.)

**11.2 Recruiter Flows**

(As previously defined: create requisitions, upload/parse resumes, edit data, associate candidates, trigger AI matching, view AI-ranked candidates, coordinate early-stage scheduling using candidate availability.)

**11.3 Administrator Flows**

* Manage domains and skills (create/update, deprecate).
* Manage questionnaires and questions, ensuring per-domain coverage.
* Reporting:
  * Candidate funnel metrics by domain, skill, and requisition.
  * Questionnaire completion rates.
  * Time-in-stage for InterviewJourneys.
  * Interviewer analytics:
    * Interviews conducted per interviewer (by type, stage).
    * No-show counts and rates.
    * Leaderboards for last 30/60 days, showing top N interviewers by number of completed interviews, with filters by organization, department, role, and interview type.

**11.4 Interviewer Flows**

* Manage personal availability and interview preferences.
* Browse and sign up for eligible interview slots.
* Accept or Decline invitations for specific InterviewSlots.
* View personal interview schedule (upcoming and past).
* Submit structured feedback; optionally paste transcript and generate AI-based behavioral feedback drafts before final submission.
* Receive notifications when:
  * A candidate they interviewed transitions to OfferAccepted.
  * The candidate’s StartDate is reached (JoinedCompany notification).

---

**12. Data Model Summary**

Core tables (as in original spec, plus new ones where needed):

* User, Role, UserRole.
* Candidate, CandidateJobHistory.
* Resume.
* InterviewJourney, InterviewJourneyStageHistory.
* InterviewSlot.
* InterviewFeedback, BehavioralFeedbackDraft (or equivalent feedback tables).
* JobRequisition.
* CandidateRequisitionLink.
* CandidateJourneyLink (encrypted mapping).
* Domain, Skill, CandidateSkill, RequisitionRequiredSkill.
* Questionnaire, Question, JobRequisitionQuestionnaire.
* CandidateQuestionnaireResponse, CandidateQuestionnaireAnswer.
* CandidatePortalToken.
* CandidateRequisitionMatch.
* CandidateAvailabilitySlot (new): captures candidate-provided availability, including type (RecruiterScreen/ManagerScreen/LoopInterview).
* InterviewerPreference (new/extended): stores max interviews per day/week and allowed interview types.

All tables must include audit fields: CreatedAt, UpdatedAt, DeletedAt, CreatedBy, UpdatedBy, DeletedBy.

---

**13. API Design – High-Level Endpoints**

**13.1 Authentication & Users**

* POST /auth/login (internal users).
* GET /users (Admin only).
* POST /users (Admin only).
* PATCH /users/{id} (Admin only).
* GET /roles.
* POST /users/{id}/roles.

**13.2 Candidates**

* POST /candidates.
* GET /candidates (filters: name/email/status).
* GET /candidates/{id}.
* PATCH /candidates/{id}.

**13.3 Resumes**

* POST /candidates/{id}/resumes or /resumes/import.
* GET /candidates/{id}/resumes.
* GET /resumes/{id}.
* PATCH /resumes/{id}.

**13.4 Job Requisitions**

* POST /requisitions.
* GET /requisitions (filters: manager, status, domain).
* GET /requisitions/{id}.
* PATCH /requisitions/{id}.
* POST /requisitions/{id}/candidates/{candidateId}.

**13.5 Interview Journeys & Interviews**

* POST /journeys (candidate + requisition).
* GET /journeys (filters: candidate/requisition/stage).
* GET /journeys/{id}.
* POST /journeys/{id}/stage-transitions.
* GET /journeys/{id}/stage-history.
* POST /journeys/{id}/interviews (create InterviewSlot).
* PATCH /interviews/{id} (update status, invitationStatus, attendanceStatus, times).
* POST /interviews/{id}/invite (send invite to interviewer).
* POST /interviews/{id}/respond (interviewer Accept/Decline).
* POST /interviews/{id}/feedback (submit structured feedback).
* POST /interviews/{id}/behavioral-feedback-draft (submit transcript; triggers BehavioralFeedbackAgent).
* GET /interviews/{id}/feedback (view feedback; subject to role permissions).

**13.6 Domains, Skills, Matching**

* GET /domains, POST /domains.
* GET /skills, POST /skills.
* POST /requisitions/{id}/required-skills.
* GET /requisitions/{id}/matches (AI-ranked results).
* POST /requisitions/{id}/matches/recompute.

**13.7 Questionnaires and Responses**

* GET /questionnaires, POST /questionnaires.
* GET /questionnaires/{id}.
* POST /questionnaires/{id}/questions.
* POST /requisitions/{id}/questionnaires.

Candidate portal endpoints:

* GET /portal/{token} – validate and return portal metadata.
* POST /portal/{token}/verify-email – complete auth.
* GET /portal/questionnaires – list questionnaires and statuses.
* GET /portal/questionnaires/{questionnaireId} – fetch questions and answers.
* POST /portal/questionnaires/{questionnaireId}/save-draft.
* POST /portal/questionnaires/{questionnaireId}/submit.
* GET /portal/availability – list candidate’s availability slots.
* POST /portal/availability – create/update candidate availability.
* GET /portal/schedule – list upcoming and past interviews for the candidate.

**13.8 Reporting**

* GET /reports/candidate-funnel.
* GET /reports/requisition-summary.
* GET /reports/questionnaire-completion.
* GET /reports/interviewer-stats – returns interview counts, no-shows, breakdown by type.
* GET /reports/interviewer-leaderboard – parameters:
  * periodDays (e.g., 30 or 60).
  * topN (e.g., 10, 20).
  * filters (organization, department, role, interviewType).

---

**14. Agentic Workflows (Google ADT & SKILLs)**

**14.1 ResumeIngestionAgent**

(As previously defined: orchestrates parsing, skill extraction, embedding, error handling.)

**14.2 MatchingAgent**

(As previously defined: requisition embedding, vector search, eligibility filtering, MatchScore & explanation generation.)

**14.3 QuestionnaireOrchestratorAgent (Optional/Extended)**

(As previously defined: determines union of required questionnaires, generates CandidateQuestionnaireResponse entries, optionally follows up with dynamic questions.)

**14.4 NotificationAgent**

Responsibilities:

* Send emails and in-app notifications:
  * Candidate questionnaire invitations with unique URL.
  * Questionnaire submission confirmations.
  * Internal notifications (e.g., candidate moves to specific stage).
  * Interview invitations to interviewers.
  * Reminders for upcoming interviews (candidate and interviewer).
  * Notifications to interviewers when:
    * A candidate they interviewed moves to OfferAccepted.
    * The candidate’s StartDate is reached (JoinedCompany).
* Respect feature flags (.env) for including full responses and controlling notification behavior.

**14.5 BehavioralFeedbackAgent**

Responsibilities:

* Accept transcript text from interviewers for specific InterviewSlots.
* Generate:
  * Structured behavioral competency ratings (e.g., ownership, communication, problem solving).
  * Narrative summary using frameworks such as STAR.
  * Highlighted strengths and risks.
* Return an editable draft feedback payload that is persisted as BehavioralFeedbackDraft.
* Handle failures gracefully (surface a clear error and allow manual feedback entry).

---

**15. Non-Functional Requirements**

**15.1 Security and Privacy**

* All internal APIs secured via authenticated requests (JWT or OAuth2).
* Candidate PII stored securely; encryption at rest for sensitive fields.
* CandidateJourneyLink encryption as specified.
* Tokens for candidate portal must be long, random, and revocable.
* Rate-limiting on public-facing endpoints.
* Detailed audit logging for:
  * Stage transitions.
  * Changes to candidate records.
  * Role and user management.
  * InterviewSlot changes (creation, time changes, invitation responses, attendance updates).
  * AI agent calls (resume parsing, matching, behavioral feedback).

**15.2 Performance and Scalability**

* Resume parsing, matching, and AI feedback generation should be asynchronous to avoid blocking UI.
* UI must indicate processing state and show partial information as available.
* Vector search and key reports (including interviewer leaderboards) should have acceptable latency for interactive use (e.g., < 500 ms on typical dataset sizes, with caching where possible).

**15.3 Observability**

* Logging for key workflows (resume ingestion, matching, questionnaire submission, interview scheduling, AI feedback generation).
* Metrics:
  * Number of resumes parsed.
  * Match computation durations.
  * Questionnaire completion rates.
  * Error rates for external AI calls.
  * Interview volume by stage and type.
  * No-show rates by interviewer and department.
* Distributed tracing for cross-service workflows via Google ADT.

**15.4 Configuration and Environment Management**

* .env parameters (examples):
  * STORAGE_BACKEND (s3|filesystem).
  * RESUME_BUCKET_NAME.
  * ENCRYPTION_KEY (for CandidateJourneyLink).
  * INCLUDE_QR_RESPONSES_IN_EMAIL (bool).
  * PORTAL_TOKEN_TTL_DAYS (default 7).
  * AI model identifiers and endpoints.
  * INTERVIEW_LEADERBOARD_DEFAULT_PERIOD_DAYS (e.g., 30).
* Config must never be hard-coded.

---

**16. UX and Security Notes for Candidate URLs**

(As previously defined: non-guessable URLs, no pattern leakage, token validation & revocation, rejection of expired or invalid tokens.)

---

**17. Open Questions / Implementation Decisions**

* Exact mapping between proficiency labels and numeric values.
* Vector DB choice (pgvector vs hosted vector store).
* Real-time vs batch matching (e.g., nightly recomputation vs on-change triggers).
* Degree and style of explanation detail for AI recommendations and behavioral feedback, and how to mitigate bias/hallucination.
* Data retention policies for:
  * Deleted candidates.
  * Interview transcripts and BehavioralFeedbackDraft content.
  * Long-term storage of encrypted CandidateJourneyLink records.
* How strictly to enforce calendar integration vs manual attendance updates for no-show tracking.

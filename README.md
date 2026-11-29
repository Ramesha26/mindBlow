# MindBloom – Computer-Based Learning Tool for Students with Intellectual Disabilities 🌻

MindBloom is a compassionate, responsive, and accessible browser-based web application tailored for special schools and developmental education programs. It provides specialized learning tools across four core pillars: **Basic Academics**, **Communication & AAC (Augmentative and Alternative Communication)**, **Social Skills & Emotional Regulation**, and **Daily Living Activities (ADLs)**.

---

## 🌟 Key Capabilities & Features

### 1. Student Learning Portal
- **Child-Friendly & Sensory-Safe UI**: Calming pastel color palette (`theme-calm`), zero neon flashing, rounded cards (`rounded-3xl`/`rounded-4xl`), and minimal sensory clutter.
- **"Bloom the Mascot Helper"**: Cheerful sunflower guide providing gentle verbal instructions and positive encouragement.
- **Audio Read-Aloud & Web Speech TTS**: Every heading, instruction, card, and social story features a tap-to-listen button with adjustable speech rates (0.75x, 0.85x, 1.0x).
- **Interactive AAC Picture Voice Board**:
  - PECS-style symbol communication cards across core wants, drinks/snacks, feelings, and social phrases.
  - Dynamic **Sentence Strip Builder**: students tap cards (e.g. `[I WANT] + [WATER] + [PLEASE]`), then press **Speak Sentence** to read aloud via voice synthesis.
  - Ability for teachers to add custom individualized communication cards.
- **Daily Living Skills & Visual Task Analysis**:
  - Step-by-step sequential checklists for **Brushing Teeth**, **20-Second Handwashing Hero** (with interactive bubble countdown timer), and **Backpack Packing Checklist**.
- **Social Stories & Emotion Recognition**:
  - Interactive feeling faces (Happy, Calm, Sad, Frustrated, Surprised) with emotion descriptions.
  - Visual social stories (e.g., *Taking Turns on the Playground*).
- **Interactive Educational Games**:
  - **Card Memory Match**: Shape and object identification with positive audio feedback.
  - **Color Basket Sorting**: Visual sorting into Red, Blue, and Yellow baskets.
  - **Sound & Object Identification Quiz**: Listening to sound clues (*Woof woof*, *Fire Engine siren*) and identifying matching objects.
- **Star Jar & Rewards**:
  - Star Jar with celebratory confetti fireworks (`canvas-confetti`) and Web Audio musical chimes.
  - Virtual sticker album with unlockable badges.
  - **Printable Certificate of Achievement** for classroom framing or sharing with parents.
- **Sensory Calming Space**:
  - Built-in 4-second animated sensory breathing bubble (*Breathe in, Hold, Breathe out, Rest*) for de-escalation during moments of distress.

### 2. Teacher Caseload & IEP Dashboard
- **Individualized Education Program (IEP) Goal Tracker**:
  - Measurable goal tracking with baseline scores, target scores, and current mastery percentages.
  - Filter by domain and status (*In Progress*, *Mastered*, *Introduced*, *Needs Review*).
  - Quick adjustment sliders and accommodation notes.
- **Student Roster & Sensory Profiles**:
  - Configurable sensory accommodations: Auditory Sensitivity (*Low*, *Medium*, *High*), Visual Environment (*Calm*, *High Contrast*, *Vibrant*), Text-to-Speech requirement flag, and Motor Touch Support (minimum 56px touch zones).
- **Behavior & Mood Observation Logging**:
  - Track student mood (*Happy*, *Calm*, *Anxious*, *Tired*, *Frustrated*), sensory regulation state (*Regulated*, *Seeking*, *Avoiding*, *Overwhelmed*), and engagement levels.
- **Printable IEP Progress Reports**:
  - Clean, official clinical summary report with IEP benchmarks, observation history, and signature lines for multidisciplinary team meetings.
- **Lesson Studio**:
  - Create and edit lessons with objectives, instructional text, supported activity types, questions, answer keys, categories, and difficulty.
  - Attach validated images and recorded audio, and configure narration, contrast, motor, distraction, and hint accommodations.
  - Preview student-facing content, save drafts, publish or unpublish lessons, and archive older content.
  - Save reusable lesson templates; templates and unpublished lessons are hidden from students.
- **Assignment Manager**:
  - Assign one or more published lessons to selected students or classrooms.
  - Set optional start and due dates, priority, completion expectations, and short teacher instructions.
  - Review each learner's ready, in-progress, or completed status; edit, cancel, or reassign activities.
  - Optionally send quiet in-app notices for new assignments and teacher updates.
  - Due dates are for planning only; students can start or continue practicing after a due date.
- **Learning Progress**:
  - Record lesson starts and completions, practice activity starts and completions, each submitted correct or incorrect response, attempt number, and hint use.
  - Student progress views use clear completion counts and response summaries; teacher profiles compare activity results by date and repeated attempts.
  - Completion is not treated as mastery, and response counts are not used to make medical or psychological classifications.
  - Elapsed time is not collected. In Supabase mode, progress writes require a live connection; there is no offline queue or automatic sync.

### 3. Administrator Portal
- **School overview**: See school-scoped counts for active students, staff, classrooms, published lessons, and recent learning activity.
- **Users and access**: Create one-time school invitations, manage staff roles through authorized database functions, assign students to classrooms, and activate or deactivate accounts with confirmations and audit records. Administrator rights cannot be set through profile fields.
- **Teacher, classroom, and lesson management**: Organize classrooms and lead teachers, review student rosters, and manage school lesson publishing and availability.
- **School usage reports**: Review aggregate 30-day activity and completion counts. School-level CSV and print exports contain summary counts only and are audited.
- **School configuration**: Set school branding, accessibility defaults, observation and report-export privacy rules, and a learning-data retention target; review the read-only school audit history.
- **Retention limitation**: The retention setting records the school's policy target but does not automatically delete data. Configure and verify deletion schedules separately with the database administrator.

### 4. Accessibility & Inclusivity Bar (Always Available)
- **Text Size Adjuster**: Normal (`16px`), Large (`18px`), Extra Large (`21px`).
- **Dyslexia-Friendly Font Toggle**: Enhances letter spacing, word spacing, and line height for dyslexic learners.
- **Theme Switcher**:
  - **Calm Pastel** (Default, soothing light tones)
  - **High Contrast** (WCAG AAA high-contrast black & yellow)
  - **Soft Dark** (Low glare for light-sensitive students)
- **Zero-Distraction Focus Mode**: Hides extraneous headers and banners for students who get easily overwhelmed.
- **Motor Touch Support**: Enlarges all buttons and touch targets to 56px–64px for students with fine motor challenges.
- **Reduced Motion (WCAG 2.2.2 & 2.3.3)**: Completely turns off animations, bouncing, spinning, and confetti bursts.
- **Untimed Activities Mode (Special Ed Standard)**: Enabled by default to eliminate test anxiety and countdown stress, with optional practice timers for routine mastery.
- **Persistent Settings**: All accessibility selections automatically persist in `localStorage` across page navigation and browser sessions.
- **Configurable spoken instructions**: Lesson and label read-aloud controls use the browser's built-in SpeechSynthesis API with replay, pause, stop, voice mute, and an adjustable 0.6×–1.2× speech rate. Speech never starts automatically when a page opens, and no voice recordings or speech data are sent to a service.
- **School language preferences**: Administrators can enable English, Kannada, and Hindi choices for their school. Student and teacher preferences are saved; until translations are reviewed and added to the dictionary, visible content and spoken instructions remain in English with an explanatory notice. Critical safety instructions are not automatically translated.
- **Graceful fallback**: Readable lesson text and accessible controls remain available when speech synthesis is muted or unsupported by the browser.

---

## 🎨 Consistent Reusable Design System

MindBloom includes a dedicated accessible UI component library under [`src/components/ui/`](file:///c:/Users/rames/OneDrive/Desktop/manju/src/components/ui/):

1. **`Button`**: Tactile, minimum 48px touch targets (auto-expands to 56px–64px with motor support), high-contrast text, focus ring (`:focus-visible`), icon slots with text labels, accessible loading spinner, and reduced-motion support.
2. **`Card`**: Rounded tactile container (`rounded-3xl` / `rounded-4xl`), high-contrast border styling, semantic `article` / `section` element support, and calm pastel tinting.
3. **`PageHeader`**: Consistent top layout with prominent **Home** and **Back** buttons, short readable instructions, category badges, and embedded `AudioButton` for full auditory narration.
4. **`AudioButton`**: Tap-to-listen button integrating the Web Speech API with rate controls, active state visualization, screen-reader announcements, and harmonious harmonic prompt chimes.
5. **`ProgressBar`**: Semantic HTML progress indicator (`role="progressbar"`, `aria-valuenow`, `aria-valuemin`, `aria-valuemax`, visible percentage) that respects reduced-motion settings.
6. **`AccessibleModal`**: Accessible dialog (`role="dialog"`, `aria-modal="true"`) with keyboard focus trap (`Tab`, `Shift+Tab`), `Escape` key listener, focus restoration, backdrop dismiss, and visible Close button with icon + text.
7. **`LoadingState`**: Non-flashing polite loading indicator (`aria-live="polite"`) with soothing language and spin suppression under reduced motion.
8. **`EmptyState`**: Friendly zero-data visual prompt with simple words, supportive mascot emoji, and prominent retry / action button.
9. **`FeedbackMessage`**: Accessible alert and status banner (`role="alert"` / `role="status"`, `aria-live`) for success, error, warning, and info states with retry actions and speech playback.

---

## 🛠️ Architecture & Tech Stack

- **Framework**: React 18, TypeScript, Vite
- **Styling**: Tailwind CSS with custom special-education color tokens (`bloom`, `skycalm`, `sunshine`, `lavender`)
- **Icons**: Lucide React
- **Audio & Speech**: HTML5 Web Speech API (speechSynthesis) + Web Audio API (real-time pleasant harmonic chimes without external mp3 dependencies)
- **Gamification**: `canvas-confetti` fireworks
- **Database & Backend**: **Supabase** (PostgreSQL, Row Level Security, Storage buckets, Auth), with a local demo-data mode that does not synchronize with Supabase.
- **Slow-connection support**: Route-level code splitting, system-font fallbacks, lazy lesson images, and a small installable app shell reduce initial network work. The service worker caches only the app shell, stylesheet, manifest, and icon; it does not cache lesson content, school records, sign-in data, or progress.

---

## Supabase database setup and security

The ordered migrations in `supabase/migrations/` define the database and require PostgreSQL 15 or newer. `202611170000_baseline.sql` contains the legacy app schema; it is **not production-secure by itself**. The following migrations add tenant isolation, school administration, bulk account controls, synchronized, audited role and account workflows, and validated school language preferences. Do not expose a project to users until every ordered migration has completed successfully. `src/supabase/schema.sql` is a pointer for older setup links, not a standalone schema.

### Apply to a new Supabase project

1. Create a project at [supabase.com](https://supabase.com) and install the Supabase CLI separately.
2. Link the repository and apply the ordered migrations:
   ```powershell
   supabase link --project-ref YOUR_PROJECT_REF
   supabase db push
   ```
   Alternatively, run every SQL file in `supabase/migrations/` in filename order in the Supabase SQL Editor.
3. Keep the application unavailable to users until all migrations complete. The baseline intentionally retains legacy policies until the production hardening migration is complete.
4. Configure only the project URL and public anon/publishable key in `.env`:
   ```env
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-public-anon-key
   ```
   The frontend key is public by design; row-level security is mandatory. **Never put a service-role key, database password, or invitation signing secret in `VITE_*` variables or frontend code.** `.env` files are ignored by Git.
5. Apply [rls_roles.sql](./supabase/tests/rls_roles.sql) to a disposable database after migrations. It creates fake test identities and rolls them back.

For an existing deployment whose baseline was previously run in the SQL Editor, back up the database, review the tenant backfill mapping, mark `202611170000` as already applied with `supabase migration repair --status applied 202611170000`, then run `supabase db push` to apply the remaining migrations. Alternatively, apply every unapplied migration in filename order in the SQL Editor. Existing profiles, classrooms, assignments, and content are initially assigned to the migration's `MindBloom School` tenant; verify this is correct before production use.

### Data model and authorization

- `schools`, `user_roles`, `profiles`, `classrooms` (also exposed through the `classes` compatibility view), `teacher_class_assignments`, and `student_class_memberships` establish tenant scope.
- `user_roles` is the authoritative role assignment. `profiles.role` and the profile's classroom fields are compatibility projections. Role, school, class, and account-state changes cannot be made through ordinary profile updates.
- `learning_categories`, `lessons`, `lesson_contents`, and `activities` store reusable learning content. `lesson_content_blocks` and `lesson_questions` are read views over the canonical `lesson_contents` document.
- `lesson_assignments` and `assignment_notifications` are school-scoped with tenant-matching foreign keys.
- `learning_plans` and `iep_goals` store teacher-directed plans/goals. `teacher_observations`, `student_rewards`, and append-only `audit_logs` store sensitive staff records.
- `learning_activity_events` remains the canonical append-only progress/attempt history. `activity_attempts` and `lesson_progress` are RLS-invoker views derived from those events, not duplicate writable stores. Legacy `student_progress` is read-only for authenticated clients.
- UUIDs, foreign keys, checks, unique constraints, indexes, and timestamps are applied in the baseline and hardening migration. RLS is enabled on sensitive tables; teachers are limited to assigned classrooms and their students, students to their own records and published or assigned lessons, and administrators to their own school.

### Initial school administrator and staff onboarding

The production auth trigger does not trust user-supplied role metadata. New auth users start as pending accounts; teacher self-registration, client-side first-admin setup, and PIN lookup from client-readable profile rows are disabled in Supabase mode.

1. Create the initial auth user through the trusted Supabase dashboard or a server-side provisioning service.
2. As the database owner, create the school and grant its first admin role. Replace the email and school details with values provided by the school:
   ```sql
   DO $$
   DECLARE
     school uuid;
     admin_user uuid;
   BEGIN
     INSERT INTO public.schools (name, external_identifier)
     VALUES ('School name supplied by the school', NULL)
     RETURNING id INTO school;

     SELECT id INTO admin_user
     FROM auth.users
     WHERE lower(email) = lower('admin@example.invalid');
     IF admin_user IS NULL THEN
       RAISE EXCEPTION 'Create the initial auth user before provisioning the school admin.';
     END IF;

     INSERT INTO public.user_roles (profile_id, school_id, role)
     VALUES (admin_user, school, 'admin');
   END $$;
   ```
3. A school admin can call `create_school_invitation(email, role)` from a trusted staff workflow and securely deliver the returned one-time token to the matching email account. The invited user must call `accept_school_invitation(token)` after authenticating. Create class-teacher assignments and student-class memberships through an authorized provisioning workflow.
4. Production student PIN authentication and student account provisioning require a trusted server/edge function with rate limiting and secure credential handling. Do not query or expose PINs through a public client key. Those workflows are not implemented by this frontend.

### Database policy tests and operational notes

Run the role-isolation test against a disposable migrated Supabase/PostgreSQL database, not production:
```powershell
psql "$env:DATABASE_URL" -v ON_ERROR_STOP=1 -f supabase/tests/rls_roles.sql
```
The test checks teacher class/student scope, student privacy and assigned-draft access, school-admin tenant boundaries, learning-plan persistence, and validated/idempotent progress recording. A local PostgreSQL/Supabase instance or configured project is required; the repository build does not execute database policies.

The `mindbloom-assets` Storage bucket is private. The migration replaces Storage object policies with lesson-scoped rules for this app bucket. New draft uploads use the authenticated uploader's ID in the object path and remain visible only to that uploader until the lesson is saved. Configure bucket limits and allowed MIME types in Supabase Storage as an additional control. A school-specific service-role key is never used by the browser.

The compatibility `profiles.role`, `profiles.classroom_id`, `classrooms.teacher_id`, legacy progress fields, and `iep_goals` naming are retained because existing UI code depends on them. Membership and role tables are authoritative; database triggers keep legacy fields synchronized where applicable. Progress report views are derived from events.

The local browser fallback can save lesson text and structure, but image and audio uploads require configured Supabase Storage. Media is checked for file extension, MIME type, file signature, size, and staff permissions before upload. Local sample learner records use generic demo labels and fictional values only; never add real student information to sample or test data.

The same schema installs the assignment tables and authorization-checked RPCs for creating, editing, cancelling, reassigning, starting, and completing assignment batches, as well as dismissing notifications. Class assignments expand to individual student records. A unique active student/lesson constraint makes retries safe, and each student can read only their own active assignments and notifications. Teachers and administrators can review only assignments they created. Configure authenticated teacher/student profiles and classroom membership before using the live assignment manager. Assignment dates never block access to a lesson.

Lesson progress is stored as append-only, idempotent events in `learning_activity_events`. Apply both ordered migrations in `supabase/migrations/` before using progress tracking with Supabase. Students can read only their own history; a teacher can review events only for students in classrooms assigned to them, while administrators can review all student progress. A database function verifies submitted answer IDs and correctness against published or assigned lesson content, assigns response accuracy server-side, and checks practice completion before accepting lesson completion. Each validated lesson completion grants one fixed, server-managed reward per student and lesson; clients cannot choose reward amounts or update reward totals directly. A response attempt is persisted before feedback is shown, and failed saves are reported so the learner can retry. In Supabase mode, a disconnected client does not queue or claim to save progress offline.

### Slow or unreliable internet

The application can be installed from the browser's install option where supported. Its service worker stores only the generic offline page, app shell, stylesheet, manifest, and application icon. It does not cache authenticated responses, credentials, school/student records, lesson content, media, or learning progress. Offline use is therefore limited to the static offline notice; this release does not provide offline lesson playback or a progress-sync queue.

An in-app connectivity banner appears when the browser reports a network change. Read-only lesson list and dashboard load failures provide a retry action, and a failed page chunk or lesson image/audio provides a friendly retry or readable/speech fallback. The online indicator reflects the browser's connection signal, not guaranteed access to Supabase.

Signing in, password recovery, loading school accounts/classes/settings/reports, fetching cloud lessons or attachments, saving lesson and assessment progress, and uploading media require a working connection to the configured Supabase services. Progress writes are never queued or replayed offline; after reconnecting, retry a failed action yourself. A page refresh while offline shows the generic offline notice and does not restore a signed-in session or student records.

Teacher and administrator reports use stored lesson activity events for lesson starts/completions, activity completions, and response counts; stored goal records supply the current goal status. Filters include authorized student/class, subject, and date range. Individual reports may include authorized teacher observations, while class summaries omit observations. CSV exports use the active filters and are protected by the staff-only report routes; reports can also be printed or saved to PDF using the browser's print dialog. No PDF-generation library is configured. Trend views state when fewer than two dates contain activity, and the report does not infer historical goal status, mastery, or missing values. School identifiers are omitted unless the school provides them.

---

## 🚀 Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Start Development Server
```bash
npm run dev
```

### 3. Production Build
```bash
npm run build
```

---

## Local demo personas
The local-storage demo includes sample student and staff personas for development only. These fictional demo accounts and local credentials are not production authentication. Supabase mode requires provisioned school profiles; client-side demo sign-in, teacher self-registration, initial admin setup, and PIN lookups are disabled or require a trusted server-side workflow.

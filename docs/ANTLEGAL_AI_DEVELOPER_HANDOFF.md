# AntLegal + DocuMind: developer/AI handoff

Prepared: 29 December 2026. This file is safe to share with the next development AI: it contains no credentials, tokens, environment values or private case records.

## Start here, next AI

Continue the existing AntLegal application and its integrated DocuMind drafting workspace. Do not rebuild the application, repeat the full repository analysis, or replace the established workflows. Read the relevant instructions and reports, inspect the current code, and make focused changes with tests. Ask the user which feature/bug to continue; the most recent task was optimizing repeated Drafting PDF downloads, and that fix is already committed locally.

Never infer production deployment from a local commit. Never expose environment contents, credentials, authorization headers, database dumps, signed storage URLs or real case records. Never enable paid eCourts requests, deploy, or send messages without authorization. Use synthetic fixtures and isolated test databases.

## 1. Repositories and current snapshot

Keep these repositories as sibling directories on the new laptop; some browser tests deliberately resolve tools from the neighboring DocuMind installation:

```text
AntLegal/
  LawFirmManagementApplicationApp/   # AntLegal Git repository
    backend/                       # Django REST APIs and database models
    frontend/                      # Next.js portal
    docs/                          # Feature reports and this handoff
    deploy/                        # Deployment helper/tests
  Document-Mindmap/                 # Separate DocuMind Git repository
    apps/mobile/                   # PDF/drafting frontend
    packages/domain/               # Shared domain/workspace types
    docs/
```

The production DocuMind checkout has a different directory name (`~/document-mindmap-mobile`); that does not change the local sibling layout above.

Verified at the start of this handoff:

- AntLegal branch: `main`.
- AntLegal HEAD: `d80cd1f` — `fixed drafting loading time`.
- Recent history: `9f631b4` — sharing/LiquidText hierarchy; `eabec43` — advocate case editing; merge commits may appear between them.
- AntLegal working tree was clean before creating this handoff.
- DocuMind branch: `main`; HEAD `af34949` (`push`), preceding commit `3356564` (`push`). Its working tree was clean.
- Verify `git status --short` and `git log -5 --oneline` again; commits can advance after this file is written.
- This handoff file itself must be committed/pushed or copied to the other laptop.

AntLegal remote repository: `https://github.com/bmahakud/LawFirmManagementApplicationApp`. Obtain the DocuMind repository URL through the user's normal Git access; do not guess it or embed credentials in URLs.

## 2. Stack and local setup

AntLegal frontend declares Next.js **16.2.1**, React **19.2.4**, TypeScript and Tailwind 4. Backend requirements pin Django **4.2.11**, Django REST Framework **3.14.0**, and use PostgreSQL in development/production. `backend/myproject/settings_test.py` supplies isolated in-memory SQLite for focused tests.

DocuMind is an npm-workspaces project using Next.js/React, PDF.js, pdf-lib, and browser-local Tesseract OCR. Its mobile package declares Next.js `^15.0.0`; use the lockfile for the resolved version, not the range as an exact installed version. Its root declares Node `>=20.11.1`. The user's existing deployment workflow uses Node 20; use `nvm install 20` / `nvm use 20` and the repository lockfiles.

On the new laptop:

1. Clone both repositories into the sibling layout above and check out the intended commits/branch.
2. Transfer required `.env` files privately, or rebuild them from example files using authorized values. Do not put secrets in Git or this handoff.
3. Set up a **local** PostgreSQL database. Do not point development or tests at production. A production database dump is not required to develop these fixes; use synthetic fixtures.
4. Create the backend virtual environment at `backend/venv`, since existing scripts use that path. Python 3.11 matches the current CI setup; install the project's requirements and any documented OS libraries needed by PDF rendering.

Example local commands, after private environment/database configuration:

```bash
# AntLegal repository root
python3.11 -m venv backend/venv
source backend/venv/bin/activate
pip install -r backend/requirements.txt
python backend/manage.py check
python backend/manage.py migrate
python backend/manage.py runserver 127.0.0.1:8000

# Another terminal, AntLegal frontend directory
nvm use 20
npm ci
npm run dev

# Another terminal, DocuMind repository root
nvm use 20
npm ci
npm run dev --workspace @workspace/mobile -- --port 3001
```

Typical local services: AntLegal frontend `localhost:3000`, backend `127.0.0.1:8000`, DocuMind `localhost:3001`. Match origins and the backend's CORS/CSRF/host settings in the private environment.

Read `frontend/AGENTS.md` before frontend edits. It explicitly requires reading relevant Next.js guidance under `frontend/node_modules/next/dist/docs/`; do not assume this Next.js version behaves like older releases. Discover any additional applicable instructions on the new checkout.

### Environment rules

- Backend: `backend/.env`; example `backend/.env.example`.
- Frontend: machine-specific ignored `.env.local` and/or `.env.production.local`; example `frontend/.env.production.example`. A tracked `frontend/.env.production` also exists: inspect variable *names/configuration* carefully and keep private credentials out of it.
- DocuMind: configure its own environment independently; consult its current documentation and code.
- Frontend API endpoints belong in **`frontend/lib/api.ts`**, referenced through `API.*`. Do not scatter endpoint literals through components.
- Backend-only provider keys stay in backend environment settings. Never use `NEXT_PUBLIC_*` for secrets.
- Relevant frontend configuration names include `NEXT_PUBLIC_API_BASE_URL`, `NEXT_PUBLIC_DOCU_MIND_URL`, and server-only `ANTLEGAL_BACKEND_ORIGIN`.
- Relevant backend groups include `DB_*`, Django secret/hosts/CORS/CSRF settings, storage settings, and `ECOURTSINDIA_API_KEY`, `ECOURTSINDIA_BASE_URL`, `ECOURTSINDIA_ENABLED`.
- OTP test mode has historically been intentionally retained by the user; do not change it as part of unrelated work.
- `frontend/.env.local` and generated `frontend/next-env.d.ts` were recently removed from Git tracking. Keep local files; Next.js regenerates its type file. Do not recommit either file.

## 3. Product and authorization rules

Roles include platform owner, Super Admin/firm owner (`super_admin`), branch Admin (`admin`), Advocate, Paralegal and Client. URL prefixes use `/super-admin`, `/firm-admin`, `/advocate`, etc.; backend role strings use underscores where applicable.

The shared permission source is **`backend/cases/access.py`**. Current rules supersede older reports that described assigned advocates as view-only:

- Case creator/legacy recognized owner has `manage` access, including permission management and deletion.
- An active **assigned advocate** can view **and edit** that case in their active firm, even when an Admin or Super Admin created it. Assignment does not transfer ownership/sharing-management/deletion rights.
- Super Admin has default view access to firm Advocate-created and Admin-created cases.
- A branch Admin has default view access to Advocate-created cases under the implemented branch hierarchy; unrelated branch users do not get access.
- Super Admin-created cases remain restricted unless ownership, explicit assignment or sharing grants allow another user in.
- Clients have no implicit access just because they are the case's client. Explicit sharing is required.
- Explicit view/comment/edit sharing, active memberships, current firm and tenant isolation still apply.
- Reassignment removes the old advocate's assignment-derived access; a separate valid explicit grant may still remain.
- Editors can use version history; viewers/commenters must not receive editing controls.

Do not implement these rules only in the UI. Listing, direct detail requests, document writes, drafting operations, client selections and assignments must agree on the backend.

## 4. Recent CRM and case fixes

Report: **`docs/CRM_ASSIGNMENT_AND_CASE_VISIBILITY.md`**.

Important paths:

- `backend/cases/access.py`: `assigned_cases`, `default_case_access`, `case_access`, `visible_cases`, `editable_cases`.
- `backend/clients/lead_scope.py`: authorized lead handlers and client validation.
- `backend/clients/views.py`: Lead creation/update/list/conversion and assignment options.
- `backend/clients/serializers.py`: lead serialization.
- `frontend/components/platform/CrmLeadPipeline.tsx`: reused CRM UI.
- `frontend/app/(platform)/super-admin/crm/page.tsx` and existing Admin/Advocate CRM pages.
- `frontend/components/platform/CaseAddForm.tsx`, `CaseWorkspace.tsx`, `CaseViewEditForm.tsx`.
- `frontend/lib/case-metadata.ts`: shared New Case/CRM completion metadata rules.

Implemented:

- Super Admin CRM: self or authorized firm advocate as handler.
- Admin CRM: self or authorized advocate from their branch.
- Advocate CRM: self only.
- `GET /api/leads/assignment-options/` supplies scoped handlers and existing clients. Its frontend definition is in `api.ts`.
- Creation/update/conversion validate scope on the server. Conversion retains handler and branch.
- CRM loads all result pages rather than showing only the first API page.
- CRM conversion now preserves supplied court metadata and reuses Case serializer field types.
- New Case and CRM completion share court metadata validation and lifecycle-number normalization. CRM can defer completion; that does not mean all fields/financial workflows have been exhaustively unified.
- Official registration/diary numbers must remain separate from internal advocate references. Preserve leading zeros and unknown values.

## 5. One drafting screen, sharing and history

Reports: **`docs/UNIFIED_CASE_DRAFT_WORKSPACE.md`**, **`docs/DRAFT_LOADING_AND_EXCERPT_FIX.md`**.

AntLegal case drafting uses one shared server-backed DocuMind viewer from first opening onward. Do not reintroduce the old private-versus-shared pair of screens or duplicate version-history implementations.

Main AntLegal files:

- `frontend/components/platform/DocuMindIntegration.tsx`
- `frontend/components/platform/SharedDraftFrame.tsx`
- `frontend/components/platform/AnnotationShareDialog.tsx`
- `frontend/lib/annotation-shares.ts`
- `backend/documents/views_annotation_shares.py`
- `backend/documents/models_annotation_shares.py`
- `backend/documents/shared_versions.py`
- `backend/documents/excerpt_assets.py`

Main DocuMind files:

- `apps/mobile/src/components/pdf/SharedDraftViewer.tsx`
- `apps/mobile/src/components/DocumentViewer.tsx`
- `apps/mobile/src/lib/shared-draft-bridge.ts`

The iframe bridge validates origin/source and forwards authenticated requests through AntLegal. DocuMind and AntLegal are deployed on separate domains/servers; do not assume shared cookies or browser storage across origins.

`POST /api/documents/annotation-shares/ensure-case-draft/` prepares/reuses the canonical draft under existing case access, without adding recipients or publishing new permissions.

Sharing panel behavior:

- Shows effective default access, not only explicit recipient records.
- Assigned advocate appears automatically as **Can edit (default)** with assignment as the source; do not require adding them again.
- Default hierarchy viewers also appear. Existing-access users are excluded from the add-person picker.
- Historical lower explicit grants must not mask assignment-based edit access or duplicate rows.
- Include workspace/annotations automatically. Do not restore the “Include current workspace” or “Update shared copy” checkboxes.
- Saved workspace updates synchronize to authorized users without another Share click.

History behavior:

- `PdfSharedVersion` stores server-saved history with known author/time/revision metadata.
- No raw node IDs/JSON/developer diffs should be exposed as the user-facing change summary.
- Version naming and restoration controls belong inside the selected version row.
- Restoration creates a new saved revision; it must not delete older versions.
- Historical unknown authors must remain honestly labelled; overwritten pre-tracking history cannot be reconstructed.

Expired excerpt image URLs are renewed through authorized backend transport helpers. Do not persist expiring signed URLs as permanent identity or make private storage public to fix 403s.

## 6. Latest completed task: repeated Drafting PDF loading

Commit **`d80cd1f`**. Detailed report: **`docs/DRAFT_PDF_CACHE.md`**.

Cause: shared Drafting downloaded the protected PDF on every iframe opening, bypassing the existing document cache; certain route/tab changes also remounted the viewer.

Current implementation:

- `frontend/lib/shared-draft-pdf.ts` revalidates live access/detail, then reuses the existing private PDF cache by `pdf_revision` and case scope.
- `frontend/lib/document-session-cache.ts` / `document-cache-storage.ts` provide bounded memory + IndexedDB caching (128 MiB limit).
- Normal refresh/reopening can reuse bytes. Workspace/annotation revision changes do not invalidate an unchanged PDF.
- A genuine PDF revision change downloads fresh bytes. Missing revision metadata bypasses reuse.
- Logout, account/firm changes and authorization failures retain private-cache clearing/isolation.
- Transfers use fresh ArrayBuffers so an iframe cannot detach the cached data.
- `DocuMindIntegration` remains the same component when its canonical shared-draft ID is added to the URL.
- `CaseWorkspace` keeps Drafting mounted when switching sections after first opening, scoped to the current case.

Limits: first downloads, new filing-pack revisions, eviction/oversized files, and new iframe PDF.js parsing/rendering still take time. No measured production speed guarantee was made. Changing workspace layout should not invalidate PDF bytes; actually reordering/recompiling filing-pack pages must fetch the changed PDF.

Latest verification:

- Eight document-cache unit tests passed.
- Actual parent bridge/cache Chrome test passed using a simulated DocuMind iframe and synthetic PDF: reopen/refresh, stable route handoff, workspace-only revisions, changed PDF versions, concurrent downloads, revoked access, session isolation and missing-revision safety.
- Existing real PDF.js document-preview cache browser regression passed.
- TypeScript passed.
- These tests did not measure production network speed or prove every live two-server interaction.
- Latest cache task changed AntLegal frontend only: no migration, new dependency or DocuMind deployment required.

## 7. eCourts integration baseline

Read `docs/ANTLEGAL_ECOURTS_PHASE2.md` through `PHASE6.md` and relevant integration analysis before changing this module. Do not repeat the entire analysis.

Existing design includes parser/manual capture, configurable providers, preview/import sessions, confirmation, provenance, duplicate identities and user-triggered refresh. Important backend models are `CourtImportSession`, `CaseCourtIdentity`, `CaseCourtProvenance`, and the existing `Case`.

Main paths:

- `backend/cases/court_import/`
- `frontend/components/platform/ECourtsImportWizard.tsx`
- `frontend/lib/api.ts` and the existing case details/import-edit components.

Important rules:

- CNR -> retrieve -> preview -> explicit import; client/team assignment can happen after import.
- Preserve complete original provider data in provenance and update the existing case when editing; do not create duplicates.
- Provider `registrationNumber` is the official case number; prefer `caseTypeRaw` for display. Do not substitute the provider's internal numeric `caseNumber`.
- Retain complete parties/counsel, available court data, hearing/order metadata and leading zeros.
- Keep manual capture as fallback. Never bypass CAPTCHA, guess official endpoints or use LexCRM's private API.
- Do not call paid APIs while testing; use sanitized existing fixtures/mocks.
- Past hearing dates/disposed cases must not create misleading future calendar events or fabricated hearing times.
- Maintain firm/solo duplicate scopes, atomic/idempotent confirmation, role/tenant/branch/subscription validation and existing manual creation.

## 8. OCR and court-document baseline

DocuMind report: **`Document-Mindmap/docs/DOCUMIND_MULTILINGUAL_OCR.md`**.

Automatic hybrid selection uses a usable native text layer when available, otherwise browser-local region OCR for English/Hindi/Odia. Users do not need a mandatory language picker or separate picture-selection action for the automatic path. Optional advanced OCR actions remain. OCR is not a full-document searchable-PDF rewrite or guaranteed handwriting recognition. Keep read-only/comment/editor behavior intact and do not upload regions to an unrelated external OCR service.

Court form/PDF work must preserve authenticated loading: protected HTML/PDF requests cannot be placed in an unauthenticated iframe/direct PDF URL without the established transport. Previous 401/406 handling, A4 preview/layout, growing party fields, and complete party-name display have been addressed in existing code; verify relevant tests before modifying those areas. Do not truncate imported parties or invent extra official data.

## 9. Production migration reconciliation: completed incident

Report: **`docs/DOCUMENT_MIGRATION_RECONCILIATION.md`**.

Production historically had eight already-applied but untracked document migration files. These were restored into Git with their original names/dependencies. `0031_alter_userdocument_document_type` restores the missing `personalized_document` and `court_form` choices; it does not rewrite stored documents or files.

The user supplied output confirming:

- Eight equivalent server migration files were backed up under the server's `~/deploy-backups/`.
- The repository fast-forwarded successfully.
- Django reported **No changes detected**.
- `documents.0031_alter_userdocument_document_type` applied **OK**.
- Gunicorn was subsequently confirmed **active**.

Do not repeat the one-time stash/reconciliation steps on a healthy server. Do not pop the old pre-deployment generated-file stash, delete applied migration history, fake migrations, or use `git reset --hard` as a generic deployment fix.

`deploy/update_code.py` compares equivalent Python migration definitions before backing up/reconciling collisions. Different definitions or tracked edits stop the update. Tests: `deploy/test_update_code.py` (five passed).

`.github/workflows/deploy.yml` now checks missing migrations before deployment; manual backend deploy scripts also check. Inspect workflows before pushing: this repository already has push-triggered deployment automation. A classic GitHub PAT needs workflow scope to push workflow-file changes; never print/request the token itself.

## 10. Deployment expectations

Production service locations reported by the user:

- AntLegal domain: `antlegal.anthemgt.com`; checkout `~/LawFirmManagementApplicationApp`; backend Gunicorn systemd service `gunicorn.service`; frontend PM2 process `lawfirm-frontend`.
- DocuMind domain: `mindmap.diracai.com`; separate server checkout `~/document-mindmap-mobile`; PM2 process `document-mobile`.

No SSH credentials are included. Local code status is not proof of production release status. The last task did not deploy the latest drafting-cache changes or measure live performance.

Normal future deployment order: commit/push code **and reviewed migrations** locally; server `git pull --ff-only`; update dependencies if needed; activate backend venv; run `makemigrations --check --dry-run` as a non-writing check, then `migrate`; collect static files as needed; rebuild the changed frontend; restart affected services; verify status and behavior. Never generate new migration files on production. Rebuild frontend environment changes before restarting: `NEXT_PUBLIC_*` values are baked into builds.

Do not use a generic existing deploy script blindly: inspect its current frontend build behavior, failure handling, backups, configured URLs and service names first. Do not delete unknown server folders, private environment files, dumps or migrations.

## 11. Focused test commands

From the AntLegal repository root:

```bash
backend/venv/bin/python backend/manage.py test \
  documents.test_annotation_shares clients.test_lead_roles \
  --settings=myproject.settings_test --noinput --verbosity 1

backend/venv/bin/python backend/manage.py test \
  documents.test_migration_history \
  --settings=myproject.settings_test --noinput

backend/venv/bin/python backend/manage.py makemigrations \
  --check --dry-run --settings=myproject.settings_test

python3 -m unittest discover -s deploy -p 'test_update_code.py'
```

The sharing/CRM run most recently passed 40 tests; the preceding assigned-advocate edit run passed 38 before two candidate-list tests were added. These are focused suites, not a claim that every repository test passed.

From `LawFirmManagementApplicationApp/frontend`:

```bash
./node_modules/.bin/tsc --noEmit --incremental false
node --import ../../Document-Mindmap/node_modules/tsx/dist/loader.mjs \
  --test tests/document-session-cache.test.ts
node tests/shared-draft-cache.browser.cjs
node tests/document-session-cache.browser.cjs
node tests/share-default-access.browser.cjs
```

Some tests import Playwright/esbuild/tsx from the sibling DocuMind installation and some default to a macOS Chrome executable. On another OS, use the documented Playwright browser installation, inspect the harness first, and adjust only platform-specific paths when needed. `tests/crm-lead-roles.browser.cjs` and `crm-case-details.browser.cjs` expect a local Next.js test server at port 3212 and mock the APIs.

Use isolated database settings and synthetic fixtures. Do not run arbitrary historical scripts against production. A browser harness with mocked APIs is not a complete live Django/DocuMind integration test; reports distinguish those outcomes.

## 12. Working style expected by the user

- Act on the requested task and test it; avoid unrelated refactors or repeated full-project analysis.
- Keep the established universal table/profile/forms design and role hierarchy.
- Keep endpoints in `api.ts` and deployment settings in environment configuration.
- Preserve documents, case provenance, shared annotations, comments and version history.
- Report the concrete cause, what changed, focused test results, migration requirements and which service needs deployment.
- Do not claim production is fixed unless its deployment and verification are confirmed.
- Before editing on the new laptop, identify current Git state and ask what task to continue. Do not reimplement already completed fixes from this history.

# ReUnite PRD: Offline Family Reunification Matching Engine

Hackathon build spec · v1.1 · 12 December 2026

Where section 14 (Amendments) differs from earlier sections, section 14 wins.

## 1. Summary

**ReUnite helps shelter volunteers find likely matches between missing-person reports and people registered at shelters, without internet and with or without photos.** It runs on one laptop. Volunteers use their phone browsers over a local Wi-Fi network. The system suggests matches and explains why. Humans verify and decide.

**Pitch:** “In a flood, many parents have no photo of their missing child. ReUnite matches on whatever they do have.”

**Assumptions:** 36 hours, a team of 3–4, one laptop, one router, 2–3 phones.

## 2. Problem

After floods in places like Nepal, families get separated across shelters.

- Internet and mobile networks may be down.
- Phones and family photos are often lost.
- Paper lists stay at one shelter and are hard to search.
- Names and villages get spelled differently, in Devanagari or Latin script.
- Young or distressed children may give only partial information.
- Publicly displaying children's photos and details invites false claims and trafficking.

## 3. Solution

| Feature | What it does | Why it matters |
| --- | --- | --- |
| Two record types | Registers **missing** and **found** persons with the same fields | Makes every pair comparable |
| Multi-signal matching | Scores face, name, village, age, marks and clothing | Works without a photo |
| Explainable results | Shows each signal's score and what is missing | Volunteers can judge the suggestion |
| Ask-next prompt | Suggests the most useful missing detail to collect | Turns a weak match into a stronger one |
| Fixed dropdowns | Colours, garments, mark type and body part are fixed choices | Avoids spelling and language mismatches |
| Shelter sync | Exports and imports a data bundle on a USB stick or phone | Connects shelters with no network |
| Safe handover | Requires verification and a second person | Stops a match from becoming an unsafe release |

ReUnite complements official tracing services such as the Red Cross Restoring Family Links program and local authorities. It does not replace them.

### Scope

**Must have:** registration, matching, explanation, review screen, volunteer login, audit log.

**Should have:** shelter sync, ask-next prompt, Nepali interface labels.

**Stretch:** voice notes for a human to listen to, printable tracing slip.

**Out of scope:** public search, cloud hosting, automatic identification, voice recognition, identification of deceased persons.

## 4. Users and main flows

- **Volunteer:** registers people and reviews matches.
- **Supervisor:** approves reunions and runs sync.
- **Family member:** gives details to a volunteer and never browses other people's records.

1. A volunteer creates a missing or found record.
2. The server immediately scores it against all records of the opposite type.
3. The volunteer sees up to 5 candidates with reasons.
4. The volunteer rejects a candidate or marks it for verification.
5. A supervisor verifies it and records the reunion.

## 5. Architecture

```
[Phone browser] --+
[Phone browser] --+-- local Wi-Fi (router, no internet)
[Phone browser] --+              |
                                 v
                  [Laptop: FastAPI server]
                    |-- Auth (PIN, roles)
                    |-- Records API --------> [SQLite + photo folder]
                    |-- Face service (YuNet detect -> SFace embed)
                    |-- Matching engine ----> [matches table]
                    |-- Review and audit
                    |-- Sync (export/import)
                                 |
                         USB stick / phone
                                 |
                                 v
                      [Other shelter's laptop]
```

**Request flow:** form submit → validate → save photo → detect face → create 128-number embedding → normalize text → score all opposite records → store candidates → show results.

All processing happens on the laptop. Phones need no app install.

## 6. What to use

| Layer | Choice | Notes |
| --- | --- | --- |
| Language | Python 3.11 | One language for API and matching |
| API | FastAPI + Uvicorn | Serves both API and web pages |
| Forms | python-multipart | Photo and form uploads |
| Database | SQLite | WAL mode, foreign keys on |
| Face detection | OpenCV below 5, `FaceDetectorYN` (YuNet) | MIT-licensed model |
| Face matching | OpenCV `FaceRecognizerSF` (SFace) | Apache-2.0-licensed model, runs on CPU |
| Fuzzy text | RapidFuzz | Name and village similarity |
| Transliteration | indic-transliteration | Devanagari to Latin, plus custom cleanup rules |
| Sync encryption | cryptography | No custom cryptography |
| Frontend | Jinja2, plain HTML, CSS, JavaScript | No build step, no CDN |
| Network | Travel router with WPA2 password | More dependable than a laptop hotspot |
| Tests | pytest, httpx | Covers scoring and API rules |

Model files from OpenCV Zoo: `face_detection_yunet_2023mar.onnx` and `face_recognition_sface_2021dec.onnx`. Download them and all Python packages **before** going offline. Check the file sizes, since a Git LFS pointer file is not a model.

Use `<input type="file" accept="image/*" capture="environment">` for photos. Live camera APIs and service workers need HTTPS on a local network address, and this input does not. Apply EXIF rotation and resize photos before face detection.

## 7. Data model

**person**

| Field | Type | Rule |
| --- | --- | --- |
| id | UUID | Primary key, stays the same across shelters |
| kind | `missing` or `found` | Required |
| shelter_id | text | Required |
| name_raw, name_norm | text | Optional |
| age_min, age_max | integer | Optional estimate range |
| gender | `female`, `male`, `other`, `unknown` | Default `unknown` |
| village_norm, ward | text, integer | Optional |
| clothing | JSON list of {colour, garment} | Optional |
| marks | JSON list of {type, body_part} | Optional |
| photo_path, embedding | text, blob | Optional |
| private_detail | text | Supervisor only; never shown in results |
| unaccompanied_minor | boolean | Display flag and last sort tie-break |
| status | `open`, `verifying`, `reunited` | Default `open` |
| updated_at | ISO 8601 | Used by sync |
| deleted_at | ISO 8601 | Set on a deletion tombstone |

**match:** id (UUID5 of the pair), missing_id, found_id, score, coverage, band, breakdown (JSON), decision (`pending`, `rejected`, `verifying`, `confirmed`), decided_by, confirmed_by, cp_officer_name, cp_approval_ref, updated_at.

**user:** id, name, pin_hash, role. **audit:** time, user_id, action, record_id.

## 8. Matching algorithm

The weights are starting values for the demo and are not validated on real disaster data.

| Signal | Weight | Score from 0 to 1 |
| --- | --- | --- |
| face | 0.40 | clamp((cosine − 0.20) / 0.30, 0, 1) |
| name | 0.20 | max(0, (RapidFuzz WRatio − 50) / 50) |
| village and ward | 0.15 | Same formula on village; multiply by 0.5 if both wards exist and differ |
| age | 0.10 | 1 if gap <= 1, else max(0, (5 − gap) / 4) |
| marks | 0.10 | 1 if type and body part match, 0.5 if only one matches |
| clothing | 0.05 | Best colour and garment overlap; 0.5 for colour or garment only |

```
present  = signals that both records have
coverage = sum(weight[s] for s in present)
if coverage == 0: skip pair
score    = sum(weight[s] * value[s] for s in present) / coverage
if one gender is male and the other female: score *= 0.5
round score and coverage to 2 decimals

High   : score >= 0.75 and coverage >= 0.60
Medium : score >= 0.60 and coverage >= 0.30
Low    : score >= 0.45 and coverage >= 0.20,
         or name value >= 0.90 (unless genders conflict or age value is 0)
Otherwise: hidden
Sort by band, then score, then coverage, then unaccompanied minor.
```

- **Age gap** is the distance between the two ranges, 0 if they overlap. A single bound means min = max.
- **Coverage** stops two matching facts from looking like certainty.
- **Missing data is ignored**, not counted as a mismatch.
- **“Other” in a fixed list is ignored**, because it means unlisted, not the same.
- **No hard filters** are used, because ages and genders can be recorded wrongly.
- **Ask next** shows the highest-weight field that only one record in the pair has.
- **Face similarity is a weak clue for children.** Photos may be old, blurry or muddy, and children's faces change. It never confirms identity. The SFace published same-person threshold is 0.363 and has not been validated here for children.

If zero or several faces are detected, ask for a retake or a face selection, and allow saving without a face.

**Fixed lists:** colour, garment, mark type and body part. Garments include kurta, kurta suruwal, daura suruwal, gunyu cholo, sari, lungi, dhoti, dhaka topi and school uniform. Every list ends with “other”.

## 9. API

| Method and path | Purpose | Role |
| --- | --- | --- |
| POST /login | Start a session | All |
| POST /logout | End a session | All |
| GET /persons | Search records | Volunteer |
| POST /persons | Create a record (multipart) and run matching | Volunteer |
| GET /persons/{id} | View a record | Volunteer |
| PATCH /persons/{id} | Update and re-run matching | Volunteer |
| DELETE /persons/{id} | Erase personal data, keep a tombstone | Supervisor |
| GET /persons/{id}/photo | Authenticated photo | Volunteer |
| GET /persons/{id}/matches | Top 5 with breakdown; `?include=rejected` shows rejected | Volunteer |
| POST /matches/{id}/decision | Reject or send to verification | Volunteer |
| POST /matches/{id}/confirm | Confirm reunion | Supervisor |
| GET /audit | Paged audit viewer | Supervisor |
| GET /sync/export | Download bundle | Supervisor |
| POST /sync/import | Merge bundle and re-match changed records | Supervisor |

HTML page routes serve the interface.

**Sync rules**

- Merge persons, match decisions and tombstones by id. The newer `updated_at` wins.
- Never automatically overwrite `confirmed` or `reunited`.
- A tombstone wins over any edit.
- Log every conflict and warn on future timestamps.
- Re-match only changed records.

## 10. Safety and privacy requirements

These are requirements, not optional polish.

- No public gallery and no family-facing search.
- A match never authorizes handover.
- Verification uses the private detail, family documents or trusted witnesses, and the child's own response in a calm setting.
- Confirm only a match in `verifying`, by a supervisor who did not send it there.
- For minors, confirmation also requires the child protection officer's name and approval reference.
- Every view, edit, export and decision is logged.
- Sync bundles are encrypted with a passphrase.
- Login uses a 6-digit PIN, with a 5-minute lock after 5 failures.
- Sessions use in-memory tokens in HttpOnly, SameSite=Strict cookies.
- Deletion erases personal data, photo and embedding. Automatic retention is out of scope for the hackathon.
- Use only consenting adult team members or synthetic faces in development and demos.

**Known limit:** plain HTTP on a password-protected router is acceptable for a demo only. A real deployment needs HTTPS, disk encryption and review by a child protection organization.

## 11. How to execute

### Instructions for the AI coding agent

- Build the milestones in order. Finish and test each one before the next.
- Do not add cloud services, external APIs or CDN links.
- Keep scoring in pure functions in `matching.py`.
- Keep weights and thresholds in `config.py`.
- Never return `private_detail` or embeddings in match responses.
- If a requirement is unclear, choose the safer option and record it in `DECISIONS.md`.

```
(project root)
  app/  main.py  config.py  db.py  auth.py  face.py
        normalize.py  matching.py  sync.py
        templates/  static/
  docs/  PRD.md
  models/   (not in git)
  data/     (not in git)
  scripts/  download_models.py
  tests/
  requirements.txt  README.md  DECISIONS.md
```

| Hours | Milestone | Done when |
| --- | --- | --- |
| 0–3 | Setup, models, database | Server opens on a phone with internet off |
| 3–10 | Registration and login | Records save with and without photos |
| 10–18 | Text matching | Acceptance tests 1–5 and 8 pass |
| 18–24 | Face service | Two photos of one adult produce a face score |
| 24–29 | Review screen and audit | Test 6 passes; breakdown visible |
| 29–33 | Sync | Test 7 passes; a record from instance A matches one on B |
| 33–36 | Freeze and rehearse | Demo runs twice without a fix |

**Team split:** backend and data; matching and face; phone interface; demo, testing and pitch.

**If time runs short:** cut Nepali labels, then ask-next, then sync.

### Acceptance tests

1. Same village and ward, compatible age, same red shirt, no photo or name: **Medium** (score 1.00, coverage 0.30).
2. Test 1 plus a matching name and mark: **High** (coverage 0.60).
3. Only age and gender match: hidden.
4. A missing photo does not lower the score.
5. “सीता” and “Sita” normalize to a name similarity of at least 0.90.
6. A volunteer cannot confirm a reunion.
7. Importing the same bundle twice creates no duplicates.
8. A name value >= 0.90 does not force Low when genders conflict or the age value is 0.

## 12. Demo script (3 minutes)

Run two instances on one laptop, on different ports with separate databases, as Shelter A and Shelter B.

1. Turn the internet off in front of the judges.
2. Shelter B registers a found boy, about 6, red shirt, with a village and Ward 4.
3. Shelter A registers a mother's report with the same village and ward and no photo. Sync, and a Medium match appears with reasons.
4. Ask next suggests the name, then a mark. Add **both** and the match becomes High.
5. Show that handover is locked until verification is complete.
6. Show a photo match using consenting adults.

## 13. Success measures and risks

**Demo targets:** registration under 90 seconds; matching under 3 seconds for 500 records; the true match in the top 5 for at least 90% of 50 synthetic pairs. These are goals to measure, not proven results.

| Risk | Mitigation |
| --- | --- |
| False match | Explanations, human verification, second person |
| Missed match | Keep records open, re-run on every update, volunteer search |
| Inconsistent spelling | Normalization, village pick list, aliases |
| Laptop or power failure | Regular encrypted backups, power bank |
| Data misuse | Roles, audit log, no public access |

## 14. Amendments

These record decisions made after v1. `DECISIONS.md` in the repository is the detailed log.

- Demo step 4 needs both a matching name and a matching mark.
- Confirmation needs a different supervisor than the sender, plus officer approval for minors.
- Added search, logout, delete, photo, audit and HTML routes.
- Clarified age gap, ward, gender, “other” and name-override scoring rules.
- Rejected matches leave the top 5, stay viewable, and re-matching never resets a decision.
- Sync now includes decisions and tombstones.
- Added columns for tombstones, match ids, approvals and timestamps.
- Added cryptography and python-multipart; OpenCV is held below version 5.

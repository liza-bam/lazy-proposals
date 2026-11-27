# Add a client

Use this procedure when adding or reconciling a LAZY client in HQ. A client is not complete just because their name appears in the list.

## 1. Check what already exists

- Read the current request and any later corrections. Establish the client's name, aliases, business/property names and known email addresses.
- Search HQ, `data/clients`, `data/websites` and Lazy admin before creating anything. Match by email, username, property slug, website and listing ID, not name alone.
- Reuse existing client, account and property identities. One client can own several properties. A website slug can differ from the account username.
- Adding an HQ record does not create a Lazy account, website or mailbox. Do not create duplicates or change account settings as a side effect.

## 2. Review all relevant correspondence

Search the connected inbox and available sent/archive mail using the client's names, aliases, personal and business addresses, partners, property names and listing ID. Read the full relevant threads, including introductions, replies, attachments and later corrections. If a connector fails, use an authorized existing mail source and report the coverage limit.

Record all business-relevant information:

- Client name, phone and contact preferences.
- Primary business recipient; distinguish it from a personal address, login or account-recovery address.
- Partners' names, email addresses, stated roles and requests. Do not infer ownership, access rights or permission to copy every partner on every email.
- Referral source, property aliases, listing links and dates.
- Requested work, access/editing requests, decisions, promises, deadlines and outstanding questions.
- Intake, photos, reviews, files and links supplied in any message.
- Dated history with source and timezone where known. Preserve uncertainty when a displayed date is relative or its timezone is unclear.

Summarize relevant facts accurately rather than uploading raw private threads unnecessarily. Do not treat an unsent draft as a sent message. Check whether a later reply resolves an earlier request.

## 3. Reconcile Lazy admin and the live website

Verify the existing account and property through the authorized admin session:

- Account display name, username, email and demo/active state.
- Property ID, slug, owner linkage, site URL and published/live state.
- Listing IDs/URLs, address/location and available integration settings.
- Onboarding status as actually shown. A banner saying an email was sent does not prove delivery, successful login or completion of the client's request.

Open the live website and match its listing link and property identity. Check its visible content, photo and review collections and booking/inquiry mode. Record which source supplied each fact; existing website copy is not independent verification of the original listing.

Keep three destinations separate: HQ business correspondence, account/login email and guest inquiry delivery. Changing one does not prove the others changed. Make only requested changes, and verify each affected setting. Never expose or copy passwords, tokens or recovery links into HQ.

## 4. Collect the property materials

For every property, reconcile the emails, intake, listing, existing site/editor and supplied folders. Check:

- Airbnb and other supplied listing links, with the correct listing ID.
- Property facts: name, address or approximate location, capacity, bedrooms/beds/bathrooms, amenities, rules, check-in/out, seasonal limits and booking details.
- Host story, owner priorities, local tips and requested website content, if supplied.
- Photos, reviews, logos, documents and other attachments.
- Calendar feeds, booking widgets, domain and external profiles, where relevant and supplied. Blank fields are missing information, not evidence that the client does not use them.

### Photos

- A live gallery link or image count is a source reference, not an archived collection.
- Inventory source originals separately from selected website images, thumbnails and optimized derivatives. Search supplied folders and original uploads rather than treating the live site's selection as the whole collection.
- Collect the available authorized files into the property's material folder. Preserve original bytes and filenames; record sources, checksums and duplicate relationships. Label generated artwork separately from real property photography.
- Use the existing convention: `data/materials/<property-id>/photos/`, with its README, manifest and original-file archive where appropriate.
- Link the actual collection through `photoRepository`, `imageLink` and `files`. Open the links and verify the recorded count against saved files.
- If originals are unavailable, state exactly what is available and what is missing. Do not call a collection complete from thumbnails or counts alone.

### Reviews

- Look for the original supplied review file before reconstructing reviews from a website. Preserve the original file and verify its checksum after transfer; create a normalized builder copy separately if conversion is needed.
- Preserve supplied review text, ratings and displayed date precision. Keep host responses separate.
- Use the existing builder CSV schema: `name,review,rating,date,location,stay,source`. Retain a JSON copy when following the current archive convention.
- Save in `data/materials/<property-id>/`; record source, count, capture/export dates and checksum in the material metadata.
- Do not convert relative dates from the export date unless the actual capture date is established. Flag relative dates before future publication.
- Link through `reviewRepository` and `files`; verify the CSV parses and the row count matches the archive. A review count on a live site is not a saved review dataset.

Use authorized sources and respect access restrictions. If material collection is blocked, preserve the source location and inventory, the exact failed operation and reason, and which files are already verified. Distinguish files found, files downloaded and files successfully archived. Do not retry a denied upload through another route; check an uncertain outcome before retrying. Record the next permitted step and continue unaffected work. An approval-system error is a blocker, not a successful transfer. Do not invent missing facts or claim all material is present.

## 5. Create or update the HQ records

- Client: `data/clients/<client-id>.json`.
- Property: `data/websites/<property-id>.json`, with the correct `clientId`.
- Materials: `data/materials/<property-id>/`.

Follow the current model and existing records. Preserve IDs, URLs, attachments, photo folders, proposal history, custom fields and unrelated edits. Fetch the current version before saving and use its SHA to avoid overwriting another save.

Set the client business email used by HQ-generated correspondence. Retain the account username separately. Add partners and complete business history in readable notes as well as any structured fields: information that exists only in an unsupported JSON field may not be visible in HQ.

Fill property content and source links, and record missing items explicitly. Link each property to exactly one client. Update the materials index if adding a collection.

This repository is public. Check the intended audience before publishing personal or private information. Follow the user's applicable approval and permission scope without repeatedly asking for the same approved action. An SOP does not grant permission to send emails, change account access or publish additional sensitive information.

## 6. Record milestones without starting the wrong clock

- Use client timeline fields only for their named events: request, confirmation, website-ready email, demo scheduling/demo, billing and cancellation.
- Use property timeline fields for build, intake, integration and launch.
- General correspondence belongs in the dated business history, not in an unrelated milestone.
- Do not infer website-ready email delivery or billing commencement from account creation, site publication or an onboarding banner. HQ uses `timeline.doneEmail` when displaying billing timing.
- Leave unknown milestone dates unset. Do not mark a step complete or skipped merely to make the record look finished.

## 7. Verify before reporting completion

- Read back the saved client, property and material records from the live data source.
- Reload HQ. Confirm the client appears, opens correctly, and shows contacts, partners, notes and the linked property. If visual verification is blocked, state that clearly.
- Confirm the current client model resolves the property to the right client and generates correspondence to the intended business address. Verify without sending.
- Open the site, listing, photo, review and file links. Confirm saved material counts and valid formats.
- Confirm no duplicate account/property/client was created and no unrelated settings or billing dates changed.
- For repository edits, run the applicable checks: `node --test tools/intake-test.cjs tools/client-model-test.cjs`. Report any check that was not run.
- Reconcile the correspondence checklist against the finished record once more. Distinguish verified facts, user-reported updates and unresolved gaps.

## Completion report

Give the HQ client link and briefly state what was added, which materials were actually collected, what was verified and what remains missing or blocked. Do not say “everything is there” while only source links or counts have been saved.

Adding a client does not send onboarding, proposals or other correspondence unless separately requested. Leave account and website settings unchanged unless their modification is part of the authorized task.

## Workflow references

- [HQ](https://liza-bam.github.io/lazy-proposals/app/)
- [Repository workflow](../README.md)
- [Client and property model](../site/app/client-model.js)
- [Client model checks](../tools/client-model-test.cjs)
- [Material collections](../data/materials/README.md)

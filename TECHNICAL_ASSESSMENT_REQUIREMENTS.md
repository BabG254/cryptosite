# Technical Assessment Requirements – NFT Campaign Platform

**Duration:** 50 minutes  
**Persona:** Brand/Company Operator  
**Credentials:** `mtngtest@chain.biz` / `testpassword`

---

## 1. Assessment Overview
The objective of this evaluation is to validate working proficiency with a TypeScript/React client that coordinates NFT campaign activity against our staging API surface. The flow mirrors how protocol partners manage collections, pre-launch assets, and go-to-market campaigns. You will complete the full lifecycle, verify data integrity, and highlight any gaps or risks you observe.

---

## 2. Core Tasks

### Task 1 – Draft an NFT (10 minutes)
**Goal:** Configure a new NFT asset with complete metadata.

**Steps**
1. Navigate to the `NFT` workspace.
2. Select **Create new NFT**.
3. Populate the form with:
   - NFT name (e.g., `Protocol Launch Badge`)
   - Media asset (PNG/JPG)
   - Description and optional holder message
   - Pricing and supply parameters
   - Royalty configuration
4. Submit via **Save draft**.

**Success Indicators**
- NFT surfaces in the `Draft` tab with accurate metadata.
- Counter badges refresh to reflect the new draft.
- Asset is selectable in downstream forms.
- Metadata payload aligns with protocol standards (collection symbol, decimal precision, royalty basis points).
- Staging API response includes deterministic token identifiers for eventual contract submission.

---

### Task 2 – Promote NFT to Ready State (10 minutes)
**Goal:** Transition the draft NFT to a campaign-ready state.

**Steps**
1. Open the draft NFT via the **Edit** icon.
2. Validate or adjust configuration inputs.
3. Progress the NFT to `Ready` (or `Live`, depending on your workflow).

**Success Indicators**
- Status updates to `Ready/Live`.
- Entity is available within the campaign selector.
- No validation warnings remain unresolved.
- Ready state response contains signature payloads or policy hashes required for on-chain mint orchestration.
- Pricing and supply guardrails respect treasury limits and royalty caps defined by governance.

---

### Task 3 – Build a Distribution Campaign (15 minutes)
**Goal:** Compose the campaign that will distribute the NFT.

**Steps**
1. Enter the `Launchpad` section.
2. Click **Create new campaign**.
3. Provide:
   - Campaign name, slug, and headline.
   - Keyword set for search optimization.
   - Banner (1450×300 recommended) and logo (500×500 recommended).
   - Distribution end date.
   - Rich-text description outlining the proposition.
   - NFT selection from Task 2.
   - At least two participant data fields (e.g., `walletAddress`, `email`).
4. Persist via **Save draft**.

**Success Indicators**
- Campaign appears in the `Draft` tab with all linked assets.
- Slug passes uniqueness and formatting validation.
- Metadata is retrievable from the staging API.
- Campaign payload exposes the distribution policy (claim window, allocation per wallet, allowlist strategy).
- Linked NFT metadata hashes remain consistent between campaign preview and staging API responses.

---

### Task 4 – Review and Iterate (7 minutes)
**Goal:** Ensure the campaign experience matches expectations.

**Steps**
1. Use **Preview** to open the consumer-facing experience.
2. Confirm layout, media, and NFT wiring are accurate.
3. Return, apply a minor update (e.g., headline refinement), and save.

**Success Indicators**
- Preview renders without console errors.
- Edits propagate immediately on reload.
- Campaign remains eligible for launch.

---

## 3. Evaluation Criteria

### Implementation Quality (45 points)
- **Technical Depth:** Practical command of React, Redux Toolkit, and TypeScript patterns.
- **Problem Solving:** Effective triage of issues surfaced during the workflow.
- **Code Hygiene:** Sensible state management and component composition.
- **Error Management:** Clear handling of validation failures and API responses.

### Task Completion (45 points)
- **Task 1:** NFT draft created correctly (10 points).
- **Task 2:** NFT promoted to a ready state (10 points).
- **Task 3:** Campaign authored with end-to-end metadata (15 points).
- **Task 4:** Preview and iteration completed, with documentation of any protocol risks (10 points).

### Attention to Detail (20 points)
- **Validation Discipline:** Required fields and business rules satisfied.
- **UX Awareness:** Observations on clarity, accessibility, or workflow friction.
- **Testing Mindset:** Manual or automated verification of changes.
- **Communication:** Documented risks, follow-up questions, or improvement ideas.

---

## 4. Known Issues & Guidance
- **NFT missing after save:** Review network responses and ensure the API call completed; re-authenticate if the session expired.
- **Submit button disabled:** Every required section must be complete; reference inline validation messages.
- **Image asset rejected:** Verify file dimensions and MIME type; oversized files may be blocked.
- **Preview failing:** Confirm the campaign references an active NFT and all required assets.
- **Tab counters stale:** Wait for the background refresh cycle or perform a manual refresh.

---

## 5. Environment & Tooling
- **Stack:** React, Redux Toolkit, Formik/Yup, Axios, TypeScript.
- **API Layer:** Requests are routed to our staging services that emulate production contracts.
- **Key Modules:** `src/pages/NFT/`, `src/CreateCampaign.js`, `src/store/nftSlice.ts`, `src/store/campaignSlice.ts`, `src/api/requests/`.
- **Testing:** Jest and React Testing Library are available through `yarn test`.

---

## 6. Suggested Timeline

| Segment | Minutes | Focus |
|---------|---------|-------|
| System check & orientation | 3 | Environment sanity check |
| Task 1 | 10 | NFT metadata capture |
| Task 2 | 10 | Promotion workflow |
| Task 3 | 15 | Campaign authoring |
| Task 4 | 7 | Preview + refinement |
| Buffer | 5 | Notes / questions |

---

## 7. Best Practices
- Confirm requirements before saving; treat validation feedback as non-negotiable.
- Keep DevTools open to monitor network traces and console output.
- Capture assumptions, risks, or recommended improvements for handoff.
- Ask clarifying questions early if something appears ambiguous.

---

## 8. Completion Checklist
- [ ] NFT drafted with correct metadata.
- [ ] NFT promoted to an active status.
- [ ] Campaign drafted and linked to the NFT.
- [ ] Preview validated with accurate content.
- [ ] Console and network traces are clean.
- [ ] Open questions or follow-up items documented.

---

## 9. Protocol Readiness Considerations
- Confirm payloads expose immutable identifiers (collection address, token ID seeds) required by minting scripts.
- Validate royalty calculations align with protocol caps and produce consistent basis points across currencies.
- Review staging responses for policy hashes, signer addresses, and expirations that would gate mainnet deployment.
- Note any discrepancies in allowlist enforcement, allocation ceilings, or per-wallet throttling—these map to validator checks.
- Capture open questions around bridging, secondary-market royalties, or treasury routing so they can be triaged with the protocol team.

---

**Thank you for investing the time—your findings help us evaluate readiness for protocol-focused initiatives.**

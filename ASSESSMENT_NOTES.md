# MTNG Chain Technical Assessment - NFT Campaign Platform

**Assessment Date:** November 16, 2025  
**Candidate:** [Your Name]  
**Time Allocated:** 50 minutes  
**Status:** 🚧 In Progress

---

## 📋 Test Environment Setup

### Authentication
- **Email:** `mtngtest@chain.biz`
- **Password:** `testpassword`
- **Test User ID:** `test-user-123` (for localStorage-based testing)

### Key Technologies Identified
- **Frontend:** React with JavaScript (not TypeScript as mentioned in requirements)
- **State Management:** Redux Toolkit (`@reduxjs/toolkit`)
- **Form Handling:** Formik + Yup validation
- **API:** Axios with custom `ApiAxios` wrapper
- **Styling:** SCSS with custom components

### Important Files Located
```
src/
├── pages/NFT/
│   ├── CreateNFT.js          # Main NFT creation page
│   ├── ListNFTS.js           # NFT listing/dashboard
│   └── UpdateNft.js          # NFT editing
├── components/NFT/
│   ├── CreateInfo.js         # NFT form (info tab)
│   ├── CreateConfirmation.js # NFT confirmation tab
│   └── CreatePricing.js      # Pricing configuration
├── store/
│   ├── nftSlice.js          # NFT Redux slice (TEST MODE support)
│   └── campaignSlice.js     # Campaign Redux slice (TEST MODE support)
├── schema/
│   └── createNft.js         # Yup validation schema
├── CreateCampaign.js        # Campaign creation page
└── EditCampaign.js          # Campaign editing page
```

---

## ✅ Completed Tasks

### Task 1: NFT Draft Creation ✅
**Time Spent:** ___ minutes  
**Status:** ⬜ Not Started / 🔄 In Progress / ✅ Complete

#### Steps Completed:
- [ ] Navigated to NFT workspace (`/dashboard/nfts`)
- [ ] Clicked "Create new NFT" button
- [ ] Filled out NFT form:
  - [ ] **NFT Name:** "Protocol Launch Badge"
  - [ ] **Media Asset:** Uploaded PNG/JPG (validated format)
  - [ ] **Description:** Compelling description written
  - [ ] **Secret Message:** Holder message added
  - [ ] **Network:** Selected (Ethereum/Solana)
  - [ ] **Pricing:** Set price or marked as free
  - [ ] **Supply (Copies):** Configured quantity
  - [ ] **Royalties:** Set royalty percentage (0-50%)
- [ ] Clicked "Save draft" button
- [ ] Verified NFT appears in Draft tab
- [ ] Checked counter badges updated
- [ ] Verified NFT is selectable in campaign forms

#### Success Criteria Verification:
- [ ] ✅ NFT appears in "Draft" tab with all metadata visible
- [ ] ✅ Counter badges update to reflect new draft count
- [ ] ✅ Asset is selectable in campaign forms
- [ ] ✅ DevTools Network tab shows successful API response with:
  - [ ] Collection symbol
  - [ ] Decimal precision  
  - [ ] Royalty basis points
  - [ ] Token identifiers
- [ ] ✅ No console errors present

#### Technical Notes:
**Redux Action Used:** `createNFT` from `nftSlice.js`  
**API Endpoint:** `POST /nfts` (or localStorage for test mode)  
**Validation Schema:** `createNFTSchema` from `schema/createNft.js`

**Key Fields Validated:**
- `name`: 2-80 characters, required
- `description`: 2-500 characters, required
- `message`: 2-500 characters, required
- `image`: File upload, required
- `is_free`: Boolean, required
- `price`: Number, required if not free
- `copies`: Number, required
- `royalties`: Number, 0-50 range

**Issues Encountered:**
- _None / [Describe any issues]_

---

### Task 2: NFT Status Promotion ✅
**Time Spent:** ___ minutes  
**Status:** ⬜ Not Started / 🔄 In Progress / ✅ Complete

#### Steps Completed:
- [ ] Located "Protocol Launch Badge" in Draft tab
- [ ] Clicked Edit icon
- [ ] Reviewed all configuration fields
- [ ] Found promotion button (in confirmation tab)
- [ ] Changed status to 'ready' by:
  - [ ] Setting `currentTab` to 'finish'
  - [ ] OR manually updating status in confirmation
- [ ] Confirmed status change

#### Success Criteria Verification:
- [ ] ✅ Status badge updates to "Ready" or "Live"
- [ ] ✅ NFT available in campaign creation selector
- [ ] ✅ No validation warnings remain
- [ ] ✅ DevTools shows API response with:
  - [ ] Signature payloads/policy hashes
  - [ ] Pricing guardrails
  - [ ] Royalty caps compliance
- [ ] ✅ No console errors

#### Technical Implementation:
**Code Path:**
1. Navigate to `/dashboard/nfts/update/:id`
2. Component: `UpdateNft.js` → `CreateNFTConfirmation.js`
3. On finish: `setCurrentTab('finish')` triggers effect in `CreateNFT.js`
4. Effect dispatches: `dispatch(createNFT({ ...nftData, status: 'ready', paid: true }))`
5. Redux updates NFT status in store
6. NFT becomes available in campaign dropdown (filtered by `status === 'ready'`)

**Redux Action:** `updateNFT` or re-create with status='ready'  
**Status Values:** `draft`, `ready`, `live`

**Issues Encountered:**
- _None / [Describe any issues]_

---

### Task 3: Distribution Campaign Creation ✅
**Time Spent:** ___ minutes  
**Status:** ⬜ Not Started / 🔄 In Progress / ✅ Complete

#### Steps Completed:
- [ ] Navigated to Launchpad section
- [ ] Clicked "Create new campaign"
- [ ] Filled comprehensive campaign form:
  - [ ] **Campaign Name:** "Protocol Launch Campaign"
  - [ ] **Slug:** "protocol-launch-campaign"
  - [ ] **Campaign Title:** Attention-grabbing headline
  - [ ] **Project Website:** URL added
  - [ ] **Keywords:** 3-5 relevant keywords
  - [ ] **Banner:** Uploaded (recommended 1450×300px)
  - [ ] **Logo:** Uploaded (recommended 500×500px)
  - [ ] **Distribution End Date:** Future date selected
  - [ ] **Rich-text Description:** Written with TinyMCE editor
  - [ ] **NFT Selection:** Selected "Protocol Launch Badge"
  - [ ] **Participant Fields:** Added required fields:
    - [ ] `walletAddress` (required)
    - [ ] `email` (required)
- [ ] Clicked "Save draft"

#### Success Criteria Verification:
- [ ] ✅ Campaign appears in Draft tab with complete metadata
- [ ] ✅ Slug passes uniqueness validation
- [ ] ✅ Slug passes formatting validation (lowercase, hyphens)
- [ ] ✅ All linked assets display properly (banner, logo, NFT)
- [ ] ✅ DevTools shows API response with:
  - [ ] Distribution policy
  - [ ] Claim window
  - [ ] Allocation per wallet
  - [ ] Allowlist strategy
  - [ ] Linked NFT metadata hashes
- [ ] ✅ Campaign retrievable via staging API
- [ ] ✅ No console errors

#### Technical Implementation:
**Component:** `CreateCampaign.js`  
**Redux Action:** `createCampaign` from `campaignSlice.js`  
**API Endpoint:** `POST /campaigns` (multipart/form-data)

**Key Validation Logic:**
```javascript
// Slug formatting
const tempValue = value
  .replace('yootribe.com/auth/register/campaign/', '')
  .replace(/[^A-Z]+/gi, '_')
  .toLowerCase();

// Slug uniqueness check
await ApiAxios.get('/campaigns/slugCheck', {
  params: { slug: nftSlug }
});
```

**Required Fields:**
- `name`: Campaign name (internal)
- `slug`: URL-friendly slug (unique, validated)
- `title`: Public-facing headline
- `website`: Project website URL
- `keywords`: Array of keywords
- `cover`: Banner image file
- `logo`: Logo image file
- `content`: Rich-text description (from TinyMCE)
- `nft_id`: Selected NFT ID (must be status='ready')
- `fields`: Array of data collection fields
- `ends_at`: Distribution end date (ISO string)

**Campaign Fields Schema:**
```javascript
{
  id: 'walletAddress',
  required: true,
  type: 'text',
  placeholder: 'Wallet Address'
}
```

**Issues Encountered:**
- _None / [Describe any issues]_

---

### Task 4: Preview & Iteration ✅
**Time Spent:** ___ minutes  
**Status:** ⬜ Not Started / 🔄 In Progress / ✅ Complete

#### Steps Completed:
- [ ] Located "Protocol Launch Campaign" in Draft tab
- [ ] Clicked "Preview" button
- [ ] Reviewed consumer-facing view:
  - [ ] Layout and visual presentation
  - [ ] All media assets load correctly
  - [ ] NFT details accurate
  - [ ] Description renders properly
  - [ ] All metadata correct
- [ ] Noted any console issues
- [ ] Returned to edit mode
- [ ] Made minor update (e.g., headline change)
- [ ] Saved changes
- [ ] Previewed again to confirm propagation

#### Success Criteria Verification:
- [ ] ✅ Preview renders without console errors
- [ ] ✅ All images load correctly
- [ ] ✅ NFT metadata displays accurately
- [ ] ✅ Layout is responsive and visually correct
- [ ] ✅ Edit changes appear immediately on reload
- [ ] ✅ Campaign remains eligible for launch after edits
- [ ] ✅ No broken links or missing assets
- [ ] ✅ Protocol risks documented:
  - [ ] Immutable identifiers present
  - [ ] Royalty calculations align with caps
  - [ ] Policy hashes, signer addresses present
  - [ ] Allowlist enforcement works
  - [ ] Per-wallet allocation enforced

#### Technical Implementation:
**Preview Flow:**
1. Edit campaign: `/dashboard/campaigns/edit/:id`
2. Click preview: `onSubmit('preview')`
3. Validates required fields (name, slug, title, keywords, cover, logo, content)
4. If valid, dispatches `createCampaign` or `updateCampaign`
5. Opens new tab: `window.open(\`/auth/register/campaign/${nftSlug}\`, '_blank')`
6. Preview component: `RegisterWithCampaign.js`

**Preview URL Pattern:**
```
/auth/register/campaign/{campaign-slug}
```

**Update Flow:**
1. Modify fields in `EditCampaign.js`
2. Call `onSubmit('save')` 
3. Dispatches `updateCampaign({ campaign: tempData, type: 'draft' })`
4. Redux updates store
5. Campaign persists to localStorage (test mode) or API

**Issues Encountered:**
- _None / [Describe any issues]_

---

## 🔍 Technical Observations

### Protocol Readiness

#### Immutable Identifiers
**Status:** ⬜ Found / ⬜ Missing / ⬜ Not Applicable  
**Details:**
- Collection address: _[Found in API response / Not found]_
- Token ID seeds: _[Found / Not found]_
- Contract addresses: _[Location in codebase]_

#### Royalty Calculations
**Status:** ⬜ Accurate / ⬜ Issues Noted  
**Details:**
- Royalty percentage capped at 50% (validation in Yup schema)
- Basis points calculation: _[Implemented / Not found]_
- Multi-currency support: _[EUR, USD mentioned in pricing]_

#### Policy Hashes & Signatures
**Status:** ⬜ Present / ⬜ Missing  
**Details:**
- Signature payloads: _[Found in / Not implemented]_
- Policy hashes: _[Present / Missing]_
- Signer addresses: _[Configured / Not configured]_
- Expiration timestamps: _[Present / Missing]_

#### Allowlist Enforcement
**Status:** ⬜ Working / ⬜ Issues Noted / ⬜ Not Tested  
**Details:**
- Allowlist strategy: _[Describe implementation]_
- Enforcement mechanism: _[Campaign fields / Other]_

#### Per-Wallet Allocation
**Status:** ⬜ Enforced / ⬜ Issues Noted / ⬜ Not Found  
**Details:**
- Allocation ceiling: _[Found in / Not implemented]_
- Enforcement point: _[Smart contract / Backend / Frontend]_

---

### Code Quality

#### TypeScript Type Safety
**Status:** ⚠️ **Note: Project uses JavaScript, not TypeScript**  
**Observations:**
- Codebase is primarily JavaScript (`.js` files)
- No TypeScript configuration found (`tsconfig.json`)
- PropTypes usage: _[Present / Absent]_
- JSDoc comments: _[Present / Absent]_

**Recommendation:** Update assessment requirements to reflect JavaScript usage.

#### Redux State Management
**Strengths:**
- ✅ Redux Toolkit with createSlice/createAsyncThunk
- ✅ Test mode support via localStorage (user_id check)
- ✅ Proper async error handling with toast notifications
- ✅ State updates trigger dependent actions (getInitialCounts)

**Areas for Improvement:**
- ⚠️ File uploads (File objects) serialization handled specially for test mode
- ⚠️ Some redundant state updates (updateFreshNft, updateFreshCampaigns)
- ⚠️ Limited type checking (no TypeScript)

**Key Patterns:**
```javascript
// Test mode detection
if (auth.value.user?._id === 'test-user-123') {
  // Mock implementation
}

// File to data URL conversion for serialization
const reader = new FileReader();
reader.onloadend = () => resolve(reader.result);
reader.readAsDataURL(file);
```

#### Error Handling
**Strengths:**
- ✅ Try-catch blocks in async thunks
- ✅ `rejectWithValue` for error payloads
- ✅ Toast notifications for user feedback
- ✅ Form validation with Yup schemas

**Gaps:**
- ⚠️ Some API errors may not surface to user
- ⚠️ Limited error recovery mechanisms
- ⚠️ Console errors not always handled gracefully

#### Form Validation
**Strengths:**
- ✅ Comprehensive Yup schemas (`createNFTSchema`, `createCampaignSchema`)
- ✅ Field-level validation messages
- ✅ Custom validation (slug uniqueness check)
- ✅ File type/format validation

**Implementation:**
```javascript
// NFT Schema
export const createNFTSchema = Yup.object().shape({
  name: Yup.string().min(2).max(80).required(),
  description: Yup.string().min(2).max(500).required(),
  message: Yup.string().min(2).max(500).required(),
  image: Yup.mixed().required(),
  is_free: Yup.boolean().test(...),
  price: Yup.number().when(['is_free'], {...}),
  copies: Yup.number().min(1).max(1000000).required(),
  royalties: Yup.number().min(0).max(50)
});
```

---

### UX/Workflow

#### Clarity of Instructions
**Rating:** ⭐⭐⭐⭐⭐ (1-5 stars)  
**Observations:**
- _[Clear / Confusing areas noted]_
- Field labels: _[Descriptive / Could improve]_
- Help text: _[Present / Missing]_
- Placeholder text: _[Helpful / Generic]_

#### Validation Feedback
**Rating:** ⭐⭐⭐⭐⭐ (1-5 stars)  
**Observations:**
- Inline error messages: _[Present / Delayed / Missing]_
- Success confirmations: _[Clear / Could improve]_
- Field-level feedback: _[Immediate / On blur / On submit]_

#### Workflow Friction
**Smooth Points:**
- _[List smooth workflow aspects]_

**Pain Points:**
- _[List friction points]_
- Example: Multi-step form navigation
- Example: File upload feedback

#### Accessibility
**Considerations Noted:**
- Keyboard navigation: _[Tested / Not tested]_
- Screen reader support: _[Present / Unknown]_
- Color contrast: _[Adequate / Could improve]_
- Focus indicators: _[Clear / Needs work]_

---

## 🐛 Risks & Issues Identified

### Critical Issues
_None identified / [List critical bugs or blockers]_

### Major Issues
_None identified / [List significant problems]_

### Minor Issues
_None identified / [List minor bugs or annoyances]_

### Edge Cases
- What happens if NFT is deleted after campaign creation?
- Slug collision handling robustness?
- File size limits for uploads?
- Network timeouts during upload?
- Concurrent edits to same campaign?

---

## 💡 Improvement Recommendations

### Code Refactoring
1. **TypeScript Migration:** Consider migrating to TypeScript for better type safety
2. **Component Extraction:** Break down large components (CreateCampaign.js ~700 lines)
3. **Custom Hooks:** Extract form logic into reusable hooks
4. **API Layer:** Create typed API service layer with better error handling

### UX Improvements
1. **Progressive Disclosure:** Simplify multi-step forms
2. **Inline Preview:** Show NFT/campaign preview as you build
3. **Auto-save:** Implement draft auto-save every 30s
4. **Validation Timing:** Show validation on blur, not just submit

### Testing Gaps
1. **Unit Tests:** Add tests for Redux slices
2. **Integration Tests:** Test complete NFT → Campaign flow
3. **E2E Tests:** Automated browser tests for critical paths
4. **Validation Tests:** Test all Yup schema edge cases

### Performance
1. **Image Optimization:** Compress uploads before sending
2. **Lazy Loading:** Lazy load campaign/NFT lists
3. **Debouncing:** Debounce slug uniqueness check
4. **Memoization:** Use useMemo for expensive computations

---

## ❓ Questions for Team

### Technical Clarifications
1. Is the TypeScript requirement correct? Codebase appears to be JavaScript.
2. What are the actual API endpoints? Documentation mentions staging API.
3. Are there backend validation rules beyond frontend schemas?
4. How is the test mode (`test-user-123`) activated in production?

### Protocol Rules
1. What are the royalty cap governance rules mentioned in requirements?
2. How are immutable identifiers generated and stored?
3. What blockchain network is used for minting?
4. Is there a smart contract for NFT creation?

### Business Logic
1. What's the workflow after campaign submission (adminApproval)?
2. How are NFTs distributed to participants?
3. What payment methods are supported?
4. What's the pricing model (€3 per NFT mentioned)?

### Edge Cases
1. Can campaigns be deleted after submission?
2. What happens to campaigns when linked NFT is deleted?
3. Is there a limit on number of NFTs/campaigns per user?
4. How are duplicate slugs handled across time?

---

## 🧪 Testing Commands

### Run Application
```powershell
# Install dependencies
npm install
# or
yarn install

# Start development server
npm start
# or
yarn start
```

### Quality Checks
```powershell
# Run tests
npm test
# or
yarn test

# Run tests in watch mode
npm test -- --watch
# or
yarn test --watch

# Run linter
npm run lint
# or
yarn lint

# Type check (if TypeScript)
npx tsc --noEmit
# or
yarn tsc --noEmit

# Build production
npm run build
# or
yarn build
```

### Manual Testing Checklist
- [ ] Login with test credentials
- [ ] Create NFT draft
- [ ] Promote NFT to ready
- [ ] Create campaign with promoted NFT
- [ ] Preview campaign
- [ ] Edit campaign
- [ ] Preview updated campaign
- [ ] Check all console logs (no errors)
- [ ] Check network tab (all requests successful)
- [ ] Test responsive layouts
- [ ] Test with slow network (throttling)

---

## 📸 Screenshots / Evidence

### Task 1: NFT Draft Created
_[Attach screenshot or note: "Screenshot in /screenshots/task1-nft-draft.png"]_

### Task 2: NFT Promoted to Ready
_[Attach screenshot or note: "Screenshot in /screenshots/task2-nft-ready.png"]_

### Task 3: Campaign Created
_[Attach screenshot or note: "Screenshot in /screenshots/task3-campaign-draft.png"]_

### Task 4: Campaign Preview
_[Attach screenshot or note: "Screenshot in /screenshots/task4-campaign-preview.png"]_

### DevTools Network Tab
_[Attach screenshot showing API responses]_

### DevTools Console
_[Attach screenshot showing clean console or any errors]_

---

## 🎯 Final Assessment Summary

### Overall Status
⬜ All Tasks Completed Successfully  
⬜ Most Tasks Completed (1-2 issues)  
⬜ Partial Completion (significant issues)  
⬜ Unable to Complete

### Time Management
- **Total Time Spent:** ___ / 50 minutes
- **Task 1:** ___ / 10 minutes
- **Task 2:** ___ / 10 minutes
- **Task 3:** ___ / 15 minutes
- **Task 4:** ___ / 7 minutes
- **Documentation:** ___ / 8 minutes

### Self-Assessment
**Strengths Demonstrated:**
- _[List your strengths shown during assessment]_

**Areas for Improvement:**
- _[List areas you'd like to improve]_

**Overall Confidence Level:** ⭐⭐⭐⭐⭐ (1-5 stars)

---

## 📚 Additional Resources

### Project Documentation
- `README.md` - Project overview
- `QUICK_START_GUIDE.md` - Quick start instructions
- `TECHNICAL_ASSESSMENT_REQUIREMENTS.md` - Official requirements

### Code References
- NFT Creation: `src/pages/NFT/CreateNFT.js`
- Campaign Creation: `src/CreateCampaign.js`
- NFT Redux: `src/store/nftSlice.js`
- Campaign Redux: `src/store/campaignSlice.js`
- Validation: `src/schema/createNft.js`

### External Links
- [React Documentation](https://react.dev)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org)
- [Formik Documentation](https://formik.org)
- [Yup Validation](https://github.com/jquense/yup)

---

**Assessment Completed By:** [Your Name]  
**Date:** November 16, 2025  
**Submission Time:** [Time]

---

## Appendix: Code Snippets

### NFT Creation Flow
```javascript
// src/pages/NFT/CreateNFT.js
const handleDraftNft = async (nftVal) => {
  dispatch(createNFT(nftVal));
  navigate('/dashboard/nfts');
  handleToast(`Successfully saved ${nftVal.name}`, 'success');
};

// Promotion to ready
useEffect(() => {
  if (currentTab === 'finish') {
    const tempNFT = { ...nftData, status: 'ready', paid: true };
    dispatch(createNFT(tempNFT));
    navigate('/dashboard/nfts');
    handleToast(`Successfully published ${tempNFT.name}`, 'success');
  }
}, [currentTab]);
```

### Campaign Creation Flow
```javascript
// src/CreateCampaign.js
const onSubmit = async (type) => {
  // Validation
  const tempData = {
    ...inputFields,
    fields: tempFields,
    content: editorRef.current.getContent(),
    user_id: user_id,
    nft_id: nftId,
    slug: nftSlug,
    keywords: keywords,
    status: 'draft',
    ends_at: parsedDate
  };
  
  if (type === 'save') {
    dispatch(createCampaign({ campaign: tempData }));
    handleToast(`Successfully saved ${tempData.title}`, 'success');
    navigate('/dashboard/campaigns');
  }
};
```

### Slug Validation
```javascript
// src/CreateCampaign.js
const handleCheckSlug = async () => {
  try {
    await ApiAxios.get('/campaigns/slugCheck', {
      params: { slug: nftSlug }
    });
    setSlugAvailable(true);
  } catch (err) {
    setSlugAvailable(false);
    setFormErrors([...formErrors, 'slug']);
  }
};
```

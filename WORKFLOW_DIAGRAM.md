# MTNG Assessment - Visual Workflow Guide

## 🗺️ Complete Workflow Map

```
┌─────────────────────────────────────────────────────────────────┐
│                    MTNG TECHNICAL ASSESSMENT                     │
│                     NFT Campaign Platform                        │
└─────────────────────────────────────────────────────────────────┘

┌──────────────┐
│   TASK 1     │  Create NFT Draft (10 min)
│   NFT DRAFT  │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Navigate to /dashboard/nfts                                 │
│  2. Click "Create new NFT"                                      │
│  3. Fill form (Info tab):                                       │
│     • Name: Protocol Launch Badge                               │
│     • Image: Upload PNG/JPG                                     │
│     • Description: [Compelling text]                            │
│     • Message: [Holder message]                                 │
│     • Network: Solana/Ethereum                                  │
│     • Pricing: €10 or Free                                      │
│     • Copies: 100                                               │
│     • Royalties: 5%                                             │
│  4. Navigate to Confirmation tab (auto-redirect)                │
│  5. Click "Save draft"                                          │
└─────────────────────────────────────────────────────────────────┘
       │
       │ Success: Toast "Successfully saved Protocol Launch Badge"
       │ Redux: NFT added to store with status='draft'
       │ Navigation: Redirect to /dashboard/nfts
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  VERIFICATION CHECKPOINT                                        │
│  ✅ NFT appears in Draft tab                                    │
│  ✅ Counter badge shows +1 draft                                │
│  ✅ DevTools Console: No errors                                 │
│  ✅ DevTools Network: POST /nfts → 201/200                      │
└─────────────────────────────────────────────────────────────────┘
       │
       │
       ▼
┌──────────────┐
│   TASK 2     │  Promote NFT to Ready (10 min)
│ NFT PROMOTE  │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Locate "Protocol Launch Badge" in Draft tab                 │
│  2. Click Edit icon (pencil)                                    │
│  3. Review NFT configuration                                    │
│  4. Navigate to Confirmation tab                                │
│  5. Click "Validate" button (NOT "Save draft")                  │
│     → This triggers: status='ready', paid=true                  │
└─────────────────────────────────────────────────────────────────┘
       │
       │ Success: Toast "Successfully published Protocol Launch Badge"
       │ Redux: NFT status updated to 'ready'
       │ Navigation: Redirect to /dashboard/nfts
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  VERIFICATION CHECKPOINT                                        │
│  ✅ NFT appears in Live tab                                     │
│  ✅ Status badge shows "Ready" or "Live"                        │
│  ✅ NFT available in campaign dropdown                          │
│  ✅ DevTools Console: No errors                                 │
│  ✅ DevTools Network: POST/PATCH /nfts/:id → 200               │
└─────────────────────────────────────────────────────────────────┘
       │
       │
       ▼
┌──────────────┐
│   TASK 3     │  Build Campaign (15 min)
│  CAMPAIGN    │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Navigate to /dashboard/campaigns                            │
│  2. Click "Create new campaign"                                 │
│  3. Fill comprehensive form:                                    │
│                                                                 │
│  BASIC INFO:                                                    │
│     • Campaign Name: Protocol Launch Campaign                   │
│     • Campaign Slug: protocol-launch-campaign                   │
│       (Type slug → blur → wait for "available" message)         │
│     • Campaign Title: Join the Protocol Launch...               │
│     • Project Website: https://protocol-launch.example.com      │
│                                                                 │
│  METADATA:                                                      │
│     • Keywords: blockchain, nft, protocol-launch, web3, etc.    │
│                                                                 │
│  ASSETS:                                                        │
│     • Banner: Upload landscape image (1450×300px)               │
│     • Logo: Upload square image (500×500px)                     │
│                                                                 │
│  TIMING:                                                        │
│     • End Date: Select future date (30 days from now)           │
│                                                                 │
│  CONTENT:                                                       │
│     • Description: Use TinyMCE editor for rich text             │
│       (Include: Welcome, Benefits, How to Participate)          │
│                                                                 │
│  NFT SELECTION:                                                 │
│     • Select NFT: Protocol Launch Badge                         │
│                                                                 │
│  DATA COLLECTION:                                               │
│     • Fields: walletAddress (required), email (required)        │
│       (Default fields may already be present)                   │
│                                                                 │
│  4. Click "Save draft"                                          │
└─────────────────────────────────────────────────────────────────┘
       │
       │ Success: Toast "Successfully saved Protocol Launch Campaign"
       │ Redux: Campaign added to store with status='draft'
       │ Navigation: Redirect to /dashboard/campaigns
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  VERIFICATION CHECKPOINT                                        │
│  ✅ Campaign appears in Draft tab                               │
│  ✅ Slug validation passed (green "available")                  │
│  ✅ All assets visible (banner, logo)                           │
│  ✅ NFT linked correctly                                        │
│  ✅ DevTools Console: No errors                                 │
│  ✅ DevTools Network: POST /campaigns → 201/200                 │
│  ✅ Response includes: distribution policy, allowlist, etc.     │
└─────────────────────────────────────────────────────────────────┘
       │
       │
       ▼
┌──────────────┐
│   TASK 4     │  Preview & Iterate (7 min)
│   PREVIEW    │
└──────┬───────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  1. Locate "Protocol Launch Campaign" in Draft tab              │
│  2. Click "Edit" button                                         │
│  3. Scroll to preview section                                   │
│  4. Click "Click here to preview your campaign"                 │
│     → Opens new tab: /auth/register/campaign/{slug}             │
└─────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  PREVIEW REVIEW (Public-Facing View)                            │
│                                                                 │
│  Check ALL of these:                                            │
│  ✅ Layout renders correctly                                    │
│  ✅ Banner displays (1450×300)                                  │
│  ✅ Logo displays (500×500)                                     │
│  ✅ Campaign title visible                                      │
│  ✅ Description renders with HTML formatting                    │
│  ✅ NFT details accurate                                        │
│  ✅ Form fields present (wallet, email)                         │
│  ✅ No broken images                                            │
│  ✅ No broken links                                             │
│  ✅ Responsive layout                                           │
│  ✅ DevTools Console: No errors                                 │
└─────────────────────────────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  5. Close preview tab                                           │
│  6. Return to edit mode                                         │
│  7. Make minor update:                                          │
│     • Change title: "...Limited Edition NFT"                    │
│  8. Click "Save" button                                         │
│  9. Click "Preview" again                                       │
│ 10. Verify change visible immediately                           │
└─────────────────────────────────────────────────────────────────┘
       │
       │ Success: Change reflected in preview
       │ Redux: Campaign updated in store
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│  VERIFICATION CHECKPOINT                                        │
│  ✅ Preview renders without errors                              │
│  ✅ All images load correctly                                   │
│  ✅ Updated title visible                                       │
│  ✅ Campaign remains in draft (eligible for launch)             │
│  ✅ DevTools Console: No errors                                 │
│  ✅ DevTools Network: PATCH /campaigns/:id → 200                │
└─────────────────────────────────────────────────────────────────┘
       │
       │
       ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ✅ ALL TASKS COMPLETE                        │
│                                                                 │
│  Now: Document findings in ASSESSMENT_NOTES.md                  │
│       • Time spent per task                                     │
│       • Issues encountered                                      │
│       • Technical observations                                  │
│       • Protocol readiness notes                                │
│       • Questions for team                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 State Flow Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                      REDUX STATE FLOW                            │
└──────────────────────────────────────────────────────────────────┘

NFT CREATION:
┌─────────┐      ┌──────────────┐      ┌──────────────┐
│  User   │─────▶│   Formik     │─────▶│     Yup      │
│  Input  │      │   Form       │      │  Validation  │
└─────────┘      └──────────────┘      └──────┬───────┘
                                               │
                                               ▼ Valid?
                                        ┌──────────────┐
                                        │   dispatch   │
                                        │  createNFT() │
                                        └──────┬───────┘
                                               │
                                               ▼
                        ┌──────────────────────────────────┐
                        │   Test Mode?                     │
                        │   (user._id === 'test-user-123') │
                        └──────┬───────────────────┬───────┘
                               │                   │
                        Yes ◀──┘                   └──▶ No
                         │                              │
                         ▼                              ▼
                ┌─────────────────┐          ┌──────────────────┐
                │  localStorage   │          │  POST /nfts      │
                │  save NFT       │          │  (API call)      │
                └────────┬────────┘          └────────┬─────────┘
                         │                            │
                         └──────────┬─────────────────┘
                                    ▼
                          ┌──────────────────┐
                          │  Redux Store     │
                          │  state.nft.nfts  │
                          │  [... newNFT]    │
                          └────────┬─────────┘
                                   │
                                   ▼
                          ┌──────────────────┐
                          │  Toast Success   │
                          │  Navigate /nfts  │
                          └──────────────────┘


CAMPAIGN CREATION:
┌─────────┐      ┌──────────────┐      ┌──────────────┐
│  User   │─────▶│    Form      │─────▶│  Validation  │
│  Input  │      │   Fields     │      │  + Slug Chk  │
└─────────┘      └──────────────┘      └──────┬───────┘
                                               │
                                               ▼ Valid?
                                    ┌──────────────────┐
                                    │     dispatch     │
                                    │ createCampaign() │
                                    └────────┬─────────┘
                                             │
                                             ▼
                        ┌──────────────────────────────────┐
                        │   Test Mode?                     │
                        │   (user._id === 'test-user-123') │
                        └──────┬───────────────────┬───────┘
                               │                   │
                        Yes ◀──┘                   └──▶ No
                         │                              │
                         ▼                              ▼
                ┌─────────────────┐          ┌──────────────────┐
                │  localStorage   │          │ POST /campaigns  │
                │  save campaign  │          │  (API call)      │
                └────────┬────────┘          └────────┬─────────┘
                         │                            │
                         └──────────┬─────────────────┘
                                    ▼
                       ┌──────────────────────┐
                       │    Redux Store       │
                       │ state.campaign.draft │
                       │ [... newCampaign]    │
                       └──────────┬───────────┘
                                  │
                                  ▼
                       ┌──────────────────────┐
                       │   Toast Success      │
                       │ Navigate /campaigns  │
                       └──────────────────────┘
```

---

## 🔄 Component Hierarchy

```
┌────────────────────────────────────────────────────────────┐
│                      APP STRUCTURE                         │
└────────────────────────────────────────────────────────────┘

src/
├── App.js (Root component)
│   └── Routes
│       ├── /dashboard/nfts
│       │   └── ListNFTS.js
│       │       ├── NFTTable (displays NFTs)
│       │       └── "Create new NFT" button
│       │
│       ├── /dashboard/nfts/create
│       │   └── CreateNFT.js (TASK 1 & 2)
│       │       ├── PageHeader
│       │       ├── NftsNavigation (tabs)
│       │       └── Conditional rendering based on currentTab:
│       │           ├── 'info' → CreateNFTInfo.js
│       │           │   └── Formik form with:
│       │           │       ├── Name input
│       │           │       ├── Image upload
│       │           │       ├── Description textarea
│       │           │       ├── Message textarea
│       │           │       ├── Network selection
│       │           │       ├── Pricing fields
│       │           │       ├── Copies input
│       │           │       ├── Royalties input
│       │           │       └── Buttons:
│       │           │           ├── "Save draft" → handleDraftNft()
│       │           │           └── "Validate" → setCurrentTab('confirmation')
│       │           │
│       │           └── 'confirmation' → CreateNFTConfirmation.js
│       │               └── Review + Buttons:
│       │                   ├── "Save draft" → handleDraftNft()
│       │                   └── "Validate" → setCurrentTab('finish')
│       │                       → Triggers promotion to ready
│       │
│       ├── /dashboard/nfts/update/:id
│       │   └── UpdateNft.js (TASK 2 alternate)
│       │       └── Similar structure to CreateNFT
│       │
│       ├── /dashboard/campaigns
│       │   └── ListCampaigns.js
│       │       ├── CampaignTable
│       │       └── "Create new campaign" button
│       │
│       ├── /dashboard/campaigns/create
│       │   └── CreateCampaign.js (TASK 3)
│       │       ├── PageHeader
│       │       ├── Form fields:
│       │       │   ├── Campaign Name input
│       │       │   ├── Campaign Slug input + validation
│       │       │   ├── Campaign Title input
│       │       │   ├── Project Website input
│       │       │   ├── Keywords input (KeywordsInput component)
│       │       │   ├── Banner upload (DragNDrop component)
│       │       │   ├── Logo upload (DragNDrop component)
│       │       │   ├── End Date picker (DateTimePicker)
│       │       │   ├── Description editor (TinyMCE Editor)
│       │       │   ├── NFT selector (Dropdown)
│       │       │   └── Participant fields (CampaignFields)
│       │       └── Buttons:
│       │           ├── "Preview" → onSubmit('preview')
│       │           ├── "Save draft" → onSubmit('save')
│       │           └── "Submit" → onSubmit('finish')
│       │
│       ├── /dashboard/campaigns/edit/:id
│       │   └── EditCampaign.js (TASK 4)
│       │       └── Similar structure to CreateCampaign
│       │           └── Loads existing campaign data
│       │
│       └── /auth/register/campaign/:slug
│           └── RegisterWithCampaign.js (TASK 4 preview)
│               ├── Loads campaign by slug
│               ├── Displays public-facing view
│               └── Form for participant registration
│
└── store/ (Redux)
    ├── nftSlice.js
    │   ├── getInitialNft (load NFTs)
    │   ├── createNFT (create/update NFT)
    │   ├── updateNFT (edit NFT)
    │   └── deleteNFT (remove NFT)
    │
    └── campaignSlice.js
        ├── getInitialCampaigns (load campaigns)
        ├── createCampaign (create campaign)
        ├── updateCampaign (edit campaign)
        └── deleteCampaign (remove campaign)
```

---

## 🧩 Data Flow

```
┌────────────────────────────────────────────────────────────┐
│                  NFT → CAMPAIGN RELATIONSHIP               │
└────────────────────────────────────────────────────────────┘

STEP 1: Create NFT (status='draft')
┌─────────────────┐
│  NFT Object     │
│  {              │
│    _id: '123',  │
│    name: '...'  │
│    status:      │
│      'draft'  ◀─┼─ Not available in campaign selector
│  }              │
└─────────────────┘

STEP 2: Promote NFT (status='ready')
┌─────────────────┐
│  NFT Object     │
│  {              │
│    _id: '123',  │
│    name: '...'  │
│    status:      │
│      'ready'  ◀─┼─ NOW available in campaign selector
│    paid: true   │
│  }              │
└─────────────────┘
        │
        │ Available for linking
        │
        ▼
STEP 3: Create Campaign (links NFT)
┌─────────────────┐
│ Campaign Object │
│  {              │
│    _id: '456',  │
│    name: '...', │
│    nft_id:      │
│      '123'   ◀──┼─ References NFT by ID
│    status:      │
│      'draft'    │
│  }              │
└─────────────────┘

When rendering campaign:
1. Load campaign by ID/slug
2. Load NFT by campaign.nft_id
3. Display NFT details within campaign

When filtering NFTs for dropdown:
const availableNFT = allNfts.filter(
  nft => nft.status === 'ready' || nft.status === 'live'
);
```

---

## 🎨 UI Layout Reference

```
┌────────────────────────────────────────────────────────────┐
│  CREATE NFT FORM LAYOUT                                    │
└────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓  │
│  ┃  Page Header: Create NFT                            ┃  │
│  ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛  │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  NFT Name: [________________________]              │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  NFT Image: [📁 Choose File] [No file chosen]     │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Description:                                       │    │
│  │  [                                                  │    │
│  │                                                     │    │
│  │  ]                                                  │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Secret Message:                                    │    │
│  │  [                                                  │    │
│  │                                                     │    │
│  │  ]                                                  │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  Network: ☐ Ethereum  ☐ Solana  ☐ Polygon              │
│                                                              │
│  Do you want to sell? ◯ Yes  ◯ No                       │
│                                                              │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                │
│  │ Price   │  │ Copies  │  │Royalties│                │
│  │ [€ ___] │  │ [_____] │  │ [___%]  │                │
│  └─────────┘  └─────────┘  └─────────┘                │
│                                                              │
│  [Save draft]                    [Validate →]              │
└──────────────────────────────────────────────────────────────┘
```

```
┌────────────────────────────────────────────────────────────┐
│  CREATE CAMPAIGN FORM LAYOUT                               │
└────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│  ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓  │
│  ┃  Page Header: Create Campaign                       ┃  │
│  ┗━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┛  │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Campaign Name: [_______________________________]  │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Campaign Slug: [_______________________________]  │    │
│  │  ✓ Campaign slug is available                      │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Campaign Title: [_____________________________]   │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Project Website: [____________________________]   │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Keywords: [blockchain] [nft] [+ Add]              │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Banner: [📁 Drag & Drop or Click]                │    │
│  │          ┌──────────────────┐                       │    │
│  │          │   Preview Area   │                       │    │
│  │          └──────────────────┘                       │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Logo: [📁 Drag & Drop or Click]                  │    │
│  │        ┌──────────────┐                             │    │
│  │        │   Preview    │                             │    │
│  │        └──────────────┘                             │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  End Date: [📅 MM/DD/YYYY]                         │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Campaign Description (Rich Text):                  │    │
│  │  ┌────────────────────────────────────────────┐    │    │
│  │  │ [B] [I] [U] │ [H1] [H2] │ [•] [1.] │ [🔗] │    │    │
│  │  ├────────────────────────────────────────────┤    │    │
│  │  │                                            │    │    │
│  │  │  Welcome to the Protocol...                │    │    │
│  │  │                                            │    │    │
│  │  └────────────────────────────────────────────┘    │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Select your NFT: [▼ Protocol Launch Badge]       │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Data Fields to Collect:                            │    │
│  │  ☑ Wallet Address (required)                       │    │
│  │  ☑ Email (required)                                │    │
│  │  ☐ First Name                                      │    │
│  │  ☐ Last Name                                       │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  [Click here to preview your campaign]                     │
│                                                              │
│  [Save draft]                          [Submit]            │
└──────────────────────────────────────────────────────────────┘
```

---

## 🔍 Debugging Flowchart

```
Issue Encountered?
        │
        ▼
┌───────────────────┐
│ Check Console     │ ← F12 → Console tab
│ Any errors?       │
└────┬────────┬─────┘
     │        │
    Yes      No
     │        │
     ▼        ▼
┌─────────┐ ┌──────────────┐
│ Red     │ │ Check Network│ ← F12 → Network tab
│ Errors? │ │ Tab          │
└────┬────┘ └──────┬───────┘
     │             │
     ▼             ▼
Fix error    ┌────────────┐
based on     │ Failed API │
message      │ calls?     │
             └──────┬─────┘
                    │
               Yes  │  No
                    │   │
                    ▼   ▼
            ┌─────────┐ ┌────────────┐
            │ Check   │ │ Check Form │
            │ Status  │ │ Validation │
            │ Code    │ └──────┬─────┘
            └────┬────┘        │
                 │             │
            4xx/5xx           ▼
                 │      ┌─────────────┐
                 ▼      │ Missing req │
            Backend     │ fields?     │
            issue       └──────┬──────┘
                               │
                              Yes
                               │
                               ▼
                        Fill missing
                        fields
```

---

**End of Visual Workflow Guide**  
*Refer to CHEAT_SHEET.md for quick commands*  
*Refer to QUICK_TASK_GUIDE.md for detailed steps*

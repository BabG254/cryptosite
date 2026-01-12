# MTNG Chain Assessment - Quick Task Execution Guide

⏱️ **Total Time: 50 minutes**

---

## 🚀 Pre-Flight Checklist (2 minutes)

```powershell
# 1. Start the application
cd "c:\Users\ndrwb\OneDrive\Desktop\PROJECTS\fetch-the-most-active-workplaces-8d3db41263f348c1ba6"
npm start
# or yarn start
```

**Browser Setup:**
1. Open http://localhost:3000
2. Open DevTools (F12)
3. Open Network tab
4. Open Console tab
5. Login with:
   - Email: `mtngtest@chain.biz`
   - Password: `testpassword`

---

## ✅ TASK 1: Create NFT Draft (10 minutes)

### Quick Steps:
1. Navigate to `/dashboard/nfts`
2. Click **"Create new NFT"** button
3. Fill the form:

   **Info Tab:**
   - ✏️ NFT Name: `Protocol Launch Badge`
   - 📷 Image: Upload a PNG/JPG file
   - 📝 Description: 
     ```
     Exclusive launch badge for early protocol supporters. 
     This NFT grants special access and commemorates your participation 
     in our protocol genesis event.
     ```
   - 💬 Secret Message:
     ```
     Thank you for being an early supporter! 
     This badge represents your commitment to our protocol's future.
     ```
   - 🌐 Network: Select **Solana** (or Ethereum)
   - 💰 Do you want to sell? **Yes** or **No**
   - 💵 Price (if selling): `10` EUR
   - 📊 Copies: `100`
   - 👑 Royalties: `5` (5%)

4. Click **"Save draft"** button

### Verification:
- ✅ Toast notification: "Successfully saved Protocol Launch Badge"
- ✅ Redirected to `/dashboard/nfts`
- ✅ NFT appears in **Draft** tab
- ✅ Counter shows +1 draft NFT
- ✅ No console errors

**DevTools Check:**
- Network tab: Look for `POST /nfts` or localStorage update
- Console: Should be clean (no errors)

---

## ✅ TASK 2: Promote NFT to Ready (10 minutes)

### Quick Steps:
1. Stay on `/dashboard/nfts` (Draft tab)
2. Find "Protocol Launch Badge"
3. Click **Edit** icon (pencil icon)
4. Review the NFT details
5. Click through to **Confirmation** tab
6. Click **"Validate"** button (this promotes to ready/live)

### Alternative Method:
If validation button doesn't change status, you need to:
1. Navigate through tabs: Info → Confirmation
2. In confirmation tab, click **"Validate"** instead of "Save draft"
3. This triggers `currentTab === 'finish'` which sets `status: 'ready', paid: true`

### Verification:
- ✅ Toast notification: "Successfully published Protocol Launch Badge"
- ✅ NFT moves from Draft to **Live** tab
- ✅ Status badge shows "Ready" or "Live"
- ✅ No console errors

**Test Campaign Selector:**
1. Go to `/dashboard/campaigns`
2. Click "Create new campaign"
3. Scroll to "Select your NFT" dropdown
4. ✅ "Protocol Launch Badge" should appear in the list

---

## ✅ TASK 3: Build Distribution Campaign (15 minutes)

### Quick Steps:
1. Navigate to `/dashboard/campaigns`
2. Click **"Create new campaign"** button

3. Fill the comprehensive form:

   **Campaign Name:** `Protocol Launch Campaign`
   
   **Campaign Slug:**
   - Type: `protocol-launch-campaign`
   - Click outside field to trigger slug check
   - ✅ Wait for "Campaign slug is available" message
   
   **Campaign Title:** `Join the Protocol Launch - Exclusive NFT Badge`
   
   **Project Website:** `https://protocol-launch.example.com`
   
   **Keywords:**
   - Add keyword: `blockchain`
   - Add keyword: `nft`
   - Add keyword: `protocol-launch`
   - Add keyword: `web3`
   - Add keyword: `ethereum` (or `solana`)
   
   **Banner Image:**
   - Upload a banner image (recommended 1450×300px)
   - Or use any landscape image
   
   **Logo:**
   - Upload a logo image (recommended 500×500px)
   - Or use any square image
   
   **End Date:**
   - Select a future date (e.g., 30 days from now)
   
   **Campaign Description (Rich Text):**
   ```
   # Welcome to the Protocol Launch Campaign
   
   We're excited to announce our genesis NFT collection for early supporters.
   
   ## What You Get:
   - Exclusive Protocol Launch Badge NFT
   - Early access to protocol features
   - Community governance rights
   - Special holder benefits
   
   ## How to Participate:
   1. Fill out the registration form
   2. Provide your wallet address
   3. Receive your unique NFT badge
   
   Join us in building the future of decentralized protocols!
   ```
   
   **Select your NFT:**
   - Choose: `Protocol Launch Badge` from dropdown
   
   **Data Fields to Collect:**
   - Field already includes: first_name, last_name, email, walletAddress
   - Ensure at least `walletAddress` and `email` are marked as **required**

4. Click **"Save draft"** button

### Verification:
- ✅ Toast notification: "Successfully saved Protocol Launch Campaign"
- ✅ Redirected to `/dashboard/campaigns`
- ✅ Campaign appears in **Draft** tab
- ✅ All metadata visible (name, slug, title, NFT)
- ✅ Images display correctly
- ✅ No console errors

**DevTools Check:**
- Network tab: `POST /campaigns` with multipart/form-data
- Response should include campaign object with all fields
- Status: 201 Created or 200 OK

---

## ✅ TASK 4: Review and Iterate (7 minutes)

### Quick Steps:
1. Stay on `/dashboard/campaigns` (Draft tab)
2. Find "Protocol Launch Campaign"
3. Click **"Edit"** button (pencil icon)
4. Scroll down and click **"Click here to preview your campaign"** button

   **What Happens:**
   - New browser tab opens
   - URL: `/auth/register/campaign/protocol-launch-campaign`
   - Shows public-facing campaign page

5. **Review the preview:**
   - ✅ Banner displays correctly
   - ✅ Logo displays correctly
   - ✅ Title shows: "Join the Protocol Launch - Exclusive NFT Badge"
   - ✅ Description renders properly (HTML formatting)
   - ✅ NFT details visible
   - ✅ Form fields present (wallet, email, etc.)
   - ✅ No broken images
   - ✅ Layout is responsive

6. **Check DevTools:**
   - Console: No errors
   - Network: All assets load successfully

7. **Make an update:**
   - Close preview tab
   - Return to edit page
   - Change Campaign Title to: `Join the Protocol Launch - Limited Edition NFT`
   - Click **"Save"** button (not Submit)

8. **Preview again:**
   - Click preview button again
   - ✅ New title appears immediately
   - ✅ All other content unchanged

### Verification:
- ✅ Preview renders without errors
- ✅ All media loads correctly
- ✅ NFT metadata accurate
- ✅ Layout visually correct
- ✅ Edit changes visible on refresh
- ✅ Campaign still in draft state (eligible for launch)

**Protocol Readiness Check:**
- Document observations about:
  - Token identifiers in NFT data
  - Royalty calculations (5% set earlier)
  - Campaign allocation rules
  - Participant data requirements

---

## 🎯 Final Checklist

### All Tasks Complete?
- [ ] ✅ Task 1: NFT "Protocol Launch Badge" in Draft → Done
- [ ] ✅ Task 2: NFT promoted to Ready/Live → Done
- [ ] ✅ Task 3: Campaign "Protocol Launch Campaign" created → Done
- [ ] ✅ Task 4: Campaign previewed and updated → Done

### Quality Checks
- [ ] No console errors throughout workflow
- [ ] All network requests successful (200/201 responses)
- [ ] Redux state updated correctly (check Redux DevTools if installed)
- [ ] NFT visible in campaign selector
- [ ] Campaign preview renders correctly
- [ ] All images display properly

### Documentation
- [ ] Fill out `ASSESSMENT_NOTES.md` with:
  - Time spent on each task
  - Issues encountered
  - Technical observations
  - Protocol readiness notes
  - Questions for team

---

## 🐛 Troubleshooting

### NFT Not Appearing in Campaign Selector?
**Cause:** NFT status is still 'draft'  
**Fix:** 
1. Edit NFT
2. Click "Validate" button (not "Save draft")
3. This sets `status: 'ready'`

### Slug Validation Fails?
**Cause:** Slug already exists or contains invalid characters  
**Fix:**
1. Try: `protocol-launch-campaign-2`
2. Or: `launch-badge-campaign`
3. Click outside field to trigger check
4. Wait for green "available" message

### Preview Opens Blank Page?
**Cause:** Campaign not saved or slug invalid  
**Fix:**
1. Save campaign first
2. Check slug is valid (lowercase, hyphens only)
3. Check no required fields are missing

### Images Not Uploading?
**Cause:** File size too large or invalid format  
**Fix:**
1. Use PNG or JPG only
2. Keep file size < 5MB
3. Try different image

### Console Errors?
**Common Errors:**
- `Failed to load resource`: Network issue, check backend running
- `Cannot read property of undefined`: Missing data, check form completion
- `Validation error`: Check all required fields filled

---

## 💾 Commit Strategy

After completing all tasks:

```powershell
# Stage all changes
git add .

# Commit with detailed message
git commit -m "feat: Complete MTNG Chain technical assessment

Tasks completed:
- Create NFT draft 'Protocol Launch Badge' with full metadata
- Promote NFT from draft to ready status
- Create campaign 'Protocol Launch Campaign' with all required fields
- Preview and iterate on campaign (updated title)

Technical highlights:
- Redux state management with nftSlice and campaignSlice
- Formik/Yup validation for all forms
- Multi-step NFT creation flow
- Campaign preview with public-facing view
- Image upload handling (banner, logo, NFT)
- Slug uniqueness validation
- Date picker for campaign end date
- Rich text editor for description

All success criteria met:
- NFTs and campaigns persist in Redux store
- Counter badges update correctly
- No console errors
- All network requests successful
- Campaign preview renders correctly"

# Push to remote
git push origin main
```

---

## 📊 Time Tracking

Use this template to track your time:

```
Start Time: [HH:MM]

Task 1 Start: [HH:MM]
Task 1 End: [HH:MM]
Task 1 Duration: [X minutes]

Task 2 Start: [HH:MM]
Task 2 End: [HH:MM]
Task 2 Duration: [X minutes]

Task 3 Start: [HH:MM]
Task 3 End: [HH:MM]
Task 3 Duration: [X minutes]

Task 4 Start: [HH:MM]
Task 4 End: [HH:MM]
Task 4 Duration: [X minutes]

Documentation Start: [HH:MM]
Documentation End: [HH:MM]
Documentation Duration: [X minutes]

End Time: [HH:MM]
Total Time: [X minutes] / 50 minutes
```

---

## 🎓 Key Learnings to Document

After completing, note these in `ASSESSMENT_NOTES.md`:

1. **Architecture Understanding:**
   - How does the NFT → Campaign relationship work?
   - Where is validation enforced (frontend vs backend)?
   - How is state persisted (localStorage vs API)?

2. **Code Patterns:**
   - Redux Toolkit patterns (createSlice, createAsyncThunk)
   - Formik form handling with Yup validation
   - File upload handling (multipart/form-data)
   - Test mode detection for local development

3. **UX Insights:**
   - Multi-step form flow (Info → Confirmation → Finish)
   - Preview functionality (opens in new tab)
   - Slug generation and validation UX
   - Image upload feedback

4. **Protocol Considerations:**
   - How are NFTs minted (blockchain integration)?
   - Where are immutable identifiers stored?
   - How is distribution managed?
   - What's the payment flow?

---

**Good luck! 🚀**

Remember:
- Work efficiently but thoroughly
- Document as you go
- Check DevTools frequently
- Ask questions if stuck
- Focus on completion over perfection

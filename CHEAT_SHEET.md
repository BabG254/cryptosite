# ⚡ MTNG Assessment - Quick Reference Cheat Sheet

**🎯 Goal:** Complete 4 tasks in 50 minutes  
**📧 Login:** mtngtest@chain.biz / testpassword  
**⏰ Time:** Task1(10m) + Task2(10m) + Task3(15m) + Task4(7m) + Docs(8m)

---

## 🔥 Critical URLs

```
Dashboard:     http://localhost:3000/dashboard
NFT List:      http://localhost:3000/dashboard/nfts
NFT Create:    http://localhost:3000/dashboard/nfts/create
Campaign List: http://localhost:3000/dashboard/campaigns  
Campaign Create: http://localhost:3000/dashboard/campaigns/create
Preview:       http://localhost:3000/auth/register/campaign/{slug}
```

---

## ⚡ Task 1: NFT Draft (10 min)

```
1. Click: "Create new NFT"
2. Fill:
   - Name: Protocol Launch Badge
   - Image: [Upload PNG/JPG]
   - Description: [Protocol launch text]
   - Message: [Holder message]
   - Network: Solana/Ethereum
   - Sell: Yes → Price: €10
   - Copies: 100
   - Royalties: 5%
3. Click: "Save draft"
4. ✅ Check: Draft tab, counter +1, no errors
```

**Quick Verification:**
- F12 → Console → No errors ✓
- F12 → Network → POST /nfts → 201 ✓
- NFT shows in list ✓

---

## ⚡ Task 2: NFT Promotion (10 min)

```
1. Draft tab → Find "Protocol Launch Badge"
2. Click: Edit icon (pencil)
3. Navigate through tabs to Confirmation
4. Click: "Validate" (not "Save draft")
5. ✅ Check: Live tab, status=ready, in campaign dropdown
```

**Quick Verification:**
- NFT moved to Live tab ✓
- Go to Create Campaign ✓
- NFT dropdown shows "Protocol Launch Badge" ✓

---

## ⚡ Task 3: Campaign Creation (15 min)

```
1. Click: "Create new campaign"
2. Fill (copy-paste ready):

Name:     Protocol Launch Campaign
Slug:     protocol-launch-campaign
Title:    Join the Protocol Launch - Exclusive NFT Badge
Website:  https://protocol-launch.example.com
Keywords: blockchain, nft, protocol-launch, web3, ethereum
Banner:   [Upload landscape image]
Logo:     [Upload square image]
End Date: [30 days from now]
Description: [Rich text - see below]
NFT:      Protocol Launch Badge
Fields:   walletAddress (required), email (required)

3. Click: "Save draft"
4. ✅ Check: Draft tab, slug validated, all assets visible
```

**Rich Text Template:**
```
# Welcome to the Protocol Launch Campaign

We're excited to announce our genesis NFT collection.

## What You Get:
- Exclusive Protocol Launch Badge NFT
- Early access to protocol features
- Community governance rights

## How to Participate:
1. Fill out the registration form
2. Provide your wallet address
3. Receive your unique NFT badge
```

**Quick Verification:**
- F12 → Network → POST /campaigns → 201 ✓
- Campaign in Draft tab ✓
- Slug check passed (green message) ✓

---

## ⚡ Task 4: Preview & Update (7 min)

```
1. Draft tab → Find campaign
2. Click: Edit
3. Click: "Click here to preview your campaign"
4. New tab opens → Review everything
5. Close preview
6. Change title: "...Limited Edition NFT"
7. Click: "Save"
8. Preview again → Verify change
9. ✅ Check: No errors, layout good, change visible
```

**Quick Verification:**
- Preview loads without errors ✓
- All images display ✓
- Title updated after edit ✓

---

## 🚨 Common Issues & Fixes

### NFT Not in Campaign Dropdown?
```
Problem: Status still 'draft'
Fix: Edit NFT → Click "Validate" (not "Save draft")
```

### Slug Validation Fails?
```
Problem: Slug already exists
Fix: Try "protocol-launch-campaign-2"
```

### Images Not Uploading?
```
Problem: File too large or wrong format
Fix: Use PNG/JPG < 5MB
```

### Preview Blank?
```
Problem: Campaign not saved
Fix: Save campaign first, then preview
```

---

## 📋 Validation Quick Check

### NFT Form Must Have:
- ✅ Name (2-80 chars)
- ✅ Image (PNG/JPG)
- ✅ Description (2-500 chars)
- ✅ Message (2-500 chars)
- ✅ Network selected
- ✅ Price (if selling)
- ✅ Copies (1-1000000)
- ✅ Royalties (0-50%)

### Campaign Form Must Have:
- ✅ Name
- ✅ Slug (unique, lowercase, hyphens)
- ✅ Title
- ✅ Website
- ✅ Keywords (at least 1)
- ✅ Banner image
- ✅ Logo image
- ✅ Description (rich text)
- ✅ NFT selected (status=ready)
- ✅ End date (future)

---

## 🔍 DevTools Checklist

### Console Tab
```
✅ Should be clean (no red errors)
⚠️ Warnings are OK
❌ Any red errors = investigate
```

### Network Tab
```
✅ POST /nfts → 200/201
✅ GET /campaigns/slugCheck → 200
✅ POST /campaigns → 200/201
✅ PATCH /campaigns/:id → 200
✅ All images loaded
```

### Application Tab (localStorage)
```
Check:
- test-nfts (if test mode)
- test-campaigns (if test mode)
```

---

## 📊 Time Tracking Template

```
⏱️ Task 1 Start: __:__
⏱️ Task 1 End:   __:__  Duration: __ min

⏱️ Task 2 Start: __:__
⏱️ Task 2 End:   __:__  Duration: __ min

⏱️ Task 3 Start: __:__
⏱️ Task 3 End:   __:__  Duration: __ min

⏱️ Task 4 Start: __:__
⏱️ Task 4 End:   __:__  Duration: __ min

⏱️ Docs Start:   __:__
⏱️ Docs End:     __:__  Duration: __ min

Total: __ / 50 minutes
```

---

## 🎨 Sample Image Specs

### NFT Image
- **Format:** PNG or JPG
- **Dimensions:** 512×512px (square) or any reasonable size
- **Size:** < 5MB
- **Use:** Any relevant image (badge, logo, art)

### Campaign Banner
- **Format:** PNG or JPG
- **Recommended:** 1450×300px (landscape)
- **Size:** < 5MB
- **Use:** Header banner for campaign

### Campaign Logo
- **Format:** PNG or JPG
- **Recommended:** 500×500px (square)
- **Size:** < 5MB
- **Use:** Project logo/icon

---

## 💻 Key Code Locations

```javascript
// NFT Redux Action
import { createNFT, updateNFT } from './store/nftSlice';

// Campaign Redux Action  
import { createCampaign, updateCampaign } from './store/campaignSlice';

// NFT Validation Schema
import { createNFTSchema } from './schema/createNft';

// NFT Creation Component
// src/pages/NFT/CreateNFT.js

// Campaign Creation Component
// src/CreateCampaign.js

// Preview Component
// src/pages/Auth/RegisterWithCampaign/RegisterWithCampaign.js
```

---

## 🧪 Quick Testing Commands

```powershell
# Start app
npm start

# Run tests (if available)
npm test

# Check for errors
npm run lint

# Build (verify no errors)
npm run build
```

---

## ✅ Success Criteria Summary

### Task 1: NFT Draft
- [ ] NFT in Draft tab
- [ ] Counter +1
- [ ] Selectable in campaign
- [ ] No errors

### Task 2: NFT Ready
- [ ] NFT in Live tab
- [ ] Status = ready
- [ ] In campaign dropdown
- [ ] No errors

### Task 3: Campaign
- [ ] Campaign in Draft tab
- [ ] Slug validated
- [ ] All assets visible
- [ ] NFT linked
- [ ] No errors

### Task 4: Preview
- [ ] Preview renders
- [ ] All images load
- [ ] Update works
- [ ] No errors

---

## 📝 Final Documentation Checklist

Before submitting:
- [ ] Fill out ASSESSMENT_NOTES.md
  - [ ] Task completion times
  - [ ] Issues encountered
  - [ ] Technical observations
  - [ ] Protocol readiness notes
- [ ] Take screenshots (optional)
- [ ] Update PR template with actual data
- [ ] Commit all changes
- [ ] Push to repository

---

## 🚀 Commit Template

```bash
git add .
git commit -m "feat: Complete MTNG Chain technical assessment

Tasks completed:
✅ Task 1: NFT Draft 'Protocol Launch Badge' created
✅ Task 2: NFT promoted to ready status  
✅ Task 3: Campaign 'Protocol Launch Campaign' created
✅ Task 4: Preview validated and updated

All success criteria met. No console errors."
```

---

## 🎯 Key Reminders

1. **Keep DevTools Open** - Monitor console & network constantly
2. **Test Mode Active** - Using test-user-123 with localStorage
3. **Slug Uniqueness** - Must check availability before saving
4. **Status Matters** - NFT must be 'ready' for campaigns
5. **Images Required** - All image fields are mandatory
6. **Save vs Validate** - Validate promotes status, Save keeps draft

---

## 🆘 Emergency Contacts

If stuck:
1. Check QUICK_TASK_GUIDE.md for detailed steps
2. Check ASSESSMENT_NOTES.md for troubleshooting
3. Review console/network errors
4. Try refreshing the page
5. Clear localStorage if needed: `localStorage.clear()`

---

## 🏁 Ready to Start?

1. ✅ Application running (`npm start`)
2. ✅ Browser open with DevTools (F12)
3. ✅ Logged in (mtngtest@chain.biz)
4. ✅ This cheat sheet open
5. ✅ Timer ready

**GO! 🚀**

---

*Good luck! Remember: Completion > Perfection*

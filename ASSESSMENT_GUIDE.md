# 🎯 MTNG Chain Technical Assessment Guide

**Complete documentation for the NFT Campaign Platform assessment**

---

## 📚 Documentation Suite Overview

This repository contains comprehensive documentation to help you complete the MTNG Chain technical assessment in 50 minutes. Choose your preferred documentation style:

### 📖 Documentation Files

| File | Purpose | Best For |
|------|---------|----------|
| **[CHEAT_SHEET.md](./CHEAT_SHEET.md)** | Quick reference guide | Fast lookup during assessment |
| **[QUICK_TASK_GUIDE.md](./QUICK_TASK_GUIDE.md)** | Detailed step-by-step instructions | Following along task by task |
| **[ASSESSMENT_NOTES.md](./ASSESSMENT_NOTES.md)** | Comprehensive documentation template | Recording your work and findings |
| **[WORKFLOW_DIAGRAM.md](./WORKFLOW_DIAGRAM.md)** | Visual flowcharts and diagrams | Understanding the big picture |
| **[PULL_REQUEST_TEMPLATE.md](./PULL_REQUEST_TEMPLATE.md)** | PR description template | Final submission |

---

## 🚀 Quick Start (Choose Your Path)

### Path 1: Speed Run (Experienced Developers)
1. Read [CHEAT_SHEET.md](./CHEAT_SHEET.md) (5 min)
2. Start application: `npm start`
3. Login: mtngtest@chain.biz / testpassword
4. Execute all 4 tasks (40 min)
5. Fill [ASSESSMENT_NOTES.md](./ASSESSMENT_NOTES.md) (5 min)

### Path 2: Guided Approach (Thorough Completion)
1. Read [QUICK_TASK_GUIDE.md](./QUICK_TASK_GUIDE.md) (10 min)
2. Review [WORKFLOW_DIAGRAM.md](./WORKFLOW_DIAGRAM.md) (5 min)
3. Start application: `npm start`
4. Login: mtngtest@chain.biz / testpassword
5. Follow detailed steps for each task (35 min)
6. Document as you go in [ASSESSMENT_NOTES.md](./ASSESSMENT_NOTES.md)
7. Prepare PR with [PULL_REQUEST_TEMPLATE.md](./PULL_REQUEST_TEMPLATE.md) (5 min)

### Path 3: First-Time Assessment (Maximum Support)
1. Read all documentation files (15 min)
2. Start application: `npm start`
3. Open [CHEAT_SHEET.md](./CHEAT_SHEET.md) in one window
4. Open [QUICK_TASK_GUIDE.md](./QUICK_TASK_GUIDE.md) in another
5. Execute tasks with both guides open (35 min)
6. Document in [ASSESSMENT_NOTES.md](./ASSESSMENT_NOTES.md) (10 min)

---

## 📋 The 4 Tasks (50 Minutes Total)

### ✅ Task 1: Create NFT Draft (10 minutes)
**Goal:** Create "Protocol Launch Badge" NFT with complete metadata

**Quick Steps:**
1. Navigate to NFT workspace
2. Click "Create new NFT"
3. Fill form (name, image, description, pricing, supply, royalties)
4. Click "Save draft"

**Success Criteria:**
- ✅ NFT in Draft tab
- ✅ Counter shows +1
- ✅ Selectable in campaigns
- ✅ No console errors

**Detailed Guide:** [QUICK_TASK_GUIDE.md - Task 1](./QUICK_TASK_GUIDE.md#-task-1-create-nft-draft-10-minutes)

---

### ✅ Task 2: Promote NFT to Ready (10 minutes)
**Goal:** Transition NFT from draft to campaign-ready state

**Quick Steps:**
1. Find NFT in Draft tab
2. Click Edit icon
3. Navigate to Confirmation tab
4. Click "Validate" button

**Success Criteria:**
- ✅ Status = "Ready/Live"
- ✅ NFT in Live tab
- ✅ Available in campaign selector
- ✅ No console errors

**Detailed Guide:** [QUICK_TASK_GUIDE.md - Task 2](./QUICK_TASK_GUIDE.md#-task-2-promote-nft-to-ready-10-minutes)

---

### ✅ Task 3: Build Distribution Campaign (15 minutes)
**Goal:** Create complete "Protocol Launch Campaign"

**Quick Steps:**
1. Navigate to Launchpad
2. Click "Create new campaign"
3. Fill comprehensive form (name, slug, title, keywords, images, description, NFT, fields)
4. Click "Save draft"

**Success Criteria:**
- ✅ Campaign in Draft tab
- ✅ Slug validated
- ✅ All assets visible
- ✅ NFT linked
- ✅ No console errors

**Detailed Guide:** [QUICK_TASK_GUIDE.md - Task 3](./QUICK_TASK_GUIDE.md#-task-3-build-distribution-campaign-15-minutes)

---

### ✅ Task 4: Review and Iterate (7 minutes)
**Goal:** Validate campaign preview and make updates

**Quick Steps:**
1. Find campaign in Draft tab
2. Click "Preview" button
3. Review public-facing view
4. Make minor update (change headline)
5. Save and preview again

**Success Criteria:**
- ✅ Preview renders correctly
- ✅ All assets load
- ✅ Changes propagate
- ✅ No console errors

**Detailed Guide:** [QUICK_TASK_GUIDE.md - Task 4](./QUICK_TASK_GUIDE.md#-task-4-review-and-iterate-7-minutes)

---

## 🛠️ Technology Stack

### Frontend
- **Framework:** React 18.x (JavaScript)
- **State:** Redux Toolkit
- **Forms:** Formik + Yup validation
- **API:** Axios
- **Rich Text:** TinyMCE
- **Styling:** SCSS

### Key Files
```
src/
├── pages/NFT/
│   ├── CreateNFT.js          # NFT creation (Tasks 1 & 2)
│   └── ListNFTS.js           # NFT dashboard
├── CreateCampaign.js         # Campaign creation (Task 3)
├── EditCampaign.js           # Campaign editing (Task 4)
├── store/
│   ├── nftSlice.js          # NFT Redux logic
│   └── campaignSlice.js     # Campaign Redux logic
└── schema/
    └── createNft.js         # Yup validation schemas
```

---

## 🔧 Setup & Installation

### Prerequisites
- Node.js (v14+)
- npm or yarn
- Modern browser (Chrome/Firefox/Edge)

### Installation
```powershell
# Navigate to project directory
cd "c:\Users\ndrwb\OneDrive\Desktop\PROJECTS\fetch-the-most-active-workplaces-8d3db41263f348c1ba6"

# Install dependencies
npm install
# or
yarn install

# Start development server
npm start
# or
yarn start
```

### Access Application
```
URL: http://localhost:3000
Email: mtngtest@chain.biz
Password: testpassword
```

---

## 📊 Assessment Checklist

### Pre-Assessment (5 minutes)
- [ ] Application installed and running
- [ ] Browser DevTools open (F12)
- [ ] Console tab visible
- [ ] Network tab visible
- [ ] Logged in successfully
- [ ] Documentation files open

### During Assessment (40 minutes)
- [ ] Task 1: NFT Draft created
- [ ] Task 2: NFT promoted to Ready
- [ ] Task 3: Campaign created
- [ ] Task 4: Preview validated and updated
- [ ] No console errors throughout
- [ ] All network requests successful
- [ ] Notes taken in ASSESSMENT_NOTES.md

### Post-Assessment (5 minutes)
- [ ] ASSESSMENT_NOTES.md completed
- [ ] Screenshots taken (optional)
- [ ] Code changes committed (if any)
- [ ] PR prepared with PULL_REQUEST_TEMPLATE.md
- [ ] Time tracking recorded

---

## 🧪 Testing & Verification

### Manual Testing
```powershell
# Start application
npm start

# Run tests (if available)
npm test

# Check linting
npm run lint

# Build production
npm run build
```

### DevTools Verification
**Console Tab:**
- Should be clean (no red errors)
- Warnings are acceptable

**Network Tab:**
- All API calls return 200/201
- Image uploads successful
- No failed requests

**Application Tab:**
- localStorage contains test data (if test mode)
- Redux state updates correctly

---

## 📝 Documentation Guide

### CHEAT_SHEET.md
**Purpose:** Quick reference for commands, URLs, and key information  
**Use When:** You need fast lookup during assessment  
**Contents:**
- Critical URLs
- Quick task steps
- Common issues & fixes
- Validation checklists
- DevTools checks

### QUICK_TASK_GUIDE.md
**Purpose:** Detailed step-by-step instructions for each task  
**Use When:** You want guided walkthrough  
**Contents:**
- Complete task instructions
- Copy-paste ready content
- Verification checkpoints
- Troubleshooting tips
- Time tracking template

### ASSESSMENT_NOTES.md
**Purpose:** Comprehensive documentation template for recording your work  
**Use When:** Documenting your assessment completion  
**Contents:**
- Task completion checklists
- Technical observations
- Protocol readiness assessment
- Code quality review
- Improvement recommendations
- Questions for team

### WORKFLOW_DIAGRAM.md
**Purpose:** Visual flowcharts and diagrams  
**Use When:** You want to understand the big picture  
**Contents:**
- Complete workflow map
- State flow diagrams
- Component hierarchy
- Data flow visualization
- UI layout reference
- Debugging flowchart

### PULL_REQUEST_TEMPLATE.md
**Purpose:** Comprehensive PR description template  
**Use When:** Preparing final submission  
**Contents:**
- Assessment summary
- Technical implementation details
- Protocol readiness assessment
- Code quality review
- Testing results
- Reflections and learnings

---

## 🐛 Troubleshooting

### Common Issues

#### NFT Not in Campaign Dropdown
**Problem:** NFT status is still 'draft'  
**Solution:** Edit NFT → Click "Validate" (not "Save draft")

#### Slug Validation Fails
**Problem:** Slug already exists or invalid format  
**Solution:** Try different slug (e.g., protocol-launch-campaign-2)

#### Images Not Uploading
**Problem:** File size too large or wrong format  
**Solution:** Use PNG/JPG < 5MB

#### Preview Opens Blank Page
**Problem:** Campaign not saved or slug invalid  
**Solution:** Save campaign first, ensure slug is valid

#### Console Errors
**Problem:** JavaScript errors breaking functionality  
**Solution:** 
1. Read error message carefully
2. Check if required fields are missing
3. Verify API is running
4. Clear browser cache if needed

**See:** [CHEAT_SHEET.md - Troubleshooting](./CHEAT_SHEET.md#-common-issues--fixes)

---

## 💡 Tips for Success

### Time Management
- ⏰ Set timer for each task (10/10/15/7 minutes)
- 🚀 Move on if stuck (document issue, continue)
- 📝 Document as you go (don't save for end)

### Quality Checks
- 👀 Keep DevTools open always
- ✅ Verify each task before moving on
- 🐛 Note any issues immediately
- 📸 Take screenshots for evidence (optional)

### Best Practices
- 📋 Follow checklist systematically
- 🎯 Focus on completion over perfection
- ❓ Ask questions if requirements unclear
- 💾 Save/commit work regularly

---

## 📚 Additional Resources

### Project Documentation
- [README.md](./README.md) - Project overview
- [QUICK_START_GUIDE.md](./QUICK_START_GUIDE.md) - Quick start guide
- [TECHNICAL_ASSESSMENT_REQUIREMENTS.md](./TECHNICAL_ASSESSMENT_REQUIREMENTS.md) - Official requirements

### External Resources
- [React Documentation](https://react.dev)
- [Redux Toolkit Documentation](https://redux-toolkit.js.org)
- [Formik Documentation](https://formik.org)
- [Yup Validation](https://github.com/jquense/yup)

---

## 🎓 Learning Objectives

After completing this assessment, you will have demonstrated:

1. **React Proficiency**
   - Component lifecycle
   - State management
   - Event handling
   - Conditional rendering

2. **Redux Expertise**
   - Redux Toolkit patterns
   - Async actions with thunks
   - State selectors
   - Error handling

3. **Form Handling**
   - Formik integration
   - Yup validation schemas
   - Field-level validation
   - Error messaging

4. **API Integration**
   - REST API calls
   - File uploads
   - Error handling
   - Response parsing

5. **UX Understanding**
   - Multi-step workflows
   - Real-time feedback
   - Preview functionality
   - Draft/save patterns

---

## 🔐 Test Mode Information

This application includes a **test mode** for local development and assessment:

### Test Mode Detection
```javascript
if (auth.value.user?._id === 'test-user-123') {
  // Use localStorage instead of API
}
```

### Test Mode Features
- **Data Persistence:** Uses localStorage instead of backend API
- **Mock Responses:** Simulates API responses
- **File Handling:** Converts images to base64 data URLs
- **No Server Required:** Works offline

### Test Credentials
```
Email: mtngtest@chain.biz
Password: testpassword
User ID: test-user-123
```

### localStorage Keys
- `test-nfts` - Stores NFT data
- `test-campaigns` - Stores campaign data

---

## 🚀 Getting Help

### During Assessment
1. Check [CHEAT_SHEET.md](./CHEAT_SHEET.md) for quick fixes
2. Review [QUICK_TASK_GUIDE.md](./QUICK_TASK_GUIDE.md) for detailed steps
3. Inspect DevTools console and network tabs
4. Document issues in [ASSESSMENT_NOTES.md](./ASSESSMENT_NOTES.md)

### After Assessment
1. Review [ASSESSMENT_NOTES.md](./ASSESSMENT_NOTES.md) questions section
2. Prepare questions for team discussion
3. Review code for areas of improvement
4. Consider additional testing scenarios

---

## 📞 Contact Information

**Assessment Questions:**
- Document in ASSESSMENT_NOTES.md
- Include in PR description
- Prepare for follow-up discussion

**Technical Issues:**
- Check browser console
- Verify Node.js version
- Clear npm cache: `npm cache clean --force`
- Reinstall dependencies: `rm -rf node_modules && npm install`

---

## ✨ Final Checklist

Before submitting:

### Code Quality
- [ ] No console errors
- [ ] All network requests successful
- [ ] All features working as expected
- [ ] Code is clean and readable

### Documentation
- [ ] ASSESSMENT_NOTES.md completed
- [ ] Time tracking recorded
- [ ] Issues documented
- [ ] Questions prepared

### Submission
- [ ] All changes committed
- [ ] PR description complete
- [ ] Screenshots included (optional)
- [ ] Ready for review

---

## 🎯 Success Criteria Summary

### Must Complete
✅ All 4 tasks completed within 50 minutes  
✅ NFT created and promoted to Ready  
✅ Campaign created with all required fields  
✅ Preview validated and iteration completed  
✅ Clean console (no errors)  
✅ All network requests successful  
✅ Documentation completed  

### Additional Credit
🌟 Code changes well-documented  
🌟 Issues identified and solutions proposed  
🌟 Protocol readiness thoroughly assessed  
🌟 Improvement recommendations detailed  
🌟 Questions demonstrate deep understanding  

---

## 📖 Documentation Hierarchy

```
START HERE
    │
    ▼
ASSESSMENT_GUIDE.md (this file)
    │
    ├─── Quick Start? ────▶ CHEAT_SHEET.md
    │
    ├─── Detailed Steps? ─▶ QUICK_TASK_GUIDE.md
    │
    ├─── Visual Guide? ───▶ WORKFLOW_DIAGRAM.md
    │
    ├─── Recording Work? ─▶ ASSESSMENT_NOTES.md
    │
    └─── Final PR? ───────▶ PULL_REQUEST_TEMPLATE.md
```

---

**Assessment Duration:** 50 minutes  
**Last Updated:** November 16, 2025  
**Version:** 1.0.0  

**Good luck! 🚀**

Remember: Focus on completion, document thoroughly, and ask questions when needed. This assessment is designed to evaluate your understanding of the codebase and ability to navigate complex workflows.

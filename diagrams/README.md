# RP Disciplemaking Pathway - Diagrams

Visual documentation for the Redemption Point Disciplemaking Pathway App.

## Completed Diagrams (Priority 1) ✅

### Architecture Diagrams

1. **System Architecture Overview** - `01-architecture/system-overview.mmd`
   - Complete system with all layers: UI, Core Features, Companion System, Admin, Data
   - Shows flow from Guest/Member → Features → Backend integration
   - Color-coded by functional area

2. **Three-System Integration** - `01-architecture/three-system-integration.mmd`
   - Detailed integration between WordPress, ChMeetings, and Disciple.Tools
   - Shows Integration Service middleware layer
   - Identifies data authority for each system
   - Webhook and sync flows included

3. **REST API Endpoints** - `01-architecture/rest-api-endpoints.mmd`
   - Complete API surface: Public, Authenticated, Admin endpoints
   - Authentication methods and permission checks
   - Request/response example for signup flow

### User Journey Diagrams

4. **Guest Signup Journey** - `03-workflows/guest-signup-journey.mmd`
   - Step-by-step flow from browsing map to signup completion
   - Includes decision points and next step recommendations
   - Backend processing shown with dotted lines

5. **Member Progress Journey** - `03-workflows/member-progress-journey.mmd`
   - Complete flow for logged-in members tracking progress
   - Mark waypoints as Started/In Progress/Completed
   - Personal dashboard and progress indicators

6. **Companion Offer Journey** - `03-workflows/companion-offer-journey.mmd`
   - Mentor/companion offering workflow
   - Admin matching process
   - Ongoing mentorship tracking

---

## How to View These Diagrams

### Option 1: VS Code (Recommended)
1. Install extension: "Mermaid Preview" (bierner.markdown-mermaid)
2. Open any `.mmd` file
3. Right-click → "Open Preview to the Side"

### Option 2: Mermaid Live Editor
1. Go to https://mermaid.live
2. Copy/paste content from any `.mmd` file
3. View and export as SVG/PNG

### Option 3: Command Line (for exports)
```bash
# Install mermaid-cli
npm install -g @mermaid-js/mermaid-cli

# Generate SVG
mmdc -i diagrams/01-architecture/system-overview.mmd \
     -o diagrams/01-architecture/exports/system-overview.svg

# Generate PNG (high-res)
mmdc -i diagrams/01-architecture/system-overview.mmd \
     -o diagrams/01-architecture/exports/system-overview.png \
     -w 2400 -H 1800
```

---

## Diagram Status Summary

| Priority | Category | Count | Status |
|----------|----------|-------|--------|
| 🔴 1 | Architecture | 3/3 | ✅ Complete |
| 🔴 1 | User Journeys | 3/3 | ✅ Complete |
| 🔴 1 | **TOTAL** | **6/6** | **✅ Complete** |
| 🟡 2 | Data Models | 0/4 | 📋 Planned |
| 🟡 2 | Integration Workflows | 0/3 | 📋 Planned |
| 🟢 3 | UI/UX Wireframes | 0/3 | 📋 Planned |
| 📊 4 | Timeline | 0/1 | 📋 Planned |

---

## Next Steps

### To Export Diagrams (for documentation)
```bash
cd ~/workspace/RPDiscipleMakingPathway

# Export all Priority 1 diagrams
for file in diagrams/01-architecture/*.mmd diagrams/03-workflows/*journey.mmd; do
  name=$(basename "$file" .mmd)
  dir=$(dirname "$file")
  mmdc -i "$file" -o "$dir/exports/$name.svg"
  mmdc -i "$file" -o "$dir/exports/$name.png" -w 2400 -H 1800
done
```

### To Continue with Priority 2 (Data Models)
Next diagrams to create:
- WordPress Data Model (ERD)
- Identity Mapping
- Integration Workflow Sequences (3 diagrams)

See `docs/diagram-index.md` for complete specifications.

---

## Color Coding Convention

All diagrams use consistent color schemes:

- **Blue** (`#e1f5ff`) - Public/Member-facing interfaces
- **Yellow** (`#fff9c4`) - Core features & content
- **Purple** (`#f3e5f5`) - Companion/mentor system & authenticated features
- **Green** (`#e8f5e9`) - Admin tools & ChMeetings system
- **Pink** (`#fce4ec`) - Data layer & Disciple.Tools
- **Gray** (`#eeeeee`, dashed) - Backend processes

---

## Integration with Main Documentation

These diagrams should be referenced in:
- Main design specification document
- Developer onboarding guide
- API documentation
- Deployment runbooks

**Embed example in Markdown:**
```markdown
## System Architecture

![System Overview](diagrams/01-architecture/exports/system-overview.svg)

For detailed integration flows, see [Three-System Integration](diagrams/01-architecture/exports/three-system-integration.svg).
```

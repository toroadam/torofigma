# Mobbin App Analysis

This folder contains detailed UI/UX analysis of 11 top-performing apps from Mobbin, totaling 4,514 screens.

## Purpose

These analyses provide **real-world pattern references** for iCentral design work, complementing the theoretical guidelines in `/rules-and-guides/`.

## Structure

```
mobbin-analysis/
├── mobile/           # 6 apps, 1,673 screens
│   └── (analysis files)
├── web/              # 5 apps, 2,841 screens  
│   ├── attio-analysis.md       # CRM patterns (693 screens)
│   ├── plane-analysis.md       # Project management (403 screens)
│   ├── shopify-analysis.md     # Admin dashboard (1,088 screens)
│   └── pattern-summary.md      # Cross-app synthesis
└── README.md
```

## Apps Analyzed

### Web Apps (Most Relevant for iCentral)

| App | Screens | Relevance | Key Patterns |
|-----|---------|-----------|--------------|
| **Attio** | 693 | ⭐⭐⭐ | CRM, data tables, filters, kanban |
| **Shopify** | 1,088 | ⭐⭐⭐ | Admin dashboard, KPIs, settings |
| **Plane** | 403 | ⭐⭐ | Issue tracking, status workflows |
| Deel | 476 | ⭐ | HR forms, compliance |
| Fey | 181 | ⭐ | Finance UI |

### Mobile Apps (Reference)

| App | Screens | Focus Areas |
|-----|---------|-------------|
| **Revolut** | 656 | Finance dashboards |
| **Airbnb** | 363 | Search, booking |
| **Upwork** | 273 | Marketplace |
| Fuse | 138 | TBD |
| Apple Maps | 137 | Navigation |
| GO Club | 106 | TBD |

## Key Documents

### [pattern-summary.md](web/pattern-summary.md)
**Start here.** Synthesizes patterns across all apps into actionable recommendations for iCentral.

### [attio-analysis.md](web/attio-analysis.md)
Most relevant for data-heavy dashboard design. Covers nav rails, data tables, detail panels, filters.

### [shopify-analysis.md](web/shopify-analysis.md)
Essential for KPI cards, activity feeds, settings architecture.

### [plane-analysis.md](web/plane-analysis.md)
Useful for status-based workflows and issue-like item management.

## How to Use

1. **Before designing**: Review `pattern-summary.md` for universal patterns
2. **During design**: Reference specific app analyses for component patterns
3. **Design review**: Compare against documented best practices and anti-patterns

## Source Data

Raw screenshots exported from Mobbin are stored in `/mobbin/` (not committed to git due to size).

---

*Created as part of LYN-249: Phase 0 Design Guidelines Foundation*

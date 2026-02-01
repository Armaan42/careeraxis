# Job Search Filters Logic

> Rules for Search Query Construction and Filtering

---

## 1. Filter Dimensions
- **Keyword**: Full-text search on Title, Description, Skills
- **Location**: Radius-based search (GeoJSON)
- **Salary**: Range filtering (Min/Max)
- **Experience**: Level matching (Entry, Mid, Senior, etc.)
- **Job Type**: Multi-select (Full-time, Contract, Remote)

## 2. Matching Logic
- **Exact Match**: Title + Location = 100% Score
- **Partial Match**: Skills overlap > 50%

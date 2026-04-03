# GIS Portfolio

A collection of spatial analysis projects completed at the University of Miami using ArcGIS Pro and ArcGIS Online.

---

## 1. Miami-Dade County Traffic Collision Hotspot Analysis & Suitability Model

**Course:** GEG 410 — Geographic Information Systems II (Spring 2025)  
**Authors:** Thomas Potts, Mercan Yanyali  
**Tools:** ArcGIS Pro, ArcGIS Online  
**Data Sources:** Florida Department of Transportation (FDOT), Vision Zero Miami-Dade, Florida Highway Safety and Motor Vehicles (FLHSMV), Miami-Dade Open Data Hub

### Objective

Analyze Miami-Dade County traffic patterns to identify high-risk crash zones and determine which road segments are most suitable for infrastructure safety improvements.

### Methods

- Analyzed approximately 60,000 crash records (2019–2023) across Miami-Dade County
- Performed **Getis-Ord Gi* hotspot analysis** on total crash counts and killed-or-seriously-injured (KSI) incidents
- Conducted **spatial joins** to calculate crash density by municipality, identifying Miami (42% of local crashes) and Hialeah (21%) as highest-density areas
- Created **buffer analysis** around major roads to quantify the proportion of crashes occurring on high-traffic corridors
- Built a **weighted suitability model** using Raster Calculator with 6 reclassified layers:

| Factor | Weight | Source |
|--------|--------|--------|
| Crash density | 30% | Point density from crash records |
| Annual Average Daily Traffic (AADT) | 20% | FDOT, converted to raster |
| Driver intoxication | 15% | Point density from crash subset |
| Driver speeding | 15% | Point density from crash subset |
| Speed limits | 10% | Road network, converted to raster |
| Traffic light density | 10% | Point density from traffic light layer |

### Key Findings

- Highest-priority road segments concentrated along I-95 (especially northern exits/entrances) and within Miami and Miami Gardens municipalities
- High-traffic roads (above 75th percentile AADT: 26,500+ vehicles/day) strongly correlated with crash hotspot areas
- Local roads accounted for 32% of all crashes despite lower traffic volumes, suggesting infrastructure deficiencies beyond congestion alone

### Files

- `Miami_Dade_Traffic_Analysis.pdf` — Full project presentation (26 slides)

---

## 2. Combatting Urban Heat Island in Little River, Miami

**Course:** MSC 372 — Climate Resilience: A Multi-Faceted Approach (Fall 2025)  
**Authors:** Thomas Potts, Kendall Arnold, Gabi Geller, Harrison Wilmot  
**Tools:** ArcGIS Pro, ArcGIS Online  
**Data Sources:** Miami-Dade Open Data Hub, CDC Social Vulnerability Index, U.S. Census Bureau, University of Miami Heat Severity Data, Urban Tree Canopy Dataset

### Objective

Assess how urban heat island effects, limited tree canopy, and poor transit infrastructure intersect with social vulnerability in Miami's Little River Adaptation Action Area (LRAAA), and propose targeted interventions for climate resilience.

### Methods

- Calculated a **Heat Sensitivity Index** by weighing social vulnerability, age demographics, vehicle access, and poverty rates from Census data
- Overlaid **heat severity raster data** with **tree canopy coverage by census block** to identify areas where low canopy coincides with extreme heat
- Mapped **walking distances from 90+ bus stops to 4 cooling centers** using network analysis, classifying access as excellent (<5 min), moderate (5–10 min), limited (10–15 min), or poor (>15 min)
- Analyzed **bus stop infrastructure gaps**: only 27% of LRAAA stops have shelters, 59% have benches, and 66% are ADA accessible
- Conducted a separate **Sunday accessibility analysis** showing residents would face 35–105 minute walks to the single cooling center open on weekends

### Key Findings

- Little River has 32% of residents below 150% poverty (vs. 26% countywide) and 10% without vehicle access (vs. 7% countywide), which are populations most vulnerable to heat with fewest resources to cope
- Majority of bus stops fall into moderate-to-limited cooling center access, with weekend access critically worse
- Areas with lowest tree canopy overlap with highest heat severity and highest social vulnerability, confirming that heat exposure in Little River is an environmental justice issue

### Proposed Interventions

- **Tree planting** with native species (Live Oak, Shumard Oak, Brazilian Beauty Leaf) along sidewalks and in parks, targeting 40% canopy coverage for 2–4°C cooling
- **Bus stop shelter expansion** with shaded, green-roof designs in unsheltered stops
- **Expanded weekend bus service** during June–September heat season
- **Green bike lane corridors** separated from roads with shrubbery as a near-term albedo and cooling intervention

### Files

- `Climate_Resilience_in_Little_River.pdf` — Full project presentation (24 slides)

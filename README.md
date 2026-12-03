# UT Data

Structured, machine-readable data from public UT Austin sources: undergraduate catalog programs and courses for the 2020–22 through 2026–28 catalog editions, a verified department/course-prefix table, public IRRIS grade distributions for Fall 2022 through Spring 2026, and minimized public Course Evaluation Survey (CES) instructor and course ratings.

Catalog, grade-distribution and CES values come from public UT Austin pages or reports. Catalog records link to their source pages, and the grade and CES datasets name their source reports. Department prefixes are compiled from a 232-code source list and verified/enriched against the public catalog; each record says which source contains it. When a source does not publish a value, the field is `null` or absent as documented; nothing is guessed or filled in by hand. The data was collected only from public pages and reports, without signing in to UT Direct, running an Interactive Degree Audit (IDA), or using authenticated/Expanded Course Evaluation Survey data.

This is **not an official degree audit, institutional research report, or evaluation of instruction**. Use UT's IDA for a student's official progress, confirm requirements with an academic advisor, and use the linked UT sources as authoritative.

> **Repository rename:** this project is being rebranded from `IEXDevs/ut-catalog-data` to **UT Data**. Only the repository owner can perform the GitHub rename. After the repository is renamed to `IEXDevs/ut-data`, GitHub's rename redirect keeps existing `IEXDevs/ut-catalog-data` links working.

## Datasets

| Dataset | Files | Coverage | Current contents |
| --- | --- | --- | --- |
| Catalog programs and courses | [`CatalogData/2026-28`](CatalogData/2026-28), [`CatalogData/2024-26`](CatalogData/2024-26), [`CatalogData/2022-24`](CatalogData/2022-24), [`CatalogData/2020-22`](CatalogData/2020-22) | Catalog editions 2020–22 through 2026–28 | 1,290 program records and 49,238 course entries across four editions |
| Departments and course prefixes | [`DeptData/departments.json`](DeptData/departments.json) | Union of a 232-prefix course list and the 232 departments in the 2026–28 Courses A–Z index | 255 records: 209 in both sources, 23 prefix-list-only, 23 catalog-only |
| Grade distributions | [`GradesData`](GradesData) | Fall 2022 through Spring 2026 (Fall and Spring semesters) | 255,708 source grade rows grouped losslessly into 45,040 section records |
| Course Evaluation Survey (CES) | [`CESData/ces-public.json`](CESData/ces-public.json) | Public Blue faculty-results reports, Fall 2022 through Spring 2026 including summers | 50,409 minimized rows across 6,244 course keys and 11 semester labels |

## Quick start

```python
import json

# Catalog: a program and a course
catalog_index = json.load(open("CatalogData/2026-28/index.json"))
bscs = next(p for p in catalog_index["programs"] if p["slug"] == "computer-science-computer-science-option-bscompsci")
cs_courses = json.load(open("CatalogData/2026-28/courses/c-s.json"))["courses"]
c311 = next(c for c in cs_courses if c["code"] == "C S 311")
print(bscs["name"], bscs["totalHours"], c311["title"])

# Departments: canonical catalog metadata for a prefix
departments = json.load(open("DeptData/departments.json"))["departments"]
cs_department = next(d for d in departments if d["prefix"] == "C S")
print(cs_department["name"], cs_department["courseCount"])

# Grades: one section's grade counts
grades = json.load(open("GradesData/fall-2025.json"))
section = next(s for s in grades["sections"] if s["courseCode"] == "C S 311")
print(section["sectionNumber"], section["grades"])

# CES: public instructor/course ratings for one course key
ces = json.load(open("CESData/ces-public.json"))
for row in ces["courses"].get("C S 311", []):
    semester = ces["semesters"][row[0]]
    instructor, responses, instructor_avg = row[1], row[3], row[5]
    print(semester, instructor, responses, instructor_avg)
```

## Repository layout

```
CatalogData/
  2026-28/                    current catalog edition: programs, courses and quality report
  2024-26/                    archived catalog edition with 2025–26 addendum
  2022-24/                    archived catalog edition
  2020-22/                    archived catalog edition
DeptData/departments.json     department/course-prefix union table
GradesData/index.json         grade-distribution coverage and per-semester counts
GradesData/<semester>.json    one grade-distribution file per semester
CESData/ces-public.json       minimized public CES dataset; replace this file to update CES
```

## Catalog programs and courses

Structured degree, minor, certificate and course data from the public UT Austin undergraduate catalog and its archive. Every catalog record keeps a `source` URL.

### Editions

| Folder | Catalog | Source | Programs | Degrees | Minors | Certificates | Courses | Requirement format |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [`CatalogData/2026-28`](CatalogData/2026-28) | 2026–28 (current) | [catalog.utexas.edu](https://catalog.utexas.edu/undergraduate/) | 462 | 266¹ | 144 | 52 | 17,415 | Structured tables |
| [`CatalogData/2024-26`](CatalogData/2024-26) | 2024–26 with 2025–26 addendum | [archive/2025-26](https://catalog.utexas.edu/archive/2025-26/undergraduate/) | 292 | 135 | 123 | 34 | 11,269 | Numbered prose |
| [`CatalogData/2022-24`](CatalogData/2022-24) | 2022–24 | [archive/2023-24](https://catalog.utexas.edu/archive/2023-24/undergraduate/) | 267 | 123 | 112 | 32 | 10,670 | Numbered prose |
| [`CatalogData/2020-22`](CatalogData/2020-22) | 2020–22 | [archive/2020-21](https://catalog.utexas.edu/archive/2020-21/undergraduate/) | 269 | 127 | 109 | 33 | 9,884 | Numbered prose |

¹ 251 bachelor's degrees, 12 integrated bachelor's/master's programs and 3 dual degrees.

Students follow the catalog in effect when they entered UT (or a later one), so the archived editions cover current students who started in 2020 or later. Catalogs before 2020 are not included.

### Catalog quick start

```js
// Node.js 22+
import index from "./CatalogData/2026-28/index.json" with { type: "json" };
import cs from "./CatalogData/2026-28/courses/c-s.json" with { type: "json" };

const bscs = index.programs.find((p) => p.slug === "computer-science-computer-science-option-bscompsci");
const c311 = cs.courses.find((c) => c.code === "C S 311");
console.log(bscs.name, bscs.totalHours, c311.title, c311.hours.min);
```

```python
import json
courses = json.load(open("CatalogData/2026-28/courses/m.json"))["courses"]
four_hour = [c["code"] for c in courses if c["hours"]["min"] == 4]
```

```sh
# Every course that satisfies a core-curriculum component, with its component code
jq -r '.courses[] | select(.coreCurriculumSec) | [.code, .coreCurriculumSec, .coreCurriculumText] | @tsv' CatalogData/2026-28/courses/*.json
```

### Catalog layout

```
CatalogData/<edition>/
  index.json               every program, with summary fields and the quality counts
  quality.json             the quality report: every known gap, by slug or code
  reference.json           colleges, degree titles, majors by college and department, dual and integrated degrees (2026-28 only)
  programs/<slug>.json     one program: requirements, plan of study and metadata
  courses/index.json       every department in Courses A–Z
  courses/<dept>.json      every course in one department (`con-courses.json` for CON, a reserved file name on Windows)
```

### Programs

`index.json → programs[]` summarizes each program and is small enough to load at once. The full record in `programs/<slug>.json` has these fields:

| Field | Meaning |
| --- | --- |
| `slug`, `name`, `source` | Catalog page slug, title and URL |
| `catalog` | Catalog edition, e.g. `2026-28` |
| `kind` | Page type: `degree`, `integrated`, `minor`, `certificate`, `bridging-disciplines` |
| `credential` | `bachelor`, `dual-degree`, `integrated`, `minor` or `certificate` |
| `degrees[]` | `{ abbreviation, title, level }`, e.g. `BSCompSci`, "Bachelor of Science in Computer Science", `bachelor`. `title` is `null` for graduate degrees; the undergraduate catalog only defines bachelor's titles. |
| `major`, `option`, `honors` | Taken from the program title, e.g. "Biology, Cell and Molecular Biology (BSBio)" |
| `college`, `department`, `jointly` | From [Degree Programs](https://catalog.utexas.edu/undergraduate/degree-programs/) for majors, and from [Certificates and Minors](https://catalog.utexas.edu/undergraduate/certificates-minors/) for minors and certificates. `collegeSource` names the page used. Minors and certificates have no `department` because the catalog doesn't list one. |
| `deptShort`, `deptLong` | The program's department as a Courses A–Z prefix and name, e.g. `C S` / "Computer Science", `ECE` / "Electrical and Computer Engineering". These match a course's `prefix` and `department`. |
| `deptSource` | How `deptShort` was found: `major`, `department` or `option` when that name matches a Courses A–Z department, or `courses` when nothing matches and it is the prefix most of the program's listed courses use (common for interdisciplinary minors and certificates) |
| `totalHours` | "Total Hours Required" from the page, or the first requirement table's total |
| `courseLists[]` | Requirement tables: `sections[] → groups[] → rules[]` |
| `planOfStudy` | Suggested plan: `years[] → terms[] → items[]` (`codes`, `title`, `hours`, `inCatalog`) |
| `policies[]` | Policy paragraphs. These are prose and are not checked automatically. |
| `courseCodes[]` | Every course code the program references |
| `unknownCourseCodes[]` | Referenced codes that Courses A–Z doesn't list (renamed, retired or typo in the catalog) |
| `reviewCount` | Number of rules that need a person to read them |

#### Rules

| `kind` | Fields |
| --- | --- |
| `course` | `code`, `title`, `hours` (as printed in the requirement table), `alternatives[]`, `with[]` / `withCourses[]` (courses taken together), `inCatalog`, `catalogHours { min, max }` |
| `choice` | `text`, `hours`, `options[]` (courses, groups or notes) |
| `group` | `label`, `courses[]`, used inside choices, e.g. "Sequence 1" |
| `note` | `text`, `hours`, `needsReview: true` |

Prose rules have `needsReview: true`. These are notes, and choices without a course list such as "upper-division electives". Each one must be checked by a person or against an IDA.

### Courses

`courses/index.json → departments[]` gives each department's `file`. `courses/<dept>.json` holds `{ slug, prefix, name, file, source, courseCount, format, pageIssue, catalog, courses[] }`. Each course has these fields:

| Field | Meaning |
| --- | --- |
| `code`, `codes[]` | Primary code and every listed number, e.g. `C S 109`, `C S 209`, `C S 309` |
| `prefix`, `number`, `department`, `departmentSlug` | e.g. `C S`, `312H`, "Computer Science", `c-s` |
| `title`, `description` | As published. `description` is `null` when the catalog has none. |
| `hours` | `{ min, max, values, text }`. `values` lists choices such as `3,6,9`; `text` is the printed value. |
| `hoursByCode` | Credit hours for each code, from its first digit (`C S 209` → 2). `null` for `X` numbers. |
| `hoursSource` | `catalog` (printed hours), `course-number` (derived from the first digit) or `null` |
| `level`, `levelSource` | `lower`, `upper`, `graduate`, `doctoral` or `professional`. `levelSource` is `catalog`, or `course-number` when it comes from the last two digits (01–19 lower, 20–79 upper, 80–99 graduate). |
| `prerequisites`, `restrictions` | Catalog text |
| `crossListings[]` | "Same as" codes |
| `coreCurriculumSec`, `coreCurriculumText` | Core component code and name, e.g. `093`, "Natural Science and Technology, Part II" |
| `tccn[]` | Texas Common Course Numbering equivalents, e.g. `MATH 1314` |
| `topics[]` | `{ number, title, description }` for each topic of a topics course, such as `C S 378` |
| `grading` | Grading basis: "Letter grade", "Credit/No Credit" or "Student Option" |
| `repeatable`, `repeatableNote` | Whether the course can be repeated for credit, and the conditions |
| `format` | `full` (Courses A–Z course block), `summary` (page gives only code, title and description) or `search` (from catalog search; see `pageIssue`) |
| `usedBy[]` | Program slugs whose requirements reference the course |
| `otherFields` | Any other labeled field on the page, kept as text |

#### Matching codes from requirements and transcripts

The generator matches a referenced code to courses. When a match isn't exact, the requirement reference gets `catalogMatch` and `catalogCodes`:

* `variable-hours`: summary pages print `X` for the hours digit, so `BIO 311C` matches `BIO X11C`. Program pages that write `PHY X01` match `PHY 101` and `PHY 301`.
* `sequence-half`: the A and B halves of a two-semester course match the whole course, with half its hours, so `ANS 678HA` matches `ANS 678H` (6 hours) with `catalogHours` 3.
* `cross-listed`: a slash pair matches each listed course, so `GOV 351C/CTI 320` matches `GOV 351C`, and `ADV/P R 332` matches `ADV 332` and `P R 332`.
* `instrument`: applied-music prefixes listed on the PRF page (`PIA`, `VIO`, …) match the PRF course with the same number, so `PIA 201` matches `PRF 201`.

### Archived editions

`2024-26/`, `2022-24/` and `2020-22/` come from the [catalog archive](https://catalog.utexas.edu/archive/) (archive folders `2025-26`, `2023-24` and `2020-21`). They have the same layout without `reference.json`, and `index.json` has `format: "prose"`.

* **Programs:** one per degree page under each college's `degrees-and-programs/`, plus one per minor or certificate on its `minor-and-certificate-programs/` page. Overview pages without requirements are listed in `quality.skippedPages`.
* **Rules:** each numbered item is `{ kind: "note", number, text, codes, needsReview: true }`. `number` is the catalog's item number (6 in "6. Mathematics 408C and 408D…"); `codes` are the courses the item links, e.g. `["M 408C", "M 408D", …]`. Which of those codes are alternatives is only in `text`. Requirement tables, where a page has them, are parsed like the current edition.
* **`suggestedArrangement`:** the page's "Suggested Arrangement of Courses", when published, as `{ source, courseLists }`.
* **Edition:** each program has `catalog` (the edition, e.g. `"2020-22"`) and `archiveEdition` (UT's archive folder, e.g. `"2020-21"`). Course files keep the General Information year their pages print.
* **Metadata:** `college` comes from the page URL (`collegeSource: "archive-url"`). Degree abbreviations come from, in order (`degreesSource`): the page title matched to the current catalog's degree titles (`"page-title"`), a parent page's title, so the BBA major "Finance" gets `BBA` (`"parent-page"`), or an abbreviation printed on the page, such as "(BSEE)" (`"page-text"`, whose `title` is `null` when the degree no longer exists). A degree with none of these has `degrees: []` and is listed in `quality.degreesWithoutAbbreviation`.
* **Courses:** every course in that year's Courses A–Z. Archived course pages use the summary format (`format: "summary"`): a heading with code, TCCN and title, then one paragraph. `prerequisites`, `restrictions`, `grading`, `crossListings` and `repeatable` are taken from that paragraph's sentences ("Prerequisite: …", "Offered on the letter-grade basis only."), and the paragraph is kept whole in `description`. Hours come from the course number (`hoursSource: "course-number"`), and archived pages give no core codes.
* **Not included:** Bridging Disciplines certificates, whose archived page describes them without listing requirements.

### Course codes

Codes use the catalog's spacing, e.g. `C S 312` and `M 408C`. UT Direct and IDA print the same codes. To compare codes, remove all spaces (`CS312`).

### Quality report

`quality.json` lists every known gap; `index.json → quality` has the same keys as counts.

| Key | Meaning |
| --- | --- |
| `programsWithoutCollege` | Programs not found on Degree Programs or Certificates and Minors |
| `degreesWithoutDepartment` | Degrees in schools without departments (e.g. Nursing, Architecture) or interdisciplinary majors |
| `programsWithoutDeptShort` | Programs whose rules are all prose, so no department or course prefix is known |
| `programsWithoutTotalHours` | The page states no total |
| `rulesNeedingReview` | Prose rules that need a person or an IDA |
| `coursesWithoutDescription`, `coursesWithoutHours` | Fields the catalog leaves blank |
| `summaryOnlyDepartments`, `emptyDepartments` | Departments whose Courses A–Z page has no full course blocks |
| `departmentPageIssues` | Pages that list another department's courses; those departments come from catalog search |
| `duplicateListings` | Codes listed on more than one department page (kept once) |
| `unknownCourseCodes` | Codes that programs reference but neither Courses A–Z nor catalog search publishes, with the programs that use them |

### Known limitations

* **Prose rules:** about half the rules ("9 hours of upper-division electives…") are text with `needsReview: true`. Public pages don't give enough structure to check them; an IDA does.
* **Archived editions are prose:** 2020–22, 2022–24 and 2024–26 program pages state requirements as numbered text, so every archived rule needs review (see [Archived editions](#archived-editions)). Catalogs before 2020 are not included.
* **Summary-only departments:** BIO, BCM and BDP pages give code, title and description only, so those courses have no prerequisites, grading or core fields.
* **Derived department codes:** `deptSource: "courses"` marks programs whose `deptShort` is the most-used course prefix, not an official department.
* **Name parsing:** `major` and `option` are split from the program name, so names with commas (e.g. "Language, Culture, and Communication") can be cut short. `name` is always the full catalog title.
* **Cross-check:** core codes agree with UT's Fall 2026 and Spring 2027 course schedule for all 597 courses both list, and credit hours agree for 4,776 of the 4,777 courses whose hours both list.


## Departments and course prefixes

`DeptData/departments.json` is a course-prefix/department table. "Department" here means the owner name used by Courses A–Z or a course-prefix label; it is **not** necessarily a UT administrative department. The table answers two different questions at once:

1. Which course prefixes does the registration-oriented source list use?
2. Which of those prefixes have a current public Courses A–Z department page, and what metadata does that page publish?

The dataset contains the union of both inputs, so no prefix from either input was dropped. It does not claim to be a list of every administrative department at UT Austin.

### Precise provenance

| Input | What it is | Count | What was used |
| --- | --- | ---: | --- |
| Source prefix list | `src/lib/data/departments.json` in IEXDevs' UTMAX project: a JSON array of active UT Direct course/department option codes used by that project's catalog sync | 232 | Every code, exactly as printed |
| Catalog index | `departments[]` in [`CatalogData/2026-28/courses/index.json`](CatalogData/2026-28/courses/index.json), generated from public Courses A–Z pages | 232 | Every prefix plus `name`, `slug`, `file`, `source`, `courseCount`, `format` and `pageIssue` |
| Output union | `departments[]` in [`DeptData/departments.json`](DeptData/departments.json) | 255 | One record per distinct prefix across both inputs |

The source prefix list is a code-only array; it does not itself contain display names or catalog metadata. UTMAX generates it from UT Direct's active department options for its synced catalog term. The public undergraduate catalog has a different purpose and publication cadence, so exact one-to-one agreement is not expected. The parenthetical instrument names used as examples below come from UTMAX's companion `department-names.json`; they explain the mismatch but are intentionally not imported into `DeptData`, because the dataset uses only the specified code list plus public catalog verification.

### Status and flag matrix

`inSourcePrefixList` and `inCatalog2026_28` are the two independent booleans. `status` is their compact combination:

| In source prefix list? | In 2026–28 catalog? | `status` | Count | Interpretation |
| --- | --- | --- | ---: | --- |
| yes | yes | `both` | 209 | The prefix is in the registration-oriented source list and has a current Courses A–Z page |
| yes | no | `prefix-list-only` | 23 | The prefix is in the source list but has no current catalog department page; catalog fields are `null` |
| no | yes | `catalog-only` | 23 | The prefix has a current catalog department page but is absent from the source list |
| no | no | — | 0 | Impossible in a union dataset; such a prefix is not in either input |

Quick verification:

```sh
jq '.counts' DeptData/departments.json
jq '[.departments[] | select(.status == "both")] | length' DeptData/departments.json
jq -r '.departments[] | select(.status == "prefix-list-only") | .prefix' DeptData/departments.json
```

### Why the two inputs differ

The count mismatch is not a missing-file or truncation problem: both inputs have 232 entries, but they are different 232-entry sets.

**Source-only prefixes.** Twenty-two of the 23 `prefix-list-only` codes are applied-music, opera or instrument prefixes used for registration, including `BSN` (Bassoon), `CLA` (Clarinet), `EUP` (Euphonium), `FLU` (Flute), `GUI` (Guitar), `OBO` (Oboe), `PER` (Percussion), `PIA` (Piano), `SAX` (Saxophone), `TBA` (Tuba), `VIO` (Violin) and `VOI` (Voice). The current undergraduate catalog instead publishes the umbrella **Performance** department as `PRF`; it does not give every instrument its own Courses A–Z department page. The remaining source-only prefix, `LAW`, is a professional-school law prefix outside the undergraduate catalog's coverage.

**Catalog-only prefixes.** These are current public catalog departments that were not present in UTMAX's active registration-oriented source list. Examples include `PRF` (Performance), `ROM` (Romanian), `SWA` (Swahili), `TAM` (Tamil), `TEL` (Telugu), `UKR` (Ukrainian), `AAR` (Applied Archaeology), `ACF` (Actuarial Foundations) and `C T` (Civic Thought). A catalog prefix can be absent from the active source list because it had no active sections in the synced schedule term, was introduced or renamed on a different publication cadence, or is represented differently for registration. The dataset records the mismatch but does not infer which cause applies to each prefix.

`PRF` is the clearest example of the structural difference: the catalog groups performance courses under `PRF`, while the registration-oriented list uses instrument-specific prefixes such as `PIA`, `VIO` and `VOI`.

### Department records

A record with full catalog metadata looks like this:

```json
{
  "prefix": "C S",
  "name": "Computer Science",
  "slug": "c-s",
  "file": "c-s.json",
  "catalogSource": "https://catalog.utexas.edu/general-information/coursesatoz/c-s/",
  "courseCount": 190,
  "format": "full",
  "pageIssue": null,
  "inSourcePrefixList": true,
  "inCatalog2026_28": true,
  "status": "both"
}
```

A source-only record keeps the prefix but leaves unverified catalog fields `null`:

```json
{
  "prefix": "PIA",
  "name": null,
  "slug": null,
  "file": null,
  "catalogSource": null,
  "courseCount": null,
  "format": null,
  "pageIssue": null,
  "inSourcePrefixList": true,
  "inCatalog2026_28": false,
  "status": "prefix-list-only"
}
```

`departments[]` contains one object per prefix:

| Field | Type | Meaning | Example |
| --- | --- | --- | --- |
| `prefix` | string | Course prefix exactly as printed, including internal spaces | `C S`, `M E`, `A I` |
| `name` | string or `null` | Current Courses A–Z department name | `Computer Science` |
| `slug` | string or `null` | Courses A–Z department slug | `c-s` |
| `file` | string or `null` | 2026–28 catalog course file for the department | `c-s.json` |
| `catalogSource` | string or `null` | Current catalog department URL | `https://catalog.utexas.edu/general-information/coursesatoz/c-s/` |
| `courseCount` | number or `null` | Number of course entries in the 2026–28 catalog file | `190` |
| `format` | string or `null` | Catalog page format: `full`, `summary` or `search` | `full` |
| `pageIssue` | string or `null` | Catalog page issue recorded by the catalog dataset | `null` |
| `inSourcePrefixList` | boolean | Whether the prefix appears in the 232-code source prefix list | `true` |
| `inCatalog2026_28` | boolean | Whether the prefix appears in the 2026–28 Courses A–Z index | `true` |
| `status` | string | `both`, `prefix-list-only` or `catalog-only` | `both` |

The top-level `counts` object is a machine-checkable summary:

| Count field | Meaning |
| --- | --- |
| `prefixList` | Number of codes read from the source prefix list (`232`) |
| `catalog2026_28` | Number of departments read from the catalog index (`232`) |
| `union` | Number of output records (`255`) |
| `both` | Records present in both inputs (`209`) |
| `prefixListOnly` | Records present only in the source prefix list (`23`) |
| `catalogOnly` | Records present only in the catalog index (`23`) |

### Department examples

```sh
# Prefix, name and catalog course count for every current-catalog department
jq -r '.departments[] | select(.inCatalog2026_28) | [.prefix, .name, .courseCount] | @tsv' DeptData/departments.json

# Prefixes present in the source list but not in the current catalog
jq -r '.departments[] | select(.status == "prefix-list-only") | .prefix' DeptData/departments.json

# Count records by status
jq -r '.departments | group_by(.status)[] | [.[0].status, length] | @tsv' DeptData/departments.json
```

```python
import json

rows = json.load(open("DeptData/departments.json"))["departments"]
by_prefix = {row["prefix"]: row for row in rows}
print(by_prefix["C S"]["name"])        # Computer Science
print(by_prefix["PIA"]["status"])      # prefix-list-only
print(by_prefix["PRF"]["status"])      # catalog-only
```

### Department limitations

* A prefix is not proof of an administrative department. Interdisciplinary programs, applied-music instruments, law courses and retired or legacy subjects can have prefixes without a current Courses A–Z department page.
* `prefix-list-only` records intentionally have `null` catalog metadata. The dataset does not invent catalog names, slugs or course counts for them.
* `catalog-only` records are current catalog departments that were absent from the source list; they are included so current catalog users get complete catalog coverage.
* The verification is against the 2026–28 undergraduate catalog edition only. Archived editions have different department coverage because Courses A–Z changes over time.
* The source list reflects active registration options for UTMAX's synced catalog term, not every subject ever published in the undergraduate catalog.

## Grade distributions

`GradesData/` contains public grade-distribution data from UT Austin's [IRRIS historical grading-distribution reports](https://reports.utexas.edu/institutional-data-reports/historical-reports/grading-distributions). The source exports are UTF-16 LE tab-separated files with one row per section and letter grade. The JSON conversion preserves every source row: each row becomes exactly one key in a section's `grades` object. No rows are dropped, no sections are merged together, and no grade counts are aggregated away.

There is one file per semester plus [`index.json`](GradesData/index.json), which repeats the coverage counts. The files are compact enough to load individually (about 2.3–2.5 MB each as formatted JSON).

### Source files and input format

The conversion uses eight IRRIS exports:

| Source file | Semester | Output file |
| --- | --- | --- |
| `Fall 2022.csv` | Fall 2022 | [`fall-2022.json`](GradesData/fall-2022.json) |
| `Spring 2023.csv` | Spring 2023 | [`spring-2023.json`](GradesData/spring-2023.json) |
| `Fall 2023.csv` | Fall 2023 | [`fall-2023.json`](GradesData/fall-2023.json) |
| `Spring 2024.csv` | Spring 2024 | [`spring-2024.json`](GradesData/spring-2024.json) |
| `Fall 2024.csv` | Fall 2024 | [`fall-2024.json`](GradesData/fall-2024.json) |
| `Spring 2025.csv` | Spring 2025 | [`spring-2025.json`](GradesData/spring-2025.json) |
| `Fall 2025.csv` | Fall 2025 | [`fall-2025.json`](GradesData/fall-2025.json) |
| `Spring 2026.csv` | Spring 2026 | [`spring-2026.json`](GradesData/spring-2026.json) |

Each input is UTF-16 LE text, tab-separated, with a header row. The final column's header is blank in the export; it contains the student count.

| Input position | Source column | Example from Fall 2025 | Output mapping |
| ---: | --- | --- | --- |
| 1 | `Semester` | `Fall 2025` | Top-level `semester` (stored once per file) |
| 2 | `Section Number` | `54455` | `sections[].sectionNumber` |
| 3 | `Department/Program` | `Computer Science` | `sections[].departmentProgram` |
| 4 | `Course Prefix` | `C S` | `sections[].coursePrefix` |
| 5 | `Course Number` | ` 311` | `sections[].courseNumber` after trimming whitespace |
| 6 | `Course Title` | `DISCRETE MATH FOR COMPUTER SCI` | `sections[].courseTitle` |
| 7 | `Course` | `C S-311: DISCRETE MATH FOR COMPUTER SCI, Section no. 54455` | `sections[].course`, verbatim |
| 8 | `Letter Grade` | `A` | One key in `sections[].grades` |
| 9 | *(blank header)* | `4` | The integer value for that grade key |

### Exact row-to-section mapping

The input rows are contiguous by section. Rows sharing the first seven input fields (`Semester` through `Course`) are grouped into one output section in source order. The eighth and ninth fields become one entry in that section's `grades` object.

For example, these six source rows for the same Fall 2025 section:

| Letter Grade input | Count input |
| --- | ---: |
| `A` | `4` |
| `A-` | `7` |
| `B+` | `5` |
| `B` | `3` |
| `B-` | `3` |
| `C+` | `1` |

become this part of one output record:

```json
{
  "sectionNumber": "54455",
  "departmentProgram": "Computer Science",
  "coursePrefix": "C S",
  "courseNumber": "311",
  "courseCode": "C S 311",
  "courseTitle": "DISCRETE MATH FOR COMPUTER SCI",
  "course": "C S-311: DISCRETE MATH FOR COMPUTER SCI, Section no. 54455",
  "grades": {
    "A": 4,
    "A-": 7,
    "B+": 5,
    "B": 3,
    "B-": 3,
    "C+": 1
  }
}
```

Because no source section has duplicate `Letter Grade` values, using an object is lossless: every key/value pair corresponds to exactly one input row. The semester is not repeated on each section because each output file contains exactly one semester.

Only three normalizations are applied:

1. `courseNumber` has leading/trailing whitespace removed (`" 311"` → `"311"`).
2. `courseCode` is derived as `coursePrefix + " " + courseNumber` so grade records can be compared with catalog-style course codes (`C S 311`).
3. Counts become JSON integers; comma thousands separators are removed (`"1,436"` → `1436`).

Every other source string is preserved verbatim, including the hyphenated source `Course` identifier.

### Grade coverage

| Semester | File | Source rows | Sections | Courses | Sum of grade counts |
| --- | --- | ---: | ---: | ---: | ---: |
| Fall 2022 | [`fall-2022.json`](GradesData/fall-2022.json) | 33,566 | 5,779 | 2,974 | 197,715 |
| Spring 2023 | [`spring-2023.json`](GradesData/spring-2023.json) | 31,364 | 5,415 | 2,971 | 185,016 |
| Fall 2023 | [`fall-2023.json`](GradesData/fall-2023.json) | 33,071 | 5,749 | 2,981 | 202,173 |
| Spring 2024 | [`spring-2024.json`](GradesData/spring-2024.json) | 30,672 | 5,409 | 2,984 | 190,109 |
| Fall 2024 | [`fall-2024.json`](GradesData/fall-2024.json) | 32,614 | 5,814 | 3,019 | 211,609 |
| Spring 2025 | [`spring-2025.json`](GradesData/spring-2025.json) | 30,314 | 5,443 | 3,014 | 196,520 |
| Fall 2025 | [`fall-2025.json`](GradesData/fall-2025.json) | 32,598 | 5,805 | 3,005 | 216,760 |
| Spring 2026 | [`spring-2026.json`](GradesData/spring-2026.json) | 31,509 | 5,626 | 3,051 | 204,573 |
| **Total** | 8 files | **255,708** | **45,040** | **23,999 course-semesters** | **1,604,475** |

Across all semesters there are 9,202 distinct prefix/number/title combinations and 185 distinct department/program labels. "Courses" in the per-semester table counts distinct prefix/number/title combinations within that semester; the total is course-semesters, not distinct courses. "Sum of grade counts" is the sum of the report's student counts in all grade buckets; it is not a distinct-student count.

### Grade file layout

```json
{
  "semester": "Fall 2025",
  "rowCount": 32598,
  "sectionCount": 5805,
  "sections": [
    {
      "sectionNumber": "54455",
      "departmentProgram": "Computer Science",
      "coursePrefix": "C S",
      "courseNumber": "311",
      "courseCode": "C S 311",
      "courseTitle": "DISCRETE MATH FOR COMPUTER SCI",
      "course": "C S-311: DISCRETE MATH FOR COMPUTER SCI, Section no. 54455",
      "grades": { "A": 4, "A-": 7, "B+": 5, "B": 3, "B-": 3, "C+": 1 }
    }
  ]
}
```

Top-level fields:

| Field | Meaning |
| --- | --- |
| `dataset` | Always `grade-distribution` in semester files |
| `semester` | Semester represented by the file, e.g. `Fall 2025`. In the source this is repeated on every row; here it is stored once because the file is semester-scoped. |
| `generatedAt` | UTC conversion time |
| `source` | IRRIS historical grading-distribution report page |
| `sourceFile` | Name of the source export used for the conversion |
| `sourceFormat` | Source encoding and delimiter |
| `rowCount` | Number of source grade rows represented in the file |
| `sectionCount` | Number of grouped section records |
| `courseCount` | Number of distinct prefix/number/title combinations in this semester |
| `departmentProgramCount` | Number of distinct department/program labels in this semester |
| `reportedStudents` | Sum of all student counts in all grade buckets, not a distinct-student count |
| `normalization` | Exact normalization applied during conversion |
| `sections[]` | Grouped section records in source order |

Each `sections[]` record has these fields:

| Field | Meaning | Example |
| --- | --- | --- |
| `sectionNumber` | The report's section identifier, preserved as printed. Do not assume it is a zero-padded five-digit course-schedule unique number. | `54455` |
| `departmentProgram` | Source `Department/Program` label | `Computer Science` |
| `coursePrefix` | Source course prefix | `C S` |
| `courseNumber` | Source course number with surrounding whitespace removed | `311` |
| `courseCode` | Derived catalog-style code, `coursePrefix + " " + courseNumber` | `C S 311` |
| `courseTitle` | Source course title, usually uppercase | `DISCRETE MATH FOR COMPUTER SCI` |
| `course` | Source `Course` identifier verbatim, including its hyphenated code and section text | `C S-311: DISCRETE MATH FOR COMPUTER SCI, Section no. 54455` |
| `grades` | Object mapping each source `Letter Grade` value to its student count | `{ "A": 4, "A-": 7 }` |

Observed grade labels are `A+`, `A`, `A-`, `B+`, `B`, `B-`, `C+`, `C`, `C-`, `D+`, `D`, `D-`, `F` and `Other`. `Other` is the source report's opaque bucket; the export does not break down which non-letter outcomes it contains. Counts are integers. A comma thousands separator in the source (for example `1,436`) is normalized to an integer (`1436`).

`GradesData/index.json` has a `semesters[]` entry per file with `semester`, `file`, `sourceFile`, `rows`, `sections`, `courses`, `departmentPrograms` and `reportedStudents`. Its `totals` object contains `files`, `rows`, `sections`, `courseSemesters`, `reportedStudents`, `distinctCourses` and `departmentPrograms`.

### Grade examples

```sh
# Every Fall 2025 section of C S 311
jq '.sections[] | select(.courseCode == "C S 311") | {sectionNumber, grades}' GradesData/fall-2025.json

# Source-row and section counts for each semester
jq -r '.semesters[] | [.semester, .rows, .sections] | @tsv' GradesData/index.json

# Total Fall 2025 students recorded with a letter grade of A
jq '[.sections[].grades.A // 0] | add' GradesData/fall-2025.json
```

```python
import json

data = json.load(open("GradesData/fall-2025.json"))
sections = [s for s in data["sections"] if s["courseCode"] == "C S 311"]
total_a = sum(s["grades"].get("A", 0) for s in sections)
total_graded = sum(sum(s["grades"].values()) for s in sections)
print(total_a, total_graded)
```

### Grade limitations

* **No instructor names:** the public IRRIS exports used here do not include instructor columns. Do not join these records to instructors without another authoritative source.
* **Section identifiers:** `sectionNumber` is preserved exactly as a string. The report does not document whether shorter values should be zero-padded to five digits, so this dataset does not pad them.
* **No course-career or meeting metadata:** the export does not include meeting times, instructor, instruction mode, campus, or a separate undergraduate/graduate career field.
* **`Other` is opaque:** it can be large for study-abroad, pass/fail or other nonstandard sections, and the export does not explain its composition.
* **No GPA or enrollment field:** only per-grade student counts are published in these rows. Totals can be summed, but they are not distinct-student counts and may include non-letter outcomes in `Other`.
* **No summer files:** the available converted set covers Fall 2022 through Spring 2026 for Fall and Spring semesters only.
* **Department labels are report labels:** `departmentProgram` is useful for grouping but is not normalized to `DeptData` or the catalog department index.

## Course Evaluation Survey (CES)

`CESData/ces-public.json` contains minimized data from UT Austin's public [Course Evaluation Survey faculty-results reports](https://testingservices.utexas.edu/cis/faculty-results), which are generated in Blue. It contains **public Blue report data only**. It does not contain Expanded results, EID-only results, or any authenticated data, and this repository must not add those datasets.

The public/Expanded distinction matters: the public faculty-results pages expose the overall instructor and course rating data represented here, while Expanded or authenticated report views can expose additional evaluation information to authorized UT users. This dataset intentionally stops at the public boundary so it can be redistributed as a public dataset without embedding EID-only content.

The file is intentionally a drop-in replacement boundary: to update CES, replace only `CESData/ces-public.json` with a newer minimized file in the same format. Consumers should not depend on the current row count or semester count because those can change when the file is replaced.

### CES top-level format

| Field | Meaning |
| --- | --- |
| `syncedAt` | UTC timestamp when the minimized public dataset was produced (`2026-12-03T20:16:46.791Z` for the current snapshot) |
| `source` | Public CES faculty-results URL |
| `scale` | Rating scale label: `1 (Very Unsatisfactory) – 5 (Excellent)` |
| `semesters` | Array of semester names. Row field `0` is an index into this array. The array is newest-first in the current snapshot. |
| `courses` | Object keyed by spaced course code, e.g. `A I 380E`, `C S 311` or `M 408C`. Each value is an array of compact rows. |

The current snapshot has 11 semester labels (Spring 2026 back through Fall 2022, including summers), 6,244 course keys, 50,409 rows, 6,344 distinct instructor display strings and 21,985 distinct unique-number tokens.

### Semester index mapping

Row field `0` is not a year or term code. It is an integer index into the top-level `semesters` array:

| `semesterIndex` | Semester |
| ---: | --- |
| `0` | Spring 2026 |
| `1` | Fall 2025 |
| `2` | Summer 2025 |
| `3` | Spring 2025 |
| `4` | Fall 2024 |
| `5` | Summer 2024 |
| `6` | Spring 2024 |
| `7` | Fall 2023 |
| `8` | Summer 2023 |
| `9` | Spring 2023 |
| `10` | Fall 2022 |

### CES coverage by semester

Rows are instructor/course/semester report rows, not individual students and not necessarily individual sections. One row can aggregate multiple section unique numbers.

| Semester | Rows | Course keys in semester | Distinct instructor display strings |
| --- | ---: | ---: | ---: |
| Spring 2026 | 5,452 | 2,641 | 3,007 |
| Fall 2025 | 6,182 | 2,776 | 3,233 |
| Summer 2025 | 559 | 421 | 488 |
| Spring 2025 | 5,801 | 2,722 | 3,074 |
| Fall 2024 | 6,157 | 2,747 | 3,199 |
| Summer 2024 | 573 | 409 | 478 |
| Spring 2024 | 5,570 | 2,697 | 3,068 |
| Fall 2023 | 6,335 | 2,930 | 3,376 |
| Summer 2023 | 748 | 533 | 624 |
| Spring 2023 | 6,155 | 2,989 | 3,289 |
| Fall 2022 | 6,877 | 3,372 | 3,257 |
| **Total / distinct overall** | **50,409** | **6,244** | **6,344** |

Course keys and instructor names overlap across semesters. The total row is not a sum of the per-semester rows in those columns; it is the distinct count across the full snapshot.

### CES compact row format

Each row in `courses[courseCode]` is an array:

| Index | Name | Type | Meaning |
| ---: | --- | --- | --- |
| `0` | `semesterIndex` | integer | Index into the top-level `semesters` array |
| `1` | `instructor` | string | Instructor display name as printed in the public report |
| `2` | `uniques` | string | Comma-joined list of five-digit section unique numbers, with no spaces |
| `3` | `responses` | integer | Number of survey responses reported for this instructor/course/semester row |
| `4` | `audience` | integer | Audience denominator reported by the evaluation report |
| `5` | `instructorAvg` | number or `null` | Average overall instructor rating for the row |
| `6` | `instructorDeptAvg` | number or `null` | Department comparison average for the instructor rating |
| `7` | `courseAvg` | number or `null` | Average overall course rating for the row |
| `8` | `courseDeptAvg` | number or `null` | Department comparison average for the course rating |

Ratings use the public CES scale from 1 (Very Unsatisfactory) to 5 (Excellent). Averages are JSON numbers and may be integers when the value is whole. A missing average is `null`. A row can aggregate several sections; in that case `uniques` contains more than one unique number and the counts and averages describe the combined public report row.

`responses` is the numerator and `audience` is the denominator shown by the report row. A naive response-rate estimate is `responses / audience`, but `audience` is not necessarily current course enrollment and should not be reinterpreted as an enrollment field.

### Decoded CES example

The first row for `C S 311` is currently:

```json
[0, "Devangi Parikh", "52885,52870,52875,52880", 70, 72, 3.93, 4.24, 3.9, 4.1]
```

Field by field:

| Index | Value | Decoded meaning |
| ---: | --- | --- |
| `0` | `0` | `semesters[0]`, which is Spring 2026 |
| `1` | `Devangi Parikh` | Instructor display name |
| `2` | `52885,52870,52875,52880` | The row combines unique numbers 52885, 52870, 52875 and 52880 |
| `3` | `70` | 70 survey responses |
| `4` | `72` | Audience denominator of 72 |
| `5` | `3.93` | Average overall instructor rating |
| `6` | `4.24` | Department comparison average for the instructor rating |
| `7` | `3.9` | Average overall course rating |
| `8` | `4.1` | Department comparison average for the course rating |

Fetch the same row yourself:

```sh
jq '.courses["C S 311"][0]' CESData/ces-public.json
```

### CES examples

```python
import json

ces = json.load(open("CESData/ces-public.json"))
for row in ces["courses"].get("C S 311", []):
    semester = ces["semesters"][row[0]]
    instructor = row[1]
    uniques = row[2].split(",")
    responses, audience = row[3], row[4]
    instructor_avg, course_avg = row[5], row[7]
    print(semester, instructor, uniques, responses, audience, instructor_avg, course_avg)
```

```sh
# Course key, instructor and semester for rows with at least 100 responses
jq -r '. as $root | .courses | to_entries[] | .key as $course | .value[] | select(.[3] >= 100) | [$course, $root.semesters[.[0]], .[1], .[3]] | @tsv' CESData/ces-public.json

# Number of rows per semester index
jq -r '[.courses[] | .[] | .[0]] | group_by(.) | .[] | [.[0], length] | @tsv' CESData/ces-public.json
```

### CES limitations and data-quality notes

* This is a minimized extract of public reports. It omits the rest of the report HTML and all non-public/Expanded data.
* This snapshot covers the completed public listing. Replacing `ces-public.json` with a newer minimized export remains intentional and requires no schema change.
* Because the data comes from web reports, validate it before analysis. In the current snapshot, 13 rows contain 14 comma-separated unique tokens that are not five digits, 62 rows repeat a unique within the comma list, three rows appear twice exactly within their course key, and six rows contain averages above the documented 1–5 scale. Eighteen rows have zero responses, and one row has `null` instructor averages. Those values are preserved verbatim rather than guessed or corrected; treat them as extraction defects. Zero response counts can produce zero averages, and a missing average is `null`.
* Examples of malformed unique tokens in the current snapshot include four-digit tokens such as `8045` and six-digit tokens such as `498340` where five-digit uniques are expected. Do not silently zero-pad or split them without checking the public report.
* The six above-scale rows are concentrated in a small set of business/medical cross-listed report rows; because the documented scale ends at 5, values such as 11 or 20 should be excluded or manually investigated rather than averaged.
* `audience` is the report denominator, not necessarily current enrollment in the course.
* Instructor names are display strings, not stable person identifiers. The same person can appear with formatting variations, and different people can share a name.
* Course keys use catalog-style spacing but are not normalized against the catalog dataset. Cross-listed courses can appear under more than one key.
* The compact format does not include report URLs, response-rate percentages, individual question text, comments, or any other fields beyond the nine tuple positions documented above.

## How it's made

IEXDevs generates the catalog data with a scraper that fetches public catalog pages at one request every 3 seconds, caches the raw HTML and parses it. The parsers are tested against saved catalog pages.

The department table is verified and enriched against the public Courses A–Z index in this repository. The grade-distribution JSON is converted losslessly from public UTF-16 LE tab-separated IRRIS exports; validation compares every output grade entry back to the source rows. The CES file is minimized from public Blue faculty-results reports only; no authenticated or Expanded data is included.

Found an error? Open an issue with the record's source URL or report and what the public UT source says.

## Contributing

`main` is protected. Create a branch, commit your change and open a pull request; a maintainer reviews and merges it.

## License and attribution

* **UT content** (catalog course titles, descriptions, requirement text and policies; grading-distribution report content; and Course Evaluation Survey report content) belongs to The University of Texas at Austin, which keeps all rights to it. This project's license does not grant any rights to UT's content.
* **The dataset compilation** (the JSON structure, parsed rules, normalized codes, cross-references, quality reports, data selection and arrangement) is © IEXDevs and licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt it, including commercially, if you credit IEXDevs.

When you use or publish anything built from this data, include this credit:

> UT Data compiled by IEXDevs (https://github.com/IEXDevs/ut-data), licensed under CC BY 4.0. Catalog, grade-distribution, and course-evaluation content © The University of Texas at Austin.

If you change the data, say so, as CC BY 4.0 requires. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). This project is not affiliated with or endorsed by The University of Texas at Austin.

# UT Austin catalog data

Structured, machine-readable data from the public [UT Austin undergraduate catalog](https://catalog.utexas.edu/): every degree, minor and certificate with its requirements, and every course in Courses A–Z, for the catalog editions from 2020–22 to 2026–28.

Every value comes from a public catalog page, and every record links to its source page. When the catalog doesn't publish a value, the field is `null` and the gap is listed in that edition's `quality.json`. Nothing is guessed or filled in by hand. The data was collected only from public pages, without signing in to UT Direct or running an Interactive Degree Audit (IDA).

This is **not an official degree audit**. Use UT's IDA for a student's official progress, and confirm requirements with an academic advisor.

## Editions

| Folder | Catalog | Source | Programs | Degrees | Minors | Certificates | Courses | Requirement format |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [`data/2026-28`](data/2026-28) | 2026–28 (current) | [catalog.utexas.edu](https://catalog.utexas.edu/undergraduate/) | 462 | 266¹ | 144 | 52 | 17,415 | Structured tables |
| [`data/2024-26`](data/2024-26) | 2024–26 with 2025–26 addendum | [archive/2025-26](https://catalog.utexas.edu/archive/2025-26/undergraduate/) | 292 | 135 | 123 | 34 | 11,269 | Numbered prose |
| [`data/2022-24`](data/2022-24) | 2022–24 | [archive/2023-24](https://catalog.utexas.edu/archive/2023-24/undergraduate/) | 267 | 123 | 112 | 32 | 10,670 | Numbered prose |
| [`data/2020-22`](data/2020-22) | 2020–22 | [archive/2020-21](https://catalog.utexas.edu/archive/2020-21/undergraduate/) | 269 | 127 | 109 | 33 | 9,884 | Numbered prose |

¹ 251 bachelor's degrees, 12 integrated bachelor's/master's programs and 3 dual degrees.

Students follow the catalog in effect when they entered UT (or a later one), so the archived editions cover current students who started in 2020 or later. Catalogs before 2020 are not included.

## Quick start

```js
// Node.js 22+
import index from "./data/2026-28/index.json" with { type: "json" };
import cs from "./data/2026-28/courses/c-s.json" with { type: "json" };

const bscs = index.programs.find((p) => p.slug === "computer-science-computer-science-option-bscompsci");
const c311 = cs.courses.find((c) => c.code === "C S 311");
console.log(bscs.name, bscs.totalHours, c311.title, c311.hours.min);
```

```python
import json
courses = json.load(open("data/2026-28/courses/m.json"))["courses"]
four_hour = [c["code"] for c in courses if c["hours"]["min"] == 4]
```

```sh
# Every course that satisfies a core-curriculum component, with its component code
jq -r '.courses[] | select(.coreCurriculumSec) | [.code, .coreCurriculumSec, .coreCurriculumText] | @tsv' data/2026-28/courses/*.json
```

## Layout

```
data/<edition>/
  index.json               every program, with summary fields and the quality counts
  quality.json             the quality report: every known gap, by slug or code
  reference.json           colleges, degree titles, majors by college and department, dual and integrated degrees (2026-28 only)
  programs/<slug>.json     one program: requirements, plan of study and metadata
  courses/index.json       every department in Courses A–Z
  courses/<dept>.json      every course in one department (`con-courses.json` for CON, a reserved file name on Windows)
```

## Programs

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

### Rules

| `kind` | Fields |
| --- | --- |
| `course` | `code`, `title`, `hours` (as printed in the requirement table), `alternatives[]`, `with[]` / `withCourses[]` (courses taken together), `inCatalog`, `catalogHours { min, max }` |
| `choice` | `text`, `hours`, `options[]` (courses, groups or notes) |
| `group` | `label`, `courses[]`, used inside choices, e.g. "Sequence 1" |
| `note` | `text`, `hours`, `needsReview: true` |

Prose rules have `needsReview: true`. These are notes, and choices without a course list such as "upper-division electives". Each one must be checked by a person or against an IDA.

## Courses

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

### Matching codes from requirements and transcripts

The generator matches a referenced code to courses. When a match isn't exact, the requirement reference gets `catalogMatch` and `catalogCodes`:

* `variable-hours`: summary pages print `X` for the hours digit, so `BIO 311C` matches `BIO X11C`. Program pages that write `PHY X01` match `PHY 101` and `PHY 301`.
* `sequence-half`: the A and B halves of a two-semester course match the whole course, with half its hours, so `ANS 678HA` matches `ANS 678H` (6 hours) with `catalogHours` 3.
* `cross-listed`: a slash pair matches each listed course, so `GOV 351C/CTI 320` matches `GOV 351C`, and `ADV/P R 332` matches `ADV 332` and `P R 332`.
* `instrument`: applied-music prefixes listed on the PRF page (`PIA`, `VIO`, …) match the PRF course with the same number, so `PIA 201` matches `PRF 201`.

## Archived editions

`2024-26/`, `2022-24/` and `2020-22/` come from the [catalog archive](https://catalog.utexas.edu/archive/) (archive folders `2025-26`, `2023-24` and `2020-21`). They have the same layout without `reference.json`, and `index.json` has `format: "prose"`.

* **Programs:** one per degree page under each college's `degrees-and-programs/`, plus one per minor or certificate on its `minor-and-certificate-programs/` page. Overview pages without requirements are listed in `quality.skippedPages`.
* **Rules:** each numbered item is `{ kind: "note", number, text, codes, needsReview: true }`. `number` is the catalog's item number (6 in "6. Mathematics 408C and 408D…"); `codes` are the courses the item links, e.g. `["M 408C", "M 408D", …]`. Which of those codes are alternatives is only in `text`. Requirement tables, where a page has them, are parsed like the current edition.
* **`suggestedArrangement`:** the page's "Suggested Arrangement of Courses", when published, as `{ source, courseLists }`.
* **Edition:** each program has `catalog` (the edition, e.g. `"2020-22"`) and `archiveEdition` (UT's archive folder, e.g. `"2020-21"`). Course files keep the General Information year their pages print.
* **Metadata:** `college` comes from the page URL (`collegeSource: "archive-url"`). Degree abbreviations come from, in order (`degreesSource`): the page title matched to the current catalog's degree titles (`"page-title"`), a parent page's title, so the BBA major "Finance" gets `BBA` (`"parent-page"`), or an abbreviation printed on the page, such as "(BSEE)" (`"page-text"`, whose `title` is `null` when the degree no longer exists). A degree with none of these has `degrees: []` and is listed in `quality.degreesWithoutAbbreviation`.
* **Courses:** every course in that year's Courses A–Z. Archived course pages use the summary format (`format: "summary"`): a heading with code, TCCN and title, then one paragraph. `prerequisites`, `restrictions`, `grading`, `crossListings` and `repeatable` are taken from that paragraph's sentences ("Prerequisite: …", "Offered on the letter-grade basis only."), and the paragraph is kept whole in `description`. Hours come from the course number (`hoursSource: "course-number"`), and archived pages give no core codes.
* **Not included:** Bridging Disciplines certificates, whose archived page describes them without listing requirements.

## Course codes

Codes use the catalog's spacing, e.g. `C S 312` and `M 408C`. UT Direct and IDA print the same codes. To compare codes, remove all spaces (`CS312`).

## Quality report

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

## Known limitations

* **Prose rules:** about half the rules ("9 hours of upper-division electives…") are text with `needsReview: true`. Public pages don't give enough structure to check them; an IDA does.
* **Archived editions are prose:** 2020–22, 2022–24 and 2024–26 program pages state requirements as numbered text, so every archived rule needs review (see [Archived editions](#archived-editions)). Catalogs before 2020 are not included.
* **Summary-only departments:** BIO, BCM and BDP pages give code, title and description only, so those courses have no prerequisites, grading or core fields.
* **Derived department codes:** `deptSource: "courses"` marks programs whose `deptShort` is the most-used course prefix, not an official department.
* **Name parsing:** `major` and `option` are split from the program name, so names with commas (e.g. "Language, Culture, and Communication") can be cut short. `name` is always the full catalog title.
* **Cross-check:** core codes agree with UT's Fall 2026 and Spring 2027 course schedule for all 597 courses both list, and credit hours agree for 4,776 of the 4,777 courses whose hours both list.

## How it's made

IEXDevs generates the data with a scraper that fetches public catalog pages at one request every 3 seconds, caches the raw HTML and parses it. The parsers are tested against saved catalog pages.

Found an error? Open an issue with the record's `source` URL and what the catalog page says.

## Contributing

`main` is protected. Create a branch, commit your change and open a pull request; a maintainer reviews and merges it.

## License and attribution

* **Catalog content** (course titles, descriptions, requirement text and policies) belongs to The University of Texas at Austin, which keeps all rights to it.
* **The dataset** (the JSON structure, parsed rules, normalized codes, cross-references and quality reports) is © IEXDevs and licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You may use, share and adapt it, including commercially, if you credit IEXDevs.

When you use or publish anything built from this data, include this credit:

> UT Austin catalog data compiled by IEXDevs (https://github.com/IEXDevs/ut-catalog-data), licensed under CC BY 4.0. Catalog content © The University of Texas at Austin.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md). This project is not affiliated with or endorsed by The University of Texas at Austin.

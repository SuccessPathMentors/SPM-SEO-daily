# Search intent check (Action #55), 26 Dec 2026

**Method and limits:** one web search per term, then a comparison with our pages in the website code. The search tool covers the US and is not Google Ontario, so this shows which kinds of pages appear, not real Ontario rankings. Competitor pages could not be opened. Confirm once in Google (Ontario) before any large change.

| Search | What appears | Our page | Match |
|---|---|---|---|
| online tutoring ontario | Free programs (TVO Mathify, TMU Study Buddy, uOttawa), school boards, tutoring companies with one Ontario online page (York Region Tutoring, Teachers On Call) | /en/locations/canada/ontario | Good: right page type, title and H1 |
| math tutor ontario | Classifieds (Kijiji), tutor lists (Filo), a franchise (Mathnasium), school boards on free Mathify | /en/subjects/math | Good: title says "Online Math Tutor in Ontario & Canada" |
| mhf4u tutor | Course outlines, video courses (Boost Math, StudyPug), tutor profiles with a price (Superprof), one company course page (York Region Tutoring) | /en/subjects/math/grade-12-advanced-functions-mhf4u | Good page type; three text problems below |

## What is missing on our side
1. **A reason to pay when free help exists.** Free Mathify appears for two of the three searches. Our pages do not explain when a regular one-to-one tutor helps more. An honest short FAQ would answer it. Needs approval.
2. **Tutor names and qualifications.** Superprof shows a person and a price. We are waiting for tutor details (Q28, #63).
3. **MHF4U page.** It says MHF4U is a "strict" and "mandatory" prerequisite for MCV4U. Ontario school board pages say it can be taken before or at the same time, and our own study plan page also says many schools allow both together. It also says university programs all require it, and that we are "ensuring students excel". The English description does not mention the free trial; the Arabic one does.

## Ready to approve
`reports/patches/2026-12-26-mhf4u-page-text.patch` fixes point 3 in English and Arabic (text only, no address change). It applies cleanly to website commit fc7587f, and also together with the 21 Dec marking patch. The syntax was checked; a full build was not run. The prerequisite rule was read on school board pages, not in the Ministry document.

## Google Ads (information only, nothing changed)
"online tutoring ontario" had a Quality Score of 2/10 on 10 Dec (#91). The Ontario page matches the search, so weak page relevance is not an obvious cause from this check. Expected click rate and landing page experience were both rated below average then.

Sources: [York Region Tutoring](https://yorkregiontutoring.com/etutoring/), [Teachers On Call](https://www.teachersoncall.ca/site/online-tutoring-canada), [CDSBEO on Mathify](https://cdsbeo.on.ca/?p=164777), [TMU Study Buddy](https://www.torontomu.ca/diversity/research/studybuddy/), [Mathnasium Toronto](https://www.mathnasium.com/ca/toronto-math-tutors), [Superprof tutor](https://www.superprof.com/uoft-math-student-tutoring-ontario-high-school-math-calculus-advanced-functions-data-management-patient-bilingual.html), [Durham board math chart](https://stmary.dcdsb.ca/en/programs-and-services/resources/Math/Math-prerequisite-chart.pdf)

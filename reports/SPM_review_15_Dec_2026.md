# SPM review, 15 Dec 2026: #87 register, leads, #89 topic titles, #75 EQAO draft

Nothing on the live site, Meta or Google Ads was changed for this file. Every change below waits for your OK.

## 1. Action #87: /en/register error

**Status: not confirmed fixed, so no test sign-up was run.**
- 10 Dec: test sign-up got 404 (LMS_ONBOARDING_REQUEST_REJECTED) on the LMS createStudent call; message sent to Qusay.
- No fix reply found in the mailbox. On 15 Dec 06:14 the LMS issue #381 (multi-sibling registration contract) got a new 'need help checking' comment, so it is still open. The LMS developer's 7 Dec note also says production activation stays OFF until both sides sign off.
- The page itself loads (EN and AR, status 200). Only the submit fails.

**Everything on the public site that sends people to the register page (checked on the live pages, EN and AR):**

| Where | Button | Goes to |
|---|---|---|
| /en/landing/ontario | Book a Free Trial | /en/register with ads_region=ontario |
| /ar/landing/ontario | احجز حصة تجريبية مجانية | /ar/register with ads_region=ontario |

No other link to the register page was found on /en, /ar, the subject, city, how-it-works, contact, about or functions pages (the other trial buttons there already open WhatsApp). Not checked: the site header or footer menus (only the main menu links were read), the Meta ad destinations (Meta ads are click-to-WhatsApp, read-only check), and Google Ads final URLs (clicks since 10 Dec landed only on /en/subjects/math, /en/landing/ontario and /en/subjects).

**Proposed temporary route (exact change, apply only after your OK):** on the two landing pages, point the 'Book a Free Trial' button to the same WhatsApp link the other buttons on those pages already use (the site's existing wa.me link with the pre-filled message), keep the button text, and keep the whatsapp_cta_clicked event on it. EN: no text change. AR: no text change. After the developer fixes #87 we switch it back and run the test sign-up.

Why this route: it needs only a link change, WhatsApp clicks are already what Google Ads counts, and it avoids sending paid clicks into a form that fails. Cost of waiting: every paid click that presses this button today hits the error.

## 2. Leads since 9 Dec (what we can see)

| Source | Since 9 Dec | Note |
|---|---|---|
| Google Ads WhatsApp-click conversions | 0 (last ones: 2 on 1 Dec, 1 on 8 Dec) | Full days 9 to 14 Dec |
| Meta messaging conversations (Success Path Mentors ad account 326270376461093), 9 to 13 Dec | about 45 | Interests CA (active) 24, Interests USA 10, Interests CA (older campaign) 4, Lookalike CA 1% 7. These are chats started, not verified leads; spend and quality not captured here |
| Trial form starts / form leads | not visible | No GA4 or LMS access in this session |
| Phone clicks | not visible | Same reason |
| Real WhatsApp leads (team count) | not visible | Team lead-quality columns R to AA are the source |

**Proposed follow-up (your decision):** the person who is on WhatsApp that shift replies within 10 minutes during opening hours and within 1 hour otherwise.

First WhatsApp reply, EN:
> Hello, thank you for contacting Success Path Mentors. I'm [name]. Which grade is your child in, and which subject do you need help with? We offer a free 60-minute trial class with a one-to-one tutor, and I can suggest a time today or tomorrow.

First WhatsApp reply, AR:
> مرحبًا، شكرًا لتواصلكم مع Success Path Mentors. معكم [الاسم]. في أي صف ابنكم/ابنتكم، وما المادة التي تحتاجون المساعدة فيها؟ نقدم حصة تجريبية مجانية مدتها 60 دقيقة مع مدرس خاص، ويسعدني اقتراح موعد اليوم أو غدًا.

Questions Q10 and Q11 are still unanswered in the Questions tab; asked as multiple choice in chat.

## 3. Action #89: subject topic pages (90 days, Google Search Console)

All 7 pages have 0 clicks. Impressions and positions are from Search Console. Titles are 60 characters or fewer, metas 155 or fewer (checked by script). Topic words in the metas must be checked against each page's own subtopics before go-live. I did not check which queries each page shows for.

Current pattern on all pages: title 'X by Grade' (some without the brand), meta 'Explore X main topics and subtopics by grade level...'. Grammar and Chemical Nomenclature EN titles have no brand name.

| Topic | Lang | Page | Impr. | Pos. | New title | New meta |
|---|---|---|---|---|---|---|
| Kinematics | EN | /en/subjects/physics/kinematics | 82 | 6.0 | Kinematics Tutor Online, Physics Help | Success Path Mentors (60) | One-to-one online Kinematics tutoring by grade: motion, velocity, acceleration and graphs. Ontario curriculum. Free 60-minute trial. (132) |
| Kinematics | AR | /ar/subjects/physics/kinematics | 2 | 5.0 | مدرس الحركة والكينماتيكا أونلاين | Success Path Mentors (55) | دروس فردية أونلاين في الكينماتيكا حسب الصف: السرعة والتسارع والرسوم البيانية. منهج أونتاريو. حصة تجريبية مجانية 60 دقيقة. (121) |
| Organic Chemistry | EN | /en/subjects/chemistry/organic-chemistry | 50 | 7.4 | Organic Chemistry Tutor Online | Success Path Mentors (53) | One-to-one online Organic Chemistry tutoring by grade: hydrocarbons, functional groups, naming and reactions. Free 60-minute trial. (131) |
| Organic Chemistry | AR | /ar/subjects/chemistry/organic-chemistry | n/a | n/a | مدرس الكيمياء العضوية أونلاين | Success Path Mentors (52) | دروس فردية أونلاين في الكيمياء العضوية حسب الصف: الهيدروكربونات والمجموعات الوظيفية والتسمية. حصة تجريبية مجانية 60 دقيقة. (122) |
| Nuclear Chemistry | EN | /en/subjects/chemistry/nuclear-chemistry | 27 | 5.6 | Nuclear Chemistry Tutor Online | Success Path Mentors (53) | One-to-one online Nuclear Chemistry tutoring by grade: radioactive decay, half-life, fission and fusion. Free 60-minute trial. (126) |
| Nuclear Chemistry | AR | /ar/subjects/chemistry/nuclear-chemistry | 10 | 8.1 | مدرس الكيمياء النووية أونلاين | Success Path Mentors (52) | دروس فردية أونلاين في الكيمياء النووية حسب الصف: الاضمحلال الإشعاعي وعمر النصف والانشطار والاندماج. حصة تجريبية مجانية 60 دقيقة. (128) |
| Stoichiometry | EN | /en/subjects/chemistry/stoichiometry-quantitative-chemistry | 27 | 6.6 | Stoichiometry Tutor Online | Success Path Mentors (49) | One-to-one online Stoichiometry tutoring by grade: moles, limiting reagents and percent yield. Ontario curriculum. Free 60-minute trial. (136) |
| Stoichiometry | AR | /ar/subjects/chemistry/stoichiometry-quantitative-chemistry | 3 | 2.3 | مدرس الحسابات الكيميائية أونلاين | Success Path Mentors (55) | دروس فردية أونلاين في الحسابات الكيميائية حسب الصف: المول والمادة المحددة ونسبة المردود. منهج أونتاريو. حصة تجريبية مجانية 60 دقيقة. (132) |
| Chemical Nomenclature | EN | /en/subjects/chemistry/chemical-nomenclature-formulas | 27 | 7.5 | Chemical Names and Formulas Tutor | Success Path Mentors (56) | One-to-one online help with chemical names and formulas by grade: ionic and molecular compounds and naming rules. Free 60-minute trial. (135) |
| Chemical Nomenclature | AR | /ar/subjects/chemistry/chemical-nomenclature-formulas | n/a | n/a | دروس التسمية والصيغ الكيميائية | Success Path Mentors (53) | دروس فردية أونلاين في التسمية والصيغ الكيميائية حسب الصف: المركبات الأيونية والجزيئية وقواعد التسمية. حصة تجريبية مجانية 60 دقيقة. (130) |
| Grammar | EN | /en/subjects/english/grammar-language-conventions | 26 | 7.4 | English Grammar Tutor, Grades 1–12 | Success Path Mentors (57) | One-to-one online English grammar tutoring for Grades 1–12: sentences, punctuation, verb tenses and editing. Free 60-minute trial. (130) |
| Grammar | AR | /ar/subjects/english/grammar-language-conventions | n/a | n/a | مدرس قواعد اللغة الإنجليزية أونلاين | Success Path Mentors (58) | دروس فردية أونلاين في قواعد اللغة الإنجليزية للصفوف 1–12: الجمل وعلامات الترقيم والأزمنة والتدقيق. حصة تجريبية مجانية 60 دقيقة. (127) |
| Thermal Physics | EN | /en/subjects/physics/thermal-physics | 1 | 5.0 | Thermal Physics Tutor Online | Success Path Mentors (51) | One-to-one online Thermal Physics tutoring by grade: heat, temperature and energy transfer. Ontario curriculum. Free 60-minute trial. (133) |
| Thermal Physics | AR | /ar/subjects/physics/thermal-physics | 28 | 7.6 | مدرس الفيزياء الحرارية أونلاين | Success Path Mentors (53) | دروس فردية أونلاين في الفيزياء الحرارية حسب الصف: الحرارة ودرجة الحرارة وانتقال الطاقة. منهج أونتاريو. حصة تجريبية مجانية 60 دقيقة. (131) |

After your OK: apply EN and AR together, keep the dev copy in sync, request indexing, submit to IndexNow, and add a check 21 days later (CTR and clicks).

## 4. Action #75: EQAO parent guide (draft, not published)

**Draft EN (short outline text, to be extended):**

# EQAO Grade 3, 6 and 9: a parent's guide for Ontario

EQAO (the Education Quality and Accountability Office) runs Ontario's provincial assessments. Grade 3 and Grade 6 students take the assessment of reading, writing and mathematics. Grade 9 students take the assessment of mathematics. [CONFIRM dates and how it counts, see list below]

**What to expect:** your child's school and board tell you the exact dates. [CONFIRM 2026-27 windows] Individual Grade 9 results are reported after each student completes the assessment (per eqao.com administration page, 2025-26 wording; confirm for 2026-27).

**How to help at home:** short daily reading, writing a few sentences about what was read, and practising number facts and word problems. A free 60-minute trial with a Success Path Mentors tutor can show where your child needs support.

**Draft AR:**

# تقييمات EQAO للصفوف 3 و6 و9: دليل ولي الأمر في أونتاريو

مكتب EQAO (مكتب جودة التعليم والمساءلة) هو الجهة التي تُجري التقييمات الإقليمية في أونتاريو. يُجري طلاب الصفين الثالث والسادس تقييم القراءة والكتابة والرياضيات، ويُجري طلاب الصف التاسع تقييم الرياضيات. [يُؤكَّد الموعد وطريقة الاحتساب، انظر القائمة أدناه]

**ماذا تتوقعون:** تُخبركم المدرسة ومجلس التعليم بالمواعيد الدقيقة. [يُؤكَّد جدول 2026-2027] تُعلن نتائج الصف التاسع الفردية بعد إنهاء كل طالب للتقييم (حسب صفحة مواعيد EQAO لعام 2025-2026؛ يُؤكَّد لعام 2026-2027).

**كيف تساعدون في البيت:** قراءة قصيرة يوميًا، وكتابة بضع جمل عمّا قرأه الطفل، وتدريب على الحقائق العددية والمسائل الكلامية. وتستطيعون حجز حصة تجريبية مجانية مدتها 60 دقيقة مع مدرس من Success Path Mentors لمعرفة مواضع الدعم.

**Not yet checked against eqao.com (do not publish until each is confirmed):**

1. 2026-27 administration dates for Grade 3, Grade 6 and Grade 9. Search showed board pages (not eqao.com) with a Grade 3 and 6 window of 26 May to 4 June 2027 and Grade 9 windows of 12 Jan to 5 Feb 2027 and 8 to 30 June 2027. One board page says EQAO revised the Grade 9 dates. Source to confirm: eqao.com administration dates page.
2. Whether Grade 9 EQAO counts for 20% of the final math mark. Seen only in a CTV News article; confirm with the Ontario Ministry or eqao.com.
3. Whether Grade 3 and 6 results appear on report cards (CTV says they do not affect report card grades; confirm on eqao.com).
4. Reporting of individual results for Grades 3 and 6 (when and to whom).
5. Online or paper format, and accommodations rules.
6. The statement that individual Grade 9 results are reported after each student completes it: from the 2025-26 eqao.com page, to re-check for 2026-27.

The eqao.com assessments page itself could not be opened directly in this session; the facts above come from search results (eqao.com snippets and board pages).

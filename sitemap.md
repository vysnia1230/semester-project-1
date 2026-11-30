# Sitemap – Community Science Museum

**Project:** Noroff Semester Project 1 (individual)
**Slogan:** "Explore together"
**Audience:** Children aged 7–15 and families with younger children
**Source content:** `CommunityScienceMuseum_copy.docx` (Noroff Assignment Assets)
**Number of pages:** 6 (within the 4–6 page requirement for individual work)

---

## 1. Site structure overview

```
Community Science Museum
│
├── Home ........................ index.html
│   ├── Exhibitions ............. exhibitions.html
│   ├── Explore ................. explore.html
│   ├── Visit ................... visit.html
│   └── Get Involved ............ get-involved.html
│
└── Coming Soon ................. coming-soon.html
    (reached from the footer "Contact" link and from all
     action buttons that would normally need JavaScript)
```

| # | Page | File | Purpose |
|---|---|---|---|
| 1 | Home | `index.html` | First impression, overview, Events & News |
| 2 | Exhibitions | `exhibitions.html` | The five exhibition spaces |
| 3 | Explore | `explore.html` | Programmes for kids, teachers and researchers |
| 4 | Visit | `visit.html` | Practical visitor information |
| 5 | Get Involved | `get-involved.html` | Support, volunteering and internships |
| 6 | Coming Soon | `coming-soon.html` | Placeholder for features that would require JavaScript |

---

## 2. Main navigation (header – every page)

Displayed in the header on every page. Must work on both mobile and desktop **without JavaScript**.

| Order | Link text | Target |
|---|---|---|
| 1 | Home | `index.html` |
| 2 | Exhibitions | `exhibitions.html` |
| 3 | Explore | `explore.html` |
| 4 | Visit | `visit.html` |
| 5 | Get Involved | `get-involved.html` |

- The museum name/logo in the header also links to `index.html`.
- The current page is marked as active in the menu.
- Coming Soon is **not** in the main navigation (it is a utility page).

---

## 3. Footer navigation (every page)

**Footer content**
- Museum name and slogan: "Community Science Museum – Explore together"
- Address: *[address to be added by student]*
- Opening hours (short): Tue–Sun, Monday closed
- "Free entry for all"

**Footer links**

| Link text | Target |
|---|---|
| Home | `index.html` |
| Exhibitions | `exhibitions.html` |
| Explore | `explore.html` |
| Visit | `visit.html` |
| Get Involved | `get-involved.html` |
| Contact | `coming-soon.html` |

---

## 4. Pages, sections and content

### 4.1 Home – `index.html`

**`<h1>`:** Community Science Museum
**`<title>`:** Community Science Museum – Explore together
**Meta description:** Interactive science museum for kids and families with over 1000 exhibits. Free entry – explore together!

| Section | Content (from source document) | Links |
|---|---|---|
| Hero | Museum name, slogan "Explore together", "Come join us at the Community Science Museum where we're committed to making science accessible to all." | "Plan your visit" → `visit.html` |
| About the museum | History of science (fire, wind, water and earth to galaxies and the building blocks of life); the museum's aim; science brought to life through exhibits; over 1000 exhibits, many interactive; the dinosaurs "only come to life at night when everyone's gone home". | "See our exhibitions" → `exhibitions.html` |
| Exhibition highlights | Five short cards: Cosmology, Evolution, Biology and Medicine, Robotics and AI, Ecology. | Each card → `exhibitions.html#<section-id>` |
| Events & News | **Visiting Professor of Aeronautics:** Prof Sheila Widnall (MIT) delivers 3 lectures on the development and future of aeronautics.<br>**Night in the Museum:** family sleepover beside dinosaurs and science displays; bring your own sleeping bag.<br>**Energetica Exhibition on Loan:** from NEMO Science Museum, Amsterdam; installations on harnessing the elements, from solar-powered lighting to "Wind Island" turbines. | "Read more" / "Book now" → `coming-soon.html` |
| Quick visit info | Free entry; opening hours summary; guided tours every hour. | "Visit us" → `visit.html` |
| Explore teaser | Learning for kids, teachers and researchers. | "Start exploring" → `explore.html` |

---

### 4.2 Exhibitions – `exhibitions.html`

**`<h1>`:** Our Exhibitions
**`<title>`:** Exhibitions – Community Science Museum
**Meta description:** Explore five exhibition spaces: Cosmology, Evolution, Biology and Medicine, Robotics and AI, and Ecology.

| Section (id) | Content (from source document) |
|---|---|
| Intro | Short introduction to the exhibition spaces. Optional jump links to each section below. |
| Cosmology (`#cosmology`) | Exhibition "The Sky Above Us": the night sky, constellations and galaxies, early navigators who travelled by the stars; the journey of solar exploration from early Arab traders and Galileo's telescope to the latest exploration of the planets. |
| Evolution (`#evolution`) | The question of our origins; Darwin's theory of evolution; the origins of life and how species have evolved over time; meet creatures that didn't survive: the Woolly Mammoth, the Dodos and dinosaurs. |
| Biology and Medicine (`#biology-medicine`) | From micro-organisms to the human body; the history of medicine; major breakthroughs such as penicillin and the first heart transplant; discoveries from observing animals in the wild. |
| Robotics and AI (`#robotics-ai`) | The information revolution; AI at home and robotics in industry; say hello and shake hands with Rob the Robot. |
| Ecology (`#ecology`) | Human impact on the planet; global warming, extinction of species and pollution; positive ways everyone can contribute to a brighter future. |
| Call to action | Plan your visit. → `visit.html` |

---

### 4.3 Explore – `explore.html`

**`<h1>`:** Explore and Learn
**`<title>`:** Explore – Kids, Teachers and Researchers | Community Science Museum
**Meta description:** Science clubs for kids, school visits for teachers and resources for researchers at the Community Science Museum.

| Section (id) | Content (from source document) | Links |
|---|---|---|
| Intro | Learning opportunities for every age. | – |
| For kids (`#kids`) | Learn Newtonian physics on the bumper swing; travel back in time to meet the Woolly Mammoth; **Young Stars club** every Saturday 10:00–13:00 with the team of experts; **holiday clubs** with a new theme each school holiday. | "Send us a message" → `coming-soon.html`; "Meet the Mammoth" → `exhibitions.html#evolution` |
| For teachers (`#teachers`) | Working with schools; guided tours for students; teaching in the learning laboratory; inspiring video presentations. | "Book a school visit" → `coming-soon.html` |
| Researchers (`#researchers`) | Use and contribute to museum resources: online records, laboratory space, and partnerships with universities around the country. | "Get in touch" → `coming-soon.html` |

---

### 4.4 Visit – `visit.html`

**`<h1>`:** Plan Your Visit
**`<title>`:** Visit – Opening Hours, Admission and Location | Community Science Museum
**Meta description:** Free entry. Find opening hours, guided tours, accessibility, café and shop information for the Community Science Museum.

| Section (id) | Content (from source document) | Links |
|---|---|---|
| Location (`#location`) | *[Address to be added by student]* | – |
| Admission (`#admission`) | Entrance is free for all. Guided tours leave every hour: 70 NOK per person, including a printed guide. Groups of 6 or more: contact the museum to arrange a tour. | "Book a group tour" → `coming-soon.html` |
| Opening hours (`#hours`) | Presented as an HTML table:<br>Monday: Closed<br>Tuesday: 10:00–16:00<br>Wednesday: 10:00–16:00<br>Thursday: 10:00–16:00<br>Friday: 10:00–19:00<br>Saturday: 9:00–16:00<br>Sunday: 9:00–13:00 | – |
| Accessibility (`#accessibility`) | Wheelchair ramps; audio guides; braille display signs for the visually impaired. | – |
| Food and drink (`#cafe`) | Café attached to the museum: light lunches, soft drinks, coffee, snacks and more. | – |
| Shop (`#shop`) | Museum memorabilia, gifts and activity packs to keep exploring science at home. | – |

---

### 4.5 Get Involved – `get-involved.html`

**`<h1>`:** Get Involved
**`<title>`:** Get Involved – Support, Volunteer and Internships | Community Science Museum
**Meta description:** Support the Community Science Museum through donations, volunteering or an internship.

| Section (id) | Content (from source document) | Links |
|---|---|---|
| Intro | Ways to help keep the museum open and accessible to the whole community. | – |
| Support (`#support`) | Donations keep the museum open and accessible; donate items of interest to the collections via the Collections Department. | "Donate" → `coming-soon.html`; "Contact Collections" → `coming-soon.html` |
| Volunteer (`#volunteer`) | Help keep displays in good order; perks include behind-the-scenes access, staff-only lectures and a monthly lunch with staff and volunteers; volunteer in many different areas. | "Become a volunteer" → `coming-soon.html` |
| Internships (`#internships`) | Work in a museum and share the wonders of science; learn from academics and people passionate about science. | "Apply for an internship" → `coming-soon.html` |

---

### 4.6 Coming Soon – `coming-soon.html`

**`<h1>`:** Coming Soon
**`<title>`:** Coming Soon – Community Science Museum
**Meta description:** This feature of the Community Science Museum website is coming soon. Visit us in person in the meantime.

| Section | Content | Links |
|---|---|---|
| Message | "This feature is coming soon." Short explanation that online contact, booking and donations will be available later. | – |
| In the meantime | Address and opening hours; invitation to visit in person. | "Plan your visit" → `visit.html` |
| Navigation back | Return to the homepage. | "Back to Home" → `index.html` |

Purpose: fulfils the brief's **Mimicked Functionality** requirement. Features that would normally need JavaScript or a server link here instead.

---

## 5. Internal links between pages

| From | Link | To |
|---|---|---|
| All pages | Header navigation (5 links) | `index.html`, `exhibitions.html`, `explore.html`, `visit.html`, `get-involved.html` |
| All pages | Logo / museum name | `index.html` |
| All pages | Footer links (6 links) | All 5 main pages + `coming-soon.html` (Contact) |
| Home – Hero | Plan your visit | `visit.html` |
| Home – About | See our exhibitions | `exhibitions.html` |
| Home – Exhibition highlights | 5 cards | `exhibitions.html#cosmology`, `#evolution`, `#biology-medicine`, `#robotics-ai`, `#ecology` |
| Home – Quick visit info | Visit us | `visit.html` |
| Home – Explore teaser | Start exploring | `explore.html` |
| Exhibitions – Call to action | Plan your visit | `visit.html` |
| Explore – For kids | Meet the Mammoth | `exhibitions.html#evolution` |
| Coming Soon | Plan your visit | `visit.html` |
| Coming Soon | Back to Home | `index.html` |

---

## 6. Coming Soon connections

All features that would normally require JavaScript or a back end link to `coming-soon.html`:

| Page | Section | Button / link |
|---|---|---|
| All pages | Footer | Contact |
| Home | Events & News: Visiting Professor | Read more |
| Home | Events & News: Night in the Museum | Book now |
| Home | Events & News: Energetica | Read more |
| Explore | For kids | Send us a message (holiday clubs) |
| Explore | For teachers | Book a school visit |
| Explore | Researchers | Get in touch |
| Visit | Admission | Book a group tour |
| Get Involved | Support | Donate |
| Get Involved | Support | Contact Collections |
| Get Involved | Volunteer | Become a volunteer |
| Get Involved | Internships | Apply for an internship |

---

## 7. Content notes

- **Address:** the source document contains the placeholder "[student to include address]". A museum address must be written before development.
- **Typos in the source text to correct:** "brought to live" → "brought to life"; "evolved our time" → "evolved over time".
- **SEO:** every page has a unique `<title>`, meta description and `<h1>` (listed above).
- **Images:** taken from `SemesterProject1/images/`; all must be compressed to about 200 KB or less and given descriptive alt text.

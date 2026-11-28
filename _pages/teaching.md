---
layout: page
permalink: /teaching/
title: Teaching
nav: true
nav_order: 4
---

<style>
  /* Hide default page title */
  .post-header h1.post-title { display: none; }

  /* Fade-in on load */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(14px); }
    to   { opacity: 1; transform: translateY(0); }
  }
  .teaching-label, .teaching-heading, .teaching-intro {
    opacity: 0;
    animation: fadeUp 0.6s ease forwards;
  }
  .teaching-label  { animation-delay: 0.05s; }
  .teaching-heading { animation-delay: 0.15s; }
  .teaching-intro  { animation-delay: 0.25s; }


  .teaching-wrapper {
    font-family: 'EB Garamond', Georgia, serif;
    max-width: 780px;
  }
  .teaching-label {
    display: block;
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.78em;
    font-weight: 600;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #52b788;
    margin-bottom: 0.4em;
  }
  .teaching-heading {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 2.2rem;
    font-weight: 400;
    color: #1b4332;
    margin: 0 0 0.3em 0;
  }
  .teaching-intro {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-style: italic;
    color: #2d6a4f;
    font-size: 1.1em;
    margin-bottom: 2rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid #d0e8dc;
  }
  .syllabus {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 1.05em;
    line-height: 1.8;
    color: #2a2218;
    padding: 0 0 1.5rem 0;
  }
  .syllabus h2 {
    font-family: 'Cormorant Garamond', Georgia, serif !important;
    font-size: 1.25rem;
    font-weight: 600;
    color: #1b4332;
    margin-top: 1.5rem;
    padding-bottom: 0.2rem;
    border-bottom: 1px solid #d0e8dc;
  }
  .syllabus h3 {
    font-family: 'Cormorant Garamond', Georgia, serif !important;
    font-size: 1.1rem;
    font-weight: 600;
    color: #2d6a4f;
    margin-top: 1.2rem;
  }
  .syllabus h4 {
    font-family: 'EB Garamond', Georgia, serif !important;
    font-size: 1.05rem;
    font-weight: 600;
    color: #2a2218;
    margin-top: 1rem;
  }
  .syllabus hr {
    border: none;
    border-top: 1px solid #d0e8dc;
    margin: 1rem 0;
  }
  .syllabus strong {
    color: #1b4332;
  }
  .syllabus ul, .syllabus ol {
    padding-left: 1.5em;
  }
  .syllabus li {
    margin-bottom: 0.3em;
  }

  /* Course cards */
  .course-card {
    padding: 1.8rem 0 1.6rem;
    border-bottom: 1px solid #e8e4dc;
    opacity: 0;
    animation: fadeUp 0.6s ease forwards;
  }
  .course-card:nth-of-type(1) { animation-delay: 0.35s; }
  .course-card:nth-of-type(2) { animation-delay: 0.48s; }
  .course-meta {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.8em;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #52b788;
  }
  .course-term {
    display: inline-block;
    color: #fff;
    background: #2d6a4f;
    border-radius: 2px;
    padding: 0.1em 0.6em;
    margin-right: 0.6em;
  }
  .course-name {
    font-family: 'Cormorant Garamond', Georgia, serif !important;
    font-size: 2rem;
    font-weight: 400;
    color: #1b4332;
    margin: 0.3em 0 0.4em;
    line-height: 1.15;
  }
  .course-questions {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.3em;
    font-style: italic;
    color: #2d6a4f;
    border-left: 3px solid #52b788;
    padding-left: 0.85em;
    line-height: 1.45;
    margin: 0 0 0.8em;
  }
  .course-lede {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 1.06em;
    line-height: 1.75;
    color: #2a2218;
    margin: 0;
  }
  .mini-label {
    display: block;
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.72em;
    font-weight: 600;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    color: #52b788;
    margin: 1.3em 0 0.55em;
  }
  .chips { display: flex; flex-wrap: wrap; gap: 0.4em; }
  .chip {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 0.92em;
    color: #1b4332;
    background: #f6faf7;
    border: 1px solid #d0e8dc;
    border-radius: 999px;
    padding: 0.12em 0.75em;
  }
  .course-arc {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
    gap: 1em;
  }
  .arc-part { border-top: 2px solid #52b788; padding-top: 0.5em; }
  .arc-num {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.72em;
    font-weight: 600;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: #52b788;
  }
  .arc-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.15em;
    font-style: italic;
    color: #1b4332;
    line-height: 1.25;
    margin: 0.1em 0 0.3em;
  }
  .arc-topics {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 0.93em;
    color: #5a5a5a;
    line-height: 1.5;
    margin: 0;
  }

  /* Full syllabus toggle */
  .syllabus-toggle { margin-top: 1.4em; }
  .syllabus-toggle > summary {
    list-style: none;
    display: inline-block;
    cursor: pointer;
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.82em;
    font-weight: 600;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: #2d6a4f;
    border: 1px solid #2d6a4f;
    border-radius: 2px;
    padding: 0.35em 1em;
    transition: background 0.25s ease, color 0.25s ease;
  }
  .syllabus-toggle > summary::-webkit-details-marker { display: none; }
  .syllabus-toggle > summary::after { content: ' ↓'; }
  .syllabus-toggle[open] > summary::after { content: ' ↑'; }
  .syllabus-toggle > summary:hover { background: #2d6a4f; color: #fff; }
  .syllabus-toggle .syllabus { padding-top: 0.6rem; }

  /* Section titles */
  .teaching-section-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.78em;
    font-weight: 600;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #52b788;
    display: flex;
    align-items: center;
    gap: 0.75em;
    margin: 2.6rem 0 0.6rem;
  }
  .teaching-section-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, #d0e8dc, transparent);
  }
  .section-note {
    font-family: 'EB Garamond', Georgia, serif;
    color: #5a5a5a;
    margin: 0 0 1.1em;
  }

  /* Writing sequence */
  .sequence {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(118px, 1fr));
    gap: 0.6em;
  }
  .step {
    border: 1px solid #d0e8dc;
    border-radius: 3px;
    padding: 0.7em 0.75em 0.8em;
    background: linear-gradient(to bottom, rgba(82, 183, 136, 0.06), transparent);
  }
  .step-num {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.72em;
    font-weight: 600;
    letter-spacing: 0.14em;
    color: #52b788;
  }
  .step-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.08em;
    color: #1b4332;
    line-height: 1.2;
    margin: 0.15em 0 0.35em;
  }
  .step-meta {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 0.86em;
    color: #5a5a5a;
    margin: 0 0 0.5em;
  }
  .step-bar { height: 3px; background: #d0e8dc; border-radius: 2px; }
  .step-bar span { display: block; height: 100%; background: #52b788; border-radius: 2px; }

  /* Other teaching list */
  .teaching-list { margin: 0; padding: 0; list-style: none; }
  .teaching-list li {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 0.2em 1em;
    padding: 0.7em 0;
    border-bottom: 1px solid #f0ede8;
    font-family: 'EB Garamond', Georgia, serif;
  }
  .teaching-list li:last-child { border-bottom: none; }
  .tl-course { font-family: 'Cormorant Garamond', Georgia, serif; font-size: 1.15em; font-style: italic; color: #1b4332; }
  .tl-role { display: block; font-size: 0.9em; color: #5a5a5a; font-style: normal; }
  .tl-terms {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.8em;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #52b788;
    align-self: center;
  }

  @media (prefers-reduced-motion: reduce) {
    .teaching-label, .teaching-heading, .teaching-intro, .course-card { animation: none; opacity: 1; }
  }
</style>

<div class="teaching-wrapper">

<span class="teaching-label">Teaching</span>
<h1 class="teaching-heading">My Courses</h1>
<p class="teaching-intro">First-year writing seminars in political theory, exploring the intersections of politics, nature, and Earth, alongside six years of teaching at Cornell as a lecturer and teaching assistant.</p>

<div class="course-card">
<p class="course-meta"><span class="course-term">Fall 2025</span>Government 1101 &nbsp;·&nbsp; First-Year Writing Seminar</p>
<h2 class="course-name">Thinking Earth</h2>
<p class="course-lede">Earth is often seen as stabilizing politics by providing a shared and common ground. This course aims to unsettle that assumption by exploring diverse approaches to planetary thinking in politics. By engaging with these distinct “Earths,” students gain a deeper understanding of the assumptions embedded in a wide range of global political issues.</p>
<span class="mini-label">Perspectives on Earth</span>
<div class="chips"><span class="chip">Geographical</span><span class="chip">Theological</span><span class="chip">Eco-feminist</span><span class="chip">Scientific</span></div>
<span class="mini-label">Applied to</span>
<div class="chips"><span class="chip">Migration</span><span class="chip">Governance</span><span class="chip">Climate change</span><span class="chip">The ecological crisis</span><span class="chip">Artificial intelligence</span></div>
<details class="syllabus-toggle" markdown="1">
<summary>Full syllabus</summary>
<div class="syllabus" markdown="1">

**Course:** Government 1101  
**Term:** Fall 2025  
**Location:** White Hall  
**Time:** M/W 2:55–4:10

**Instructor:** Sjors Verhaak, Government Department  
**Office:** White Hall  
**Email:** sfv7@cornell.edu  
**Office Hours:** Wednesdays, 4:15–5:15

---

## Course Description
Earth is often seen as stabilizing politics by providing a shared and common ground. This course aims to unsettle that assumption by exploring diverse approaches to planetary thinking in politics. Readings will include geographical, theological, eco-feminist, and scientific perspectives, among others. By engaging with these distinct "Earths," students will gain a deeper understanding of the assumptions embedded in a wide range of global political issues such as migration, governance, and climate change. Writing assignments in the course will focus on interpreting the meaning of texts, evaluating their persuasiveness, and applying these ideas to contemporary challenges ranging from the ecological crisis to the rise of artificial intelligence.

---

## FWS Learning Outcomes
- Learning how to actively read a text, which entails thinking critically about the arguments of a text including: thinking about the arguments a text claims to make, how these arguments are presented (including form, structure, and content), and the assumptions of these arguments.
- Critically thinking about a text's arguments, and the evidence employed in service of those arguments, through students writing about these arguments in their own words as well as reflecting on what makes the writing of others successful.
- Seeing the practice of reading and writing about texts as a way to enter into the "academic conversation." Specifically, this means introducing the practice of reading and writing about texts as a way to enter into a conversation, dialogue, or debate that spans across time and beyond academia.

---

## Course Requirements
**Readings:** Each week about 15–30 pages of readings will be assigned, which you will be responsible for reading before our discussion on the day the readings are assigned. In addition, some of the weeks have some audio and/or visual content assigned.

**Participation (25%):** Participation is 25% of your total grade for the course. Your participation grade will be determined by your attendance and active participation in small group activities and class discussions. Please come to section prepared with comments and questions related to the readings in order to actively participate in class discussions. Note that when evaluating participation, I am not primarily concerned with the frequency of your comments, but rather with their thoughtfulness. As you participate, think critically about the underlying assumptions, missing points, evidentiary strength, and conclusions and implications of the readings and your peers' and your own arguments.

**Paper Assignments (75% total):** Written work will constitute 75% of your final grade which will be broken down as follows:

- **Ungraded Diagnostic Essay (500 words): 5%**  
  A brief essay about a contemporary event that exemplifies the theme of the relationship between politics and nature.
- **2 Response Papers (250 words): 2.5% each**  
  A brief summary of one text.
- **Interpretation and Evaluation Essay (1000 words): 10%** *(2.5% draft; 7.5% final)*  
  An essay where you will give an interpretation of a text and offer an evaluation of the authors argument.
- **Comparative Evaluation Essay (2000 words): 20% total** *(5% draft; 15% final)*  
  An essay where you will give an interpretation of two texts and offer a comparative evaluation of the authors arguments.
- **Case Study Essay (1000 words): 10%** *(2.5% Case Selection; 7.5% final)*  
  An essay where you will discuss a case of your choice in light of one of course's thinkers.
- **Final Essay (2500 words): 25% total** *(5% draft; 20% final)*  
  The final essay of the course, where you will respond to a prompt to develop an argumentative essay that draws on at least three separate texts.

**Grading Scale:**  
A+ (100–97); A (96–93); A- (92–90) | B+ (89–87); B (86–83); B- (82–80) | C+ (79–77); C (76–73); C- (72–70) | D+ (69–67); D (66–63); D- (62–60) | F (59–0) | S = C- or above

---

## Course Policies
- **Canvas:** Canvas will be where you can find all course materials including the syllabus, readings, and important class announcements. In addition, all assignments will be uploaded to Canvas.
- **Absence Policy:** Any more than two unexcused absences will result in the lowering of your participation grade by one grade level per absence (e.g., B to C). I will excuse absences that occur for legitimate reasons including, but not limited to sickness or family emergencies if the student informs me in advance of our section's meeting time.
- **Communication:** I can be best reached by email. On weekdays, you should hear back from me within 48 hours. Over email, I will not respond to questions that necessitate answers more than a few lines long.
- **Late Policy:** Everyone has two no-questions-asked 24-hour extensions on any assignment (except for your diagnostic essay). In all other cases, for every 24 hours an assignment is turned in late, your final assignment grade will be lowered by one grade level (e.g., B to C).
- **Classroom Climate:** I ask that you treat everyone's views with respect and generosity. If at any point you feel uncomfortable with any aspect of the course please let me know.
- **Academic Integrity:** Your work in this course should be your own. All sources you use should be cited clearly, and plagiarism of any kind will not be tolerated.
- **Disabilities Statement:** It is Cornell policy to provide reasonable accommodations to students who have a documented disability. Students with disabilities are encouraged to contact Student Disability Services and their instructors for a confidential discussion of their individual need for academic accommodations.

</div>
</details>
</div>

<div class="course-card">
<p class="course-meta"><span class="course-term">Spring 2023</span>Government 1101 &nbsp;·&nbsp; First-Year Writing Seminar</p>
<h2 class="course-name">Politics and Nature</h2>
<p class="course-questions">What is nature? Who speaks for nature? And how should humans relate to nature?</p>
<p class="course-lede">This course explores the relationship between politics and nature in light of both anthropogenic climate change and enduring questions of power, freedom, and what it means to be human, reading ancient Greek philosophy; 17th &amp; 18th century political theory; and contemporary Indigenous, feminist, and environmental thought.</p>
<span class="mini-label">Course arc</span>
<div class="course-arc">
<div class="arc-part"><span class="arc-num">Part 1</span><p class="arc-title">Central Concepts and Ideas</p><p class="arc-topics">Nature · Climate change and climate futures · The Anthropocene</p></div>
<div class="arc-part"><span class="arc-num">Part 2</span><p class="arc-title">Nature and Rights</p><p class="arc-topics">States of nature · Rights of nature</p></div>
<div class="arc-part"><span class="arc-num">Part 3</span><p class="arc-title">Politics and Nature Beyond Rights</p><p class="arc-topics">Settler colonialism and Indigenous knowledges · Eco-feminism · Ecologies</p></div>
</div>
<span class="mini-label">Thinkers we read</span>
<div class="chips"><span class="chip">Aristotle</span><span class="chip">Thomas Hobbes</span><span class="chip">Jean-Jacques Rousseau</span><span class="chip">Bruno Latour</span><span class="chip">Donna Haraway</span><span class="chip">James Tully</span><span class="chip">Christopher Stone</span><span class="chip">Thomas Berry</span><span class="chip">Kyle Whyte</span><span class="chip">Robin Wall Kimmerer</span><span class="chip">Val Plumwood</span><span class="chip">Arne Naess</span><span class="chip">Rachel Carson</span></div>
<details class="syllabus-toggle" markdown="1">
<summary>Full syllabus</summary>
<div class="syllabus" markdown="1">

**Course:** Government 1101  
**Term:** Spring 2023  
**Location:** White Hall B04  
**Time:** T/Th 9:40–10:55

**Instructor:** Sjors Verhaak, Government Department  
**Office:** B11 White Hall  
**Email:** sfv7@cornell.edu  
**Office Hours:** Thurs. 11:00–12:00

---

## Course Description
What is nature? Who speaks for nature? And how should humans relate to nature? In this course, we will explore the theme of the relationship between politics and nature through thinking about answers to questions like these in light of both anthropogenic climate change and enduring questions of power, freedom, and what it means to be human. We will read a variety of perspectives including ancient Greek philosophy; 17th & 18th century political theory; and contemporary indigenous, feminist, and environmental thought.

---

## FWS Learning Outcomes
- Learning how to actively read a text, which entails thinking critically about the arguments of a text including: thinking about the arguments a text claims to make, how these arguments are presented (including form, structure, and content), and the assumptions of these arguments.
- Critically thinking about a text's arguments, and the evidence employed in service of those arguments, through students writing about these arguments in their own words as well as reflecting on what makes the writing of others successful.
- Seeing the practice of reading and writing about texts as a way to enter into the "academic conversation." Specifically, this means introducing the practice of reading and writing about texts as a way to enter into a conversation, dialogue, or debate that spans across time and beyond academia.

---

## Course Requirements
**Readings:** Each week about 40–60 pages of readings will be assigned, which you will be responsible for reading before our discussion on the day the readings are assigned.

**Participation (25%):** Participation is 25% of your total grade for the course. Your participation grade will be determined by your attendance and active participation in small group activities and class discussions.

**Paper Assignments (75% total):**

- **Ungraded Diagnostic Essay (500 words): 5%**
- **2 Response Papers (250 words): 2.5% each**
- **Interpretation and Evaluation Essay (1000 words): 10%** *(2.5% draft; 7.5% final)*
- **Comparative Evaluation Essay (2000 words): 20% total** *(5% draft; 15% final)*
- **Case Study Essay (1000 words): 10%** *(2.5% Case Selection; 7.5% final)*
- **Final Essay (2500 words): 25% total** *(5% draft; 20% final)*

**Grading Scale:**  
A+ (100–97); A (96–93); A- (92–90) | B+ (89–87); B (86–83); B- (82–80) | C+ (79–77); C (76–73); C- (72–70) | D+ (69–67); D (66–63); D- (62–60) | F (59–0)

---

## Course Policies
- **Canvas:** Canvas will be where you can find all course materials including the syllabus, readings, and important class announcements. In addition, all assignments will be uploaded to Canvas.
- **Absence Policy:** It is vital that you attend every class in order to participate actively in classroom discussions and activities. Any more than two unexcused absences will result in the lowering of your participation grade by one grade level per absence (e.g., B to C). I will excuse absences that occur for legitimate reasons including, but not limited to sickness or family emergencies if the student informs me in advance of our section's meeting time.
- **Communication:** I can be best reached by email. On weekdays, you should hear back from me within 48 hours. Over email, I will not respond to questions that necessitate answers more than a few lines long. Any questions about topics such as grades and course materials – which I'm more than happy to answer – should take place in-person or via Zoom.
- **Late Policy:** Everyone has two no-questions-asked 24-hour extensions on any assignment (except for your diagnostic essay). Please clearly state at the top of your assignment submission that you are taking the extension. In all other cases, for every 24 hours an assignment is turned in late, your final assignment grade will be lowered by one grade level (e.g., B to C).
- **Classroom Climate:** In this course, we will be tackling challenging questions and there will be a variety of perspectives and views one may take in response to these questions. I ask that you treat everyone's views with respect and generosity. That said, if at any point, you feel uncomfortable with any aspect of the course please let me know and we can work together to address any concerns you may have.
- **Academic Integrity:** Your work in this course should be your own. All sources you use should be cited clearly, and plagiarism of any kind will not be tolerated. You are expected to abide by Cornell's Code of Academic Integrity. If you are unsure about how and when to cite sources, please be in touch with me. That said, generally, if you're unsure if you should be citing a source, you should probably cite the source. If you have concerns about writing generally or citing sources, you may find it helpful to visit the Knight Institute for Writing (http://knight.as.cornell.edu).
- **Disabilities Statement:** It is Cornell policy to provide reasonable accommodations to students who have a documented disability (e.g., physical, learning, psychiatric, vision, hearing, or systemic) that may affect their ability to participate in course activities or to meet course requirements. Students with disabilities are encouraged to contact Student Disability Services and their instructors for a confidential discussion of their individual need for academic accommodations.

---

## Weekly Schedule

### Introduction

**Week 1: Politics and Nature?**
- **Jan 24:** Syllabus
- **Jan 26:** Andrew Dobson, "Nature (and Politics)"

*Ungraded Diagnostic Essay due Friday, January 27th at 5pm*

### Part 1: Central Concepts and Ideas

**Week 2: Nature, I**
- **Jan 31:** Aristotle, *Politics*, selections
- **Feb 2:** Jill Frank, "Citizens, Slaves, and Foreigners: Aristotle on Human Nature"

*Writing Goals: Diagnostic Essays and Summarization*  
*Response Paper 1 due Friday, February 3rd at 5:00 pm*

**Week 3: Nature, II**
- **Feb 7:** Bruno Latour, "First Lecture: On the instability of the (notion of) nature" in *Facing Gaia: Eight Lectures on The New Climatic Regime*
- **Feb 9:** Jonathan Schell, "Nature and Value" and "The Human Shadow" in *Nature and Value*

*Writing Goals: Reading for the Structure of an Argument*  
*Response Paper #2 due Friday, February 10th at 5:00 pm*

**Week 4: Climate Change and Climate Futures**
- **Feb 14:** Joel Wainwright and Geoff Mann, "Climate Leviathan"  
  *Recommended:* IPCC, 2021: Summary for Policymakers (Sixth Assessment Report, WG1)
- **Feb 16:** James Tully, "Sustainable Democratic Constitutionalism and Climate Crises"

*Writing Goals: Developing an Interpretation*  
*Interpretation and Evaluation Draft due Friday, February 17th at 5:00 pm*

**Week 5: Anthropocene?**
- **Feb 21:** Steffen et al., "The Anthropocene: Conceptual and Historical Perspectives"
- **Feb 23:** Donna Haraway, "Anthropocene, Capitalocene, Plantationocene, Chthulucene: Making Kin"; Davis et al., "Anthropocene, Capitalocene, … Plantationocene? A Manifesto for Ecological Justice in an Age of Global Crises"

*Writing Goals: Evaluating an Argument*  
*Interpretation and Evaluation Essay due Friday, February 24th at 5:00 pm*

### Part 2: Nature and Rights

**Week 6: States of Nature, I**
- **Feb 28:** February Break
- **Mar 2:** Thomas Hobbes, *Leviathan*, selections

**Week 7: States of Nature, II**
- **Mar 7:** Jean-Jacques Rousseau, *Discourse on Inequality*, Preface and First Part
- **Mar 9:** Jean-Jacques Rousseau, *Discourse on Inequality*, Second Part

*Writing Goals: Developing a Thesis*  
*Comparative Evaluation Draft due Friday, March 10th at 5 pm*  
*Sign up for Individual Conferences*

**Week 8: Conferences and Peer Review**
- **Mar 14:** NO CLASS; Individual Conferences
- **Mar 16:** In-Class Peer Review

*Writing Goals: Framing and Structuring an Argument*

**Week 9: Rights of Nature, I**
- **Mar 21:** Essay Revision — *Comparative Evaluation Essay due Wednesday, March 22nd at noon*
- **Mar 23:** Christopher Stone, "Should Trees Have Standing? –Towards Legal Rights for Natural Objects"

*Writing Goals: Entering into the Conversation, I*

**Week 10: Rights of Nature, II**
- **Mar 28:** Craig M. Kauffman and Pamela L. Martin, "Rights of Nature for 2030 and Beyond"; Thomas Berry, "Legal Conditions for Earth Survival"; **Universal Declaration of the Rights of Mother Earth**
- **Mar 30:** *Invisible Hand*

*Writing Goals: Entering into the Conversation, II*  
*Case Study Selection due Friday, March 31st at 5 pm*

### Part 3: Politics and Nature Beyond Rights

**Week 11: Spring Break**
- **Apr 4:** NO CLASS
- **Apr 6:** NO CLASS

**Week 12: Settler Colonialism and Indigenous Knowledges**
- **Apr 11:** Kyle Whyte, "Settler Colonialism, Ecology, and Environmental Injustice"
- **Apr 13:** Robin Wall Kimmerer, *Braiding Sweetgrass: Indigenous Wisdom, Scientific Knowledge, and the Teachings of Plants*, selections

**Week 13: Eco-Feminism**
- **Apr 18:** Val Plumwood, "Feminism and ecofeminism" in *Feminism and the Mastery of Nature*
- **Apr 20:** Val Plumwood, "Nature as Agency and the Prospects for a Progressive Naturalism," selections

**Week 14: Ecologies, I**
- **Apr 25:** Arne Naess, "The Deep Ecology Movement: Some Philosophical Aspects"
- **Apr 27:** Rachel Carson, *Silent Spring*, selections

*Case Study Essay due Friday, April 28th 5:00 pm*

**Week 15: Ecologies, II**
- **May 2:** Bruno Latour, *Politics of Nature: How to Bring the Sciences into Democracy*
- **May 4:** Bruno Latour, *Politics of Nature: How to Bring the Sciences into Democracy*, cont.

**Week 16: Wrapping Up**

*Final Draft due Monday, May 8th at 11:59 pm*

- **May 9:** Final Paper Workshop

*Final Essay Due Tuesday, May 16th at 4:30 pm*

</div>
</details>
</div>

<div class="teaching-section-title">The Writing Sequence</div>
<p class="section-note">Both seminars build toward a final argumentative essay through a scaffolded sequence of drafts, revisions, and peer review.</p>
<ol class="sequence">
<li class="step"><span class="step-num">01</span><p class="step-title">Diagnostic Essay</p><p class="step-meta">500 words · ungraded</p><div class="step-bar"><span style="width: 20%;"></span></div></li>
<li class="step"><span class="step-num">02</span><p class="step-title">Response Papers</p><p class="step-meta">2 × 250 words</p><div class="step-bar"><span style="width: 20%;"></span></div></li>
<li class="step"><span class="step-num">03</span><p class="step-title">Interpretation &amp; Evaluation</p><p class="step-meta">1,000 words · draft + final</p><div class="step-bar"><span style="width: 40%;"></span></div></li>
<li class="step"><span class="step-num">04</span><p class="step-title">Comparative Evaluation</p><p class="step-meta">2,000 words · draft + final</p><div class="step-bar"><span style="width: 80%;"></span></div></li>
<li class="step"><span class="step-num">05</span><p class="step-title">Case Study</p><p class="step-meta">1,000 words · case selection + final</p><div class="step-bar"><span style="width: 40%;"></span></div></li>
<li class="step"><span class="step-num">06</span><p class="step-title">Final Essay</p><p class="step-meta">2,500 words · draft + final</p><div class="step-bar"><span style="width: 100%;"></span></div></li>
</ol>

<div class="teaching-section-title">Other Teaching</div>
<ul class="teaching-list">
<li><span class="tl-course">What Makes Us Human?<span class="tl-role">Graduate Lecturer</span></span><span class="tl-terms">WI23</span></li>
<li><span class="tl-course">What Makes Us Human?<span class="tl-role">Teaching Assistant</span></span><span class="tl-terms">SU22 – SU26, WI25 – WI26</span></li>
<li><span class="tl-course">American Political Thought<span class="tl-role">Teaching Assistant</span></span><span class="tl-terms">FA22</span></li>
<li><span class="tl-course">The U.S. Constitution<span class="tl-role">Teaching Assistant</span></span><span class="tl-terms">SP22</span></li>
<li><span class="tl-course">Civil Disobedience<span class="tl-role">Teaching Assistant</span></span><span class="tl-terms">FA21</span></li>
<li><span class="tl-course">Introduction to Political Theory<span class="tl-role">Teaching Assistant</span></span><span class="tl-terms">SP21</span></li>
<li><span class="tl-course">Introduction to American Government and Politics<span class="tl-role">Teaching Assistant</span></span><span class="tl-terms">FA20</span></li>
</ul>

</div>

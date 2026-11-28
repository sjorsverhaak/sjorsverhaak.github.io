---
layout: page
permalink: /research/
title: Research
nav: true
nav_order: 2
---

<style>
  /* Hide default page title */
  .post-header h1.post-title { display: none; }

  /* Fade-in */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(14px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  .research-label, .research-heading, .research-intro {
    opacity: 0;
    animation: fadeUp 0.6s ease forwards;
  }
  .research-label   { animation-delay: 0.05s; }
  .research-heading { animation-delay: 0.15s; }
  .research-intro   { animation-delay: 0.25s; }

  .research-section {
    opacity: 0;
    animation: fadeUp 0.6s ease forwards;
  }
  .research-section:nth-of-type(1) { animation-delay: 0.35s; }
  .research-section:nth-of-type(2) { animation-delay: 0.48s; }
  .research-section:nth-of-type(3) { animation-delay: 0.58s; }

  /* Page layout */
  .research-wrapper {
    font-family: 'EB Garamond', Georgia, serif;
    max-width: 780px;
  }

  /* Header */
  .research-label {
    display: block;
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.78em;
    font-weight: 600;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #52b788;
    margin-bottom: 0.4em;
  }
  .research-heading {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 2.2rem;
    font-weight: 400;
    color: #1b4332;
    margin: 0 0 0.3em 0;
  }
  .research-intro {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-style: italic;
    color: #2d6a4f;
    font-size: 1.1em;
    margin-bottom: 2rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid #d0e8dc;
    line-height: 1.6;
  }

  /* Section headers */
  .research-section-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.78em;
    font-weight: 600;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: #52b788;
    display: flex;
    align-items: center;
    gap: 0.75em;
    margin-bottom: 1.4rem;
    margin-top: 2.5rem;
  }
  .research-section-title::after {
    content: '';
    flex: 1;
    height: 1px;
    background: linear-gradient(to right, #d0e8dc, transparent);
  }

  /* Dissertation block */
  .dissertation-block {
    border-left: 3px solid #52b788;
    padding-left: 1.2em;
    margin-bottom: 2rem;
  }
  .dissertation-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.45rem;
    font-weight: 400;
    font-style: italic;
    color: #1b4332;
    margin: 0 0 0.4em 0;
  }
  .dissertation-meta {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.82em;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #52b788;
    margin-bottom: 0.75em;
  }
  .dissertation-desc {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 1.05em;
    color: #2a2218;
    line-height: 1.75;
    margin: 0;
  }
  .dissertation-desc p {
    margin: 0 0 1.2em 0;
  }
  .dissertation-desc p:last-child {
    margin-bottom: 0;
  }

  /* Next project block */
  .next-project-block {
    background: transparent;
    border: 1px solid #d0e8dc;
    border-radius: 3px;
    padding: 1.2em 1.4em;
    margin-bottom: 2rem;
  }
  .next-project-label {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.75em;
    font-weight: 600;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: #52b788;
    margin-bottom: 0.3em;
  }
  .next-project-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.3rem;
    font-style: italic;
    font-weight: 400;
    color: #1b4332;
    margin: 0 0 0.5em 0;
  }
  .next-project-desc {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 1.02em;
    color: #2a2218;
    line-height: 1.7;
    margin: 0;
  }
  .next-project-desc p {
    margin: 0 0 1.1em 0;
  }
  .next-project-desc p:last-child {
    margin-bottom: 0;
  }

  /* Presentation items */
  .presentation-item {
    padding: 1.2rem 0;
    border-bottom: 1px solid #f0ede8;
  }
  .presentation-item:last-child {
    border-bottom: none;
  }
  .presentation-title {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 1.2rem;
    font-weight: 400;
    font-style: italic;
    color: #1b4332;
    margin: 0 0 0.3em 0;
    line-height: 1.4;
  }
  .presentation-venue {
    font-family: 'EB Garamond', Georgia, serif;
    font-size: 1em;
    color: #2a2218;
    margin: 0 0 0.2em 0;
  }
  .presentation-meta {
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.78em;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: #52b788;
    margin: 0;
  }
  .presentation-type {
    display: inline-block;
    font-family: 'Cormorant Garamond', Georgia, serif;
    font-size: 0.72em;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    color: #fff;
    background: #2d6a4f;
    border-radius: 2px;
    padding: 0.1em 0.5em;
    margin-right: 0.5em;
    vertical-align: middle;
  }
  .presentation-type.invited {
    background: #52b788;
  }
  .presentation-type.scheduled {
    background: transparent;
    color: #2d6a4f;
    border: 1px solid #2d6a4f;
  }
</style>

<div class="research-wrapper">

<h1 class="research-heading">Research</h1>

<p class="research-intro">My work sits at the intersection of political theory, environmental political thought, and the environmental humanities. I study Earth imaginaries—the shared background understandings of Earth carried in images, metaphors, and stories—and how they shape the human-planet relation and the climate futures we can envision. Against the dominance of systems-based understandings of the planet, I ask how planetary politics might be emplaced: known and enacted through relationships to place among entangled human and more-than-human beings.</p>

<!-- DISSERTATION -->
<div class="research-section">
<div class="research-section-title">Dissertation</div>

<div class="dissertation-block">
  <p class="dissertation-title">Imaginaries of Earth</p>
  <p class="dissertation-meta">Cornell University &nbsp;·&nbsp; Defended: July 2026 &nbsp;·&nbsp; Committee: Patchen Markell, Jill Frank, Alex Livingston</p>
  <div class="dissertation-desc">
    <p>This dissertation investigates the relationship of humans to their planet through the framework of Earth imaginaries: the implicit, shared background understandings of Earth, carried in images, metaphors, and stories, that make sense of practices including Earth photography, climate science and engineering, and the extension of rights to nature. The dominant planetary imaginary figures a promethean human-planet relation of human exceptionalism, mastery, and stewardship that is premised on the disavowal of terrestriality, the constitutive earthliness of human being. The opposing Earth community imaginary, sustained by the transnational Rights of Nature movement, avows a figuration of terrestriality through declaration. The philosophical encounter between these imaginaries is investigated through the problem space of Gaia, which is characterized by the displacement of ontological reflection about planetary being by systems understandings of the planet. However, instead of adjudicating between these imaginaries, I propose attending to their meeting at sites of confluence: where the disavowal of terrestriality meets its avowal. Reading the self-declaration of the personhood of the Mutehekau Shipu/Magpie River alongside Jacques Rancière’s theory of politics, I argue that confluential politics can emerge at these confluence sites, generating the more-than-human collective political subjects whose emplaced practices refigure the human-planet relation.</p>
  </div>
</div>

<div class="next-project-block">
  <p class="next-project-label">Book Project</p>
  <p class="next-project-title">Emplacing Earth</p>
  <div class="next-project-desc">
    <p>I am currently turning my dissertation into a book, tentatively titled <em>Emplacing Earth</em>, by developing the politics of emplacement that I started to work out in the dissertation. Against the displacement of political approaches to building climate futures by systems-based ways of knowing, the book asks how those ways of knowing might be emplaced, that is, known and enacted in and through relationships to place constituted by entangled human and more-than-human political practices. In doing so, it asks how emplaced planetary politics can contribute to the cultivation of more optimistic visions of climate futures.</p>
  </div>
</div>
</div>

<!-- CONFERENCE PRESENTATIONS -->
<div class="research-section">
<div class="research-section-title">Conference Presentations</div>

<div class="presentation-item">
  <p class="presentation-title">"Emplacing the Planetary: Rivers at the Limits of the Earth System"</p>
  <p class="presentation-venue">Western Political Science Association Annual Meeting</p>
  <p class="presentation-meta"><span class="presentation-type scheduled">Upcoming</span> Denver &nbsp;·&nbsp; March 2027</p>
</div>

<div class="presentation-item">
  <p class="presentation-title">"Towards a Democratic Theory of Confluential Earth Politics"</p>
  <p class="presentation-venue">Western Political Science Association Annual Meeting</p>
  <p class="presentation-meta"><span class="presentation-type">Paper</span> San Diego &nbsp;·&nbsp; 2026</p>
</div>

<div class="presentation-item">
  <p class="presentation-title">"Figures of Gaia: Planetary Thinking Beyond Systems Theory"</p>
  <p class="presentation-venue">Association for Political Theory Conference</p>
  <p class="presentation-meta"><span class="presentation-type">Paper</span> Chicago &nbsp;·&nbsp; 2025</p>
</div>

<div class="presentation-item">
  <p class="presentation-title">"Contestable Earth: On the Earth Community and the Rights of Nature Movement"</p>
  <p class="presentation-venue">American Political Science Association Annual Meeting</p>
  <p class="presentation-meta"><span class="presentation-type">Paper</span> Philadelphia &nbsp;·&nbsp; 2024</p>
</div>
</div>

<!-- INVITED TALKS & WORKSHOPS -->
<div class="research-section">
<div class="research-section-title">Invited Talks &amp; Workshops</div>

<div class="presentation-item">
  <p class="presentation-title">"What Makes a Good Environmentalist from a Political Perspective?"</p>
  <p class="presentation-venue">Cornell Faith &amp; Environment Collective</p>
  <p class="presentation-meta"><span class="presentation-type invited">Invited</span> Ithaca &nbsp;·&nbsp; 2025</p>
</div>


</div>

</div>

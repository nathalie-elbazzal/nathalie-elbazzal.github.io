---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<style>
.home-wrapper {
  max-width: 900px;
}

.home-title {
  font-size: 1.15rem;
  font-weight: 600;
  color: #111;
  margin: 0 0 1.4rem 0;
  line-height: 1.35;
}

.section-title {
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: #7A263A;
  margin: 0 0 0.8rem 0;
}

/* News */
.news-list {
  margin-bottom: 2.2rem;
}

.news-item {
  display: grid;
  grid-template-columns: 90px minmax(0, 1fr);
  gap: 1rem;
  padding: 0.7rem 0;
  border-bottom: 1px solid #e6e6e6;
  font-size: 0.84rem;
  line-height: 1.5;
  color: #111;
}

.news-item:first-child {
  border-top: 1px solid #e6e6e6;
}

.news-date {
  font-size: 0.74rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
  color: #7A263A;
  padding-top: 0.1rem;
}

.news-head {
  font-weight: 600;
}

.news-item a {
  color: #1f3a5f;
  text-decoration: none;
  border-bottom: 1px solid rgba(31, 58, 95, 0.3);
}

.news-item a:hover {
  border-bottom-color: #1f3a5f;
}

/* About + interests */
.home-layout {
  display: grid;
  grid-template-columns: minmax(0, 2.4fr) minmax(150px, 0.8fr);
  gap: 2rem;
  align-items: start;
}

.home-text {
  font-size: 0.86rem;
  line-height: 1.65;
  color: #111;
  margin: 0;
  text-align: justify;
  text-justify: inter-word;
}

.home-text a {
  color: #1f3a5f;
}

.profile-links {
  margin-top: 0.9rem;
}

.profile-links a {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  color: #7A263A;
  border: 1px solid #7A263A;
  border-radius: 3px;
  padding: 0.25rem 0.7rem;
  text-decoration: none;
}

.profile-links a:hover {
  background: #7A263A;
  color: #fff;
}

.interests-box {
  border-left: 2px solid #7A263A;
  padding-left: 0.9rem;
  margin-top: 2rem;
}

.interests-title {
  color: #7A263A;
  font-size: 0.74rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  margin-bottom: 0.6rem;
}

.interest-item {
  font-size: 0.78rem;
  color: #111;
  margin-bottom: 0.3rem;
}

/* Logos */
.home-logos {
  display: flex;
  align-items: center;
  gap: 1.8rem;
  margin-top: 2.2rem;
  flex-wrap: wrap;
}

.home-logos a {
  border: none;
}

.home-logos img {
  width: auto !important;
  max-width: 125px !important;
  max-height: 42px !important;
  object-fit: contain !important;
}

@media (max-width: 768px) {
  .home-layout {
    display: block;
  }

  .interests-box {
    margin-top: 1.4rem;
  }

  .news-item {
    grid-template-columns: 1fr;
    gap: 0.2rem;
  }

  .home-logos {
    gap: 1.2rem;
    justify-content: flex-start;
  }

  .home-logos img {
    max-width: 100px !important;
    max-height: 34px !important;
  }
}
</style>

<div class="home-wrapper">

  <h2 class="home-title">Hello and welcome to my website!</h2>

  <div class="section-title">News</div>

  <div class="news-list">

    <div class="news-item">
      <div class="news-date">Dec 2026</div>
      <div>
        <span class="news-head">Next-Geo Program 2027</span><br>
        Selected for the Kiel Institute's one-year research and training fellowship in geoeconomics<br>
        <a href="https://www.kielinstitut.de/institute/career/next-geo-program/" target="_blank">Kiel Institute for the World Economy</a>
      </div>
    </div>

    <div class="news-item">
      <div class="news-date">Nov 2026</div>
      <div>
        <span class="news-head">CEPR ReCIPE Working Paper</span><br>
        <a href="https://grp.cepr.org/publications/recipe-working-papers/chokepoint-risk-and-trade-evidence-red-sea-crisis" target="_blank"><em>Chokepoint Risk and Trade: Evidence from the Red Sea Crisis</em></a>
      </div>
    </div>

    <div class="news-item">
      <div class="news-date">Sep 2026</div>
      <div>
        <span class="news-head">Best Graduate Student Paper Award</span><br>
        Sardinian Empirical Trade Conference (SETC - FREIT), Alghero, Italy<br>
        <a href="https://freit.org/SETC/grad-competition.html" target="_blank"><em>Chokepoint Risk and Trade: Evidence from the Red Sea Crisis</em></a>
      </div>
    </div>

  </div>

  <div class="home-layout">

    <div>
      <div class="section-title">About</div>
      <p class="home-text">
        Growing up amid recurrent geopolitical tensions, and later working across the Middle East, I witnessed how political shocks reshape economic life: trade routes shift, markets fragment, and firms adapt to persistent uncertainty. These observations raised questions that have stayed with me ever since: how do geopolitical and geoeconomic shocks, from conflicts to sanctions, propagate through trade networks, markets, and global value chains, and who bears their costs?
        What began with my Master's theses has since grown into a broader research agenda. As a PhD candidate in Economics at the University of Paris 8 and a Research Affiliate at the Paris School of Economics, I address these questions by combining international trade with applied microeconometric methods, with a focus on maritime trade, market integration, and global value chains. My work is supported by a CEPR ReCIPE Big Research Grant.
      </p>
      <p class="home-text" style="margin-top: 0.8rem;">
        I am also part of the 2027 cohort of the <a href="https://www.kielinstitut.de/institute/career/next-geo-program/" target="_blank">Next-Geo Program</a>, the Kiel Institute's one-year research and training fellowship in geoeconomics, which brings together around ten advanced PhD students and early postdocs from across Europe.
      </p>
      <div class="profile-links">
        <a href="https://cepr.org/about/people/nathalie-el-bazzal" target="_blank">CEPR Profile</a>
      </div>
    </div>

    <div class="interests-box">
      <div class="interests-title">Research Interests</div>
      <div class="interest-item">International Trade</div>
      <div class="interest-item">Geoeconomics</div>
      <div class="interest-item">Global Value Chains</div>
      <div class="interest-item">Political Economy</div>
    </div>

  </div>

  <div class="home-logos">
    <img src="/images/paris8-logo.jpg" alt="Université Paris 8">
    <img src="/images/pse-logo.png" alt="Paris School of Economics">
    <a href="https://cepr.org/about/people/nathalie-el-bazzal" target="_blank">
      <img src="/images/cepr-logo.png" alt="CEPR ReCIPE">
    </a>
  </div>

</div>

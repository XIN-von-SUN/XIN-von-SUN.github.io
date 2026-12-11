---
title: "Xin Sun"
date: 2022-10-24
type: landing

# The old /papers/ page now lives on the homepage.
aliases:
  - /papers/

design:
  spacing: "5rem"

# All four sections are hand-written blocks. Their styles are in
# layouts/partials/hooks/head-end/homepage-style.html.
# Keep each block free of blank lines: a blank line would end the raw-HTML block in Markdown.
# To add an education / experience entry, a paper or a news item, copy one <li> ... </li>
# in the matching list below and edit it. Lists run newest first.

sections:
  - block: markdown
    id: about
    content:
      text: |-
        <div class="not-prose home-bio">
          <div class="home-masthead">
            <img class="home-masthead-avatar" src="/uploads/avatar.jpg" alt="Portrait of Xin Sun" width="176" height="176">
            <div class="home-masthead-text">
              <h1 class="home-masthead-name">Xin Sun</h1>
              <p class="home-masthead-role">Specially Appointed Assistant Professor</p>
              <p class="home-masthead-org"><a href="https://www.nii.ac.jp/en/" target="_blank" rel="noopener">National Institute of Informatics (NII)<span class="org-city">Tokyo, Japan</span></a></p>
              <div class="home-masthead-actions"><a class="home-talk-btn" href="/slides/" target="_blank" rel="noopener" data-open-talk><svg viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M6 3.5v17l14-8.5z"/></svg>Watch the research talk</a><span class="home-masthead-links"><a class="home-icon" href="mailto:xin.von.sun@gmail.com" aria-label="E-mail"><svg viewBox="0 0 24 24"><path fill="none" stroke="currentcolor" stroke-linecap="round" stroke-width="1.5" d="M16.5 12a4.5 4.5.0 11-9 0 4.5 4.5.0 019 0zm0 0c0 1.657 1.007 3 2.25 3S21 13.657 21 12a9 9 0 10-2.636 6.364M16.5 12V8.25"/></svg></a><a class="home-icon" href="https://scholar.google.com/citations?user=fy_JeXUAAAAJ&amp;hl=en" target="_blank" rel="noopener" aria-label="Google Scholar"><svg viewBox="0 0 512 512"><path fill="currentcolor" d="M343.759 106.662V79.43L363.524 64h-213.89L20.476 176.274h85.656a82.339 82.339.0 00-.219 6.225c0 20.845 7.22 38.087 21.672 51.861 14.453 13.797 32.252 20.648 53.327 20.648 4.923.0 9.75-.368 14.438-1.024-2.907 6.5-4.374 12.523-4.374 18.142.0 9.875 4.499 20.43 13.467 31.642-39.234 2.67-68.061 9.732-86.437 21.163-10.531 6.5-19 14.704-25.39 24.531-6.391 9.9-9.578 20.515-9.578 31.962.0 9.648 2.062 18.336 6.219 26.062 4.156 7.726 9.578 14.07 16.312 18.984 6.718 4.968 14.469 9.101 23.219 12.469 8.734 3.344 17.406 5.718 26.061 7.062A167.052 167.052.0 00180.555 448c13.469.0 26.953-1.734 40.547-5.187 13.562-3.485 26.28-8.642 38.171-15.493 11.86-6.805 21.515-16.086 28.922-27.718 7.39-11.68 11.094-24.805 11.094-39.336.0-11.016-2.25-21.039-6.75-30.14-4.468-9.073-9.938-16.542-16.452-22.345-6.501-5.813-13-11.155-19.516-15.968-6.5-4.845-12-9.75-16.468-14.813-4.485-5.046-6.735-10.054-6.735-14.984.0-4.921 1.734-9.672 5.216-14.265 3.455-4.61 7.674-9.048 12.61-13.306 4.937-4.25 9.875-8.968 14.796-14.133 4.922-5.147 9.141-11.827 12.61-20.008 3.485-8.18 5.203-17.445 5.203-27.757.0-13.453-2.547-24.46-7.547-33.314-.594-1.022-1.218-1.803-1.875-3.022l56.907-46.672v17.119c-7.393.93-6.624 5.345-6.624 10.635V245.96c0 5.958 4.875 10.834 10.834 10.834h3.989c5.958.0 10.833-4.875 10.833-10.834V117.293c0-5.277.778-9.688-6.561-10.63zm-107.36 222.48c1.14.75 3.704 2.78 7.718 6.038 4.05 3.243 6.797 5.695 8.266 7.414a443.553 443.553.0 016.376 7.547c2.813 3.375 4.718 6.304 5.718 8.734 1 2.477 2.016 5.461 3.047 8.946a38.27 38.27.0 011.485 10.562c0 17.048-6.564 29.68-19.656 37.859-13.125 8.18-28.767 12.274-46.938 12.274-9.187.0-18.203-1.093-27.063-3.196-8.843-2.116-17.311-5.336-25.39-9.601-8.078-4.258-14.577-10.204-19.5-17.797-4.938-7.64-7.407-16.415-7.407-26.25.0-10.32 2.797-19.29 8.422-26.906 5.594-7.625 12.938-13.391 22.032-17.315 9.063-3.946 18.25-6.742 27.562-8.398a157.865 157.865.0 0128.438-2.555c4.47.0 7.936.25 10.405.696.455.219 3.032 2.07 7.735 5.563 4.704 3.462 7.625 5.595 8.75 6.384zm-3.359-100.579c-7.406 8.86-17.734 13.288-30.953 13.288-11.86.0-22.298-4.764-31.266-14.312-9-9.523-15.422-20.328-19.344-32.43-3.937-12.109-5.906-23.984-5.906-35.648.0-13.694 3.596-25.352 10.781-34.976 7.187-9.65 17.5-14.485 30.938-14.485 11.875.0 22.374 5.038 31.437 15.157 9.094 10.085 15.61 21.413 19.517 33.968 3.922 12.54 5.873 24.53 5.873 35.984.0 13.446-3.702 24.61-11.076 33.454z"/></svg></a><a class="home-icon" href="https://github.com/XIN-von-SUN" target="_blank" rel="noopener" aria-label="GitHub"><svg fill="currentcolor" viewBox="3 3 18 18"><path d="M12 3C7.0275 3 3 7.12937 3 12.2276c0 4.0833 2.57625 7.5321 6.15374 8.7548C9.60374 21.0631 9.77249 20.7863 9.77249 20.5441 9.77249 20.3249 9.76125 19.5982 9.76125 18.8254 7.5 19.2522 6.915 18.2602 6.735 17.7412 6.63375 17.4759 6.19499 16.6569 5.8125 16.4378 5.4975 16.2647 5.0475 15.838 5.80124 15.8264 6.51 15.8149 7.01625 16.4954 7.18499 16.7723 7.99499 18.1679 9.28875 17.7758 9.80625 17.5335 9.885 16.9337 10.1212 16.53 10.38 16.2993 8.3775 16.0687 6.285 15.2728 6.285 11.7432c0-1.0035.34875-1.834.92249-2.47994C7.1175 9.03257 6.8025 8.08674 7.2975 6.81794c0 0 .753749999999999-.24223 2.47499.94583.72001-.20762 1.48501-.31143 2.25001-.31143C12.7875 7.45234 13.5525 7.55615 14.2725 7.76377c1.7212-1.19959 2.475-.94583 2.475-.94583C17.2424 8.08674 16.9275 9.03257 16.8375 9.26326 17.4113 9.9092 17.76 10.7281 17.76 11.7432c0 3.5411-2.1037 4.3255-4.1063 4.5561C13.98 16.5877 14.2613 17.1414 14.2613 18.0065 14.2613 19.2407 14.25 20.2326 14.25 20.5441 14.25 20.7863 14.4188 21.0746 14.8688 20.9824 16.6554 20.364 18.2079 19.1866 19.3078 17.6162c1.0999-1.5705 1.6917-3.4551 1.6922-5.3886C21 7.12937 16.9725 3 12 3z"/></svg></a><a class="home-icon" href="https://www.linkedin.com/in/xin-sun-b6669b184/" target="_blank" rel="noopener" aria-label="LinkedIn"><svg viewBox="0 0 448 512"><path fill="currentcolor" d="M416 32H31.9C14.3 32 0 46.5.0 64.3v383.4C0 465.5 14.3 480 31.9 480H416c17.6.0 32-14.5 32-32.3V64.3c0-17.8-14.4-32.3-32-32.3zM135.4 416H69V202.2h66.5V416zm-33.2-243c-21.3.0-38.5-17.3-38.5-38.5S80.9 96 102.2 96c21.2.0 38.5 17.3 38.5 38.5.0 21.3-17.2 38.5-38.5 38.5zm282.1 243h-66.4V312c0-24.8-.5-56.7-34.5-56.7-34.6.0-39.9 27-39.9 54.9V416h-66.4V202.2h63.7v29.2h.9c8.9-16.8 30.6-34.5 62.9-34.5 67.2.0 79.7 44.3 79.7 101.9V416z"/></svg></a></span></div>
            </div>
          </div>
          <div class="home-band">
            <div class="home-band-col">
              <section class="home-band-group home-band-group--edu" aria-labelledby="band-edu">
                <h2 class="home-band-head" id="band-edu">Education</h2>
                <ol class="home-band-list">
                  <li class="home-band-item"><span class="home-band-when">2021 – 2025</span><div><b>PhD in NLP-HCI-Psychology</b><span>University of Amsterdam</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2017 – 2020</span><div><b>MSc in Optimization and AI (NLP)</b><span>Heidelberg University</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2011 – 2015</span><div><b>BSc in Computational Mathematics</b><span>Xidian University</span></div></li>
                </ol>
              </section>
              <p class="home-band-statement"><span>Researcher in NLP, Human-Computer Interaction and Cognitive Psychology:</span><span>LLMs learn the <b class="is-learn">right signals</b> from humans, and give the <b class="is-support">right support</b> back to humans.</span></p>
              <section class="home-band-group home-band-group--interests" aria-labelledby="band-interests">
                <h2 class="home-band-head" id="band-interests">Interests</h2>
                <ul class="home-interests"><li>LLM Evaluation</li><li>LLM-as-Judge</li><li>Eye Tracking &amp; Sensing</li><li>Trustworthy LLMs</li><li>Human–AI Alignment</li><li>LLM for Mental Health</li></ul>
              </section>
            </div>
            <i class="home-band-rule" aria-hidden="true"></i>
            <div class="home-band-col">
              <section class="home-band-group home-band-group--exp" aria-labelledby="band-exp">
                <h2 class="home-band-head" id="band-exp">Experience</h2>
                <ol class="home-band-list">
                  <li class="home-band-item is-now"><span class="home-band-when">2025 – now</span><div><b>Specially Appointed Assistant Professor</b><span>NII, Tokyo</span></div></li>
                  <li class="home-band-item is-now"><span class="home-band-when">2026 – now</span><div><b>Technical Advisor</b><span>Amsterdam UMC, Amsterdam</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2025 – 2026</span><div><b>Guest Postdoctoral Researcher</b><span>University of Amsterdam</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2023 – 2025</span><div><b>PhD Researcher</b><span>CWI, Amsterdam</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2020</span><div><b>NLP Algorithm Engineer Intern</b><span>Alibaba Group, Hangzhou</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2019</span><div><b>Data Scientist Intern</b><span>SAP, Walldorf</span></div></li>
                  <li class="home-band-item"><span class="home-band-when">2018</span><div><b>Machine Learning Researcher Intern</b><span>Tsinghua University</span></div></li>
                </ol>
              </section>
            </div>
          </div>
        </div>
    design:
      css_class: home-hero-section
      background:
        color: "#f5f1e8"
        image:
          filename: stacked-peaks.svg
          filters:
            brightness: 0.35
          size: cover
          position: right center
          parallax: false

  - block: markdown
    id: research
    content:
      title: "Research"
      subtitle: "People and AI now shape how each other think. I study this two-way loop — how human signals shape AI, and how AI in turn reshapes human trust and decisions — and how to make that coupling trustworthy where the stakes are highest, from fact-checking to healthcare."
      text: |-
        <div class="home-lead-copy is-intro">
          <p>AI is aligned on human data — but <strong>human signals aren't always ground truth</strong>. I work on LLMs that <strong>learn the right signals from humans</strong> and <strong>give the right support back</strong> — one bidirectional loop toward calibrated trust, appropriate reliance, and sharper decisions.</p>
        </div>
        <div class="home-grid home-focus-grid">
          <div class="home-card home-focus-card">
            <div class="focus-eyebrow"><span class="focus-num">01</span><span class="focus-label">Mechanism</span><span class="focus-flow"><b class="flow-h">Human</b><i class="flow-arrow">⇄</i><b class="flow-l">LLM</b></span></div>
            <h3>Does AI Think Like Humans?</h3>
            <p class="focus-question">Do Humans and AI share "cognitive" patterns and can biases pass between them?</p>
            <p>Humans and LLMs lean on the same hidden cues — <em>who</em> wrote a text, not just <em>what</em> it says. That shared habit is how bias travels between the two sides.</p>
            <div class="focus-tags"><span>Eye-tracking</span><span>Physiological sensing</span><span>Cognitive bias</span></div>
          </div>
          <div class="home-card home-focus-card">
            <div class="focus-eyebrow"><span class="focus-num">02</span><span class="focus-label">Method</span><span class="focus-flow"><b class="flow-h">Human</b><i class="flow-arrow">→</i><b class="flow-l">LLM</b></span></div>
            <h3>How to Align AI with Human Signals?</h3>
            <p class="focus-question">Which human signals should enter a model — and which should be kept out?</p>
            <p>Human data holds both expertise and bias. I align AI to keep the expert strategy, filter the bias, and adapt to the user.</p>
            <div class="focus-tags"><span>Selective alignment</span><span>Bias mitigation</span><span>Controllable generation</span></div>
          </div>
          <div class="home-card home-focus-card">
            <div class="focus-eyebrow"><span class="focus-num">03</span><span class="focus-label">Augmentation</span><span class="focus-flow"><b class="flow-l">LLM</b><i class="flow-arrow">→</i><b class="flow-h">Human</b></span></div>
            <h3>Adaptive AI for Cognitive Augmentation</h3>
            <p class="focus-question">Can AI sense your trust and effort in real time — and adapt to truly support you?</p>
            <p>AI senses human cognitive states from eye and body signals, then builds a closed-loop adaptive system for cognitive augmentation.</p>
            <div class="focus-tags"><span>User-state modeling</span><span>Adaptive LLMs</span><span>Cognitive augmentation</span></div>
          </div>
        </div>
        <div class="home-brace" aria-hidden="true"><svg viewBox="0 0 28 44" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><path d="M1 1C1 14 8 21 28 21"/></svg><i></i><svg viewBox="0 0 72 44" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><path d="M0 21C22 21 33 26 36 43C39 26 50 21 72 21"/></svg><i></i><svg viewBox="0 0 28 44" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"><path d="M1 1C1 14 8 21 28 21"/></svg></div>
        <div class="home-overview-image home-loop" data-slide="3"><svg class="hl-art" viewBox="140 120 1640 920" aria-hidden="true" focusable="false"><g transform="translate(0 8)"><g fill="none" stroke="#6c46a0" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M847.8,330 H428 A28,28 0 0 0 400,358 V660"/><path d="M1072.2,330 H1492 A28,28 0 0 1 1520,358 V660"/></g><g fill="none" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path stroke="#285d9e" d="M424.1,668.1 C514.3,561.2 673.1,489.8 871.8,473.5"/><path stroke="#285d9e" d="M1048.2,473.5 C1246.9,489.8 1405.7,561.2 1495.9,668.1"/><path stroke="#d08a17" d="M1495.9,731.9 C1408.7,835.3 1257.3,905.5 1067.7,924.7"/><path stroke="#d08a17" d="M852.3,924.7 C662.7,905.5 511.3,835.3 424.1,731.9"/><path stroke="#285d9e" d="M1482.1,662.0 L1495.9,668.1 L1492.2,653.5"/><path stroke="#d08a17" d="M437.9,738.0 L424.1,731.9 L427.8,746.5"/></g><g class="hl-pulses" fill="none" stroke-linecap="round" stroke-linejoin="round"><path class="hl-p hl-p-ev" pathLength="1" d="M847.8,330 H428 A28,28 0 0 0 400,358 V660"/><path class="hl-p hl-p-ev" pathLength="1" d="M1072.2,330 H1492 A28,28 0 0 1 1520,358 V660"/><path class="hl-p hl-p-fb1" pathLength="1" d="M424.1,668.1 C514.3,561.2 673.1,489.8 871.8,473.5"/><path class="hl-p hl-p-bias" pathLength="1" d="M424.1,668.1 C514.3,561.2 673.1,489.8 871.8,473.5"/><path class="hl-p hl-p-fb2" pathLength="1" d="M1048.2,473.5 C1246.9,489.8 1405.7,561.2 1495.9,668.1"/><path class="hl-p hl-p-su1" pathLength="1" d="M1495.9,731.9 C1408.7,835.3 1257.3,905.5 1067.7,924.7"/><path class="hl-p hl-p-su2" pathLength="1" d="M852.3,924.7 C662.7,905.5 511.3,835.3 424.1,731.9"/></g><circle cx="400" cy="700" r="24" fill="#fff" stroke="#6c46a0" stroke-width="2"/><circle cx="1520" cy="700" r="24" fill="#fff" stroke="#285d9e" stroke-width="2"/><circle cx="400" cy="700" r="11" fill="#6c46a0"/><circle cx="1520" cy="700" r="11" fill="#285d9e"/></g><text class="hl-lead" x="960" y="201" text-anchor="middle">LLMs learn from humans. Humans rely on LLMs.&#160;<tspan class="hl-q" fill="#8e1b26">Can we trust this loop?</tspan></text><text fill="#6c46a0" class="hl-name" x="354" y="722" text-anchor="end">Humans</text><text fill="#285d9e" class="hl-name" x="1566" y="722" text-anchor="start">LLMs</text><text class="hl-lab" x="960" y="348" text-anchor="middle"><tspan fill="#6c46a0">1</tspan><tspan dx="10">Evaluate</tspan></text><text class="hl-ln" x="960" y="406" text-anchor="middle">The same information can be processed differently<tspan class="hl-to" dx="16">→</tspan><tspan class="hl-take" dx="16" fill="#6c46a0">evaluate both</tspan></text><text class="hl-lab" x="960" y="488" text-anchor="middle"><tspan fill="#285d9e">2</tspan><tspan dx="10">Align</tspan></text><text class="hl-ln" x="960" y="580" text-anchor="middle">Human feedback isn’t always right<tspan class="hl-to" dx="16">→</tspan><tspan class="hl-take" dx="16" fill="#285d9e">learn selectively</tspan></text><text class="hl-centre" x="960" y="723" text-anchor="middle"><tspan class="hl-tw" fill="#8e1b26">Trustworthy</tspan>&#160;human–AI loop</text><text class="hl-ln" x="960" y="854" text-anchor="middle">AI support isn’t always appropriate<tspan class="hl-to" dx="16">→</tspan><tspan class="hl-take" dx="16" fill="#9a5f07">adaptive support</tspan></text><text class="hl-lab" x="960" y="948" text-anchor="middle"><tspan fill="#9a5f07">3</tspan><tspan dx="10">Support</tspan></text></svg></div>
    design:
      css_class: home-focus-section

  - block: markdown
    id: publications
    content:
      title: "Publications"
      text: |-
        <div class="not-prose home-pubs">
          <p class="home-section-intro">First-author, co-first and last-author papers at CHI, CSCW, IUI, ACL, EMNLP, COLING and UMAP, and in journals.</p>
          <section class="home-card home-pub-sheet">
            <ol class="home-pub-list">
              <li class="home-pub">
                <div class="home-pub-venue"><b>EMNLP</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://aclanthology.org/2026.findings-emnlp.389/" target="_blank" rel="noopener">When Trust Meets Truth: Trust–Truth Separability in LLM-as-Judge</a><p class="home-pub-authors"><b>Xin Sun</b>, Di Wu, Yuchen Guo, Jiahuan Pei, Isao Echizen, Abdallah El Ali, Saku Sugawara</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A*</b></span><span class="home-field"><b class="f-nlp">NLP</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>ACL</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://aclanthology.org/2026.acl-long.1495/" target="_blank" rel="noopener">Label Effects: Shared Heuristic Reliance in Trust Assessment by Humans and LLM-as-a-Judge</a><p class="home-pub-authors"><b>Xin Sun</b>, Di Wu, Sijing Qin, Isao Echizen, Abdallah El Ali, Saku Sugawara</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A*</b></span><span class="home-field"><b class="f-nlp">NLP</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>UMAP</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3774935.3806190" target="_blank" rel="noopener">Eyes Can’t Always Tell: Fusing Eye Tracking and User Priors for User Modeling under AI Advice Conditions</a><p class="home-pub-authors"><b>Xin Sun</b>, Shu Wei, Ting Pan, Yajing Wang, Jos A. Bosch, Isao Echizen, Abdallah El Ali, Saku Sugawara</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A</b></span><span class="home-field"><b class="f-cog">CogSci</b><i aria-hidden="true">·</i><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>IJHCS</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1016/j.ijhcs.2025.103714" target="_blank" rel="noopener">Understanding Trust Toward Human versus AI-generated Health Information through Behavioral and Physiological Sensing</a><p class="home-pub-authors"><b>Xin Sun</b>, Rongjun Ma, Shu Wei, Pablo Cesar, Jos A. Bosch, Abdallah El Ali</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>JCR</i><b>Q1</b></span><span class="home-field"><b class="f-cog">CogSci</b><i aria-hidden="true">·</i><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>BIT</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1080/0144929x.2026.2719735" target="_blank" rel="noopener">From Search Agents to Dissemination Interfaces: Understanding Human Trust in Health Information from Conversational Search</a><p class="home-pub-authors"><b>Xin Sun</b>, Rongjun Ma, Xiaochang Zhao, Janne Lindqvist, Jan de Wit, Zhuying Li, Abdallah El Ali, Jos A. Bosch</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>JCR</i><b>Q1</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>CHI</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3772363.3798613" target="_blank" rel="noopener">Seeing the Reasoning: How LLM Rationales Influence User Trust and Decision-Making in Factual Verification Tasks</a><p class="home-pub-authors"><b>Xin Sun</b>, Shu Wei, Jos A. Bosch, Isao Echizen, Saku Sugawara, Abdallah El Ali</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A*</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>CHI</b><i>2026</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3772318.3790421" target="_blank" rel="noopener">Zenergy: Designing Taoist-Inspired Transformative Nature Imagery for Everyday Empowerment</a><p class="home-pub-authors">Zhuying Li, Yishu Wang, Yan Wang, <b>Xin Sun</b></p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A*</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
            </ol>
            <details class="home-pub-more">
              <summary><span class="when-closed">Show earlier papers</span><span class="when-open">Show fewer</span><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg></summary>
              <ol class="home-pub-list">
              <li class="home-pub">
                <div class="home-pub-venue"><b>CSCW</b><i>2025</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3757655" target="_blank" rel="noopener">Script-Strategy Aligned Generation: Aligning LLMs with Expert-Crafted Dialogue Scripts and Therapeutic Strategies for Psychotherapy</a><p class="home-pub-authors"><b>Xin Sun</b>, Jan de Wit, Zhuying Li, Jiahuan Pei, Abdallah El Ali, Jos A. Bosch</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A</b></span><span class="home-field"><b class="f-hci">HCI</b><i aria-hidden="true">·</i><b class="f-nlp">NLP</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>CSCW</b><i>2025</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3711014" target="_blank" rel="noopener">Interface Matters: Exploring Human Trust in Health Information from Large Language Models via Text, Speech, and Embodiment</a><p class="home-pub-authors"><b>Xin Sun</b>, Yunjie Liu, Jos A. Bosch, Zhuying Li</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>COLING</b><i>2025</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://aclanthology.org/2025.coling-main.136/" target="_blank" rel="noopener">Rethinking the Alignment of Psychotherapy Dialogue Generation with Motivational Interviewing Strategies</a><p class="home-pub-authors"><b>Xin Sun</b>, Xiao Tang, Abdallah El Ali, Zhuying Li, Pengjie Ren, Jan de Wit, Jiahuan Pei, Jos A. Bosch</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>B</b></span><span class="home-field"><b class="f-nlp">NLP</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>COLING</b><i>2025</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://aclanthology.org/2025.coling-main.135/" target="_blank" rel="noopener">How Well Can Large Language Models Reflect? A Human Evaluation of LLM-generated Reflections for Motivational Interviewing Dialogues</a><p class="home-pub-authors">Erkan Basar, <b>Xin Sun</b>, Iris Hendrickx, Jan de Wit, Tibor Bosse, Gert-Jan de Bruijn, Jos A. Bosch, Emiel Krahmer</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>B</b></span><span class="home-field"><b class="f-nlp">NLP</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>IJHCS</b><i>2025</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1016/j.ijhcs.2025.103530" target="_blank" rel="noopener">Integrating Culture in Human–Food Interaction: A Study of Cultural and Creative Food Experiences and Technological Interactions</a><p class="home-pub-authors">Zhuying Li, Yan Wang, <b>Xin Sun</b></p></div>
                <div class="home-pub-note"><span class="home-rank"><i>JCR</i><b>Q1</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>COLING</b><i>2024</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://aclanthology.org/2024.lrec-main.498/" target="_blank" rel="noopener">Eliciting Motivational Interviewing Skill Codes in Psychotherapy with LLMs: A Bilingual Dataset and Analytical Study</a><p class="home-pub-authors"><b>Xin Sun</b>, Jiahuan Pei, Jan de Wit, Mohammad Aliannejadi, Emiel Krahmer, Jos T.P. Dobber, Jos A. Bosch</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>B</b></span><span class="home-field"><b class="f-nlp">NLP</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>CHI</b><i>2024</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3613905.3650837" target="_blank" rel="noopener">Trust by Interface: How Different User Interfaces Shape Human Trust in Health Information from Large Language Models</a><p class="home-pub-authors"><b>Xin Sun</b>, Yunjie Liu, Jan de Wit, Jos A. Bosch, Zhuying Li</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A*</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>CSCW</b><i>2023</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3584931.3606998" target="_blank" rel="noopener">Plug and Play Conversations: The Micro-Conversation Scheme for Modular Development of Hybrid Conversational Agent</a><p class="home-pub-authors"><b>Xin Sun</b>, Emiel Krahmer, Jan de Wit, Reinout Wiers, Jos A. Bosch</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>IUI</b><i>2023</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3581754.3584142" target="_blank" rel="noopener">Human-in-the-Loop Interaction for Continuously Improving Generative Model in Conversational Agent for Behavioral Intervention</a><p class="home-pub-authors"><b>Xin Sun</b>, Jos A. Bosch, Jan de Wit, Emiel Krahmer</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              <li class="home-pub">
                <div class="home-pub-venue"><b>IUI</b><i>2023</i></div>
                <div class="home-pub-body"><a class="home-pub-title" href="https://doi.org/10.1145/3581754.3584158" target="_blank" rel="noopener">TIMELY: Providing In-Time and Intelligent Support for Cardiovascular Rehabilitation with ‘Patients and Practitioners in the Loop’ Interaction</a><p class="home-pub-authors"><b>Xin Sun</b>, Boris Schmitz, Jos A. Bosch</p></div>
                <div class="home-pub-note"><span class="home-rank"><i>CORE</i><b>A</b></span><span class="home-field"><b class="f-hci">HCI</b></span></div>
              </li>
              </ol>
            </details>
          </section>
          <p class="home-more"><a href="https://scholar.google.com/citations?user=fy_JeXUAAAAJ&amp;hl=en" target="_blank" rel="noopener">All publications<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M7 17 17 7M8 7h9v9"/></svg></a></p>
        </div>
    design:
      css_class: home-pubs-section

  - block: markdown
    id: news
    content:
      title: "News"
      text: |-
        <div class="not-prose home-news">
          <section class="home-card home-pub-sheet">
            <ol class="home-pub-list">
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2026-12"><b>Dec</b><i>2026</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">Talk at HKUST (Guangzhou)</h3><p class="home-pub-authors">Research talk at The Hong Kong University of Science and Technology (Guangzhou).</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Talk</span></div>
              </li>
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2026-08"><b>Aug</b><i>2026</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">Talk at CUHK-Shenzhen</h3><p class="home-pub-authors">Research talk at The Chinese University of Hong Kong, Shenzhen.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Talk</span></div>
              </li>
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2026-05"><b>May</b><i>2026</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">Joined Amsterdam UMC</h3><p class="home-pub-authors">Started as a Technical Advisor at Amsterdam UMC, the Netherlands.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Appointment</span></div>
              </li>
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2025-11"><b>Nov</b><i>2025</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">PhD from the University of Amsterdam</h3><p class="home-pub-authors">Graduated with a PhD from the University of Amsterdam.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Degree</span></div>
              </li>
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2025-10"><b>Oct</b><i>2025</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">Talk at Vrije Universiteit Amsterdam</h3><p class="home-pub-authors">Research talk at Vrije Universiteit Amsterdam.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Talk</span></div>
              </li>
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2025-08"><b>Aug</b><i>2025</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">Wellcome Trust AI Accelerator</h3><p class="home-pub-authors">A VR and AI project was selected for first-round incubation funding.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Funding</span></div>
              </li>
            </ol>
            <details class="home-pub-more">
              <summary><span class="when-closed">Show earlier news</span><span class="when-open">Show fewer</span><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="m6 9 6 6 6-6"/></svg></summary>
              <ol class="home-pub-list">
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2025-06"><b>Jun</b><i>2025</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">Joined NII, Tokyo</h3><p class="home-pub-authors">Started as a Specially Appointed Assistant Professor at the National Institute of Informatics.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Appointment</span></div>
              </li>
              <li class="home-pub home-news-item">
                <time class="home-pub-venue" datetime="2021-02"><b>Feb</b><i>2021</i></time>
                <div class="home-pub-body"><h3 class="home-pub-title">EU Horizon project TIMELY funded</h3><p class="home-pub-authors">TIMELY, an AI-driven platform for cardiovascular rehabilitation, was funded by the European Union.</p></div>
                <div class="home-pub-note"><span class="home-news-kind">Funding</span></div>
              </li>
              </ol>
            </details>
          </section>
        </div>
    design:
      css_class: home-news-section
---

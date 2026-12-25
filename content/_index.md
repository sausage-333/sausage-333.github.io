---
title: ''
summary: ''
date: 2026-12-23
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: |-
        I am a Research Scientist on the Speech Conversational Team at **SB Intuitions**, where I build
        simultaneous speech-to-speech translation systems.

        I received my integrated Ph.D. in Electrical Engineering from **KAIST** in 2025, advised by
        Prof. Hoi-Rin Kim. My dissertation was on compressing speech foundation models with knowledge
        distillation and an architectural re-design of the Transformer. I then spent a year as a
        post-doctoral associate at KAIST with Prof. Joon Son Chung, where I built the Korean speech
        recognition component of a voice phishing detection system.
      headings:
        about: 'About'
        education: 'Education'
        interests: 'Interests'
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle

  - block: life-timeline
    id: journey
    content:
      title: 'Journey'
    design:
      detail: false

  - block: markdown
    id: news
    content:
      title: 'News'
      text: |-
        - **Dec 2026**: Joined SB Intuitions as a Research Scientist (Speech Conversational Team).
        - **Sep 2026**: Received the Outstanding Reviewer Award at Interspeech 2026.
        - **2026**: Papers accepted to Interspeech 2026 and Findings of ACL 2026.
        - **Aug 2025**: Received my Ph.D. from KAIST.
        - **Apr 2024**: STaR received the Best Student Paper Award at ICASSP 2024.
    design:
      columns: '1'

  - block: collection
    id: papers
    content:
      title: Selected Publications
      text: 'Full list on the [Publications](publications/) page. \* equal contribution.'
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: citation

  - block: travel-gallery
    id: travel
    content:
      title: 'Beyond Research'
      text: |-
        I love travelling and have visited around 30 countries, and I am happiest in nature.
        My door is always open to anyone who wants to chat about travelling!
    design:
      placeholders: 4
---

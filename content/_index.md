---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: 'About'
        education: 'Education'
        interests: 'Research Areas'
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: 'Political Terror Scale'
      subtitle: ''
      text: |-
        Daniel Arnon is a Principal Investigator with the [Political Terror Scale](https://politicalterrorscale.org/)
        (PTS), an annual dataset of state violations of personal integrity rights used widely across political
        science, economics, and policy research.
    design:
      columns: '1'
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: collection
    content:
      title: All Publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: talks
    content:
      title: Invited Talks
      filters:
        folders:
          - events
    design:
      view: card
  - block: markdown
    content:
      title: 'Public Writing & Media'
      subtitle: ''
      text: |-
        - "Palestine 1948 and Its Lessons for Displacement Today" — with Michael Rubin and Richard McAlexander. *Lawfare* (June 2023)
        - "Grassroots Environmental Activism Is One Answer to China's Climate Commitments" — with Pearce Edwards and Handi Li. *Carnegie Mellon University Journal of Politics and Strategy* (December 2021)
        - "More than Reporting: Media Portrayal of Protests can Impact their Success and Failure" — with Pearce Edwards. *Political Violence at a Glance* (November 2019)
        - "Do coups improve human rights in countries like Gabon?" — with Travis Curtice. *Democracy in Africa* (January 2019)
        - "Measuring Violations of Human Rights Standards" — with Mark Gibney, Linda Cornett, Reed M. Wood, and Peter Haschke (2016). In *Politics: Oxford Research Encyclopedias*, Oxford University Press.
        - "Interview with Daniel Arnon on award-winning MSc Dissertation." *London School of Economics – Government Blog* (October 2014)
    design:
      columns: '1'
---

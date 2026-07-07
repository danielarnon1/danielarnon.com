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
        Daniel Arnon is co-Executive Director of the [Political Terror Scale](https://politicalterrorscale.org/)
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
      title: Published Papers
      text: ''
      filters:
        folders:
          - publications
        publication_type: article-journal
        exclude_featured: false
    design:
      view: citation
  - block: markdown
    content:
      title: 'Working Papers'
      subtitle: ''
      text: |-
        - ["Navigating Conflicting Information in Autocratic Protests: A Survey Experiment in China"](/publications/navigating-conflicting-information-in-autocratic-protests-a-/) — with Xiao Ding
        - ["The Politics of Punishment in Mandate Palestine: Administrative Capacity, Social Cleavages, and the Repertoires of Colonial Repression"](/publications/the-politics-of-punishment-in-mandate-palestine-administrati/) — with Michael Rubin and Adee Weller
        - ["Rallying the Public for Repression? Security Entrepreneurs and Their Rhetoric"](/publications/rallying-the-public-for-repression-security-entrepreneurs-an/)
        - ["From Abundance to Insight: Evaluating Long-Term Knowledge Transfer in Standards-Based Measurement of Human Rights"](/publications/from-abundance-to-insight-evaluating-long-term-knowledge-tra/) — with Baekkwan Park and Peter Haschke
        - ["Civilian Suffering, Social Media, and Foreign Policy Attitudes: Evidence from the Israel-Hamas War"](/publications/civilian-suffering-social-media-and-foreign-policy-attitudes/) — with Daniel Silverman and Caitlin A. Fealing
        - ["Does Backlash Stop At the Water's Edge? Civilian Suffering, Social Media, and Responses to Palestinian and Israeli Supporters in the U.S."](/publications/does-backlash-stop-at-the-water-s-edge-civilian-suffering-so/) — with Rongbo Jin and Daniel Silverman
        - ["Repression and Dissent in Mandate Palestine: A Village Level Dataset"](/publications/repression-and-dissent-in-mandate-palestine-a-village-level-/) — with Michael Rubin and Adee Weller
        - ["Measuring Intergroup Rivalry Across Cultural Contexts: How Cultural Norms Distort Expressed Out-Group Animosity"](/publications/measuring-intergroup-rivalry-across-cultural-contexts-how-cu/) — with Samara Klar and Faten Ghosn
        - ["Information Corrections and Out-Group Perceptions: Evidence from the Israeli-Palestinian Conflict"](/publications/information-corrections-and-out-group-perceptions-evidence-f/) — with Samara Klar and Faten Ghosn
        - ["What Makes an Atrocity a Genocide? Thresholds in Public Perception"](/publications/what-makes-an-atrocity-a-genocide-thresholds-in-public-perce/) — with Rachel Schoner and Rachel Van Nostrand
        - ["From Grievances to Targets: How Target Selection Tradeoffs are Resolved by Lone Actors"](/publications/from-grievances-to-targets-how-target-selection-tradeoffs-ar/)
    design:
      columns: '1'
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

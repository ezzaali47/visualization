# Data Visualization

## Assignment 2: Good and Bad Data Visualization

### Requirements:

- Data visualizations are important tools for communication and convincing; we need to be able to evaluate the ways that data are presented in visual form to be critical consumers of information 
- To test your evaluation skills, locate two public data visualizations online, one good and one bad  
    - You can find data visualizations at https://public.tableau.com/app/discover or https://datavizproject.com/, or anywhere else you like! 
- For each visualization (good and bad):  
    - Explain (with reference to material covered up to date, along with readings and other scholarly sources, as needed) why you classified that visualization the way you did.
      ```
      Good Example: https://public.tableau.com/app/profile/pradeepkumar.g/viz/WebTrafficDashboardRedesign/Cockpit
      This visualisation stands out as good because it leverages best practices for clear, accurate, and audience-appropriate presentation. First, it uses an interactive dashboard layout that allows users to explore data without being overwhelmed. The colour palette is cohesive, offering contrast between categories while remaining consistent with design conventions (colour used to differentiate rather than distract). The chart types are appropriate: for web traffic metrics, time-series, categorical breakdowns, and filters are used rather than forcing all in one pie chart or other poor format. The dashboard also includes context: clear labels, legends, and tool-tips allow the user to interpret the data accurately (not simply infer). It avoids common pitfalls such as truncated axes or misleading scales, which are known to distort conclusions. The combination of interactive capability, clean design, suitable chart types, and supportive annotation means the viewer quickly grasps key insights (e.g., traffic trends, top sources) and can act on them. This aligns with storytelling in data visualisations: presenting the message clearly while letting the user explore deeper. In general, it communicates effectively, looks professional, and respects the viewer’s cognitive load.


      Bad Example: https://www.reddit.com/r/dataisugly/comments/1cc4rbn/crushing_victory/
      This visualisation is a poor example of data communication because it breaks several rules of effective chart design, leading to misleading perception. One major flaw is the truncated y-axis: although the actual difference (46 % vs 47 %) is trivial, the chart’s y-axis is scaled such that the bars appear dramatically different. Truncating axes distorts human perception of magnitude and exaggerates minor differences. 
      A second flaw is the wrong chart type for the message: the visual is presented as a regular bar chart but the magnitude difference is so small that perhaps a line chart, dot plot, or simply a numeric display would better convey the point. 
      A third flaw is lack of context: viewers are not given full background on sample size, error margins, what “46 % vs 47 %” refer to, nor are these percentages anchored within a broader story. Without context, consumers may draw false conclusions. 
      Additionally, colour and legend issues may exist if the chart uses similar colours or lacks clear labels, compounding the interpretive burden. Because of these issues, the visualization is misleading: it visually amplifies a small difference, potentially convincing viewers that a meaningful gap exists when in fact it’s minimal. The viewer’s trust may be undermined when they learn the true data, and decision-making based on this could be flawed. From a data-literacy standpoint, it fails the test of honest representation.  Furthermore, the visual increases cognitive load rather than easing understanding: instead of presenting insight, it invites suspicion and confusion.

      ```
    - How could this data visualization have been improved?  
      ```
      Good Example: https://public.tableau.com/app/profile/pradeepkumar.g/viz/WebTrafficDashboardRedesign/Cockpit
      - While interactivity is present, a short guided narrative or “key insight” panel could help users unfamiliar with dashboards draw the correct conclusion quickly.
      - A colour-blind accessible palette could be explicitly noted/improved to ensure inclusive design.
      - For print/export mode, a static version with simplified layout could be provided, so users who cannot interact still get the core story.


      Bad Example: https://www.reddit.com/r/dataisugly/comments/1cc4rbn/crushing_victory/
      - Start the y-axis at zero (or clearly indicate in the axis that the scale has been intentionally truncated) so that the visual reflects true magnitude and does not exaggerate differences.
      - Replace the bar chart with a dot plot or small-multiple line chart showing the 46 % and 47 % values side-by-side with error bars or confidence intervals to emphasise how similar they are.
      - Provide clear context: e.g., “Based on survey of N=1,200 respondents, margin of error,” and a short caption explaining the small difference in practical terms.
      - Use distinct colours or shading to highlight comparison, and add data labels directly on the points so the viewer doesn’t have to rely solely on visual bar lengths.
      
      ```
- Word count should not exceed (as a maximum) 500 words for each visualization (i.e. 
300 words for your good example and 500 for your bad example)

### Why am I doing this assignment?:

- This assignment ensures active participation in the course, and assesses the learning outcomes
* Apply general design principles to create accessible and equitable data visualizations
* Use data visualization to tell a story

### Rubric:

| Component               | Scoring   | Requirement                                                 |
|-------------------------|-----------|-------------------------------------------------------------|
| Data viz classification and justification | Complete/Incomplete | - Data viz are clearly classified as good or bad<br />- At least three reasons for each classification are provided<br />- Reasoning is supported by course content or scholarly sources |
| Suggested improvements  | Complete/Incomplete | - At least two suggestions for improvement<br />- Suggestions are supported by course content or scholarly sources |

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 10/26/2025`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (assignment_2.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/visualization/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via our Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.

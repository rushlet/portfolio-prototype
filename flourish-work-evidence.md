# Flourish work evidence

Private reference for job applications and interviews. Based on the evidence pasted into this conversation. The Jira counts and customer quotes are preserved as supplied.

## Pick a story for the question

| Interview prompt | Story | What it demonstrates |
| --- | --- | --- |
| Tell me about a tricky bug or a change that crossed components. | Cards, carousel and dialogs | Customer-led diagnosis, accessible semantics and coordinating related fixes |
| Tell me about working through technical uncertainty. | Projection map screen-reader spike | Prototyping around rendering constraints and handing off a viable approach |
| How have you made a product more inclusive? | Photo slider, legend filtering or the audit | Input alternatives, accessible state and translating findings into engineering work |
| Tell me about a feature with clear customer impact. | CSV data download or pie-chart leader lines | Long-standing customer needs and direct feedback |
| Tell me about working under time pressure or outside your usual area. | Presenter plan launch | Full-stack work across gating, upsell and account flows under a tight deadline |
| How have you handled a large or ambiguous body of work? | Accessibility audit coordination | Organising audit findings, preparing a workshop and documenting core flows |

## Application-ready wording

- **Accessibility audit.** “Completed nine high-priority Jira tickets from Flourish’s February 2025 accessibility audit, including five marked critical. The work covered screen-reader access and interaction across charts, cards, tables and maps.”
- **Cards and dialogs.** “Fixed a screen-reader issue reported by a customer by updating how cards announced their purpose and applying named dialog semantics to the panels they opened. Shipped the related fixes together so the workflow made sense from card to popup.”
- **Projection map.** “Prototyped screen-reader announcements for projection-map tooltips despite a difficult rendering order. The shipped fix was built from my write-up, and I identified a separate popup focus issue for follow-up.”
- **Data download.** “Helped ship a long-requested CSV download feature that made chart data easier for readers to access. BMJ highlighted its value for scientific publishing, and the Institute for Fiscal Studies expected it to save time and support wider adoption.”
- **Pie-chart leader lines.** “Delivered direct labelling for pie charts on Flourish’s most-used template, addressing a long-standing request and a labelling challenge cited by customers.”
- **Presenter launch.** “Helped launch Flourish’s Presenter plan, working across premium feature gating, upsell flows, account linking and UI consistency. The team delivered the plan in about two months.”

## Accessibility audit

### Counts and scope

| Snapshot | Evidence |
| --- | --- |
| Overall audit backlog, 144 tickets | 31 Done, 14 Won’t Do, 5 Duplicate and 94 open. The open tickets were mostly template improvement tickets awaiting triage. |
| Becky’s tickets in the overall snapshot, 14 | 12 Done, one in progress and blocked (axe comparison test), and one awaiting triage (treemap focus indicator contrast). |
| Completed, high-priority February 2025 audit tickets assigned to Becky, 9 | Five On-fire / Critical and four Painful / Must-do. Filtered by the supplied Jira label `tetralogical-audit-feb-25`, current assignee, Done status and priority. |
| Team remediation as of 6 February 2026 | Luisa reported 26 distinct engineering issues from the 2025 audit had been remediated. |
| 2026 follow-up audit | The announcement and related discussions described an updated audit of 13 frequently used visualisation templates. A like-for-like compliance comparison remains unverified. |

The nine-ticket count includes an investigation and related tickets for the same customer journey. Current assignment can miss contributions on tickets owned by colleagues. Use “nine high-priority Jira tickets” as the unit. The team figure uses a different date and counts distinct engineering issues, so keep it as team context. The overall snapshot date was unspecified.

| Jira priority | Completed tickets assigned to Becky |
| --- | --- |
| On-fire / Critical (5) | Cards and carousel accessibility, Cards modal roles and states, screen-reader access to info popups, screen-reader filtering in legends, treemap control roles and states |
| Painful / Must-do (4) | Photo-slider interaction, bar-chart-race captions, table pagination accessibility, projection-map screen-reader investigation |

### Cards, carousel, info popups and modals

- **Situation.** A customer reported that their screen reader read the next tile instead of the open popup. Cards were marked up as articles with long labels. Some popup panels looked like modals but lacked dialog semantics.
- **My contribution.** Implemented the card and carousel fix so cards were announced as buttons with concise labels and a cue that they opened a dialog. Added dialog roles and accessible names to info panels and modals.
- **Decision to explain.** The trigger, panel and modal fixes had to ship together. Updating only part of the interaction made the screen-reader experience more confusing.
- **Result.** The shipped changes gave screen-reader users clearer cues about what the card did and what opened.
- **Before an interview.** Recall the exact announcement or test sequence if asked how you verified the fix.

### Projection map screen-reader support

- **Situation.** The map’s rendering order made tooltip content difficult to announce to a screen reader.
- **My contribution.** Ran the spike, built a working proof of concept and drafted a PR showing that the tooltip content could be announced. Flagged that focus stayed outside the popup and recommended a follow-up.
- **Result.** The shipped fix was built from my write-up. The focus issue was identified separately.
- **Before an interview.** Recall which rendering or DOM constraint mattered and how the proof of concept worked around it.

### Legend filtering

- **Situation.** Legend filtering needed to support screen-reader users across both single-select and multi-select interactions.
- **My contribution.** Specified the two behaviours and recommended a labelled group in place of the fieldset proposed by TetraLogical, because most visualisations lack a visible legend title.
- **Handoff.** Liam implemented the fix and refined the live-region behaviour.
- **Before an interview.** Recall what state needed to be conveyed in each mode and what the live region announced.

### Photo slider

- **Situation.** The comparison control relied on dragging. WCAG 2.2’s dragging-movements criterion called for a single-pointer alternative.
- **My contribution.** Scoped tap-to-position so a reader could move the slider with one touch. Split the hover state into a separate ticket to keep the interaction change focused.
- **Before an interview.** Recall the behaviour on touch and the exact parts of the implementation you owned if asked.

### Other remediation and coordination

- Worked on correct `aria-sort` placement in tables, table pagination labels, treemap controls and `aria-live` captions for bar chart race.
- Compiled and organised the full audit ticket set and prepared the questions for the TetraLogical workshop.
- Documented Flourish’s core flows for accessibility audits ahead of the European Accessibility Act (EAA) deadline.
- The axe comparison test was blocked at the time of the supplied snapshot. The treemap focus indicator contrast ticket was awaiting triage and was distinct from the completed controls ticket.

## CSV data download

- **Customer need.** Data download had been among Flourish’s most frequently requested features for years and on the wishlist since at least 2020.
- **My contribution.** Assigned the release epic. The evidence supports saying I helped ship data download. Before an interview, add the engineering decisions and parts of the release I personally owned.
- **Impact.** Readers could access underlying data as CSV. IFS expected time savings and a stronger case for wider adoption. BMJ highlighted the value for scientific publishing. Health Affairs welcomed the feature. Support reported that NICB liked it once shown, which is one concrete example of a discoverability gap.

**Quotes and feedback**

- Amy Gee, Institute for Fiscal Studies: “We’ve been so keen for this for ages so thrilled to see it in action! It will save us so much time going forward and will massively help the case for wider Flourish adoption across IFS as we go forward.”
- Will, BMJ: “That’s a huge plus for us in scientific publishing, as the whole reason we want to use Flourish is to make the data we publish more available to our readers.”
- Larry Wheeler, Managing Editor, Health Affairs / Project Hope: “New ‘ornaments’ that you installed - such as the ‘data download’ are welcome. Keep them coming.”
- Luisa, Flourish product: “This has been one of our most frequently requested features for years. Not only does it make our visualizations more accessible, but it finally crushes that ‘but your competitors have data downloads’ conversation forever!”
- NICB, via customer support: liked both timestamps and data download after being shown them.

## Pie-chart leader lines

- **Customer need.** Direct labelling was one of the most requested features on Flourish’s most-used template.
- **My contribution.** Delivered the pie-chart labelling improvement. Engineering work is recorded in `FLOURISH-1914`.
- **Impact.** EUAA described direct labelling as a long-standing request, and Allens said pie-chart labels had been a challenge for the team. Customer support described the launch as a major improvement.
- **Before an interview.** Add the label-placement problem and the implementation trade-off you remember best.

**Quotes and feedback**

- Vosnier, EUAA: “The direct labelling on pie charts is a great improvement!! We have been wishing for this since long time.”
- Jen, Allens: “The pie chart labels is a great update I will let the team know, it has been a challenge for us.”
- Luisa, Flourish product: “One of our most-requested features on our most used template!!!!”
- Georgie, Flourish customer support: “This has changed EVERYTHING for us… no more apologising to users for our pie chart. Absolute game changer!!!”

## Presenter plan launch

- **Situation.** The team got the new plan out in about two months.
- **My contribution.** Worked across premium feature gating, upsell flows, account linking, visual inconsistencies and system-wide changes. Helped keep the launch moving alongside Jonty.
- **Result.** The plan launched under a tight deadline. The two-month figure describes the team delivery.
- **Before an interview.** Choose one feature or cross-system dependency you owned and recall what you decided, who you coordinated with and how you checked it before launch.

**Internal feedback**

- Winna, Flourish engineering: “A big thank you … to Jonty and Becky Rush for being on top of the launch and getting us to the other side when time was most certainly not on our side.”
- Winna described the team effort as getting the new plan out “in about two months.”
- Luisa, Flourish product: “You tackled premium feature gating, upsell flows, account linking, visual inconsistencies and system-wide changes like you’ve been doing it forever.”

## Live-data timestamps

- **Customer need.** Customers had long requested a way to see when a live-data visualisation was last updated.
- **Result.** “Last updated” timestamps went live in visualisation footers in time for the UK general election. Mediacorp singled out timestamps as especially useful. Support also reported positive feedback from NICB after a demo.
- **Before an interview.** Add the part of the implementation or launch you owned before turning this into a first-person achievement.

**Quotes and feedback**

- Dawn, Mediacorp, on timestamps and another feature: “Both useful features, especially the timestamp - thanks!”
- Luisa, Flourish product: “Getting ‘last updated’ timestamps in visualization footers live just in time for the UK general election! Such a long-standing request.”

## Evidence to fill in as it comes in

- **Audit comparison.** Ask Luisa whether the 2025 and 2026 TetraLogical audits used comparable scopes and test conditions, and whether there is a breakdown of comparable WCAG criteria or findings that improved or met the standard in each audit.
- **Source references.** Add original Jira, release and feedback links where available. The pasted evidence supplied a Jira label and a leader-lines ticket ID.
- **Impact figures.** Keep customer expectations as expectations, especially the IFS comments about time savings and wider adoption. Add measured outcomes if you find them.
- **Application and interview use.** Use the first-person wording for your contribution, state who implemented shared work, and keep the supplied quotes as private reference unless cleared for external use.

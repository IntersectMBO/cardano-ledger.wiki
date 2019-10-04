# Team goal and the need for planning

Our goal:

> Release the Shelley ledger to mainnet with the highest level of **quality**
> assurance in a **reasonable** time frame.

Here a reasonable time frame could be something like "no later than end of March 2020".

Achieving this goal requires that we **know**:

<details><summary>the amount of <b>essential</b> work to be done</summary>
Why? To be able to:

- Allocate developers.
- Enable product managers to define more realistic deadlines.
- Look plan B's on time (better cut corners soon enough than do work that will
  be discarded anyway)
- Enable IOHK to plan for the incorporation of our work into Cardano.
- Better understand the work that we're doing and how our work fits the overall
  picture.

</details>

<details><summary>what every team member is doing</summary>

Why? To be able of:

- Reduce duplication of work.
- Identify places where we can collaborate more effectively.
- Identify additional issues that need solving.
  
</details>  
  
<details><summary>our priorities</summary>

Why? To:

- Avoid working on features that could have been scrapped out in favor of
  essential ones.
- Avoid wasting time in experimentation when there is no time.
- Understand what is the next thing one should be doing when idle.

</details>

<details><summary>our progress </summary>

Why? To:

- Identify potential problematic areas, e.g. issue X is taking too long? Should
  we proceed? Look for alternatives? Re-evaluate costs/benefits.
- Improve our planning process: did we do an appropriate breakdown?
- Enable to our product managers to report on our progress to higher
  management. For instance Chris would like to know the progress expected
  against a set of tasks in the scope of an iteration.

</details>

The following sections contain a proposal on how we could achieve this.

# Tracking required work

We could use [ZenHub
*epics*](https://www.zenhub.com/blog/how-to-use-epics-and-milestones/). Epics
should have:

- Background: why do we need it, how does this fit the bigger picture.
- Definition of done: when can this epic be closed.

Use *GitHub* labels for issues that don't fit epics (e.g. technical debt and
bugs).

Tracking the required work requires that:

- people assigned to the epic or that have knowledge of it should hold meetings
  where it is refined to the extent possible, and issues are created as a
  result of this refinement. We should aim at a breakdown in which each issue
  **should not** take more than one week. It doesn't make sense to have a
  "refinement session" with all team members. It'd be much more efficient to
  explain the breakdown to the other teammates, and receive feedback if any.
    
- there is a person **responsible** for ensuring that:
  - all issues have labels, or
  - all issues are assigned to epics.
  
This will require that said person periodically goes through the issues and
assign them labels, and/or add them to epics. if that person is unsure,
delegate "issue sorting" to some other team member(s).

# Tracking what each member is doing

This should be visible in the [ZenHub
board](https://app.zenhub.com/workspaces/ledger-circle-5bd06fd44b5806bc2bee9af2/board?repos=149791280,150113380),
by [selecting a team
member](https://app.zenhub.com/workspaces/ledger-circle-5bd06fd44b5806bc2bee9af2/board?authors=dnadales&filterLogic=any&repos=149791280,150113380).

We do daily stand-ups, so keeping the board up to day *requires* a person
**responsible** for asking team members to keep it up to date (at least till this
becomes an habit).

# Determining our priorities

Issues can be moved up or down in the ZenHub pipelines. In addition, issues can
be pinned as having high priority.

Determining priorities require periodically:

- Having team members think offline about priorities (possibly related to the
  work they're doing).
- Come together to discuss the priorities.

# Tracking our progress

A **single** GitHub milestone can be used to group together a set of issues we
will try to close during the week.

This requires:

- Having team members think offline about what they want to achieve, based on
  the epics and topics, and pre-fill the milestone for the week.
- Come together to discuss the scope of the milestone.
- If needed, we could identify a milestone that spans more than one week for a
  well defined feature or artifact (e.g. design spec, or The Shelley Chain
  Genration as a Service (in the IoT)).

# Meetings 

## Planning (on Monday)

Goals:

- Discuss new epics and epics breakdown.
- Discuss any change in priorities. 
- Define the scope for the week: which tasks do we want to complete. Besides
  addressing issues associated to epics, we need to make sure to plan for
  issues related to:
  - bugs (specs or implementation)
  - technical debt

Process:

- Looking at the kanban (ZenHub) board:
  - For every new or modified epic, the owner(s) present this to the team.
  - Look for epics that need to be re-prioritized
  - Look at the milestone for the week (ideally we should have pre-filled this
    with issues), add/remove issues based on other member's feedback.

## Technical meeting (on Monday)

Goals:

- Give each other project updates.
- Have a high level discussion about the work ahead.
- Discuss any potential re-arrangement of priorities.

Process:

- Look at the kanban board and give updates one by one.
- Discuss the prioritized epics.
- Free form discussion on other technical issues.


## Retrospective (on Friday)

Goals:

- Discus the work we did during the past week, focusing on:
  - :heavy_check_mark: positive things that we should keep doing.
  - :stop_sign: things that we should stop doing.
  - :rocket: things that we're not currently doing, but we should start
     doing.
- Discuss any potential changes to the teams procedures. 

Format:

- Take 5 minutes to write down sticky notes referring to the topics above. The
  site [sticky.io](sticky.io) seems to work well for this.
- Vote on the sticky notes on the board. Each person has 3 votes.
- Select the top 3 notes.
- Discuss each note within a certain time bound.
- Record the meeting outputs and action points if any (we could put these notes
  in our repo).

# Additional notes:

If this approach (modulo feedback from y'all) makes sense this means that:

- We should vanish the Roadmap: ZenHub contains the list of epics, the open
  milestone contains information about work in progress, the closed milestones
  contain information about past work.
- We need to redefine our current Epics, most of them do not contain a
  definition of done. For these maybe a label is more appropriate.
- We need to appoint people to the roles mentioned here.
- We need to understand that planning takes time, and need to allocate time for this.

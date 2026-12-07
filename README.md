Cashis: Begin Here


## Module Two Team Project Plan

### Project Concept and Brainstorming
**Contributor: Colin Farrington (cfarr93)**

Our team has discussed developing a dark carnival-themed game. The concept could include an abandoned carnival, a haunted funhouse, interactive attractions, and environmental puzzles. These ideas would allow us to create an immersive atmosphere while incorporating gameplay mechanics appropriate to our assigned scenario.

The final scenario and four additional elements are awaiting team confirmation.

### Proposed Development Timeline

**Module Two — Planning**
- Confirm the scenario and four additional elements.
- Finalize team responsibilities and the game concept.
- Complete the initial level blockout.
- Establish communication and task tracking.

**Alpha Stage — Core Development**
- Create the basic playable environment.
- Implement player controls and initial gameplay mechanics.
- Add placeholder assets and basic interactions.
- Test essential functionality and document issues.

**Beta Stage — Feature Completion**
- Implement all required gameplay elements.
- Integrate environmental art and UI components.
- Conduct playtesting and fix major bugs.
- Verify gameplay against the design requirements.

**Final Release — Testing and Polish**
- Resolve remaining critical issues.
- Complete final testing.
- Prepare the final game build and release branch.
- Document lessons learned for the postmortem.

Exact milestone dates will be added after reviewing the course schedule.

### Proposed Communication and Task Management
Discord will serve as our primary communication platform. Thursday check-ins have been proposed to review progress and identify any challenges.

I recommend using GitHub Issues to assign responsibilities, track progress, and document bugs. Team members can use feature branches for individual development tasks.

### Colin Farrington — Individual Contribution
Prepared the initial project planning recommendations, proposed development timeline, Alpha and Beta goals, and task management approach for team review.

### Charlie Witzel- Individual contribution
Suggested the theme of the game (Dark Carnival) and took on the role of artist.

### Angel Morales - Individual Contribution
Recommended defining our core gameplay mechanics before development, including player movement, inventory, object interactions, enemy behavior, and win or lose conditions. I also suggested organizing tasks through GitHub Projects using Todo, In Progress, In Review, and Done so we can track responsibilities and progress.

## Module Three Project Log - Team Development: QA and Testing Plan

**Contributor:** Colin Farrington (cfarr93)
**Project:** Dark Carnival (proposed)

### Communication and Collaboration
Our proposed primary communication method is Discord, with weekly Thursday check-ins to review testing progress, discuss bugs, and coordinate fixes. GitHub Issues will be used to document test failures and assign responsibility for resolving them. Team members should update the shared test plan whenever gameplay requirements change.

### Testing Schedule
| Stage | Testing Activities | Completion Criteria |
| --- | --- | --- |
| Play Test — Preproduction | Test prototype movement, placeholder objects, basic level navigation, and initial interactions. | Core mechanics function and major design problems are documented. |
| Demo — Before Marketing Demonstration | Test the full intended demo path, UI, interactions, visual presentation, and stability. | Demo-critical features pass and no known blocker prevents completion. |
| Code Release — Before Release Submission | Execute the full test plan against the release candidate, verify fixed bugs, and perform regression testing. | All required features pass and no unresolved critical bugs remain. |

Testing will also take place after each significant gameplay change. Specific dates will be aligned with course deadlines and team milestones.

### Pass/Fail Testing Checklist
| Test Item | Expected Result | Status |
| --- | --- | --- |
| Player movement | Character moves according to design specifications. | Not tested |
| Camera controls | Camera responds correctly without unintended behavior. | Not tested |
| Level navigation | Player can navigate required areas without becoming stuck. | Not tested |
| Object collision | Objects block or allow movement as intended. | Not tested |
| Interactive objects | Objects activate when the correct interaction occurs. | Not tested |
| Gameplay objectives | Objectives trigger and complete as designed. | Not tested |
| UI and menus | Buttons and displays function correctly. | Not tested |
| Level progression | Required transitions and completion conditions work. | Not tested |
| Game stability | No crashes or blocking errors occur during the test. | Not tested |

Each test will be marked Pass or Fail after execution. Failed tests will be linked to a bug report. The checklist will be adjusted to match the team's selected scenario and four additional elements.

### Updating the Test Plan
When the game design document or gameplay functionality changes, the team will review affected requirements and update the relevant test cases. New mechanics will receive additional tests, while changed mechanics will have their expected results revised. Changes should be recorded in GitHub commits so the team can identify when and why the test plan was updated.

### Bug Reporting
Bugs will be reported using GitHub Issues with the following information:
- Bug title and description
- Game version or development branch
- Steps to reproduce
- Expected result
- Actual result
- Severity level (Critical, High, Medium, or Low)
- Screenshots or video evidence when available
- Assigned team member and current status

### Bug Tracking and Verification
Each bug will be tracked through the following workflow:

Open → Assigned → In Progress → Ready for Retest → Closed

Developers will reference the relevant GitHub Issue when submitting a fix. The tester will reproduce the original test and perform regression testing to verify that the fix works without breaking other features. If the bug remains, the issue will be reopened.

### Individual Contribution — Colin Farrington
Prepared the proposed QA and testing schedule, pass/fail checklist, test-plan update process, bug-reporting procedure, and bug-tracking workflow for team review.
### Individual Contribution - Ashley Bougher 
Helped establish the specific gameplay elements that would need testing 

### Cashis Reynero - Individual Contribution
Established the repository, as well as created a project board for team members to view their specific job related tasks. 

### Ashley Bougher - Individual Contribution
Helped when it came to role decisions, even though I only helped narrow things down by giving my strengths and weaknesses

### Angel Morales - Individual Contribution
I opened the team project in Unreal Engine 5.8.4 and performed preliminary checks of movement, jumping, and camera controls. For our testing plan, I recommended focusing on gameplay interactions, enemy behavior, and room progression, with failed tests documented and retested after corrections. These initial checks do not replace formal Alpha testing.

### Charlie Witzel- Individual Contribution
Honestly confused about what else I should be doing so I've been focused on the art and figuring out modeling. I've created a tent, crystal ball, table, curtains so far, and tried to figure out materials.
## MODULE FOUR PROJECT LOG- TEAM REFLECTION 
Throughout the development of our Alpha release, I think one of the parts of our testing process that may have gone well was us being able to identify areas of the game that needed improvement as we continued developing it. Having a clear idea that we wanted a dark carnival theme so our environment would have to match; obviously, this helped us recognize when certain features were not working as intended. Testing these different elements of a game, including the environment, menus, and the gameplay mechanics, allowed us to catch any issues before moving forward with our development.
Some errors were identified through testing and observing how different elements of the game behaved during gameplay. When something didn’t work as we expected, we could always go back into Unreal Engine and troubleshoot any of the problems. Some issues required adjusting blueprints, changing our designs, or changing how things interacted with one another. I think identifying these issues early helped us prevent any bigger problems later.
If I could change anything about our QA and Testing process, it would be better communication throughout development. I would also encourage our team to do more frequent testing throughout our development rather than waiting for larger portions to be completed. I also wish we were a lot more organized with bug tracking so our team can document problems, prioritize them, and keep track of which issues have been resolved. This would help improve our communication and make sure everyone understands what still needs attention. 
One of the most important tools for our project was Unreal Engine 5.8. It provided the ability to build the environment within our game, create movable characters, and develop the overall atmosphere of the dark carnival. Our blueprints were also helpful because they allowed us to have functionality without having to rely on programming. These tools gave us flexibility when we developed our alpha release, especially with different features, and they allowed us to bring all of our ideas from the game design document into the result.
One area I found really challenging was when I was trying to get my main menu to fully function; Unreal Engine has many settings and systems and sometimes finding the right buttons to use and it took more time than anticipated. I also think having more consistent documentation and testing would make development easier. While the tools themselves were useful, learning how to use them effectively was sometimes a challenge.  
Our initial analysis of the game design document helped us decide the direction which we wished to take the game and gave the team a better understanding of what we wished to accomplish. By identifying our game's theme, the type of game we wanted, the rooms, the types of puzzles, and some of the mechanics, Unreal Engine was a good choice because it offered the tools we needed to create an immersive environment and interactive gameplay for the players. Overall, having a clear understanding of our video game before we started working on it helped guide any decisions and kept our team focused on creating a game that matches a vision we agree on. 

Ashley Bougher - Individual Contribution: I opened up my Unreal Engine 5.8.4 and designed the Main menu  for our Alpha Phase 

### Angel Morales - Individual Development Contributions and QA Results

**Project:** GAM 305 - Dark Carnival  
**Development Period:** November 22–23, 2026  
**Engine:** Unreal Engine 5.8.4  
**Implementation:** Blueprint Visual Scripting  
**Testing:** Private staging and local team-project integration

#### Development Contributions

I developed, tested, and submitted three gameplay systems for integration into the team project.

**1. Key and Locked Door System**

Implemented a reusable interaction system that supports key pickups, key inventory, locked doors, and unlocking through player interaction.

- Configured Enhanced Input interaction controls.
- Implemented matching-key requirements.
- Integrated interaction functionality with the existing third-person character.
- Created a dedicated integration test level.
- Verified pickup, inventory, and locked-door functionality in PIE.

**Pull Request:** [#14 - Key Lock and Door System Integration](https://github.com/ReyneroC/GAM305/pull/14)

**2. Room Progression System**

Developed a reusable five-room progression system supporting sequential completion, room unlocking, and progression management.

- Implemented room completion tracking.
- Prevented duplicate completion events.
- Prevented progression out of sequence.
- Implemented progression reset functionality.
- Created reusable access-gate functionality for integration.

Private staging tests passed. Physical gate integration and final combined-project testing remain pending.

**Pull Request:** [#15 - Five-Room Progression](https://github.com/ReyneroC/GAM305/pull/15)

**3. Enemy AI, Combat, Health, and Spawning**

Implemented and integrated the following systems:

- Flying enemy detection, pursuit, and projectile attacks.
- Ground enemy patrol, pursuit, and melee attacks.
- Enemy health, damage reception, and destruction.
- Player punch input and damage application.
- Player health and damage reception.
- Player death detection and temporary death screen.
- Randomized enemy spawning with configurable countdown intervals.
- Random selection between flying and ground enemies.
- Reusable enemy spawn locations.

Integrated these systems with the existing third-person character and created a separate Dark Carnival integration test level.

**Pull Request:** [#16 - Enemy AI, Combat, Health, and Randomized Spawning](https://github.com/ReyneroC/GAM305/pull/16)

#### QA and Testing Results

| Test | Expected Result | Result | Test Scope |
|---|---|---|---|
| Player movement | WASD and camera controls function | PASS | Local team integration |
| Player punching | Left mouse button damages enemies | PASS | Local team integration |
| Flying AI | Detects, pursues, and attacks player | PASS | Local team integration |
| Ground AI | Pursues and performs melee attacks | PASS | Local team integration |
| Enemy health | Both enemy types receive damage and die | PASS | Local team integration |
| Player health | Enemy attacks reduce player health | PASS | Local team integration |
| Player death | Death screen appears and gameplay pauses | PASS | Local team integration |
| Spawn timer | Spawning repeats after randomized intervals | PASS | Local team integration |
| Spawn locations | Enemies spawn from selected locations | PASS | Local team integration |
| Enemy selection | Flying and ground enemies spawn randomly | PASS | Local team integration |
| KLD interaction | Keys can be acquired and doors unlocked | PASS | Dedicated KLD integration test |
| Room progression | Sequential completion and reset function | PASS | Private staging |
| Full combined game | All team features function together | PENDING | Final team integration |

Tests marked PASS reflect the specific environments listed above. They do not establish completion of the final combined game.

#### Bugs Identified and Corrected

During development and integration, I identified and corrected several issues:

- Ground AI failed to maintain pursuit while attacking. Corrected the relationship between behavior-tree movement and attack activation.
- Ground AI patrol and attack tasks were not completing as expected. Corrected task execution and behavior-tree sequencing.
- Enemy projectiles could damage unintended actors. Restricted projectile damage to the player character.
- Player punches initially affected only the flying enemy. Updated targeting so both enemy types receive damage.
- Migrated input mapping assets conflicted with the team's existing controls. Consolidated input mappings and preserved the working movement configuration.
- Enemy AI originally referenced the staging player character. Updated relevant Blueprints to recognize the team's existing third-person character.
- Resolved asset cleanup and reference issues during migration.

Corrected gameplay functionality was retested in PIE.

#### Remaining Integration Work

The following items are not yet considered complete:

- Integrating the final main menu with the player death event.
- Verifying the intended player combat animation.
- Connecting room progression to the final physical room layout and gates.
- Completing final testing with all approved team features combined.
- Completing the team's formal QA checklist and final release validation.

#### Development and QA Tools

I used Unreal Engine 5.8.4, Blueprint Visual Scripting, Play In Editor testing, Blueprint debugging, GitHub Desktop, GitHub Issues, feature branches, and pull requests.

Each submitted system is maintained in a separate feature branch to allow review and testing before integration into the team's main branch.

#### Individual Reflection

One of the most effective parts of my testing process was building and verifying systems independently before introducing them into the team project. This helped isolate gameplay problems and made it easier to identify whether failures originated in the AI, player controls, or integration.

The most challenging part was integrating systems that had originally been developed with different player Blueprints and input configurations. Resolving those conflicts reinforced the importance of maintaining consistent asset references and coordinating shared gameplay dependencies.

I also found that testing immediately after individual changes was more effective than waiting until several systems had been modified. Documenting expected behavior, reproducing failures, and retesting corrections helped prevent previously resolved issues from returning.

Going forward, I would improve the process by establishing clearer integration ownership, maintaining a shared testing tracker, and requiring documented regression testing before pull requests are merged.

My primary focus has been delivering functional gameplay systems that can be reviewed, tested, and integrated without replacing existing team contributions.

**Current Status:** Three development pull requests submitted for team review. Final combined-project acceptance remains pending.

---

## Dark Carnival - Beta and Final Release Development Plan

**Planning Date:** November 24, 2026  
**Team:** Blue Team  
**Team Lead:** Cashis Reynero  
**Target Final Submission:** December 13, 2026  
**Engine:** Unreal Engine 5.8.4

### Current Development Status

The project has transitioned from Alpha into Beta development. Pull requests #13, #14, #15 and #16 have been merged into the main branch.

The existing gameplay foundation includes player movement, camera controls, combat, health, enemy AI, randomized enemy spawning, key inventory, locked doors and room progression. Main menu assets have also been integrated.

Core gameplay systems have passed previous local or private staging tests. Regression testing on the combined main branch and final gameplay environment remains necessary.

### Project Management

Development tasks are organized through the [GAM 305 - Dark Carnival Project](https://github.com/users/ReyneroC/projects/4).

The project contains 13 primary development issues and nine supporting sub-issues, organized using the following statuses:

- **Todo:** Work awaiting development.
- **In Progress:** Work actively being developed.
- **Ready for Testing:** Implemented functionality awaiting verification.
- **Done:** Work completed and verified.

Team members should update their assigned issues as work progresses and document any problems affecting their deadlines.

### Team Responsibilities

| Team Member | Responsibilities |
| --- | --- |
| Cashis Reynero | Team leadership, five-room level construction, gameplay actor placement, level configuration and submission coordination. |
| Colin Farrington | Puzzle design, puzzle programming, room completion conditions and basic combat animation. |
| Ashley Bougher and Charlie Witzel | Environment artwork, materials, textures, enemy visual design, puzzle artwork, main menu and gameplay UI. |
| Angel Morales | Victory condition, gameplay system maintenance, technical integration, programming assistance, GitHub organization, QA and final build verification. |

Detailed responsibilities, individual assignments, completion checklists and deadlines are maintained within GitHub Issues and the Project board.

### Development Schedule

| Date | Development Target |
| --- | --- |
| November 27 | Finalize puzzle designs and confirm course requirements. |
| November 29 | Initial integrated gameplay regression and Beta checkpoint. |
| November 30 | Complete reusable room materials and color palette. |
| December 3 | Complete room layout and core gameplay integration tasks. |
| December 4 | Complete enemy visuals, HUD, puzzle artwork and victory functionality. |
| December 5 | Complete room puzzles, environmental artwork and gameplay menus. |
| December 6 | Complete an integrated, playable game and verify rubric requirements. |
| December 7–9 | Integrated testing, bug correction and regression testing. |
| December 10–11 | Final regression and packaged build verification. |
| December 12 | Final documentation and release preparation. |
| December 13 | Target final submission. |

These are internal development targets. Official course submission deadlines take precedence.

### Minimum Release Requirements

- [ ] Functional main menu.
- [ ] Five playable rooms of varying sizes.
- [ ] Functional puzzles and room completion conditions.
- [ ] Sequential room progression.
- [ ] Functional player movement, combat and health.
- [ ] Functional ground and flying enemies.
- [ ] Randomized enemy spawning and countdown.
- [ ] Functional player interaction and locked doors.
- [ ] Completed enemy visual designs.
- [ ] Readable gameplay HUD and controls.
- [ ] Consistent Dark Carnival theme.
- [ ] Fully textured playable environment.
- [ ] Functional death and restart behavior.
- [ ] Clearly identified victory condition.
- [ ] All required scenario elements.
- [ ] At least four approved additional elements.
- [ ] No known game-breaking defects.

Power and Access Control is outside the current development scope. Existing gameplay systems should be reused wherever possible.

### Updated QA and Testing Plan

The Module Three QA and Testing Plan remains the foundation for testing. Previous test results are retained in the Module Four Project Log.

New testing will focus on the integrated main branch and final release candidate.

| Test Area | Expected Result | Current Status |
| --- | --- | --- |
| Player movement and camera | All controls function correctly. | Pending regression |
| Player combat | Attacks damage both enemy types. | Pending regression |
| Player health and death | Damage and death conditions function correctly. | Pending regression |
| Ground and flying AI | Enemies navigate, pursue and attack correctly. | Pending regression |
| Enemy spawning | Enemies spawn at randomized intervals. | Pending regression |
| Countdown display | Countdown updates and resets correctly. | Pending integration testing |
| Key inventory and locked doors | Keys can be acquired and matching doors unlocked. | Pending regression |
| Room progression | Rooms unlock sequentially without unintended bypasses. | Pending integration testing |
| Room puzzles | All five puzzles can be completed. | Pending development and testing |
| Enemy visuals | Both enemies display correctly without affecting functionality. | Pending development and testing |
| Main menu and HUD | Menus, buttons and gameplay displays function correctly. | Pending integration testing |
| Death and restart | Restarting correctly resets gameplay. | Pending integration testing |
| Victory condition | Completing all required rooms triggers victory. | Pending development and testing |
| Environment | All playable rooms are textured and navigable. | Pending development and testing |
| Course requirements | Required scenario and additional elements are present. | Pending requirements verification |
| Full gameplay | The game can be completed without blocking defects. | Pending final testing |
| Packaged build | The packaged game launches and functions correctly. | Pending final testing |

Testing results must identify the tested build, tester, date and actual outcome. Failed tests should be documented through GitHub Issues and retested following corrections.

### Remaining Requirements Confirmation

The team must confirm the exact required scenario elements, four selected additional elements and official course milestone deadlines before final release.

### Angel Morales - Individual Project Organization Contribution

I reviewed the existing repository, development progress and outstanding tasks. I reorganized the GitHub Issues, established development deadlines, created supporting sub-issues and configured the shared Project board to improve task visibility, coordination and accountability.

The updated development plan preserves existing gameplay systems and individual contributions while identifying the remaining work required for Beta and final release.

Generative AI assisted with repository assessment, project organization, task descriptions and administrative documentation. Development contributions and testing results remain the responsibility of the individual team members.

#### Cashis Reynero Individual Contribution 

Throughout the development of our alpha release, my primary responsibility has been repo management, level design, project management and coordinating efforts between team members
I completed the initial block out of four of the five rooms, fifth room pending. 
I established the projects initial level structure using the third person template in UE. 
With the help of the entire team, I coordinated development responsibilities and communication between team members. 
I attempted to facilitate a pipeline to generate 3d assets using an 8-bit style artwork that fits our dark carnival theme, though this process can be conclusively called a failure. 

#### QA and Testing Reflection
One of the the most successful aspects of our testing process was identifying technical issues during development rather than waiting until the final integration of our project. Testing Individual components allowed us to better isolate issues and determine cause. During the development of the level, I encountered issues with floor collision and doorways appearing differently in the editor than they did during gameplay. These issues required troubleshooting within UE and reviewing the affected level geometry and configurations. One area where I believe our team could improve is the frequency of integration testing. Although individual gameplay systems have demonstrated functionality within their respective testing environments, we still need to verify that these systems function properly when fully integrated. Moving forward, I would establish more frequent checkpoints and clearer communication. 
### Ashley Bougher Individual contribution
Individual Contribution- I worked along with the main menu, making sure the design fit well with the theme of the game. I also made sure the color scheme of the buttons flowed well and that the buttons, when you hovered over them or clicked on them, presented a different color. 

#### Development Tools and Techniques
UE, GitHub and Discord have been the most prominent tools used. 

#### Initial Game Design Analysis
Our initial approach to analyzing the game design document focused on combining the creative interests and technical strengths of our team members. By establishing a room based level structure, we were able to divide development responsibilities and provide individual members with a foundation for implementing their assigned gameplay mechanics. 

#### Remaining Development Priorities
Complete the fifth room blockout 
Complete environmental asset development and placement
Integrate individual systems to the final product
Conduct comprehensive testing of the combined project
Document and resolve remaining bugs
Verify final project meets the rubrics guidelines. 

## Module Six Project Log - Team Reflection

**Contributor: Angel Morales**

### What Went Well

The team made progress toward integrating the individual gameplay systems into the overall project. Developing systems independently allowed team members to work on different responsibilities without constantly interfering with each other's work. From an artistic standpoint, this provides a foundation for incorporating environmental assets, interactive objects, and user interface elements into the level while maintaining the intended carnival theme.

### What Went Wrong

One of the challenges was the separation between individual system development and level integration. Although individual systems were developed and tested, their functionality within the completed environment required additional verification. This also affected the artistic process because asset placement, collision, lighting, and visual indicators depend on how the gameplay systems function within each room. Earlier integration would have provided more time to identify and correct these issues before the final release.

### Integration of Previous Evaluations

The Module Three QA and Testing Plan established a foundation for testing individual objects, gameplay systems, and the overall level. The Alpha and Beta stages demonstrated the importance of testing individual features before evaluating them collectively. During the final release stage, this approach should extend beyond technical functionality to include environmental consistency, textures, lighting, interface readability, and visual feedback. Previous evaluations also highlighted the need for regression testing after integrating new assets and gameplay systems.

### What I Would Do Differently

I would establish earlier integration deadlines and schedule regular reviews between the programming and art teams. I would also introduce a dedicated artistic QA checklist covering asset placement, missing textures, lighting, collision, visual consistency, and the visibility of interactive objects. Establishing a shared visual reference and asset standards earlier in development would help maintain consistency and reduce unnecessary revisions.

### Tools and Techniques That Were Not Helpful

GitHub, Discord, and Unreal Engine were useful throughout development. However, relying too heavily on independent feature branches without frequent integration was less effective. While this approach supported parallel development, it limited opportunities to evaluate how individual systems and artistic assets worked together. I would continue using feature branches but establish more frequent integration checkpoints and require testing within the shared environment before considering a feature complete.

Overall, I believe closer collaboration between programming, level design, and art development would improve both the functionality and visual quality of future projects.

**AI Usage Acknowledgment:** ChatGPT was used to assist with organizing and refining this reflection.

###Cashis Reynero Module 5 Individual Contribution
###What Went Well

Despite internal disagreements regarding creative differences and the overall direction of the project, the team has continued to make progress toward the final release. Angel has taken on a tremendous workload throughout development, and his contributions have been instrumental in moving the project forward. From a level design standpoint, all five rooms have been established, and locked doors and corresponding keys have been implemented to control player progression. Although the team has encountered challenges, we have continued working toward completing the project.

###What Went Wrong

As the team leader, I believe I failed to adequately prepare the team for production. I did not elaborate on the creative direction of the project well enough, nor did I ensure that everyone had a mutual understanding of the project's overall scope and expectations. This contributed to confusion, creative disagreements, and inconsistencies throughout development. I take responsibility for not establishing a clearer foundation before production began.

###Integration of Previous Evaluations

Previous evaluations helped identify the importance of testing individual mechanics before integrating them into the complete level. This approach was applied when testing the ring toss physics, environmental collision, and key and door interactions. These evaluations also reinforced the importance of maintaining a functional shared repository and verifying functionality after merging contributions.

###What I Would Do Differently

I would establish better lines of communication among all team members and ensure that production did not begin until the full scope, creative direction, and expectations of the project were understood and mutually agreed upon. I would also establish clearer individual responsibilities and conduct more frequent team evaluations throughout development. I believe this approach would eliminate unnecessary confusion, mitigate internal disagreements, and create a more cohesive and efficient development process.

###Tools and Techniques That Were Not Helpful

Although Unreal Engine, GitHub, and Discord were beneficial, the extensive time spent experimenting with AI-generated assets and voxel-remeshing techniques was not particularly productive. Additionally, developing mechanics independently for extended periods made it more difficult to identify compatibility issues. Earlier integration and simpler asset development techniques would have improved development efficiency.

###Beta Completion and Final Release Schedule


## Module 6 Individual Contribution: Helped make the HUD font stand out to match my design of the main menu 

The project has progressed into the Beta stage, with the five-room environment established and player progression through locked doors and keys implemented. The remaining development period should focus on completing gameplay integration, resolving outstanding bugs, refining environmental presentation, and conducting comprehensive playtesting. The priority moving forward is ensuring that all gameplay mechanics function cohesively and that the project meets the final release requirements.

### Module Six Project Log – Team Reflection

Cashis Reynero

###What Went Well

This stage of development allowed the project to transition from a predominantly functional prototype into an environment with a more recognizable identity. My contributions included implementing atmospheric lighting, environmental fog, custom keys and doors, and improving the overall presentation of the individual rooms. These additions helped establish a darker and more immersive carnival experience.

###What Went Wrong

Balancing artistic quality with the remaining development time proved challenging. Creating original assets required considerably more time than initially anticipated, limiting the amount of environmental detail I could incorporate. Additionally, introducing artistic elements into an environment with established gameplay systems required careful consideration to avoid interfering with the work of other team members.

###Integration of Previous Evaluations

Drawing from previous evaluations, I prioritized completing essential features before pursuing additional visual enhancements. Rather than attempting to perfect every individual asset, I concentrated on improvements that would have the greatest impact on the player's experience while preserving existing gameplay functionality.

###What I Would Do Differently

In future projects, I would establish an organized asset library, standardized artistic requirements, and individual production deadlines. I would also incorporate regular artistic reviews throughout development to identify visual inconsistencies earlier and reduce unnecessary revisions.

###Tools and Techniques

Some of the modeling and material application techniques I experimented with were inefficient and required extensive troubleshooting. The time spent resolving issues with mesh geometry, materials, and lighting could have been better allocated toward environmental development. In future projects, I would establish a more consistent asset development workflow and verify compatibility with the game engine before incorporating assets into the level.

###LATE SUBMISSION Module Five Project Log – Team Reflection

Cashis Reynero

###What Went Well

Our team made considerable progress integrating independently developed gameplay systems into a shared environment. Angel took the initiative to reorganize our GitHub project board, establish clearer responsibilities, and assist with programming and integration. I completed the design of all five rooms and established functional locked doors and corresponding keys. Our team also demonstrated a willingness to assist one another when technical difficulties arose or personal obligations affected individual availability.

###What Went Wrong

We experienced difficulties merging branches, maintaining current versions of the project, and resolving Blueprint errors. Certain gameplay mechanics were developed independently, which created additional challenges when integrating them into the main level. During testing, I encountered difficulties interacting with keys, rings, and matching cards. Uneven workload distribution also placed additional pressure on individual team members as the deadline approached.

###Integration of Previous Evaluations

Following our previous evaluations, we implemented a more structured approach to project management through GitHub. Tasks, priorities, responsibilities, and deadlines became better organized. We also increased communication regarding gameplay requirements and technical integration. These changes helped us identify outstanding development tasks and determine where additional assistance was necessary.

###What I Would Do Differently

I would establish a consistent integration and testing schedule rather than allowing independently developed systems to accumulate before merging them. I would also require each gameplay mechanic to be tested within the primary level at regular intervals. This would allow the team to identify compatibility issues earlier and reduce the amount of troubleshooting required near submission deadlines.

###Tools and Techniques

Developing gameplay mechanics within separate testing environments was useful for isolated testing but created complications when transferring those mechanics into the primary level. Additionally, repeatedly downloading repository files to obtain current versions of the project was inefficient. Establishing standardized GitHub procedures and maintaining a consistent shared testing environment would improve development efficiency.

###Beta Development and Final Release Schedule

The project has progressed through the primary level design, core gameplay development, and substantial systems integration. All five rooms have been constructed, with carnival-inspired challenges involving a maze, target shooting, card matching, ring tossing, and a bed-of-nails obstacle course. The remaining development priorities are completing puzzle integration, verifying enemy behavior, establishing the final victory condition, and conducting comprehensive gameplay testing before the final release.

---
layout: project
title: "Who Gets the Final Say? An Ethical Analysis of the Boeing 737 MAX"
description: MAE 4300 Engineers and Society Portfolio Project
technologies: [Luegenbiehl ten-step case analysis, ASME Code of Ethics, Stakeholder analysis, Accident and regulatory reports]
image: /assets/images/mae4300-737max.png
---
*MAE 4300: Engineers and Society, Cornell University, Fall 2026. Portfolio project.*

The Boeing 737 MAX crashes were not caused by one bad sensor or one bad line of code. They were caused by a chain of decisions in which the people who understood the risks did not have the power to stop them, the people who carried the risk were never told about it, and an early warning was treated as something to manage rather than something to act on. This essay uses the ten-step case-study framework from Luegenbiehl and Clancy's *Global Engineering Ethics* to work through that chain and to answer three "should" questions about what engineers, Boeing and the FAA ought to have done.

## Background

In December 2010 Airbus launched the A320neo, a re-engined version of its best-selling narrowbody that promised large fuel savings. Boeing answered in August 2011 with the 737 MAX rather than a clean-sheet design. The MAX's main selling point was continuity: airlines could add it to their fleets and move pilots over from the 737NG with minimal additional training, and no simulator time.

The new CFM LEAP-1B engines were larger than the ones they replaced, so they were mounted farther forward and higher on the wing. At high angles of attack this geometry tends to pitch the nose up. To make the MAX handle like the 737NG, Boeing added the Maneuvering Characteristics Augmentation System (MCAS). This software commands the horizontal stabilizer nose-down when it senses a high angle of attack. MCAS read from a single angle-of-attack (AOA) sensor, could activate repeatedly, and was not described to pilots in their flight crew operations manual.

On October 29, 2018, Lion Air Flight 610 crashed into the Java Sea 13 minutes after takeoff, killing all 189 people on board. A faulty AOA sensor had fed MCAS bad data, and the system pushed the nose down repeatedly while the crew fought it. On March 10, 2019, Ethiopian Airlines Flight 302 crashed six minutes after takeoff under very similar circumstances, killing all 157 people on board. In total, 346 people died. The FAA grounded the MAX on March 13, 2019, after most other regulators had already done so, and the aircraft did not return to service in the U.S. until November 2020.

The easiest way to describe the 737 MAX crisis is as a "software failure." Over the semester that framing turned out to be too narrow. In the terms we used in Week 1, MCAS by itself was a *hard* problem: bounded, technical and solvable. The 737 MAX crisis was a *wicked* problem, where that hard problem collided with *soft* problems (organizational incentives, regulatory delegation) and *messy* ones (competing values about safety, cost and who gets to decide). This essay tries to treat it that way.

I should also name my own positionality, a Week 2 concept. I am a mechanical engineering student whose research is in biomechanics, and I lead a subteam designing a prosthetic socket. Most of my work involves building models of how a human body will respond to a device. That made one part of this case stand out to me more than any other: Boeing's entire safety argument rested on a model of how fast a human pilot would react, and nobody tested whether that model held up under realistic conditions.

## Ethical issues and scope (Steps 1 and 2)

In Week 7 I started with ten ethical questions. Some were about the 737 MAX directly, and some were about engineering problems with the same structure elsewhere:

1. Should engineers cut short safety-validation redundancy to meet project timelines?
2. Should the public be kept uninformed when engineers need to redesign public systems, to prevent panic?
3. Should a company staff a program with fewer engineers than it needs in order to save money?
4. Who gets a voice when a city decides to build a waste incinerator?
5. If a safety engineer and management disagree about a launch, whose judgment should prevail?
6. What assumption is built into crash-test dummies modeled on male bodies?
7. Is driver-assist automation safe if it assumes drivers stay fully attentive?
8. Is a part that fails 2 times in 1,000 tests "safe enough"?
9. Should an engineer report early signs of a hazard before the data are conclusive?
10. Who bears the cost when a water utility skips corrosion control to save money?

Completeness is better than superficiality, so I narrowed these to three. Each one maps onto a different stage of the MAX's life: design, certification, and the months between the two crashes.

**Issue A: Power and judgment (from Question 5).** Boeing was racing to match the A320neo. Decisions about MCAS, pilot training and what to disclose followed schedule and cost priorities. Employee concerns did not change that direction, while pilots and passengers had no say at all. I chose this issue because power decided whose judgment counted, which means it shaped every other issue downstream of it.

**Issue B: The untested human-performance assumption (from Question 7).** The MAX's safety case assumed that pilots would recognize an MCAS malfunction and respond within seconds, even though they had never been told MCAS existed. Training, manuals and certification all relied on that one assumption. When it failed, nothing else held. This is the same structure as Question 7 about driver-assist automation, which is why I see it as the most transferable lesson in the case.

**Issue C: Acting on uncertain evidence (from Question 9).** Boeing knew in 2017 that the AOA DISAGREE alert did not work on most MAX aircraft and did not disclose it. After the Lion Air crash, the plane kept flying until Ethiopian 302. This was the last point where acting on early, uncertain evidence could have prevented the second crash.

I set aside the other seven questions not because they are unimportant but because they are either outside the case (Questions 4, 6 and 10) or are specific instances of the three above. Cutting validation redundancy (Question 1) is part of Issue B, and the "safe enough" threshold (Question 8) is part of Issue C.

## Evidence: facts and reasonable assumptions (Steps 3 and 4)

Week 3 taught us to separate description from interpretation, and Week 6 warned against assuming motives or causal links without evidence. So I sort the evidence into documented facts, grouped by Luegenbiehl's three categories, and then reasonable assumptions, labeled as such.

### Material facts

- **Single-sensor dependency.** MCAS took input from one AOA sensor. On Lion Air 610 the flight data recorder showed a large disagreement between the left and right AOA sensors for the entire flight, and MCAS acted on the faulty one (NTSB, *Safety Recommendation Report ASR-19-01*, 2019).
- **Repeated activation.** On Lion Air 610, automatic nose-down stabilizer trim inputs occurred more than 20 times. The crew countered each one with electric trim until the last few, which were not fully countered (NTSB, 2019).
- **Expanded authority.** During flight testing in 2016, MCAS was extended to operate at low speeds, and its authority per activation was increased substantially. The FAA's certification engineers were not fully informed of the change (U.S. DOT Office of Inspector General, *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*, 2021).
- **Broken alert.** In August 2017 Boeing discovered that the AOA DISAGREE alert worked only on aircraft that had bought an optional AOA indicator. Most crews therefore had no warning that their sensors disagreed (DOT OIG, 2021, p. 24).
- **Multiple simultaneous alerts.** An erroneous AOA reading also triggers stick shaker, airspeed and altitude disagreement alerts at the same moment. Boeing's safety assessment did not account for how this flood of alerts would affect pilot response (NTSB, 2019).

### Facts regarding individuals

- **The four-second assumption.** Boeing's hazard assessment assumed pilots would recognize and respond to uncommanded stabilizer movement within about four seconds (NTSB, 2019).
- **The ten-second test.** In a 2012 simulator session, a Boeing test pilot took more than 10 seconds to diagnose and respond to an uncommanded MCAS activation and found the condition "catastrophic." Boeing employees acting as FAA authorized representatives knew about this result (U.S. House Committee on Transportation and Infrastructure, *Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*, 2020).
- **"No real requirement violation."** In 2016 Boeing engineers discussed whether repeated MCAS activation could leave pilots fighting the system and accumulating a large mistrim, yet treated the concern as not a requirement violation (House Committee, 2020, pp. 109–111).
- **The chief technical pilot.** In 2016 messages, Boeing's chief technical pilot Mark Forkner described MCAS behaving aggressively in the simulator and wrote that he had "basically lied to the regulators (unknowingly)" (House Committee, 2020).
- **Boeing's own Lion Air response.** After Lion Air 610, Boeing issued an operations bulletin and the FAA issued an emergency airworthiness directive on November 7, 2018, pointing pilots to the existing runaway-stabilizer procedure (House Committee, 2020).

### Organizational facts

- **Derivative certification.** The FAA certified the MAX as an amended version of the 737-800 type certificate, focusing review on the areas that had changed. That framework favored reviewing individual changes over aircraft-level interactions (DOT OIG, 2021, pp. 5–7, 10–14).
- **Delegation.** Through the Organization Designation Authorization (ODA), Boeing employees performed certification work on the FAA's behalf, including on systems like MCAS (DOT OIG, 2021).
- **The training incentive.** Under a 2011 contract, Boeing would have owed Southwest Airlines $1 million per aircraft if MAX pilots needed simulator training (House Committee, 2020).
- **The TARAM analysis.** On December 3, 2018, the FAA's own risk analysis projected that without a fix, MCAS could cause about 15 fatal crashes over the life of the fleet. The FAA let the MAX keep flying while Boeing developed a software update (House Committee hearing, December 11, 2019).
- **The alerting regulation.** 14 CFR §25.1322 requires flight-crew alerts to give crews the information needed to identify non-normal conditions and determine the right action. The alerts must be readily detectable and intelligible under all foreseeable operating conditions, including when multiple alerts are provided.

### Missing facts and reasonable assumptions

Facts will always be missing. The ones that matter most here, and what I think can reasonably be assumed about them, are:

- **Missing fact:** exactly what Boeing engineers told their managers about MCAS risks, and what was said in the meetings where pilot disclosure was decided. **Assumption:** engineers were less likely to escalate issues when cost and schedule were the top priority. Their concerns were either not carried up the chain or were overruled. The 2016 "no real requirement violation" discussion and the Forkner messages support this pattern.
- **Missing fact:** whether line pilots had reported unusual trim behavior on other MAX flights before Lion Air 610. **Assumption:** some anomalies were reported and treated as isolated events. Lion Air's own previous flight on the same aircraft experienced a similar problem, which supports this.
- **Missing fact:** the documented reasons for leaving MCAS out of pilot materials. **Assumption:** pilots were left uninformed at least in part because disclosure risked triggering simulator training requirements. The Southwest contract shows what that would have cost.
- **Missing fact:** what pilots were told about earlier system issues on the same aircraft model. **Assumption:** information was not shared across airlines quickly enough to change crew behavior before Ethiopian 302.

## Clarifying value-laden terms (Step 5)

Before judging what happened, I need to say what I mean by the words I am judging it with. Everyone involved would agree that the MAX should be "safe" and that Boeing should act "justly." They disagreed about what those words required. In Week 2 we saw that Boeing's "technological truths" (14–20% fuel savings, lower maintenance costs) were negotiated outcomes that different stakeholders read differently. The same is true of ethical vocabulary.

| Term | How Boeing might define it | How crash victims' families and pilots might define it | How the FAA might define it |
| --- | --- | --- | --- |
| **Good** | Advancing aviation: a more efficient aircraft, delivered on time, that keeps the company competitive | Preserving the quality and safety of human life | An aircraft that meets every applicable standard and can be certified |
| **Benefit** | Advancement gained relative to resources spent (fuel savings, avoided training costs) | Quality of life protected relative to the risks people are asked to take | Public safety gains relative to the regulatory burden imposed |
| **Safe** | Compliant with certification requirements, with residual risks classified as acceptable | Pilots can recognize and survive any foreseeable failure, including ones they were never told about | Meeting the probability thresholds in the regulations for each hazard classification |
| **Just** | Resources spent match the benefit achieved; risk falls where the rules allow it to fall | Those who carry the risk get a say in it and are protected from it; failures are penalized | Safety regulations are enforced consistently, and violations are penalized |
| **Transparency** | Supplying technically accurate information to regulators, as legally required | Proactively sharing every safety-critical detail, in plain terms, with everyone who could be affected | Promptly receiving all technical data needed for effective oversight, especially about changes |

The definitions change the verdict. If "safe" means "compliant," then the 2016 engineers who called repeated MCAS activation "no real requirement violation" were technically right, and the MAX was safe until it crashed. If "transparency" means meeting legal obligations, then leaving MCAS out of the pilot manual was a documentation choice. But if "safe" means that the people operating the system can survive its foreseeable failures, and transparency means sharing safety-critical information with the people who need it, then the same facts describe a serious ethical failure.

For the rest of this essay I use the second set of definitions. Week 5's lesson about compliance versus performance is the reason: the Grenfell Tower fire showed that a system built from individually compliant components can still fail catastrophically when the components interact. Compliance is the legal floor. It is not the definition of safety.

## Ethical analysis and resolution (Steps 6–8)

For each issue I refine the question so it names who had decision-making authority and what they knew at the time. Then I identify the stakeholders, the relevant ASME canons, where those canons conflict, and which should take precedence. The canons I rely on most are:

- **Canon 1:** hold paramount the safety, health and welfare of the public.
- **Canon 2:** perform services only in areas of competence.
- **Canon 4:** act for each employer as a faithful agent or trustee, and avoid conflicts of interest.
- **Canon 7:** issue public statements only in an objective and truthful manner.
- **Fundamental Principle II:** be honest and impartial, and serve with fidelity both employers and the public.

### Issue A: Whose judgment governs safety?

**Refined question:** When Boeing's schedule and cost commitments (matching the A320neo, avoiding simulator training) conflicted with engineers' and test pilots' concerns about MCAS, should those engineers' safety judgments have governed the design and disclosure decisions, and should Boeing have had a mechanism that guaranteed they could?

**Stakeholders.** The primary stakeholders are passengers and flight crews worldwide, who carried the risk with no voice. Secondary stakeholders are airlines, Boeing shareholders, the FAA and the families of crash victims. The decision-makers were Boeing program management and the engineers and authorized representatives working on MCAS.

**Canons and conflict.** Canon 1 conflicts directly with Canon 4. Being a faithful agent to Boeing meant meeting the schedule, protecting the Southwest contract and keeping the MAX a "no-sim" airplane. Holding public safety paramount meant escalating a concern that, if taken seriously, would have threatened all three. Fundamental Principle II asks engineers to serve both the employer and the public with fidelity, which is impossible when the two directly conflict.

**Hierarchy.** Canon 1 takes precedence over Canon 4. This ordering is universal, not specific to this case. ASME's own interpretation says engineers should not approve designs that are not safe for the public, and an engineer's loyalty to an employer cannot extend to imposing hidden life-safety risks on people who never agreed to them.

**Resolution.** Yes. When qualified engineers and test pilots raised concerns about repeated activation and pilot reaction time, those concerns should have governed, and Boeing should have had an escalation path that did not run through the same managers who owned the schedule. This was not mainly a failure of individual courage. Week 2 described engineers as "small cogs in big machines," and that applies here. The ethical failure was structural: Boeing's organization made the ethically correct action into an act of individual defiance.

### Issue B: The untested human-performance assumption

**Refined question:** Before design approval, should the engineers responsible for the MCAS safety assessment have required simulator testing to confirm that pilots who had not been told MCAS existed could recognize and counter repeated nose-down trim within seconds?

**Stakeholders.** The primary stakeholders are pilots and passengers worldwide. Secondary stakeholders are airlines, especially those with less experienced crews, and the FAA. The decision-makers were Boeing's safety-assessment engineers and the ODA engineers who approved the assessment.

**Canons and conflict.** Canons 1, 2, 4 and 7 apply. Canon 1 conflicts with Canon 4. Testing the reaction-time assumption risked triggering a simulator-training requirement, which would have cost Boeing its central selling point and, under one contract alone, $1 million per aircraft. Canon 2 is also at stake. A safety assessment that depends on a human-performance claim is only competent if that claim has been validated, and Boeing's own 2012 simulator result contradicted it.

**Hierarchy.** Canon 1, then Canon 2, then Canon 4. Canon 1 comes first universally. Placing Canon 2 above Canon 4 is specific to this issue: the entire safety case rested on one untested human-performance assumption. Under those conditions, the duty to validate one's work before signing it is part of what it means to protect the public, and it outranks the employer's commercial interest.

**Resolution.** Yes. The engineers should have required the test, and should not have approved the assessment without it. Week 5 is relevant here too: standardized tests are built for routine problems, and a novel interaction between automation and a human who doesn't know it exists is not routine. Week 10 makes the same point about AI and automation. MCAS was an automated system that overrode human decisions without the human knowing why. That is exactly the transparency and autonomy problem the AI-ethics literature warns about. As a biomechanics student, I find this the hardest part of the case to accept. A four-second human reaction time under a flood of simultaneous alarms is a testable claim about the human body and mind, and it went untested.

### Issue C: Acting before the evidence was conclusive

**Refined question:** After Lion Air 610, should Boeing engineers and FAA officials have disclosed the inoperative AOA DISAGREE alert and recommended grounding the MAX before the data conclusively showed that MCAS caused the crash?

**Stakeholders.** The primary stakeholders are passengers and crews who flew the MAX between the two crashes, including those on Ethiopian 302. Secondary stakeholders are airlines, foreign regulators, Boeing and the families of crash victims. The decision-makers were Boeing engineering leadership and FAA officials.

**Canons and conflict.** Canons 1, 7 and 4, and Fundamental Principle II, apply. Canon 1 conflicts with Canon 7's emphasis on objectivity, which warns against claims the evidence does not yet support. Canon 4 also pulls the other way, since grounding would carry large financial and reputational costs for Boeing.

**Hierarchy.** Canon 1, then Canon 7, then Canon 4. Unlike the ordering in Issue A, this one is specific to the issue. Acting on uncertain evidence takes precedence here because the possible harm was catastrophic and irreversible, and the FAA's own TARAM analysis had already put a number on it: about 15 more fatal crashes if nothing changed. For low-stakes hazards, waiting for conclusive data can be justified. When the consequence is hundreds of deaths and your own analysis says the risk is real, Canon 7's objectivity is satisfied by stating the uncertainty honestly, not by staying silent until it is resolved.

**Resolution.** Yes. Boeing should have disclosed the inoperative alert to the FAA and every operator as soon as it learned of it in 2017, and certainly immediately after Lion Air. The FAA should have grounded the aircraft, or at minimum required a fix and specific crew training on an urgent timeline, once its own analysis projected more fatal crashes. The emergency directive pointing pilots back to an existing procedure was not enough, because the procedure assumed exactly the fast recognition that Issue B shows was never validated.

### Reviewing the process (Step 7)

Going back over the first steps, the three issues turn out to be one failure seen from three angles. Issue A explains why Issue B's test was never run: the people who could have demanded it lacked authority, and the incentive (no simulator training) pointed the other way. Issue B explains why Issue C mattered so much: once the human-performance assumption failed, the only remaining safeguard was information reaching pilots, and that information was withheld. This is the incentive → decision → impact chain from Week 6. In the carbon-emissions game, rules made individually rational choices produce bad outcomes for the system. Here, each decision was defensible inside its own box and catastrophic in combination.

## Practical constraints (Step 9)

The resolutions above describe the ideal. Real engineers work under constraints that limit what any individual can do, and some of those constraints partly excuse them. Being honest about the constraints keeps the analysis from turning into hindsight blame, and it also shows where prevention has to happen.

**Organizational pressure and job security.** The MAX program put schedule and cost ahead of almost everything else. For an individual engineer, refusing to sign off on MCAS, or insisting on a test that could trigger simulator training, could have been a career-ending decision. This constraint most directly excuses individuals in Issue A, though it does not excuse the managers who created the pressure.

**Information silos.** Week 2's black-boxing lesson applies here. Engineers working on subsystems often lacked visibility into how MCAS's changes affected the rest of the aircraft. The 2016 expansion of MCAS's authority is a clear example: the people who approved the original safety assessment were not necessarily the people who knew the system had changed. An engineer cannot escalate a risk they cannot see.

**Regulatory ambiguity and assumed oversight.** Under ODA delegation, responsibilities were blurred between Boeing and the FAA. Engineers could reasonably assume that meeting the regulatory minimum was enough, or that the FAA would catch anything serious. FAA staff, in turn, relied on Boeing's representatives. Each side assumed the other was the safeguard, which is the "problem of many hands" from Week 10.

**Hierarchical culture.** Boeing's culture discouraged engineers from challenging management decisions and established practice. The 2016 conclusion that repeated activation was "no real requirement violation" shows how a culture of compliance can turn a real concern into a non-issue on paper.

**Uncertainty after Lion Air.** In the weeks after the first crash, investigators did not yet have the full picture, and groundings are costly and disruptive. This is the strongest excusing condition for Issue C. It weakens considerably, though, once the FAA's own December 2018 analysis put the risk at around 15 future fatal crashes.

These constraints explain the failures, but they excuse less than they seem to. Most of them were not facts of nature. They were created by Boeing's management and by the structure of FAA delegation. That is why the most important prevention measures are organizational and systemic, not individual.

## Preventing the problem (Step 10)

Each prevention measure below is matched to the constraint it removes. A measure that does not remove a constraint is just a slogan.

### Individual level

- **Ethics training aimed at the real conflict.** Engineers need training that focuses specifically on conflicts between employer loyalty and public safety, including how to escalate, document and, if necessary, refuse. This addresses job-security pressure by making the correct action a practiced procedure rather than an improvised act of courage.
- **Validating human-performance assumptions.** Any engineer whose safety case depends on how a person will react should treat that reaction as a hypothesis to test, not a constant to plug in. This would have directly prevented Issue B.
- **Documentation and professional networks.** A written record of concerns, plus connections to professional societies outside the company, gives engineers support when internal channels fail. This addresses professional isolation and the hierarchical culture.

### Organizational level

- **Independent safety authority.** Boeing needed a safety review board that did not report through program management and had the authority to stop certification. This removes the power imbalance at the center of Issue A.
- **System-level information flow.** Any change to a safety-critical function, such as the 2016 MCAS expansion, should automatically trigger re-review of every assessment that depends on it. This breaks the information silos.
- **Whistleblower protection that works.** Protections must be strong enough that raising a safety concern is not a career risk. This addresses job security directly.
- **Disclosure by default.** Safety-critical information, such as an inoperative alert, should go to regulators and operators on a fixed, short timeline. Commercial considerations should not have the power to delay it. This would have prevented the 2017 non-disclosure in Issue C.

### Systemic level

- **Reformed delegation.** Delegation itself is not the problem, because the FAA cannot certify everything alone. The problem is a delegated representative who answers to the manufacturer's management. Congress moved in this direction with the Aircraft Certification, Safety, and Accountability Act in December 2020, which strengthened FAA oversight of ODA personnel. This addresses regulatory ambiguity.
- **Whole-aircraft certification for derivatives.** Week 5's "regulation fit for complexity" argued that regulators must move from controlling components to understanding system interactions. A derivative that adds automation affecting flight control should be assessed as a whole aircraft, not as a set of isolated changes.
- **International coordination.** Other regulators grounded the MAX before the FAA did. Stronger mechanisms for regulators to challenge a single country's certification would keep one agency's blind spot from becoming everyone's.
- **Industry agreements that remove the incentive.** As long as "no simulator training" is a competitive advantage, every manufacturer has a reason to avoid it. Industry-wide standards for when new automation requires training would stop safety from becoming a bargaining chip.

## Conclusion

The answer to all three of my "should" questions is yes. Engineers' safety judgments should have governed, the human-performance assumption should have been tested, and the early warnings should have been disclosed and acted on. But the more useful conclusion is about why none of that happened. The MAX did not fail because engineers didn't know the ethical answer. It failed because the organization and the regulatory system were built so that knowing the answer was not enough.

Week 14's reading on the engineering method helped me see this clearly. Hammack describes engineering as solving problems with incomplete information through rules of thumb, and he warns that those rules depend on context. "Pilots will respond within four seconds" was a rule of thumb. It may have been reasonable for a well-understood failure on an aircraft whose pilots knew every system. It stopped being reasonable the moment MCAS was hidden from those pilots and given more authority. The rule stayed the same while its context changed underneath it, and no one in the organization was positioned to notice.

The case also shows that safety and public trust are linked. Week 12 showed that public opposition to engineering projects usually comes from a lack of trust and misaligned values, not ignorance, and that more facts alone do not fix it. When the MAX returned to service in late 2020, it had a redesigned MCAS that compares both AOA sensors, activates only once per event and has limited authority, and pilots now receive simulator training. The technical fix was a hard problem and took about 20 months. Rebuilding the trust of passengers, pilots and foreign regulators is a messy problem with no equivalent deadline, and the 2024 Alaska Airlines door-plug blowout showed how fragile it remains.

In May 2027 I plan to take the Obligation of the Engineer, a ceremony that traces back to the Quebec Bridge collapses of 1907 and 1916. The ring is worn on the working hand as a reminder that engineering decisions carry lives. What this case taught me is that the obligation has two parts. The first is personal: to test my own assumptions, especially about how people will respond to what I design, and to speak up when something is wrong. The second is collective: to help build organizations where speaking up is the expected path rather than the brave one. The 346 people who died on Lion Air 610 and Ethiopian 302 were failed on both counts.

## References

- ASME. *Code of Ethics of Engineers*: Fundamental Principles and Fundamental Canons.
- Code of Federal Regulations, Title 14, §25.1322: Flightcrew alerting.
- Ewen, S. (2023). *Before Grenfell: Fire, Safety and Deregulation in Twentieth-Century Britain.*
- FlightGlobal (2019). [FAA 2018 analysis warned of 15 fatal MAX crashes months before second accident](https://www.flightglobal.com/news/faa-2018-analysis-warned-of-15-fatal-max-crashes-months-before-second-accident/135747.article).
- Hammack, B. (2023). *The Things We Make: The Unknown History of Invention from Cathedrals to Soda Cans.*
- Huang, C., et al. (2022). An overview of artificial intelligence ethics. *IEEE Transactions on Artificial Intelligence.*
- Luegenbiehl, H., and Clancy, R. (2017). *Global Engineering Ethics.* Butterworth-Heinemann.
- Madhavan, G. (2024). *Wicked Problems: How to Engineer a Better World.* W. W. Norton & Company.
- National Transportation Safety Board (September 19, 2019). *Safety Recommendation Report ASR-19-01: Assumptions Used in the Safety Assessment Process and the Effects of Multiple Alerts and Indications on Pilot Performance.*
- Rand, J., et al. (2025). More power to them. *Frontiers in Sustainable Energy Policy.*
- U.S. Department of Transportation, Office of Inspector General (February 23, 2021). *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8.*
- U.S. House Committee on Transportation and Infrastructure (September 2020). [*Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*](https://democrats-transportation.house.gov/imo/media/doc/final_boeing_737_max_report.pdf).
- Yates, J., and Murphy, C. N. (2019). *Engineering Rules: Global Standard Setting since 1880.*
- MAE 4300 lecture materials, Weeks 1–14, Fall 2026, and my Week 7–9 activity worksheets.

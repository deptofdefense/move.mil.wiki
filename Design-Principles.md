## Introduction

[Move.mil](https://www.move.mil) is the official Department of Defense (DoD) moving portal. The website provides service members, DoD civilian employees, and their families with accurate, timely, and relevant information related to their Permanent Change of Station (PCS) move. Move.mil serves as the digital gateway to the Defense Personal Property System (DPS) and is operated by [United States Transportation Command](https://www.ustranscom.mil) (USTRANSCOM).

This document describes the set of principles used by the [Defense Digital Service](https://dds.mil) (DDS) and USTRANSCOM for the design, development, and maintenance of Move.mil. These principles capture a consensus approach based on existing values and principles held by USTRANSCOM, DDS, the [U.S. Digital Service](https://usds.gov) (USDS), and other user-centered design organizations. They represent a pragmatic approach and must be considered holistically and weighed against one another.

## Design Principles

### Find the Truth. Tell the Truth.

> "We expect our people to be humble, not quiet, and challenge the status quo wherever data supports it. As has been said before, everyone is entitled to their own opinion, but not their own facts." – [U.S. Digital Service Values](https://www.usds.gov/values)

Every service family is instructed to use Move.mil as the one-stop resource for information related to their move. As stewards of the content on Move.mil, it is incumbent upon us to guarantee its accuracy and honesty using modern design best practices and plain language.

We should strive to accurately and honestly inform service families of the ups and downs of the moving process. Acknowledge the stress that the moving process places on families and present information in a way that drives users toward success. Admit openly that problems exist and offer users clear paths to avoiding or overcoming those problems.

### Optimize for Results, Not Optics.

> "We work for the people — not credit, prestige, or headlines. This means tackling the hard stuff, even when success isn't guaranteed." – [U.S. Digital Service Values](https://www.usds.gov/values)

Move.mil serves as the digital gateway to the DoD moving process. By providing accurate, timely, and relevant information to users, we help alleviate the stress of relocating, support USTRANSCOM's mission, and contribute to overall military readiness. Users of the website must immediately recognize its trustworthiness, authority, and accuracy. Content should be friendly, conversational, and written in plain language. Avoid confusing legalese and promote direct, actionable content.

We recommend using the resources at [plainlanguage.gov](https://plainlanguage.gov/) for help writing website content.

### Design with Users, Not for Them.

> "To deliver products and services that provide value to users, it's essential that we experience their experiences. The best products and services aren't created behind closed doors." – [U.S. Digital Service Values](https://www.usds.gov/values)

Move.mil primarily serves the needs of service members, civilian DoD employees, and their families. It's critical that we work alongside these user communities, understand their needs and challenges, and design solutions that address these needs and challenges.

We place a higher value on quickly identifying possible solutions and validating assumptions than we do on attempting to find the perfect solution to a problem. Our process involves regular iteration cycles where we conduct design research, prototype possible solutions, develop and deploy features, and validate our solutions by working with users.

### Address the Whole Experience, from Start to Finish.

> "We need to understand the different ways people will interact with our services, including the actions they take online, through a mobile application, on a phone, or in person. Every encounter—whether it's online or offline—should move the user closer towards their goal." – [The Digital Services Playbook](https://playbook.cio.gov)

Move.mil occupies an important spot in the entire moving process, but it's far from the only part of the process. Service families will interact with digital services, transportation or shipping office workers, packers, movers, inspectors, claims officials, and more. We must consider Move.mil in the context of the entire moving process and use this understanding of the process to inform design decisions.

As we learn more about the entire moving process, we should share our gained knowledge with those responsible for other parts of the process. We can provide service families with an improved moving experience by considering the entirety of the process, freely accepting user feedback and input, and openly sharing lessons learned.

### Make It Simple and Intuitive.

> "Using a government service shouldn't be stressful, confusing, or daunting. It's our job to build services that are simple and intuitive enough that users succeed the first time, unaided." – [The Digital Services Playbook](https://playbook.cio.gov)

The content on Move.mil should be clearly-written and organized in a manner consistent with user expectations. Avoid using terminology specific to back-office functions that may be unfamiliar to service families. Website navigation should be intuitive and page content should be arranged in logical groupings based on topic. Where they exist, calls to action should be visually distinctive and written using active language.

Consider that the moving process involves entire families, not merely the individual being relocated. As such, Move.mil should be accessible to all users.

### Default to Open.

> "When we collaborate in the open and publish our data publicly, we can improve Government together. By building services more openly and publishing open data, we simplify the public's access to government services and information, allow the public to contribute easily, and enable reuse by entrepreneurs, nonprofits, other agencies, and the public." – [The Digital Services Playbook](https://playbook.cio.gov)

The code powering Move.mil is completely open source and available on GitHub at [github.com/deptofdefense/move.mil](https://github.com/deptofdefense/move.mil). Anyone may report problems (via [Issues](https://github.com/deptofdefense/move.mil/issues)), offer recommendations for improvement, or submit change requests (via [Pull Requests](https://github.com/deptofdefense/move.mil/pulls)). Developing in the open promotes transparency and accountability, increases collaboration between government and the American people, and improves the reliability, accessibility, and security of the project.

Similarly, we rely on open source tools and technology to design, develop, and continually improve the website's user experience. Information about these tools is available in the project's [LICENSE.md](https://github.com/deptofdefense/move.mil/blob/master/LICENSE.md) file. Using these community-vetted tools allows us to rapidly and reliably deliver quality solutions that serve user needs.

### Reliably Resolve Conflicts.

"In case of conflict, consider users over authors over implementers over specifiers over theoretical purity. In other words, costs or difficulties to the user should be given more weight than costs to authors; which in turn should be given more weight than costs to implementers; which should be given more weight than costs to authors of the spec itself, which should be given more weight than those proposing changes for theoretical reasons alone. Of course, it is preferred to make things better for multiple constituencies at once." – [HTML Design Principles](https://www.w3.org/TR/html-design-principles)

While we should work hard to avoid conflict, we should anticipate its arrival. In order to prepare for conflict, we must establish a conflict resolution framework. Respective to Move.mil, we define our priority of constituencies as follows:

In case of conflict and in accordance with established law, consider users over administrators over implementers over organizational policy. In other words, the needs of users should carry more weight than the needs of those responsible for front- or back-office personnel; which in turn should be prioritized over those responsible for the design and development of the system; which should be prioritized over existing policies.

This framework is specifically designed to help resolve conflicts. We should strive to improve the moving experience and its associated processes for as many constituencies as possible.

## Additional Resources

- [U.S. Digital Service Values](https://www.usds.gov/values)
- [The Digital Services Playbook](https://playbook.cio.gov)
- [Federal Plain Language Guidelines](https://plainlanguage.gov/guidelines)
- [Government Digital Service Design Principles](https://www.gov.uk/guidance/government-design-principles)
- [HTML Design Principles](https://www.w3.org/TR/html-design-principles)

Back in the November/December 2000 issue of "Software Testing & Quality Engineering" magazine (now called "Better Software Magazine"), Jonathan Bach published an article titled "Session-Based Test Management" (SBTM). In the article, he describes a method for managing and measuring exploratory testing (ET).

The general idea behind this approach is to look at what testers do during their workday and track the _testing_ effort in ‘sessions’. Each session has a specific charter or mission, is time-boxed, produces a reviewable result, and is debriefed with a peer or (technical) Lead. It’s like applying the Pomodoro Technique to Testing, except with longer time-boxes and peer reviews. BTW, this method applies to more than just exploratory testing, so please don’t think you have to do ET to use this tool/approach.

After reading the article, I started to apply SBTM in small ways on some of the testing projects I worked on at the time. To be honest, I didn’t get much traction with this approach until several years later. In 2004, I reviewed the material again on the Satisfice web site, downloaded the Perl-based “Scan Tool” prototype, installed it and tried it out.

The SBTM method and tool worked for us at the time. However, we soon started to identify bugs and gaps in the scripts and contacted the author to report them, being the good testers we were. The response we got was that the prototype is freely available to all and we can make whatever changes we wanted, and that they only made updates to paying clients.

Unfortunately, I didn’t know anyone who knew Perl, the language the Scan Tool was written in. I struggled to make changes to our copy of the Perl scripts for a few years and in 2007 I gave up and spent several months porting the tools over to Ruby, a language I did know. BTW, kudos to the great people on `comp.lang.perl` and `comp.lang.ruby` for helping me with that!

Version 1.0 of the Ruby scripts were a straight port of the Perl scripts written in 2001. The nice thing was that now I could do all sorts of bug fixes and enhancements to help meet our team and project needs. I put a copy of the [v1 Ruby Scan Tools on my web site](http://staqs.com/docs/sbtm/).

The actual Ruby Scan Tools I use are so far ahead of those v1 scripts it isn’t funny. I am currently up to 20 ruby scripts/tools in the framework to help me manage the day-to-day testing activities depending on the project. I only include the basic ones here in this repo because many are specific to particular projects I worked on. Ruby is easy enough to use to create new reports once you become familiar with the basic CLR-Sessions file and report structures.

### Why This Project?

Seeing as how the initial SBTM Scan Tool prototype appears to be a dead project that has had no updates in over a decade, I decided that I would make my Ruby tools available to anyone who wants to give this method a try.  I have been actively working on these tools and improving them over the last 4 years. I continue to update them based on feedback from the different teams and projects I work with at different companies.

The major reason I started this repo is that I changed the folder structure, session template and framework scripts, and I was tired of rebuilding the framework from scratch every time I went to a new company. The Scan and Report tools are version 2.0 because they work differently than the original 1.0 scripts. The 1.0 tools use a fixed session-sheet template structure and time-box length, and the 2.0 scripts have many customisable options and sections to suit different project and team needs. For example, I added a new section to the session-sheet template to help me link individual session sheets to a [testing dashboard](http://swtester.blogspot.com/2011/03/radiating-testing-information-part-1.html).

I have a short list of additional feature enhancements that I wish to complete for this project, and then I think I will move onto the next project. I believe it is a good tool to help introduce you to a new way of thinking about managing testing through sessions.  It is also good for quick or short-term projects; however, I find it can be a bit challenging for long-term use with large teams.

Having said that, I recognise that there are still many people out there who don’t know Session-Based Testing, and may find some value in the customisable scripts that I have here.

Please read up on [Session-Based Testing](http://en.wikipedia.org/wiki/Session-based_testing), download these tools and give the framework a try. Ruby is a nice, human-readable language so you should be able to change the scripts to suit your needs. If you make changes that you find useful, please let me know so I can add them back into the main repo. Also, please let me know about any important bugs you find - please log them in the “Issues” section here.

My hope is that these tools will help make your life a little bit easier. Remember that I’m a Tester not a Programmer, so the tools may not be perfect. I am always learning, so I appreciate any feedback you may have.

Cheers!

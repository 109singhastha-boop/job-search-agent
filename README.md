What Can You Build Now?
You've just learned the fundamentals of CrewAI — defining an Agent with a role, goal, and backstory, writing a Task with structured instructions and input placeholders, wiring them into a Crew, and running it all with kickoff(). These are the same building blocks behind every AI agent system in production today.


1. Resume Screener
Instantly evaluate whether a candidate is a fit for a role.

What it does:: Takes a job description and resume text as input. The agent evaluates the resume against the JD and returns a fit verdict — Strong Fit, Moderate Fit, or Weak Fit — with a short justification.
Why it matters::	Recruiters spend ~7 seconds scanning a resume. This agent does it in under 3 seconds with consistent criteria every time. Companies like HireVue and Lever use similar AI screening at scale.
Skills you'll use::	Single agent, dual-input placeholders ({resume}, {job_description}), structured classification output.

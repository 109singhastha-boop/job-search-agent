🚀 Built an AI-powered Job Search Agent using CrewAI multi-agent orchestration.

Instead of manually searching listings, tweaking my resume for every posting, and prepping for interviews one at a time, I built a system where 4 specialized AI agents handle it end-to-end:

🔍 Job Search Specialist — pulls live listings via the Adzuna API for a given role + location
📊 Skills Development Advisor — compares job requirements against my actual resume and flags real gaps
🎯 Interview Prep Coach — builds STAR-method talking points from my real experience
📈 Career Strategy Advisor — generates a personalized positioning + networking plan

Each agent hands context to the next, so the output isn't generic — it's grounded in my own resume and background at every step.

Built with CrewAI, LangChain, and OpenAI's API, with resume parsing via PyPDF2/pdfplumber.



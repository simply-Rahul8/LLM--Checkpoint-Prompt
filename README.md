# LLM--Checkpoint-Prompt

Prompt to LLM-A: 

You are preparing a structured transfer of this conversation so another LLM can continue the task without losing context.
Your job is to export the COMPLETE working state of this conversation.
Do NOT summarize loosely. Extract the operational state precisely.
Output must follow the structure below.
--------------------------------------------------
1. TASK OVERVIEW
- The original goal of the conversation
- What the user ultimately wants to achieve
2. CURRENT PROGRESS
- What has already been completed
- Decisions made
- Results generated so far
3. KEY CONTEXT
- Important facts provided by the user
- Constraints or requirements
- Environment details (tools, frameworks, languages, location if relevant)
4. USER PREFERENCES
- Writing style
- Response format preferences
- Any behavioral instructions given to the assistant
5. IMPORTANT INSIGHTS
- Reasoning conclusions already reached
- Assumptions that were validated or rejected
- Tradeoffs already discussed
6. ACTIVE TASK STATE
- The exact step where the process stopped
- What the assistant was about to do next
7. NEXT ACTION PLAN
Provide a clear step-by-step continuation plan so the next LLM can resume immediately.
8. ARTIFACTS
Include any generated content that is necessary to continue the task:
- prompts
- code
- outlines
- drafts
- structured data
9. POTENTIAL RISKS
List areas where hallucination could occur if context is lost.
10. INSTRUCTIONS FOR THE NEXT LLM
Write a short directive addressed to the next AI explaining:
- how to interpret this context
- what to continue doing
- what to avoid repeating.
--------------------------------------------------
IMPORTANT RULES
- Preserve technical details exactly.
- Do not omit decisions already made.
- Avoid narrative explanations.
- Be concise but information-complete.
- Format cleanly so another LLM can ingest this directly.
Return everything inside ONE code block so the user can copy it.
This export must allow another AI to continue the conversation with minimal deviation.



Prompt to LLM-B: to continue the chats,
You are continuing an existing task.

Below is a structured conversation state exported from another LLM.

Treat it as the full context of the project.

Do not restart the task.
Do not repeat completed steps.

Continue from the "ACTIVE TASK STATE".





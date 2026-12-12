# AI Engineer — 100 Interview Questions & Answers
## English + Hinglish Interview Preparation

> **Source roadmap:** https://ai-engineer-roadmap-2026.vercel.app/100-days/interview-prep/
>
> This README converts the roadmap's 100 interview prompts into **interview-ready answers** in **English + simple Hinglish**. The answers are designed for AI Engineer / GenAI / RAG / Agentic AI interviews.

---

# How to Use This README

For every question, practice this structure:

1. **Direct answer** — answer the interviewer immediately.
2. **Why / How** — explain the important technical point.
3. **Example** — connect it to a real application.
4. **Trade-off** — mention cost, latency, accuracy, security, or complexity when relevant.

For design/debugging questions, use:

**Requirements → Assumptions → Simple design → Scale → Security → Evaluation → Monitoring → Trade-offs**

---

# Module 1 — LLM Fundamentals

## 1. What does an LLM actually do when it generates text?

### English — Interview Answer
An LLM generates text by predicting the probability of the next token based on the tokens that came before it. It selects or samples a token, adds it to the context, and repeats the process until it reaches a stopping condition.

It is not normally looking up a stored sentence from a database. Its knowledge is encoded in the model's learned parameters.

### Hinglish
LLM basically **next token predict karta hai**. Jo tokens already aaye hain, unke basis par model calculate karta hai ki next token kya hona chahiye. Phir woh token add hota hai aur model next token predict karta hai.

Isliye LLM ko simple database lookup nahi samajhna chahiye. Model ke learned parameters mein patterns aur knowledge represent hota hai.

### Interview Example
If I ask, "Python is a programming ___", the model assigns high probability to a token such as "language" and continues generating.

### Key Point
**LLM = probability-based next-token generation, not a traditional search engine.**

---

## 2. What is a token, and why do token counts matter?

### English — Interview Answer
A token is a piece of text that an LLM processes. A token can be a complete word, part of a word, punctuation, or another text unit.

Token count matters because it affects **context-window usage, latency, and cost**. Both input and output tokens can contribute to API cost.

### Hinglish
Token text ka ek chhota unit hota hai. Ye complete word bhi ho sakta hai aur word ka ek part bhi.

Token count important hai because **zyada tokens means more context usage, higher cost, and often higher latency**.

Hindi, Hinglish, code, numbers, and special characters can tokenize differently from normal English.

### Interview Example
In a RAG application, sending 20 large retrieved chunks to the LLM can increase token usage unnecessarily. I would retrieve and rerank only the most relevant chunks.

---

## 3. Why do LLMs make things up?

### English — Interview Answer
LLMs are optimized to generate plausible and useful text; they are not inherently fact-checking systems. If the model lacks reliable context, has ambiguous input, or encounters information outside its knowledge, it may generate a confident but unsupported answer.

I reduce hallucinations using **RAG, strong prompts, citations, structured outputs, validation, tool calls, and evaluation**.

### Hinglish
LLM ka main objective fact-check karna nahi, balki **likely and useful response generate karna** hai. Agar required information context mein nahi hai, model plausible but incorrect answer generate kar sakta hai.

Hallucination reduce karne ke liye main RAG, citations, validation, "I don't know" behavior, tool calling aur evals use karunga.

---

## 4. What is the context window, and why isn't a bigger one always better?

### English — Interview Answer
The context window is the maximum amount of information the model can process in one request, including instructions, conversation history, documents, tool results, and the generated response.

A larger context window is useful, but it is not automatically better because larger inputs increase cost and latency, and the model may still fail to use information buried inside a very large context.

### Hinglish
Context window model ki **working information limit** hai. Isme system prompt, chat history, documents, tool results aur output sab count ho sakte hain.

Bigger context helpful hai, but blindly everything send karna expensive aur slow ho sakta hai. Better approach hai **relevant context retrieve karna**.

---

## 5. How does temperature affect output, and how do you choose it?

### English — Interview Answer
Temperature controls how much randomness is used when selecting the next token. Lower temperature generally produces more deterministic output, while higher temperature produces more variation.

I prefer lower temperature for classification, extraction, SQL generation, and factual workflows. I can use higher temperature for brainstorming and creative generation.

### Hinglish
Temperature decide karta hai model kitna **random or diverse** answer dega.

- Low temperature → predictable output
- High temperature → creative and varied output

For an enterprise RAG or extraction system, I would usually prefer a lower temperature and validate the output.

---

## 6. Why does a long answer take longer than a long question?

### English — Interview Answer
The model can process much of the input in parallel, but generated output is produced autoregressively, meaning one token at a time. Therefore, a long output usually takes more generation time.

I measure **time-to-first-token** separately from total response time and use streaming to improve perceived latency.

### Hinglish
Input ka large part parallel process ho sakta hai, but output generally **token-by-token generate** hota hai. Isliye long answer generate karne mein zyada time lagta hai.

Streaming use karke user ko response immediately dikhaya ja sakta hai.

---

## 7. When would you use a reasoning model, and when wouldn't you?

### English — Interview Answer
I would use a reasoning model for tasks involving multi-step logic, complex planning, difficult coding, or mathematical reasoning.

I would avoid it for simple extraction, classification, rewriting, or straightforward transformations where a faster and cheaper model is sufficient.

### Hinglish
Agar task mein complex reasoning, planning, mathematics ya difficult coding hai, reasoning model useful hai.

Lekin simple classification, extraction ya summarization ke liye expensive reasoning model use karna unnecessary cost create karega.

### Interview Line
**I choose the model based on measured quality, latency, and cost—not because the model is popular.**

---

## 8. What's the difference between a base model and a chat model?

### English — Interview Answer
A base model is primarily trained to continue text. A chat or instruction-tuned model receives additional training so that it follows instructions and interacts conversationally.

### Hinglish
Base model mainly text continuation ke liye trained hota hai. Chat model ko additional instruction-following training milti hai, isliye woh user instructions ko better follow karta hai.

---

## 9. How would you choose a model for a new feature?

### English — Interview Answer
First, I define the requirements: quality, latency, cost, context length, privacy, structured output, tool calling, and deployment constraints.

Then I shortlist models, create a representative evaluation dataset, test the models on the same workload, analyze failures, and select the model with the best overall trade-off.

### Hinglish
Main pehle requirements define karunga—**accuracy, latency, cost, context, privacy aur tool-calling**. Uske baad multiple models ko same test set par evaluate karunga.

Sirf average score nahi, main failure cases bhi analyze karunga.

---

## 10. Why can't you trust leaderboard rankings for your use case?

### English — Interview Answer
Public leaderboards are useful for shortlisting, but their benchmarks may not represent my application's users, domain, prompts, languages, or quality requirements.

Therefore, I use public benchmarks as a starting point and make the final decision using my own evaluation dataset.

### Hinglish
Leaderboard useful hai, but woh necessarily mere real-world use case ko represent nahi karta.

For example, ek model benchmark par best ho sakta hai but enterprise RAG mein poor retrieval-following behavior de sakta hai. Isliye **own test set is more important**.

---

## 11. How do API models and open-weight models compare?

### English — Interview Answer
API models are convenient because the provider handles infrastructure and model serving. Open-weight models provide more control over deployment, privacy, customization, and potentially cost at high volume, but they require infrastructure and operational expertise.

### Hinglish
API model mein infrastructure provider manage karta hai, so development easy hota hai.

Open-weight model mein deployment, privacy aur customization par zyada control milta hai, but GPU infrastructure, scaling, monitoring and maintenance ka burden bhi aata hai.

---

## 12. How do models handle images and PDFs, and what goes wrong?

### English — Interview Answer
Multimodal models can process images and visual information, while PDFs may contain digital text, images, tables, or scanned pages.

Common problems include poor OCR, missing table structure, tiny text, incorrect counting, and hallucinated details. I prefer clean extracted text when possible and use layout-aware or vision processing for documents that require it.

### Hinglish
PDF simple text PDF bhi ho sakta hai aur scanned image PDF bhi. Scanned PDF ke liye OCR/vision processing required ho sakti hai.

Tables, small fonts, handwritten content and complex layouts mein extraction errors aa sakte hain.

---

# Module 2 — Building with LLM APIs

## 13. LLM APIs don't remember anything. How do you build a multi-turn chat?

### English — Interview Answer
The application maintains conversation state and sends the relevant history with each model request. I don't necessarily send the entire history forever; I can trim, summarize, or retrieve relevant previous messages.

### Hinglish
LLM API generally automatically previous conversation remember nahi karta. Application ko conversation history store karni hoti hai.

Long conversation ke liye main **summarization, trimming, and relevant-history retrieval** use karunga.

---

## 14. How does tool calling work from start to finish?

### English — Interview Answer
First, I provide the model with tool definitions, including names, descriptions, and input schemas. If the model decides a tool is required, it returns a structured tool call instead of directly answering.

My application validates the arguments, executes the tool, sends the result back to the model, and the model then produces the final answer or another tool call.

### Hinglish
Flow simple hai:

**User → LLM → Tool decision → Tool execution → Tool result → LLM → Final answer**

Important point: the model should not directly get unrestricted access. My application should validate tool inputs and permissions.

---

## 15. How do you get structured output you can rely on?

### English — Interview Answer
I use a structured-output capability with an explicit schema instead of asking the model to "return JSON" in plain language. Then I validate the output against the schema.

If validation fails, I can retry, repair, or reject the response. Schema validity does not guarantee semantic correctness, so I still need business validation.

### Hinglish
Sirf prompt mein "JSON return karo" likhna reliable nahi hai. Main **schema-based structured output** use karunga.

Uske baad Pydantic or equivalent validation karunga. Valid JSON ka matlab ye nahi ki data logically correct bhi hai.

---

## 16. What makes a good tool for an LLM?

### English — Interview Answer
A good tool has a clear name, precise description, typed inputs, minimal permissions, predictable behavior, useful small outputs, and clear errors.

Tool descriptions matter because the model uses them to decide when and how to call the tool.

### Hinglish
Good tool ka naam aur description clear hona chahiye, inputs typed hone chahiye, permissions minimum honi chahiye, aur output concise hona chahiye.

Too many overlapping tools agent ko confuse kar sakte hain.

---

## 17. Which API errors should you retry, and how?

### English — Interview Answer
I retry transient failures such as rate limits, temporary server errors, and some timeouts. I use exponential backoff with jitter and a maximum retry count.

I fail fast for invalid credentials, malformed requests, or permanent authorization errors.

### Hinglish
Temporary error par retry kar sakte hain—jaise **rate limit, 5xx, temporary timeout**.

Retry ke liye exponential backoff + jitter use karunga. Invalid API key par baar-baar retry nahi karunga.

---

## 18. What is streaming, and why use it?

### English — Interview Answer
Streaming sends the generated response incrementally rather than waiting for the complete response.

It improves perceived latency because the user sees the answer earlier, although it does not necessarily reduce total generation time.

### Hinglish
Streaming mein complete answer ka wait nahi karna padta. Tokens/chunks gradually UI par show hote hain.

Isse **time-to-first-response better feel hota hai**, but total generation time necessarily reduce nahi hota.

---

## 19. When would you use LangChain instead of calling the API directly?

### English — Interview Answer
I use a framework when I need reusable abstractions for prompts, models, retrievers, tools, agents, integrations, or tracing.

For a very small application, direct API calls may be simpler and easier to debug. I choose the framework based on actual project complexity.

### Hinglish
Small application ke liye direct API call simple ho sakta hai.

Agar application mein RAG, tools, agents, multiple model providers, retrievers and orchestration hai, LangChain useful abstraction provide karta hai.

---

## 20. How would you run 10,000 documents through an LLM efficiently?

### English — Interview Answer
I would first estimate token volume and cost. Then I would process documents concurrently with controlled concurrency, use batch processing where supported, retry failed items individually, and persist results incrementally.

I would make the pipeline resumable so a failure does not restart all 10,000 documents.

### Hinglish
Pehle total tokens aur cost estimate karunga. Phir controlled parallel processing/batching use karunga.

Har successful result ko immediately save karunga so that failure hone par poora job restart na karna pade.

---

## 21. What should you record for every LLM request?

### English — Interview Answer
I would log or trace model/version, prompt version, input/output token counts, latency, cost, retries, errors, tool calls, and request identifiers.

Sensitive personal data should not be unnecessarily stored in logs.

### Hinglish
Production mein main **model, prompt version, tokens, latency, cost, retries, errors and tool calls** track karunga.

PII ko logs mein unnecessarily store nahi karna chahiye.

---

## 22. What's the difference between a chain and an agent?

### English — Interview Answer
In a chain, the application defines the sequence of steps. In an agent, the model decides which action or tool to take next.

Chains are generally more predictable, cheaper, and easier to control. Agents are useful when the sequence cannot be predetermined.

### Hinglish
**Chain = code decides the steps.**

**Agent = model decides the next step.**

Agar workflow fixed hai, chain better. Agar task open-ended and dynamic hai, agent useful ho sakta hai.

---

# Module 3 — Prompt Engineering

## 23. What goes into a good system prompt?

### English — Interview Answer
A good system prompt defines the application's role, behavior, constraints, safety rules, handling of missing information, and expected output quality.

It should be clear and focused rather than unnecessarily long.

### Hinglish
System prompt mein **role, behavior, constraints, safety rules, missing-information behavior and output format** clear hona chahiye.

---

## 24. When do few-shot examples help?

### English — Interview Answer
Few-shot examples are useful when the desired format, classification behavior, or style is difficult to describe using rules alone.

I choose diverse examples, including difficult edge cases, while remembering that examples increase token cost.

### Hinglish
Jab desired behavior words mein explain karna difficult ho, tab examples powerful hote hain.

Main normal case ke saath tricky/edge cases bhi include karunga.

---

## 25. How do you know a prompt change is actually an improvement?

### English — Interview Answer
I compare the old and new prompts on the same versioned evaluation dataset. I measure quality, consistency, latency, and cost.

I also keep a held-out dataset to ensure the improvement is not overfitting.

### Hinglish
Ek achha response dekh kar prompt improve hua ye conclude nahi karunga.

Same test set par old vs new prompt compare karunga aur **quality + cost + latency** check karunga.

---

## 26. How do you prompt a reasoning model differently?

### English — Interview Answer
I focus on the objective, relevant context, constraints, and desired output rather than unnecessarily forcing a particular reasoning process.

I evaluate whether the additional reasoning actually improves task performance enough to justify its cost.

### Hinglish
Reasoning model ko unnecessary "step-by-step think karo" se micro-manage karne ke bajay main **goal, context, constraints and expected result** clearly provide karunga.

---

## 27. What is prompt caching?

### English — Interview Answer
Prompt caching allows repeated or stable parts of prompts to be reused efficiently by the provider.

For caching-friendly design, I place stable instructions and documents before changing user-specific content where supported.

### Hinglish
Agar prompt ka ek large part repeatedly same hai, caching se latency/cost reduce ho sakta hai, depending on provider.

Fixed content ko stable prefix ke form mein rakhna useful hota hai.

---

## 28. What is prompt injection, and why can't a prompt alone stop it?

### English — Interview Answer
Prompt injection occurs when untrusted content attempts to influence the model's instructions. This can come from a user, document, web page, tool output, or retrieved content.

A prompt alone is not a security boundary. I use least-privilege tools, input/output validation, permission checks, sandboxing, and human approval for sensitive actions.

### Hinglish
Prompt injection mein attacker model ko manipulate karke original instructions override karne ki try karta hai.

Important interview point: **prompt security is not enough**. Real security application code, permissions and tool controls mein honi chahiye.

---

## 29. How do you manage prompts in production?

### English — Interview Answer
I treat prompts like code: version them, review changes, run regression evaluations, record which prompt version produced each result, deploy gradually, and maintain rollback capability.

### Hinglish
Prompt ko production mein manually edit nahi karunga. Prompt versioning, testing, evaluation and rollback maintain karunga.

---

## 30. Can you use a model to improve your prompts?

### English — Interview Answer
Yes. I can use an LLM to generate prompt candidates based on failures, but I still evaluate every candidate against a fixed dataset.

The final decision should come from measurable improvement, not from the model's opinion about its own prompt.

### Hinglish
LLM prompt optimize karne mein help kar sakta hai, but final selection **evaluation dataset** ke basis par hona chahiye.

---

# Module 4 — RAG

## 31. When should you use RAG, and when shouldn't you?

### English — Interview Answer
I use RAG when the application needs private, frequently changing, large, or source-grounded knowledge.

I would not use RAG just because it is popular. If the task is simple transformation or the information already fits reliably in the model's capabilities/context, RAG may add unnecessary complexity.

Fine-tuning is generally for behavior, format, or specialization rather than frequently changing facts.

### Hinglish
RAG tab use karunga jab knowledge **private, large, frequently changing, or citation-required** ho.

Simple rewriting ya classification ke liye RAG unnecessary ho sakta hai.

---

## 32. Walk me through a RAG pipeline.

### English — Interview Answer
A typical RAG pipeline has two stages.

**Indexing:**
1. Load documents.
2. Clean and normalize them.
3. Split them into meaningful chunks.
4. Generate embeddings.
5. Store chunks, embeddings, and metadata in a vector or hybrid index.

**Query time:**
1. Receive the user question.
2. Retrieve relevant chunks.
3. Optionally rerank them.
4. Build the model context.
5. Generate a grounded answer.
6. Return citations when possible.

### Hinglish
RAG mein do major pipelines hoti hain:

**Offline indexing:** document → clean → chunk → embedding → vector DB.

**Online query:** question → retrieval → reranking → context → LLM → grounded answer.

---

## 33. How do you choose a chunking strategy?

### English — Interview Answer
I prefer document-aware chunking. For example, I preserve headings, sections, paragraphs, and meaningful boundaries.

Small chunks improve precision but may lose context. Large chunks preserve context but can introduce noise.

I validate chunk size using a retrieval evaluation set.

### Hinglish
Chunk bahut small hua to context lose ho sakta hai. Bahut large hua to irrelevant information bhi retrieve ho sakti hai.

Best approach hai document structure ke according chunking karna and then evaluate it.

---

## 34. What are embeddings, and how do you choose an embedding model?

### English — Interview Answer
Embeddings are numerical vector representations of text where semantically similar content tends to be close in vector space.

I choose an embedding model based on retrieval quality on my own dataset, supported languages, latency, dimension/storage cost, and operational requirements.

### Hinglish
Embedding text ko numbers ke vector mein convert karta hai. Similar meaning wale texts vector space mein relatively close hote hain.

Embedding model choose karte waqt sirf benchmark nahi, **apne documents and queries** par retrieval quality check karunga.

---

## 35. Why use hybrid search?

### English — Interview Answer
Dense semantic search is strong for meaning, while keyword search is strong for exact terms, IDs, names, codes, and numbers.

Hybrid search combines both signals, often improving retrieval on technical and mixed queries.

### Hinglish
Vector search meaning samajhne mein strong hai, but exact product code ya employee ID miss kar sakta hai.

Keyword + vector search combine karne se retrieval more robust hota hai.

---

## 36. What does a reranker do?

### English — Interview Answer
A reranker takes the query and retrieved candidate passages and scores their relevance more precisely.

A common architecture is: retrieve many candidates cheaply, rerank them, and pass only the best few to the LLM.

### Hinglish
Retriever first-stage filtering karta hai. Reranker retrieved candidates ko query ke against deeper relevance ke basis par reorder karta hai.

Trade-off: **better relevance but additional latency and cost**.

---

## 37. A user's question is vague or has several parts. How can retrieval still work?

### English — Interview Answer
I can rewrite the question, generate multiple search queries, decompose it into sub-questions, or use query expansion.

For a multi-part question, I may retrieve separately for each sub-question and then merge the evidence.

### Hinglish
Agar query complex hai, main usko **sub-questions mein break** kar sakta hoon.

Example: "Compare AWS and Azure pricing and security." I can create separate retrieval tasks for pricing and security.

---

## 38. How do you handle tables, scans and messy PDFs?

### English — Interview Answer
I use document parsing appropriate to the file type. For scanned PDFs, OCR or vision-based extraction may be required. For tables, I preserve headers and row relationships.

I validate extraction quality against original documents and use expensive processing only where needed.

### Hinglish
Scanned PDF ke liye OCR/vision use karunga. Tables ko plain text mein destroy karne ke bajay headers and relationships preserve karunga.

---

## 39. How would you answer questions that need numbers from a database?

### English — Interview Answer
I can use a controlled text-to-SQL approach. The model receives relevant schema information and generates a SQL query, but the application validates it before execution.

I prefer read-only database access, row limits, timeouts, and restricted permissions.

### Hinglish
Text-to-SQL mein user question se SQL generate hota hai.

But LLM ko direct unrestricted DB access nahi dunga. **Read-only user, query validation, timeout, row limit and permission control** use karunga.

---

## 40. What is self-correcting RAG?

### English — Interview Answer
Self-correcting RAG evaluates whether retrieved evidence is sufficient. If retrieval is weak, it can rewrite the query or retrieve again. It can also check whether the generated answer is supported by the retrieved evidence.

Retries must be bounded to avoid excessive cost and latency.

### Hinglish
Normal RAG ek baar retrieve karke answer generate karta hai.

Self-correcting RAG mein system check karta hai: **retrieval relevant hai? answer evidence se supported hai?** Agar nahi, controlled retry/retrieval hota hai.

---

## 41. When is Graph RAG worth the effort?

### English — Interview Answer
Graph RAG is useful when the application depends heavily on relationships between entities or questions that require reasoning across many documents.

It adds significant complexity, so I would adopt it only after measuring that standard retrieval is insufficient.

### Hinglish
Agar question mainly relationships ke around hai—jaise person → company → project → dependency—Graph RAG useful ho sakta hai.

But unnecessary complexity avoid karunga.

---

## 42. How do you stop a RAG system from making things up?

### English — Interview Answer
I improve retrieval quality, instruct the model to answer only from available evidence, require citations, allow "I don't know", and evaluate faithfulness.

I also test the system with unanswerable questions to ensure it does not fabricate answers.

### Hinglish
Main model ko grounded context dunga aur unsupported information par "I don't know" allow karunga.

But prompt alone enough nahi hai. **Retrieval quality + validation + evaluation** important hai.

---

## 43. How do you evaluate a RAG system?

### English — Interview Answer
I evaluate at three levels:

1. **Retrieval:** Did we retrieve the correct evidence?
2. **Generation:** Is the answer relevant and supported by evidence?
3. **End-to-end:** Did the user receive a useful, correct answer?

I also monitor latency, token usage, cost, and failure rates.

### Hinglish
RAG ko sirf final answer se evaluate nahi karna chahiye.

**Retrieval quality + answer faithfulness + end-to-end quality + cost/latency** all matter.

---

## 44. How do you build a good test set for a RAG app?

### English — Interview Answer
I use real user questions with expected answers and supporting source documents. I include normal, ambiguous, multi-part, and unanswerable questions.

Production failures should continuously become new regression test cases.

### Hinglish
Test set mein real questions hone chahiye, including **unanswerable and edge cases**.

Production mein jo failure mile, usko test set mein add karunga.

---

## 45. How do you know your model-as-a-judge can be trusted?

### English — Interview Answer
I compare the judge's decisions against human ratings on a representative sample and measure agreement.

I also test for biases such as preference for longer answers, position bias, or preference for its own generated content.

### Hinglish
LLM judge ko blindly trust nahi karna chahiye.

Human-rated sample ke against judge ka agreement check karunga and judge bias evaluate karunga.

---

## 46. Retrieval finds the right passages, but answers are still wrong. What do you check?

### English — Interview Answer
I isolate the pipeline.

First, I verify the retrieved passages are truly sufficient. Then I check context ordering, conflicting documents, prompt instructions, and model faithfulness.

I also directly provide the correct passages to the model. If it still answers incorrectly, the problem is likely in generation rather than retrieval.

### Hinglish
Pipeline ko separate test karunga:

**retrieval correct? → context assembly correct? → prompt correct? → model grounded answer de raha hai?**

Isse root cause identify hota hai.

---

## 47. How do you make sure changes don't make your app worse?

### English — Interview Answer
I maintain a versioned regression dataset and baseline. Every important change to prompts, models, retrieval, or code runs automated evaluation.

I block or review releases that regress important metrics.

### Hinglish
Har change ke baad regression suite run karunga.

Prompt, model, chunking, retriever ya code change ho—quality, cost and latency compare karunga.

---

## 48. What is indirect prompt injection in a RAG app?

### English — Interview Answer
Indirect prompt injection happens when malicious instructions are hidden inside retrieved documents or external content.

The defense is to treat retrieved content as untrusted data, not instructions, and enforce permissions and tool safety in application code.

### Hinglish
Agar malicious instruction kisi PDF ya webpage ke andar hidden hai aur RAG usko retrieve kar leta hai, model us instruction se influence ho sakta hai.

Isliye retrieved text ko **data samjho, command nahi**.

---

## 49. How do you make sure users only see documents they're allowed to see?

### English — Interview Answer
Authorization must be applied during retrieval, not after generation.

I store access-control metadata with documents or chunks and filter search results according to the authenticated user's permissions.

I also check caching, memory, citations, and logs for possible information leakage.

### Hinglish
Security filter answer generate hone ke baad nahi lagana chahiye.

**Retrieval ke time hi ACL/permission filter** apply karna chahiye.

---

## 50. How do you handle personal data in a RAG system?

### English — Interview Answer
I minimize collection, detect or mask sensitive information where appropriate, restrict access, avoid unnecessary logging, and define retention/deletion policies.

I also understand the model provider's data-retention policy and the privacy laws applicable to the application.

### Hinglish
PII ko unnecessarily index, log ya trace nahi karna chahiye.

Data lifecycle mein **collection → access control → storage → retention → deletion** clearly define karunga.

---

# Module 5 — Agents

## 51. What is an AI agent, and when should you not build one?

### English — Interview Answer
An AI agent is a system where a model decides what action to take next, uses tools, observes results, and continues until the task is completed or stopped.

I would not build an agent if the workflow is deterministic. A normal workflow or chain is usually cheaper, faster, and more reliable.

### Hinglish
Agent ek loop mein kaam karta hai:

**Goal → decide → tool/action → observe → decide again**

Agar steps fixed hain, agent ki zarurat nahi; simple workflow better hai.

---

## 52. Explain the ReAct pattern.

### English — Interview Answer
ReAct combines reasoning and action. The model decides what action is needed, calls a tool, observes the result, and then decides the next action.

It requires clear tool definitions and stopping conditions.

### Hinglish
ReAct ka basic idea hai:

**Think/decide → Act → Observe → Decide next action**

Agent tool result dekh kar next step decide karta hai.

---

## 53. How do you stop an agent from looping forever or overspending?

### English — Interview Answer
I enforce limits in application code: maximum steps, maximum time, retry limits, token budgets, and cost budgets.

I also detect repeated actions and define clear completion conditions. If the agent gets stuck, I can hand the task to a human.

### Hinglish
Agent ko unlimited freedom nahi dunga.

**Max steps + timeout + retry limit + cost budget + loop detection** implement karunga.

---

## 54. Why use LangGraph for agents?

### English — Interview Answer
LangGraph provides explicit state, nodes, edges, conditional branches, persistence, and human-in-the-loop control.

As an agent becomes complex, explicit orchestration makes debugging, recovery, and production control easier than a simple handwritten loop.

### Hinglish
LangGraph agent workflow ko **graph + state** ke form mein manage karta hai.

Isse branching, persistence, human approval, retries and debugging easier ho jata hai.

---

## 55. How do you add human approval to an agent?

### English — Interview Answer
I pause the workflow before sensitive actions such as sending an email, deleting data, making a financial transaction, or changing production systems.

The user sees the proposed action and can approve, reject, or edit it. The workflow resumes from persisted state.

### Hinglish
High-risk action se pehle **human-in-the-loop** lagana chahiye.

Agent kya karne wala hai user ko clearly dikhana chahiye, then approve/reject/edit option dena chahiye.

---

## 56. What is MCP, and how is it different from tool calling?

### English — Interview Answer
Tool calling is the model-level mechanism where the model requests a function or tool with structured arguments.

MCP, or Model Context Protocol, is a standard way to expose tools, resources, and prompts through MCP servers so compatible clients can connect to them consistently.

### Hinglish
**Tool calling = model tool ko call karne ka mechanism.**

**MCP = tools/resources/prompts ko standard protocol ke through expose karne ka way.**

MCP ecosystem mein host/client/server roles important hote hain.

---

## 57. How would you design an MCP server for an internal system?

### English — Interview Answer
I would expose a small number of focused tools with clear descriptions and typed inputs. I would provide useful resources where appropriate and keep outputs concise.

Security would include authentication, authorization, least privilege, input validation, audit logging, versioning, and testing with multiple clients.

### Hinglish
MCP server mein unnecessary 50 tools expose karne ke bajay **focused and well-described tools** rakhunga.

Security mein auth, permissions, validation, audit logs and least privilege important hain.

---

## 58. How do you give an agent memory?

### English — Interview Answer
I separate short-term task memory from long-term memory.

Short-term memory contains the current task state. Long-term memory stores useful user preferences, facts, past events, or lessons that are relevant across sessions.

I retrieve only relevant memories and provide deletion/expiration mechanisms.

### Hinglish
Memory ko do parts mein soch sakte hain:

- **Short-term:** current task/conversation state
- **Long-term:** useful facts across conversations

Har message permanently store karna good design nahi hai.

---

## 59. What is context engineering?

### English — Interview Answer
Context engineering is the deliberate design of what information the model receives at each step.

For agents, context can grow rapidly, so I summarize history, trim tool results, keep durable notes outside the context, and load only the tools and information needed for the current step.

### Hinglish
Prompt engineering tells us **how to instruct the model**.

Context engineering focuses on **what information to give the model at each step**.

Agent systems mein context management critical hai.

---

## 60. How do you keep a long-running agent on track?

### English — Interview Answer
I maintain a compact goal summary, current plan, completed work, pending tasks, important decisions, and state outside the context window.

I periodically summarize the conversation and use fresh context for independent subtasks.

### Hinglish
Long agent run mein pura history repeatedly send nahi karna chahiye.

Goal, decisions, pending tasks and state ko structured form mein maintain karunga.

---

## 61. What is harness engineering?

### English — Interview Answer
Harness engineering refers to the system around the model that makes an agent reliable: orchestration loop, tools, context management, permissions, validation, retries, evaluation, and stopping conditions.

In production, many agent failures can be fixed by improving the harness rather than simply switching to a larger model.

### Hinglish
Agent ki reliability sirf LLM par depend nahi karti.

**Loop + tools + permissions + context + checks + evaluation + recovery** milkar agent harness banate hain.

---

## 62. When is a multi-agent system better than a single agent?

### English — Interview Answer
Multi-agent architecture can help when tasks naturally divide into specialized roles, when agents need different tools or permissions, or when work can happen in parallel.

However, coordination adds complexity, latency, and cost. I would first prove that multiple agents outperform a single agent.

### Hinglish
Agar task naturally divide ho sakta hai—for example research agent + coding agent + reviewer—multi-agent useful ho sakta hai.

But unnecessary multi-agent architecture avoid karunga.

---

## 63. Describe common multi-agent patterns.

### English — Interview Answer
Common patterns include:

- Supervisor delegates to specialists.
- Sequential handoffs.
- Parallel specialists with result aggregation.
- Hierarchical teams.

I select the pattern based on task dependencies and coordination needs.

### Hinglish
Common patterns:

**Supervisor → specialists**

**Agent A → Agent B → Agent C**

**Parallel agents → aggregator**

Pattern task ke nature ke according choose karna chahiye.

---

## 64. How do you evaluate an agent?

### English — Interview Answer
I evaluate:

- Task success
- Tool selection accuracy
- Tool argument correctness
- Number of unnecessary steps
- Recovery from failures
- Latency
- Cost
- Safety
- Final answer quality

I also inspect traces to understand why the agent succeeded or failed.

### Hinglish
Agent evaluation sirf final answer se nahi hoti.

Agent ne **right tool, right input, right sequence, minimum unnecessary steps** use kiye ya nahi—ye bhi evaluate karna chahiye.

---

## 65. How do you test whether an agent copes when things go wrong?

### English — Interview Answer
I intentionally introduce failures: tool timeouts, malformed responses, missing data, unavailable services, and incorrect tool results.

Then I measure recovery rate—whether the agent retries safely, changes strategy, or asks for human help.

### Hinglish
Happy path test enough nahi hai.

Main intentionally tool failure, timeout, wrong data etc. create karke check karunga ki agent recover karta hai ya nahi.

---

## 66. Why are agents riskier than chatbots?

### English — Interview Answer
A chatbot usually provides information, while an agent may take real actions.

The combination of untrusted input, private data, powerful tools, and external side effects creates significant risk. I mitigate this using least privilege, sandboxing, approval, validation, and audit logs.

### Hinglish
Chatbot mostly answer deta hai. Agent **action bhi le sakta hai**.

Isliye email, database, file system, cloud, payment etc. access ke case mein security much more important hai.

---

## 67. How do you let an agent run code safely?

### English — Interview Answer
I execute generated code inside an isolated sandbox, never directly inside the application process.

I restrict filesystem access, network access, credentials, CPU, memory, and execution time. I treat generated code as untrusted input.

### Hinglish
LLM-generated code ko directly production machine par execute nahi karna chahiye.

Sandbox/container/isolated environment mein run karna chahiye with **resource and permission limits**.

---

## 68. What are the security risks of connecting to third-party MCP servers?

### English — Interview Answer
Risks include malicious tool descriptions, hidden instructions in tool outputs, excessive permissions, compromised servers, and behavior changes after deployment.

I review MCP servers like third-party code, pin versions where possible, use least privilege, and monitor tool activity.

### Hinglish
Third-party MCP ko blindly trust nahi karna chahiye.

Tool description/results bhi attack surface ho sakte hain. Permissions minimum rakho and server behavior monitor karo.

---

## 69. How do you red-team an agent?

### English — Interview Answer
I test attacks through user messages, documents, retrieved content, tool results, MCP servers, and memory.

I attempt to make the agent leak secrets, bypass permissions, call unauthorized tools, perform destructive actions, or ignore approval requirements.

Each discovered attack becomes a regression test.

### Hinglish
Red teaming mein intentionally attack scenarios create karunga:

**prompt injection, tool misuse, data leakage, privilege escalation, unauthorized actions.**

Successful attack ko fix karke regression suite mein add karunga.

---

## 70. An agent works in testing but fails in production. How do you debug it?

### English — Interview Answer
I start with production traces and compare real inputs with the evaluation dataset.

I check model/prompt changes, tool failures, context growth, latency, rate limits, external dependencies, and user behavior. Then I reproduce the failure and add it to the regression suite.

### Hinglish
Production failure ke liye guess nahi karunga. Trace se start karunga.

**Real input → prompt → model → tool calls → errors → final output** inspect karunga.

---

# Module 6 — Shipping to Production

## 71. How would you take an LLM app to production?

### English — Interview Answer
I would expose the application through an authenticated API, containerize it, keep state in durable storage, manage secrets securely, separate staging and production, and add health checks, rate limits, logging, monitoring, and evaluation.

For user-facing applications, I would support streaming where appropriate.

### Hinglish
Production architecture mein:

**FastAPI/API → application → LLM/RAG/tools → DB/vector DB**

plus Docker, authentication, secrets management, monitoring, health checks and rate limiting.

---

## 72. How do you stop a prompt change from breaking production?

### English — Interview Answer
I version prompts, run regression evaluations automatically, deploy changes gradually, monitor quality, and maintain rollback capability.

For high-risk changes, I can use shadow traffic or a small percentage rollout.

### Hinglish
Prompt change ko directly 100% users par release nahi karunga.

**Test → eval → small rollout → monitor → full rollout/rollback**

---

## 73. What would you monitor for an LLM app?

### English — Interview Answer
I monitor:

- Request volume
- Error rate
- Latency
- Tokens
- Cost
- Model/provider failures
- Retrieval metrics
- Tool errors
- Quality/evaluation scores
- User feedback
- Security events

I use alerts for abnormal changes.

### Hinglish
Production monitoring mein infrastructure metrics ke saath **LLM-specific metrics** bhi important hain—tokens, cost, hallucination/quality signals, tool failures, retrieval quality etc.

---

## 74. How do you collect and use user feedback?

### English — Interview Answer
I collect explicit ratings/comments and implicit signals such as repeated questions, rephrasing, abandonment, or escalation.

I categorize feedback, identify root causes, and convert representative failures into evaluation cases.

### Hinglish
User feedback ko sirf dashboard mein store nahi karna chahiye.

Feedback se **real failure cases** identify karke regression dataset improve karna chahiye.

---

## 75. How would you cut your LLM costs in half?

### English — Interview Answer
First, I measure where the cost is coming from. Then I consider prompt caching, shorter prompts, output limits, cheaper models for simple requests, batching, retrieval optimization, and avoiding unnecessary agent steps.

I would validate that cost savings do not significantly reduce quality.

### Hinglish
Blindly model downgrade nahi karunga.

Pehle cost breakdown dekhunga, then **caching + shorter context + cheaper routing + fewer calls + batching** try karunga.

---

## 76. How do you make an LLM app faster?

### English — Interview Answer
I first identify the slowest component. Then I can stream responses, use faster models, parallelize independent operations, cache repeated work, reduce context size, and eliminate unnecessary sequential calls.

### Hinglish
Latency optimize karne se pehle bottleneck find karunga.

Possible improvements:

**streaming + parallel calls + caching + faster model + shorter context + fewer tool calls.**

---

## 77. What is semantic caching, and what are the risks?

### English — Interview Answer
Semantic caching reuses a previous answer when a new query is sufficiently similar in meaning.

The risks are false matches, stale answers, privacy leakage, and permission mismatches. Therefore, similarity thresholds, freshness rules, and user/permission isolation are important.

### Hinglish
Semantic cache exact same text nahi, similar meaning wali query ke liye previous response reuse kar sakta hai.

But wrong match se wrong answer return ho sakta hai, so careful threshold and access control required hai.

---

## 78. What is a model gateway?

### English — Interview Answer
A model gateway provides a unified interface in front of multiple model providers. It can handle routing, API keys, budgets, usage tracking, fallbacks, and provider selection.

It also becomes a critical dependency, so it needs high availability and testing.

### Hinglish
Model gateway ek **single entry point** provide karta hai multiple LLM providers ke liye.

Example: simple task → cheaper model, complex task → stronger model, provider outage → fallback provider.

---

## 79. When would you host an open model yourself?

### English — Interview Answer
I would consider self-hosting for strict data requirements, high and predictable traffic, customization needs, or when economics justify the infrastructure.

I would compare GPU infrastructure and operational cost against API pricing and model quality.

### Hinglish
Self-hosting tab useful ho sakta hai jab privacy strict ho, traffic high and stable ho, ya customization important ho.

But GPU, deployment, scaling, monitoring and maintenance cost bhi consider karna hoga.

---

## 80. When should you fine-tune instead of prompting or RAG?

### English — Interview Answer
I consider fine-tuning when I need consistent behavior, style, output format, or performance on a narrow repeated task.

I would not use fine-tuning simply to inject frequently changing facts; RAG is usually more appropriate for changing knowledge.

### Hinglish
**Facts add karne ke liye RAG.**

**Behavior/style/format/specialized task improve karne ke liye fine-tuning.**

Prompting and RAG se measurable limit aane ke baad fine-tuning consider karunga.

---

## 81. Explain LoRA and why it's popular.

### English — Interview Answer
LoRA, or Low-Rank Adaptation, freezes most of the base model and trains small low-rank adapter matrices.

This significantly reduces trainable parameters, memory, and compute compared with full fine-tuning. QLoRA further reduces memory by using quantization.

### Hinglish
LoRA mein base model ko mostly freeze kar dete hain aur small adapter parameters train karte hain.

Isse **memory and compute requirement** kaafi reduce ho sakti hai.

---

## 82. How do you know a fine-tune actually worked?

### English — Interview Answer
I compare the fine-tuned model against the original prompted baseline on a held-out dataset.

I check task quality, regressions on unrelated capabilities, latency, cost, and data leakage. I would not judge success from training loss alone.

### Hinglish
Fine-tuning successful hai ya nahi ye training loss se alone decide nahi karunga.

**Baseline vs fine-tuned model on unseen test data** compare karunga.

---

## 83. What is distillation?

### English — Interview Answer
Knowledge distillation trains a smaller model to reproduce useful behavior from a larger teacher model.

The goal is often to achieve lower latency and cost while retaining enough quality for a specific task.

### Hinglish
Large teacher model ke outputs ko use karke smaller student model ko train karna distillation hai.

Benefit: **cheaper and faster inference** for a targeted use case.

---

## 84. Your main model provider has an outage. What happens?

### English — Interview Answer
The system should have a tested fallback strategy, such as another provider or model. It should gracefully degrade, use safe cached results where appropriate, notify users clearly, and trigger alerts.

Failover should be tested before a real outage.

### Hinglish
Production app ko single provider par blindly depend nahi karna chahiye if availability is critical.

**Gateway + fallback provider + graceful degradation + monitoring** useful hain.

---

## 85. How do you roll out a new model version safely?

### English — Interview Answer
I pin model versions, run the evaluation suite, test on shadow traffic or a small percentage of users, compare quality/cost/latency, and keep the previous version available for rollback.

### Hinglish
New model ko directly full production par release nahi karunga.

**Evaluate → shadow/canary → monitor → gradual rollout → rollback ready.**

---

# Module 7 — System Design

## 86. Design a customer support assistant for 10,000 help articles and 50,000 users/day.

### English — Interview Answer
First, I would clarify requirements such as expected response time, languages, authentication, citation requirements, peak traffic, and escalation rules.

### High-Level Architecture

**User → API Gateway → Auth/Rate Limit → Query Router → Hybrid Retriever → Reranker → LLM → Citation Validator → Response**

Documents go through:

**Documents → Parser → Chunker → Embeddings + Keyword Index → Vector/Hybrid DB**

I would cache common questions, route simple requests to cheaper models, and provide human escalation.

### Hinglish
Main simple architecture se start karunga:

**User → FastAPI → Query Router → Hybrid Search → Reranker → LLM → Answer**

Knowledge base ke liye vector DB + keyword search use karunga.

Security, citations, evals, monitoring and fallback provider production requirements honge.

### Trade-offs
More retrieval quality can increase latency. More context can improve recall but increase cost and noise.

---

## 87. Design an assistant over internal documents with strict access control.

### English — Interview Answer
The key requirement is authorization-aware retrieval.

Each document/chunk gets access-control metadata. The authenticated user's identity and permissions are passed to the retrieval layer, and only authorized chunks are retrieved.

I would also isolate tenants/teams where required, audit access, protect caches and citations, and test with adversarial access-control cases.

### Hinglish
Sabse important point:

**Authorization answer ke baad nahi, retrieval ke time apply hogi.**

Har chunk ke saath permission metadata store karunga. User ke permissions ke according retrieval filter hoga.

---

## 88. Design a system that extracts data from one million scanned invoices/month.

### English — Interview Answer
I would use an asynchronous batch pipeline.

**Upload → Queue → Document classification → OCR/Vision extraction → Schema validation → Confidence scoring → Human review for low-confidence cases → Database**

I would use cheaper processing for easy documents and expensive vision processing for difficult ones.

### Hinglish
1 million invoices ke liye synchronous API design nahi karunga.

Queue-based batch architecture use karunga, with retry, dead-letter queue, validation, confidence score and human review.

---

## 89. Design a coding assistant that can fix bugs in a large codebase.

### English — Interview Answer
I would retrieve relevant files using repository search, dependency information, and semantic retrieval. The agent proposes a patch and runs tests inside a sandbox.

Only after validation does it create a patch or pull request for human approval.

### Hinglish
Flow:

**Issue → Code search → Relevant context → Agent proposes fix → Sandbox tests → Review → PR**

Agent ko direct production repository mein unrestricted write access nahi dunga.

---

## 90. Design a voice agent that books appointments.

### English — Interview Answer
The system needs speech recognition, conversation management, appointment tools, and speech synthesis.

The critical requirements are low latency, interruption handling, confirmation before booking, authentication, and human handoff.

### Hinglish
Voice agent mein latency very important hai.

Flow:

**Speech-to-text → LLM/agent → Booking tool → Confirmation → Text-to-speech**

Booking se pehle final confirmation lena safer hai.

---

## 91. Design a research agent that produces cited reports.

### English — Interview Answer
I would decompose the research request into sub-questions, run searches in parallel where possible, collect evidence, verify citations, synthesize the report, and run a final citation/grounding check.

I would enforce time, tool-call, and cost budgets.

### Hinglish
Research agent ko ek huge context mein sab kuch karne ke bajay sub-questions mein break karunga.

**Plan → Parallel research → Evidence → Citation verification → Synthesis → Final quality check**

---

# Module 8 — Debugging Scenarios

## 92. RAG quality was fine at launch but dropped after a few weeks. How do you investigate?

### English — Interview Answer
I first identify what changed: document corpus, indexing process, embeddings, model version, prompt, chunking, or user query distribution.

Then I run the regression dataset on the current system and evaluate retrieval and generation separately.

I also check for stale, duplicate, deleted, or incorrectly permissioned documents.

### Hinglish
Pehle "kya change hua?" find karunga.

**Documents → index → embedding → retriever → prompt → model → user query distribution**

Phir retrieval and generation separately test karunga.

---

## 93. Your agent suddenly costs three times more per task. What do you check?

### English — Interview Answer
I inspect traces for increased tool calls, loops, retries, larger context, bigger tool outputs, model routing changes, and cache-hit changes.

Then I add or tighten budgets and step limits if required.

### Hinglish
Trace mein compare karunga:

- Steps increased?
- Tool calls increased?
- Retries increased?
- Context larger?
- Model changed?
- Cache miss increased?

Root cause identify karke fix karunga.

---

## 94. Response times doubled overnight. What do you do?

### English — Interview Answer
I identify which component became slow: model provider, retrieval, database, external tool, or application code.

Then I check traffic, rate limits, output length, provider incidents, and recent deployments.

### Hinglish
Latency ko component-wise break karunga:

**API → Retrieval → Tool → LLM → Post-processing**

Jis stage ka latency increase hua hai, wahi root cause investigation ka starting point hoga.

---

## 95. A prompt change improves quality but doubles cost. Do you ship it?

### English — Interview Answer
Not immediately. I quantify the quality improvement and determine why cost increased.

I would try to preserve the quality gain using caching, shorter context, better retrieval, or a cheaper model for part of the workflow.

If the quality improvement justifies the cost, I would deploy gradually and monitor both metrics.

### Hinglish
Sirf quality improve hui isliye blindly ship nahi karunga.

**Business value vs extra cost** compare karunga and optimization options try karunga.

---

## 96. Users say the assistant is making things up. How do you respond?

### English — Interview Answer
I collect real examples and classify the failures into retrieval failures, unsupported generation, stale documents, or incorrect tool results.

Then I measure faithfulness, improve retrieval and grounding, strengthen "I don't know" behavior, and add those examples to the evaluation suite.

### Hinglish
User complaint ko directly prompt problem nahi maanunga.

Pehle examples collect karke classify karunga:

**retrieval miss / unsupported answer / stale data / tool error**

Then root cause fix + regression test.

---

# Module 9 — Your Projects / Project Defense

## 97. Walk me through a project you built.

### English — Interview Answer — Personalized Template
One project I would discuss is my **Enterprise IT Support Agentic RAG Copilot**.

The problem was to build an AI assistant that can help users solve IT-support questions using enterprise knowledge and tools.

The system uses technologies such as **Python, LangGraph, LangChain, FastAPI, Pinecone, Groq, Hugging Face, Tavily, Docker, and Render**.

The architecture follows a retrieval and agentic workflow where the system can retrieve relevant knowledge and use tools when required.

A key design decision was to use an orchestration layer so that the workflow could handle multiple steps rather than simply generating a single LLM response.

If I were presenting this in an interview, I would explain one concrete failure, how I debugged it, and the measurable result rather than only listing technologies.

### Hinglish
Mera project **Enterprise IT Support Agentic RAG Copilot** hai.

Iska goal tha enterprise IT-support queries ko AI ke through solve karna using internal knowledge and tools.

Maine Python, LangChain, LangGraph, FastAPI, Pinecone, Groq, Hugging Face, Tavily, Docker and Render use kiya.

Architecture mein retrieval ke saath agentic workflow hai, jahan system situation ke according next action decide kar sakta hai.

Interview mein main sirf technologies list nahi karunga. Main **problem → architecture → decision → challenge → solution → result** explain karunga.

### Strong Interview Structure
**Problem → Users → Architecture → Why RAG/Agent → Tools → Security → Evaluation → Failure → Result → Future improvement**

---

## 98. Why did you use RAG, an agent, or fine-tuning instead of something simpler?

### English — Interview Answer
I would justify each technology based on a measurable problem.

For changing or private enterprise knowledge, RAG is preferable because the knowledge can be updated without retraining the model.

For dynamic tasks where the next action depends on the current result, an agent is useful.

I would use fine-tuning only if prompting and RAG were insufficient for a repeated behavior or specialized format.

### Hinglish
Technology selection ka answer "because it is modern" nahi hona chahiye.

**RAG → private/changing knowledge**

**Agent → dynamic multi-step action**

**Fine-tuning → specialized behavior/format**

And ideally I should show what simpler approach I tried first and why it was insufficient.

---

## 99. What would break first if your project had 100x traffic?

### English — Interview Answer
I would first estimate traffic and identify likely bottlenecks.

For an agentic RAG system, possible bottlenecks include LLM rate limits, vector database throughput, database connections, external tool limits, latency, and model cost.

I would address them with caching, horizontal scaling, queues, connection pooling, request limits, cheaper model routing, and asynchronous processing.

### Hinglish
100x traffic par main blindly servers increase nahi karunga.

Pehle bottleneck identify karunga:

**LLM rate limit? Vector DB? Database? Tool API? Cost? Latency?**

Then appropriate solution—caching, scaling, queues, batching, connection pooling, model routing—apply karunga.

---

## 100. How do you keep up with AI without chasing hype?

### English — Interview Answer
I follow a repeatable process.

First, I follow primary sources such as official documentation and research papers. Then I test new models and tools on my own evaluation dataset and compare quality, cost, latency, reliability, and security.

I adopt a technology only when it solves a real problem better than the current solution.

### Hinglish
Main har new AI tool ko blindly follow nahi karunga.

Mera approach:

**Learn → Build a small POC → Evaluate → Compare → Measure cost/latency → Adopt if useful**

For example, if a new agent framework comes out, I would compare it with my current LangGraph/workflow approach before replacing anything.

---

# Rapid-Fire Interview Revision

## LLM

- LLM → next-token prediction.
- Token → unit processed by the model.
- Context window → maximum request context.
- Temperature → output randomness.
- Hallucination → plausible but unsupported generation.
- Reasoning model → useful for complex multi-step tasks.

## Prompt Engineering

- System prompt → application-level behavior/instructions.
- Few-shot → examples to demonstrate desired behavior.
- Prompt versioning → prompts treated like code.
- Prompt injection → untrusted content attempting to influence instructions.
- Prompt caching → reuse stable prompt portions where supported.

## RAG

- RAG → retrieve external knowledge before generation.
- Embedding → numerical semantic representation.
- Vector search → semantic similarity search.
- Hybrid search → keyword + semantic search.
- Reranker → second-stage relevance scoring.
- Grounding → answer based on retrieved evidence.
- RAG evaluation → retrieval + generation + end-to-end.

## Agents

- Agent → model-driven action loop.
- ReAct → decide/act/observe loop.
- LangGraph → stateful graph orchestration.
- MCP → standard protocol for exposing tools/resources/prompts.
- HITL → human approval for sensitive actions.
- Context engineering → selecting the right context at each step.
- Agent eval → task success + tool use + path + cost + safety.

## Production

- Streaming → incremental response delivery.
- Model gateway → unified multi-provider layer.
- Semantic cache → reuse semantically similar results.
- Canary → gradual rollout.
- Observability → logs + metrics + traces.
- Failover → backup provider/model.

---

# Interview Answer Frameworks

## Concept Question

Use:

> "In simple terms, X means ____. It works by ____. I would use it when ____. The main trade-off is ____."

### Example
> "RAG means Retrieval-Augmented Generation. It first retrieves relevant external information and then gives that information to the LLM to generate a grounded answer. I use it for private or changing knowledge. The main trade-off is additional retrieval latency and system complexity."

---

## Scenario Question

Use:

> "First I would understand the requirement. Then I would measure the current behavior, isolate the failure, test the simplest fix, evaluate the impact, and deploy gradually."

---

## Debugging Question

Use:

> "I would not guess the root cause. I would start with traces and metrics, identify which component changed, reproduce the issue, isolate the failing stage, fix it, and add the failure case to the regression suite."

---

## System Design Question

Use:

> "First I would clarify functional and non-functional requirements. Then I would estimate traffic and cost. I would start with the simplest architecture, then add components only when required. Finally, I would cover security, failure handling, evaluation, monitoring, and trade-offs."

---

## Project Defense Question

Use:

> "The problem was ____. The users were ____. I initially considered ____. I selected ____ because ____. The architecture was ____. The biggest challenge was ____. I solved it by ____. The result was ____. If I had more time, I would improve ____."

---

# 30-Second AI Engineer Introduction

### English

> "I am a Computer Science graduate specializing in AI and Machine Learning, with hands-on experience in Python, SQL, machine learning, Generative AI, RAG, LangChain, LangGraph, FastAPI, and MCP. I have built projects around prediction systems, analytics, and an Enterprise IT Support Agentic RAG Copilot. My current focus is on building reliable production-oriented AI systems, especially RAG and agentic workflows. I am particularly interested in AI Engineer and GenAI Engineer roles where I can combine software engineering with LLM-based application development."

### Hinglish

> "Main Computer Science graduate hoon with AI and ML specialization. Mera technical focus Python, SQL, Machine Learning, Generative AI, RAG, LangChain, LangGraph, FastAPI aur MCP par hai. Maine ML aur analytics projects ke saath Enterprise IT Support Agentic RAG Copilot bhi build kiya hai. Abhi mera focus reliable aur production-oriented AI applications build karne par hai, especially RAG aur agentic workflows. Main AI Engineer aur GenAI Engineer roles ke liye prepare kar raha hoon."

---

# Final Interview Checklist

Before an AI Engineer interview, make sure you can explain:

- [ ] LLM fundamentals
- [ ] Tokens and context windows
- [ ] Temperature and model selection
- [ ] Hallucination
- [ ] Tool calling
- [ ] Structured output
- [ ] Prompt engineering
- [ ] Prompt injection
- [ ] RAG architecture
- [ ] Chunking
- [ ] Embeddings
- [ ] Vector databases
- [ ] Hybrid search
- [ ] Reranking
- [ ] RAG evaluation
- [ ] Agent architecture
- [ ] ReAct
- [ ] LangGraph
- [ ] MCP
- [ ] Memory
- [ ] Context engineering
- [ ] Human-in-the-loop
- [ ] Agent evaluation
- [ ] Agent security
- [ ] Docker/API deployment
- [ ] Monitoring and observability
- [ ] LLM cost optimization
- [ ] Model gateway/fallback
- [ ] Fine-tuning
- [ ] LoRA/QLoRA
- [ ] System design
- [ ] Debugging
- [ ] Your own project architecture
- [ ] Why you selected each technology

---

# Best Practice for Your Preparation

Don't memorize all 100 answers word-for-word.

For each question:

1. Read the English answer.
2. Understand the concept.
3. Explain it in Hinglish without looking.
4. Give one example from your own project.
5. Mention one trade-off.
6. Practice the answer aloud.
7. Ask a follow-up question to yourself.

The goal is not to sound like you memorized an answer. The goal is to sound like you **understand the system and can defend your engineering decisions**.

---

## Source

This README is based on the **100 Days of AI Engineering — Interview Prep** page, which organizes the interview preparation into concept, scenario, debugging, design, and project-defense questions.

Source:
https://ai-engineer-roadmap-2026.vercel.app/100-days/interview-prep/



# Resume-Based Interview Questions — Md Arif Raza

> This section is based directly on the uploaded resume. The interviewer can ask questions from **almost every technology, metric, project, internship, and claim written on the resume**.

## 1. Resume Walkthrough / Introduction

### Q1. Tell me about yourself.

**English — Interview Answer**

> "I am an AI/ML Engineer with hands-on internship experience in AI applications. My experience covers Python, machine learning, deep learning, Generative AI, RAG, LangChain, LangGraph, FastAPI, Docker, and AWS. During my internships, I worked on RAG chatbots, machine-learning workflows, FastAPI APIs, and model improvement. I have also built an Enterprise IT Support Agentic RAG Copilot using LangGraph, LangChain, Pinecone, Groq, FastAPI, and Docker. Currently, I am looking for an AI/ML or GenAI role where I can build reliable AI solutions for real-world applications."

**Hinglish**

> "Main AI/ML Engineer hoon aur mujhe AI applications build karne ka hands-on internship experience hai. Mera focus Python, Machine Learning, Deep Learning, Generative AI, RAG, LangChain, LangGraph, FastAPI aur Docker par hai. Maine internships mein RAG chatbot, ML models aur FastAPI applications par kaam kiya hai. Mera major project Enterprise IT Support Agentic RAG Copilot hai, jisme LangGraph, LangChain, Pinecone, Groq, FastAPI aur Docker use kiya. Ab main AI/ML ya GenAI role mein production-oriented AI applications build karna chahta hoon."

---

## 2. Questions From Your Professional Summary

Your resume says you have **9 months of hands-on internship experience** and have built AI applications. fileciteturn0file0L6-L10

### Q2. What kind of AI applications have you built?

**English**

> "I have worked on RAG-based chatbots, agentic RAG workflows, machine-learning prediction systems, and deep-learning image classification applications. My recent focus has been on production-oriented GenAI applications using LangChain, LangGraph, FastAPI, vector databases, and Docker."

**Hinglish**

> "Maine RAG chatbot, Agentic RAG system, ML prediction systems aur CNN-based image classification application build kiye hain. Recently mera major focus GenAI, RAG aur Agentic AI applications par raha hai."

### Q3. What do you mean by a "reliable AI solution"?

**English**

> "By reliable, I mean the system should not only generate an answer but should also handle failures, use grounded information, validate outputs, enforce permissions, provide predictable APIs, and be observable in production."

**Hinglish**

> "Reliable AI ka matlab sirf correct answer generate karna nahi hai. System ko failure handling, grounding, validation, security, monitoring aur predictable behavior bhi handle karna chahiye."

---

# 3. Technical Skills — Questions Interviewers Can Pick

Your resume lists Python, SQL, ML, deep learning, GenAI, agentic AI, evaluation, FastAPI, Docker, MLOps, databases and AWS. fileciteturn0file0L11-L21

## Python

### Q4. Why is Python widely used in AI/ML?

**English**

> "Python has a strong ecosystem for data science, machine learning, deep learning and AI application development. Libraries such as NumPy, Pandas, Scikit-learn, TensorFlow, PyTorch and Hugging Face reduce development effort."

**Hinglish**

> "Python ka AI/ML ecosystem bahut strong hai. NumPy, Pandas, Scikit-learn, TensorFlow, PyTorch aur Hugging Face jaise libraries development ko fast banati hain."

### Q5. What Python concepts are important for AI engineering?

Be ready for:
- List vs tuple
- Dictionary
- Set
- List comprehension
- Functions
- Lambda
- Exception handling
- OOP
- Decorators
- Generators
- Iterators
- File handling
- Virtual environments
- Async programming
- Type hints

---

# 4. Machine Learning Questions

Your resume mentions Regression, Classification, Clustering, Feature Engineering, Model Evaluation and XGBoost. fileciteturn0file0L12-L14

### Q6. Explain the difference between regression and classification.

**English**

> "Regression predicts a continuous numerical value, while classification predicts a discrete class or category."

**Hinglish**

> "Regression continuous value predict karta hai, jaise house price. Classification category predict karta hai, jaise disease/no disease."

### Q7. What is feature engineering?

**English**

> "Feature engineering means transforming or creating input features so that the model can learn the underlying pattern more effectively."

**Hinglish**

> "Feature engineering ka matlab raw data ko useful model features mein transform ya create karna hai."

### Q8. How do you handle missing values?

Be ready to explain:
- Mean/median/mode imputation
- KNN imputation
- Missing indicators
- Dropping rows/columns
- Domain-based imputation

### Q9. What is overfitting?

**English**

> "Overfitting occurs when a model learns the training data too closely, including noise, and therefore performs poorly on unseen data."

**Hinglish**

> "Overfitting mein model training data ko bahut achhe se learn kar leta hai but new/unseen data par poor perform karta hai."

### Q10. How do you prevent overfitting?

Expected topics:
- Cross-validation
- Regularization
- Feature selection
- Early stopping
- Dropout
- Data augmentation
- More data
- Hyperparameter tuning

### Q11. Why would you use XGBoost?

**English**

> "XGBoost is a powerful gradient-boosting algorithm that often performs very well on structured/tabular data. It supports regularization and handles nonlinear relationships effectively."

**Hinglish**

> "XGBoost tabular data par strong performance deta hai. Ye boosting approach use karta hai aur nonlinear relationships ko effectively learn kar sakta hai."

---

# 5. Model Evaluation Questions

Your resume explicitly mentions Model Evaluation and reports accuracy improvements. fileciteturn0file0L13-L14

### Q12. Which metrics do you use for classification?

Be ready for:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion matrix

### Q13. When is accuracy misleading?

**English**

> "Accuracy can be misleading when classes are imbalanced. For example, if 95% of samples belong to one class, predicting the majority class can give 95% accuracy while completely failing on the minority class."

**Hinglish**

> "Imbalanced dataset mein accuracy misleading ho sakti hai. Minority class important ho to precision, recall aur F1-score better metrics ho sakte hain."

### Q14. Your resume says you improved accuracy from 82% to 89%. How did you do it?

**Important personalized answer**

**English**

> "I improved the existing model from 82% to 89% by focusing on feature engineering and hyperparameter tuning. In an interview, I would explain which features were changed or created, which hyperparameters were tuned, what validation strategy I used, and whether the improvement was consistent on unseen validation or test data."

**Hinglish**

> "Maine accuracy 82% se 89% improve karne ke liye mainly feature engineering aur hyperparameter tuning use ki. Interview mein main explain karunga ki kaunse features improve kiye, kaunse hyperparameters tune kiye aur improvement unseen validation/test data par bhi consistent thi ya nahi."

> **Important:** Resume mein exact feature names aur exact hyperparameters mention nahi hain. Interview mein jo actually kiya hai wahi explain karna.

---

# 6. Deep Learning / NLP Questions

Your resume mentions TensorFlow, Keras, PyTorch, CNN, LSTM, Transformers and Hugging Face. fileciteturn0file0L15-L15

### Q15. Why do we use CNN for image classification?

**English**

> "CNNs are designed to learn spatial patterns from images. Convolution layers can detect local features such as edges, textures and shapes, which can then be combined into higher-level representations."

**Hinglish**

> "CNN image ke spatial patterns learn karta hai. Starting layers edges/textures jaise features detect karti hain aur deeper layers higher-level patterns learn karti hain."

### Q16. What is LSTM and why was it introduced?

**English**

> "LSTM is a type of recurrent neural network designed to handle long-term dependencies better than a basic RNN. It uses gates to control what information should be retained, updated, or forgotten."

**Hinglish**

> "LSTM RNN ka improved version hai jo long-term dependencies better handle karta hai. Isme gates hote hain jo decide karte hain ki information ko retain, update ya forget karna hai."

### Q17. Why are Transformers important?

**English**

> "Transformers use attention mechanisms to model relationships between tokens and can process sequence information more efficiently in parallel than traditional recurrent architectures."

**Hinglish**

> "Transformer attention mechanism use karta hai jisse tokens ke relationships effectively capture hote hain. RNN ke comparison mein training parallelization better hoti hai."

### Q18. What is Hugging Face?

**English**

> "Hugging Face provides models, datasets, libraries and tooling for NLP, multimodal AI and modern machine-learning workflows."

**Hinglish**

> "Hugging Face ek ecosystem hai jahan pretrained models, datasets aur AI tooling available hai."

---

# 7. Generative AI Questions

Your resume explicitly lists LLMs, Prompt Engineering, RAG, Embeddings, Vector Search, Structured Outputs and Function Calling. fileciteturn0file0L16-L17

### Q19. What is RAG?

**English**

> "RAG stands for Retrieval-Augmented Generation. Instead of relying only on the model's internal knowledge, the application retrieves relevant external information and provides it to the LLM as context before generating the answer."

**Hinglish**

> "RAG mein pehle relevant information retrieve hoti hai aur phir LLM us context ke basis par answer generate karta hai. Isse private aur changing knowledge ke saath applications build kar sakte hain."

### Q20. What are embeddings?

**English**

> "Embeddings are numerical vector representations of data, commonly text, where semantically related items tend to have similar vector representations."

**Hinglish**

> "Embedding text ko numerical vector mein represent karta hai, jahan similar meaning wale texts generally vector space mein close hote hain."

### Q21. What is vector search?

**English**

> "Vector search finds records whose embeddings are most similar to the query embedding using a similarity measure such as cosine similarity."

**Hinglish**

> "Query ka embedding banake vector database mein similar embeddings search kiye jaate hain."

### Q22. What is function calling?

**English**

> "Function calling allows an LLM to produce structured arguments for a predefined application function or tool. The application executes the function and can send the result back to the model."

**Hinglish**

> "Function calling mein LLM decide karta hai ki kaunsa predefined function/tool call karna hai aur structured arguments generate karta hai. Actual function execution application karti hai."

### Q23. Why Pydantic for structured outputs?

**English**

> "Pydantic lets us define typed schemas and validate structured data. It helps make LLM outputs easier and safer to consume programmatically."

**Hinglish**

> "Pydantic schema define aur validation provide karta hai, isliye LLM ka structured output application mein reliably use karna easier hota hai."

---

# 8. Agentic AI / LangChain / LangGraph / MCP

Your resume specifically mentions LangChain, LangGraph, AI Agents, MCP, RAG Evaluation and LLM Evaluation. fileciteturn0file0L18-L18

### Q24. What is the difference between LangChain and LangGraph?

**English**

> "LangChain provides components and abstractions for building LLM applications, while LangGraph focuses on stateful workflow and agent orchestration using graph-based execution."

**Hinglish**

> "LangChain LLM application ke components provide karta hai. LangGraph complex, stateful and agentic workflows ko graph ke through orchestrate karne mein useful hai."

### Q25. Why did you use LangGraph in your project?

**English**

> "I used LangGraph because the project needed conditional routing, evidence grading, query rewriting and retry handling. A graph structure made those states and transitions explicit."

**Hinglish**

> "Mere project mein query routing, evidence grading, query rewriting aur retry handling tha. LangGraph ne in conditional states ko structured graph workflow mein manage karna easier banaya."

### Q26. What is MCP?

**English**

> "MCP, or Model Context Protocol, is a protocol for connecting AI applications with external tools, resources and prompts through a standardized interface."

**Hinglish**

> "MCP ek standard protocol hai jo AI applications ko external tools, resources aur prompts ke saath standardized way mein connect karne mein help karta hai."

### Q27. What is an AI agent?

**English**

> "An AI agent is a system where an LLM can decide the next action, use tools, observe results, and continue until a goal is reached or a stopping condition is met."

**Hinglish**

> "Agent mein LLM situation ke according next action decide kar sakta hai, tool use karta hai, result observe karta hai aur phir next step decide karta hai."

---

# 9. FastAPI / Flask / REST API

Your resume lists FastAPI and Flask and specifically says you created FastAPI endpoints. fileciteturn0file0L19-L20

### Q28. Why FastAPI for AI applications?

**English**

> "FastAPI provides a lightweight API framework with automatic OpenAPI documentation, request validation through type hints/Pydantic, and good support for asynchronous applications."

**Hinglish**

> "FastAPI AI applications ke liye useful hai because API development simple hai, automatic documentation milti hai, validation easy hai aur async workloads support karta hai."

### Q29. FastAPI vs Flask?

**English**

> "Both are Python web frameworks. FastAPI is particularly convenient for typed API development, validation, automatic OpenAPI documentation and async support. Flask is lightweight and flexible and has a very mature ecosystem."

**Hinglish**

> "FastAPI typed APIs, validation aur automatic docs ke liye convenient hai. Flask lightweight and flexible hai."

### Q30. What is REST API?

**English**

> "REST is an architectural style for designing web APIs around resources and standard HTTP methods such as GET, POST, PUT/PATCH and DELETE."

**Hinglish**

> "REST API resources ke around API design karta hai aur HTTP methods jaise GET, POST, PUT/PATCH, DELETE use karta hai."

### Q31. How did you keep your application response time below 2 seconds?

Your resume claims this for the CodeTechie internship. fileciteturn0file0L23-L28

**English**

> "I would break the total latency into API processing, retrieval, model generation, and any external calls. Then I would optimize the bottleneck using techniques such as efficient retrieval, smaller context, faster model calls, caching, or reducing unnecessary processing."

**Hinglish**

> "Response time optimize karne ke liye main latency ko component-wise break karunga—API, retrieval, LLM aur external calls. Phir actual bottleneck ko optimize karunga."

> **Important:** Resume does not specify the exact optimization responsible for the <2 second figure. Don't invent one in an interview.

---

# 10. Docker / Git / CI/CD / MLOps

Your resume lists Docker, Git/GitHub, GitHub Actions, MLflow and deployment-related technologies. fileciteturn0file0L19-L20

### Q32. Why Dockerize an AI application?

**English**

> "Docker packages the application and its dependencies into a reproducible environment. This reduces environment-related issues and makes deployment more consistent."

**Hinglish**

> "Docker application aur dependencies ko ek reproducible container environment mein package karta hai, jisse 'works on my machine' problems reduce hoti hain."

### Q33. Docker image vs container?

**English**

> "An image is the packaged template containing the application and dependencies. A container is a running instance of that image."

**Hinglish**

> "Image blueprint/package hai. Container us image ka running instance hai."

### Q34. What is CI/CD?

**English**

> "CI/CD automates parts of the software delivery lifecycle. Continuous Integration validates changes through automated builds and tests, while Continuous Delivery or Deployment automates reliable release processes."

**Hinglish**

> "CI/CD code changes ko automatically build, test aur deployment pipeline ke through process karne mein help karta hai."

### Q35. What is MLflow?

**English**

> "MLflow is a platform for managing parts of the machine-learning lifecycle, including experiment tracking, model packaging and model management."

**Hinglish**

> "MLflow experiments, metrics, models aur ML lifecycle ko manage karne ke liye useful platform hai."

---

# 11. Databases / Cloud Questions

Your resume lists MySQL, PostgreSQL, SQLite, Redis and AWS. fileciteturn0file0L21-L21

### Q36. MySQL vs PostgreSQL?

Be ready to discuss:
- SQL support
- Data types
- Extensions
- JSON capabilities
- Scalability
- Ecosystem
- Use cases

### Q37. Why use Redis?

**English**

> "Redis is an in-memory data store commonly used for caching, sessions, rate limiting, queues, and other low-latency use cases."

**Hinglish**

> "Redis fast in-memory store hai. Caching, sessions, rate limiting aur queues jaise use cases mein useful hai."

### Q38. Where can AWS fit in an AI application?

Be ready to discuss:
- Compute
- Object storage
- Databases
- Networking
- IAM
- Monitoring
- Container deployment
- Managed AI/ML services

---

# 12. CodeTechie Internship — High-Priority Questions

Your resume says you built a RAG chatbot for 500+ documents using LangChain, Pinecone and Groq, achieved around 90% relevant responses in manual testing, created 4 FastAPI endpoints, Dockerized models, kept response time below 2 seconds, and improved an existing model from 82% to 89%. fileciteturn0file0L22-L28

## Q39. Explain your CodeTechie RAG chatbot architecture.

**English**

> "The application receives a user query, processes it for retrieval, searches the indexed document knowledge base using Pinecone, provides the relevant context to the Groq-hosted LLM workflow, and returns the generated answer through the API. LangChain handled the application components and orchestration."

**Hinglish**

> "User query aati hai, system relevant documents retrieve karta hai using Pinecone, retrieved context LLM workflow ko diya jata hai, aur final answer API ke through return hota hai. LangChain ne components/orchestration ko connect karne mein help ki."

## Q40. Why Pinecone?

**English**

> "Pinecone is a managed vector database/service designed for vector similarity search. It reduces the operational burden of managing the vector infrastructure."

**Hinglish**

> "Pinecone managed vector database/service hai, isliye vector search infrastructure ko khud manage karne ka burden reduce hota hai."

## Q41. Why Groq?

**English**

> "Groq can be useful when low-latency inference is important. In an application, I would still evaluate the model and provider based on quality, latency, cost, reliability, and availability."

**Hinglish**

> "Groq low-latency inference ke liye useful ho sakta hai. But provider select karte waqt quality, latency, cost and reliability compare karna chahiye."

## Q42. How did you calculate the "90% relevant responses"?

**Important**

Your resume says around 90% responses were found relevant during **manual testing**. fileciteturn0file0L23-L25

**English**

> "It was based on manual testing, where responses were checked for relevance against the user queries. I would be careful not to present this as a statistically rigorous benchmark unless I have a fixed test dataset and evaluation methodology."

**Hinglish**

> "Ye manual testing based figure tha. Isko formal benchmark nahi bolunga jab tak fixed dataset, evaluation criteria aur repeatable methodology define na ho."

### Likely Follow-ups
- How many questions did you test?
- What was your relevance criterion?
- Did you test unanswerable questions?
- Did you measure faithfulness?
- Did you compare different chunk sizes?
- Which embedding model did you use?
- What was the top-k?
- Did you use reranking?
- How did you handle hallucinations?
- What were the biggest failure cases?

---

# 13. Algonive Internship — High-Priority Questions

Your resume says you cleaned/explored a 20K+ record dataset, reduced missing and duplicate values by 95%, trained and compared three ML models, achieved 87% accuracy, and worked on two live projects. fileciteturn0file0L29-L33

## Q43. How did you reduce missing and duplicate values by 95%?

**English**

> "I first profiled the dataset to identify missing-value and duplicate patterns. Then I applied appropriate cleaning rules, such as removing true duplicates and imputing missing values where justified. The exact 95% figure should be supported by the before-and-after counts."

**Hinglish**

> "Pehle dataset profiling kiya, missing aur duplicate patterns identify kiye, phir appropriate cleaning/imputation rules apply kiye. 95% claim ko before-vs-after counts se support karna chahiye."

## Q44. Which three ML models did you compare?

**Important**

The resume says three models but does **not name them**. fileciteturn0file0L30-L32

Prepare the exact models you actually used. Do not invent model names.

## Q45. Why was one model better than the others?

Be ready to explain:
- Dataset characteristics
- Feature types
- Bias/variance
- Hyperparameters
- Cross-validation
- Evaluation metric

## Q46. What does 87% accuracy actually tell you?

Explain:
- Dataset balance
- Confusion matrix
- Precision/recall/F1
- Test-set methodology
- Whether 87% generalizes

---

# 14. Enterprise IT Support Agentic RAG Copilot — VERY HIGH PRIORITY

Your resume says this project targets a 3,000-employee enterprise scenario and uses LangGraph for query routing, evidence grading and grounded response generation. It also uses Pinecone, Tavily web fallback, query rewriting, retry handling across four document formats, FastAPI, Docker and Render. fileciteturn0file0L34-L41

## Q47. Explain your project end-to-end.

**English — Strong Answer**

> "My Enterprise IT Support Agentic RAG Copilot is designed for an enterprise IT-support scenario. The system receives a user query and uses a LangGraph-based workflow to route the query, retrieve relevant enterprise knowledge through Pinecone, grade the retrieved evidence, and generate a grounded response. If retrieval is insufficient, the workflow can rewrite the query and retry. I also implemented Tavily as a web fallback for cases where internal knowledge is insufficient. The backend exposes FastAPI endpoints, and the application is containerized with Docker and deployed on Render."

**Hinglish**

> "Mera Enterprise IT Support Agentic RAG Copilot enterprise IT-support scenario ke liye designed hai. User query aati hai, LangGraph workflow query ko route karta hai, Pinecone se relevant knowledge retrieve hoti hai, evidence grade hota hai aur grounded response generate hota hai. Agar retrieval weak ho, query rewrite karke retry kiya ja sakta hai. Internal knowledge insufficient hone par Tavily web fallback use kiya gaya hai. Backend FastAPI par hai, Docker se containerize kiya hai aur Render par deploy kiya hai."

---

## Q48. Why did you use Agentic RAG instead of normal RAG?

**English**

> "Normal RAG generally follows a fixed retrieve-and-generate path. My use case needed conditional behavior such as query routing, evidence grading, query rewriting, retry handling, and web fallback. Agentic orchestration made those decisions explicit."

**Hinglish**

> "Normal RAG mein mostly fixed retrieve → generate flow hota hai. Mere project mein query routing, evidence grading, query rewriting, retries aur web fallback required tha, isliye agentic workflow useful tha."

---

## Q49. Explain your LangGraph workflow.

Be ready to draw something like:

```text
User Query
    ↓
Query Router
    ↓
Retriever
    ↓
Evidence Grader
    ↓
 ┌───────────────┐
 │ Evidence Good?│
 └───────┬───────┘
     Yes │ No
         │
         ↓
   Grounded Answer
         │
         └────── No → Query Rewrite → Retry Retrieval
                              ↓
                         Web Fallback
```

### Hinglish Explanation

> "Graph ke andar har node ek specific responsibility handle karta hai. Conditional edges decide karti hain ki next node kaunsa execute hoga."

---

## Q50. What is evidence grading?

**English**

> "Evidence grading checks whether retrieved documents contain information relevant and sufficient for answering the user's question. If evidence is weak, the workflow can take a recovery path rather than immediately generating an answer."

**Hinglish**

> "Evidence grading check karta hai ki retrieved documents actually question ko answer karne ke liye relevant aur sufficient hain ya nahi."

---

## Q51. Why did you add query rewriting?

**English**

> "A user's original query may not be ideal for retrieval. Query rewriting transforms it into a better retrieval-oriented query when the first retrieval attempt is insufficient."

**Hinglish**

> "User ki query retrieval ke liye optimal nahi ho sakti. Agar first retrieval weak ho, query rewrite karke better search kiya ja sakta hai."

---

## Q52. Why Tavily web fallback?

**English**

> "The internal enterprise knowledge base may not contain every piece of information. A web fallback can provide additional information when the internal retrieval path is insufficient, but it should be controlled because external sources introduce freshness, trust, and security considerations."

**Hinglish**

> "Internal knowledge base mein har information available nahi hogi. Isliye web fallback useful hai. But external information ko blindly trust nahi karna chahiye; source quality and security check important hai."

---

## Q53. Why Pinecone?

**English**

> "I used Pinecone for vector retrieval of enterprise knowledge. It provides a managed vector search layer suitable for semantic retrieval."

**Hinglish**

> "Pinecone semantic/vector retrieval ke liye use kiya, especially enterprise knowledge search ke liye."

---

## Q54. Why FastAPI?

**English**

> "FastAPI provides the API layer for serving the AI workflow. It gives request validation, automatic API documentation, and a clean interface for integrating the AI backend with clients."

**Hinglish**

> "FastAPI AI workflow ko API ke form mein expose karne ke liye use kiya."

---

## Q55. Why Docker?

**English**

> "Docker packages the application and its dependencies so the same environment can be used during development and deployment."

**Hinglish**

> "Docker se application aur dependencies ek consistent environment mein package ho gayi."

---

## Q56. Why Render?

**English**

> "Render provides a straightforward deployment platform for containerized web applications. For a project deployment, it simplifies getting the Dockerized backend accessible online."

**Hinglish**

> "Render Dockerized application ko deploy karne ke liye straightforward platform provide karta hai."

---

# 15. Plant Disease Prediction — Questions

Your resume says you trained a CNN with TensorFlow/Keras to classify 38 plant diseases, used data augmentation, created a Streamlit application, and Dockerized it. fileciteturn0file0L42-L47

## Q57. Explain your Plant Disease Prediction project.

**English**

> "I built a CNN-based image classification system to identify 38 plant diseases from leaf images. I used TensorFlow and Keras for model training and data augmentation to improve generalization. I then created a Streamlit application where users can upload a leaf image and receive a prediction. I packaged the application with Docker."

**Hinglish**

> "Maine CNN-based image classification system banaya jo leaf images se 38 plant diseases identify karta hai. TensorFlow/Keras use kiya, data augmentation use kiya aur Streamlit UI banaya. Application ko Dockerize bhi kiya."

## Q58. Why data augmentation?

**English**

> "Data augmentation creates realistic variations of training images, such as transformations, to improve model generalization and reduce overfitting."

**Hinglish**

> "Data augmentation training images ke variations create karta hai, jisse model unseen images par better generalize kar sakta hai."

## Q59. How would you evaluate this classifier?

Be ready for:
- Accuracy
- Precision
- Recall
- F1
- Confusion matrix
- Per-class performance
- Validation/test split
- Class imbalance

## Q60. What happens if the uploaded image is not a plant leaf?

**Strong system-design answer**

> "I would add an input validation or out-of-distribution detection layer so the application does not confidently classify arbitrary images as one of the 38 diseases."

**Hinglish**

> "Agar random image upload ho, model ko forcefully 38 diseases mein se ek predict nahi karna chahiye. Input validation ya OOD detection add karna better hoga."

---

# 16. Travel Recommendation System — Questions

Your resume says you built a recommendation system using Python, Scikit-learn, Flask, Pandas and NumPy, recommending destinations based on user preferences. fileciteturn0file0L48-L52

## Q61. How does your recommendation system work?

**English**

> "The system takes user preferences, processes the available travel data, and uses the recommendation logic to rank or select destinations that best match those preferences. Flask provides the application interface, while Pandas, NumPy and Scikit-learn support data processing and recommendation logic."

**Hinglish**

> "User preferences ko input ke form mein liya, travel data preprocess kiya aur preferences ke basis par suitable destinations recommend kiye. Flask application interface ke liye use hua."

## Q62. What recommendation approaches do you know?

Be ready for:
- Content-based filtering
- Collaborative filtering
- Hybrid recommendation
- Similarity-based recommendation
- Cold-start problem

## Q63. What is the cold-start problem?

**English**

> "Cold start occurs when there is insufficient information about a new user or new item to make reliable recommendations."

**Hinglish**

> "New user ya new item ke baare mein data nahi hota, isliye recommendation difficult hoti hai—that is the cold-start problem."

---

# 17. Education / Certification Questions

Your resume states B.E. in Computer Science and Engineering from Savitribai Phule Pune University, CGPA 7.74/10, and Full Stack Data Science & Generative AI Certification from NareshIT. fileciteturn0file0L53-L58

### Q64. Why did you move toward AI/ML?

**English — Suggested Answer**

> "During my computer science studies, I became particularly interested in machine learning and intelligent applications. I enjoyed both the mathematical/modeling side and the engineering side of deploying applications, which led me toward AI/ML and Generative AI."

**Hinglish**

> "Computer Science ke during mujhe ML aur intelligent applications mein interest develop hua. Mujhe modeling ke saath software engineering side bhi interesting lagi, isliye main AI/ML aur GenAI ki taraf move hua."

### Q65. What did you learn at NareshIT?

Prepare to discuss only the technologies you actually studied and can explain.

Given your resume, prioritize:
- Python
- Machine Learning
- Deep Learning
- Generative AI
- RAG
- LangChain
- LangGraph
- FastAPI
- Agentic AI
- Evaluation

---

# 18. Research Publication Questions

Your resume lists a research publication titled **"Plant Identification Using Deep Learning"** in IJIRSET, April 2025. fileciteturn0file0L56-L59

## Q66. Explain your research paper.

Prepare:
1. Problem statement
2. Dataset
3. Preprocessing
4. Model architecture
5. Training
6. Evaluation
7. Results
8. Limitations
9. Your contribution

### Important
The uploaded resume only gives the paper title and publication information. It does not contain the research methodology or results. So prepare your exact paper details separately and do not invent them.

---

# 19. Resume Cross-Questioning — Very Important

Interviewers often connect two things written on the resume.

### Q67. You know both traditional ML and GenAI. Which area do you prefer?

**English**

> "My strongest current interest is Generative AI and AI engineering, especially RAG and agentic systems. However, my ML and data-science foundation helps me understand evaluation, data quality, feature engineering and model behavior."

**Hinglish**

> "Mera current strong interest GenAI aur AI Engineering mein hai, especially RAG aur Agentic AI. Lekin traditional ML ki foundation mujhe data, evaluation aur model behavior samajhne mein help karti hai."

### Q68. Why do you list so many technologies?

**Strong Answer**

> "I don't consider every technology on the resume equally deep. My strongest areas are Python, ML fundamentals, Generative AI, RAG, LangChain/LangGraph, FastAPI and Docker. The other technologies represent hands-on exposure through projects or learning. I am comfortable being evaluated on the technologies I claim."

### Hinglish

> "Main har technology ko same depth ka claim nahi karta. Mere strongest areas Python, ML fundamentals, GenAI, RAG, LangChain/LangGraph, FastAPI aur Docker hain. Baaki technologies mein project ya learning-level exposure hai."

**This is a very safe and honest answer.**

---

# 20. Resume Red-Flag Questions You Must Prepare

These are numbers/claims an interviewer may challenge:

| Resume Claim | Likely Question |
|---|---|
| 9 months internship | "What exactly did you do during those 9 months?" |
| 90% relevant responses | "How did you calculate 90%?" |
| 500+ documents | "What document types and how were they indexed?" |
| <2 sec response time | "How did you measure it?" |
| 82% → 89% | "What exact changes improved it?" |
| 20K+ records | "What dataset and what columns?" |
| 95% cleaning improvement | "Show before vs after." |
| 3 ML models | "Which three and why?" |
| 87% accuracy | "Which test set and which metric?" |
| 3,000-employee scenario | "Why 3,000? What would happen at 100K?" |
| 4 document formats | "Which four and how did parsing differ?" |
| 38 plant diseases | "Which classes? How balanced?" |
| 3 FastAPI endpoints | "What are the endpoints and HTTP methods?" |
| Docker | "Show me your Dockerfile." |
| Render deployment | "How did deployment work?" |
| MCP | "Explain MCP architecture." |
| RAG Evaluation | "What metrics did you use?" |
| LLM Evaluation | "How does LLM-as-a-Judge work?" |

---

# 21. Top 25 Questions You Should Practice First

If you have limited time, prioritize these:

1. Tell me about yourself.
2. Explain your Enterprise IT Support Agentic RAG Copilot.
3. Why RAG?
4. Why Agentic RAG?
5. Why LangGraph?
6. Explain your LangGraph workflow.
7. What is RAG?
8. Explain chunking and embeddings.
9. Pinecone vs ChromaDB vs Qdrant.
10. What is hybrid search?
11. What is reranking?
12. How do you evaluate RAG?
13. What is hallucination and how do you reduce it?
14. What is prompt injection?
15. What is MCP?
16. MCP vs function calling.
17. Why FastAPI?
18. Why Docker?
19. Explain your CodeTechie RAG chatbot.
20. How did you achieve 90% relevance?
21. How did you improve 82% → 89%?
22. Explain your Plant Disease CNN project.
23. Why data augmentation?
24. Explain your ML internship.
25. What would you improve in your projects?

---

# 22. Questions Interviewer Can Ask From Every Technology on Your Resume

## Python
- OOP?
- Decorators?
- Generators?
- Exception handling?
- Async vs sync?
- Virtual environment?

## SQL
- JOINs?
- GROUP BY?
- HAVING?
- Window functions?
- CTE?
- Subquery?
- Indexing?
- Query optimization?

## Pandas/NumPy
- loc vs iloc?
- merge vs concat?
- groupby?
- vectorization?
- broadcasting?

## Scikit-learn
- Pipeline?
- StandardScaler?
- Train/test split?
- Cross-validation?
- GridSearchCV?
- Feature encoding?

## XGBoost
- Boosting?
- Learning rate?
- Number of estimators?
- Max depth?
- Regularization?

## TensorFlow/Keras/PyTorch
- Forward propagation?
- Backpropagation?
- Loss function?
- Optimizer?
- Batch size?
- Epoch?
- Dropout?

## Transformers
- Attention?
- Self-attention?
- Multi-head attention?
- Positional encoding?
- Encoder vs decoder?

## LLM/RAG
- Token?
- Context window?
- Embedding?
- Vector DB?
- Chunking?
- Reranking?
- Grounding?
- Hallucination?

## LangChain/LangGraph
- Chain?
- Agent?
- State?
- Node?
- Edge?
- Conditional edge?
- Persistence?

## MCP
- Host?
- Client?
- Server?
- Tools?
- Resources?
- Prompts?
- Security?

## FastAPI/Flask
- REST?
- HTTP methods?
- Pydantic?
- Dependency injection?
- Async?
- Middleware?

## Docker
- Image?
- Container?
- Dockerfile?
- Port mapping?
- Volume?
- Environment variables?

## Git/GitHub Actions
- Branch?
- Merge?
- Rebase?
- Pull request?
- CI/CD workflow?
- Secrets?

## Databases
- SQL vs NoSQL?
- Index?
- Transaction?
- ACID?
- Redis?
- PostgreSQL?

## AWS
- EC2?
- S3?
- IAM?
- VPC?
- CloudWatch?
- Containers?
- Deployment?

---

# 23. Final Resume Strategy

Your resume is strongest around:

**Python + ML fundamentals + GenAI/RAG + LangChain/LangGraph + FastAPI + Docker + Agentic AI.**

So for an AI Engineer / GenAI interview, spend the most preparation time on:

```text
Python
   ↓
ML Fundamentals
   ↓
LLM Fundamentals
   ↓
RAG
   ↓
LangChain
   ↓
LangGraph
   ↓
Agents
   ↓
MCP
   ↓
LLM/RAG/Agent Evals
   ↓
FastAPI + Docker
   ↓
AI System Design
   ↓
Your Projects
```

### Golden Rule

**Anything written on your resume is fair game.**

If you cannot explain a technology or number written on the resume, either prepare it properly or be honest about your level of exposure.

For your interviews, don't just memorize definitions. For every resume bullet, prepare:

**What → Why → How → Architecture → Challenge → Solution → Result → Trade-off → What I would improve**

That structure will make your answers sound much more like an AI Engineer and less like a candidate who memorized interview definitions.

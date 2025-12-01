# Simple Architecture Diagrams for Viva

## Diagram 1: High-Level System Flow (30 seconds to draw)

```
┌──────────────┐
│    User      │
│  POST /solve │
└──────┬───────┘
       │
       ▼
┌──────────────────────┐
│   FastAPI Server     │
│   (main.py)          │
│                      │
│  1. Validate secret  │
│  2. Return 200 OK    │
│  3. Spawn bg task    │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│  LangGraph Agent     │
│   (agent.py)         │
│                      │
│  ┌────────────────┐  │
│  │  Agent Loop    │  │
│  │  ┌──────────┐  │  │
│  │  │LLM thinks│  │  │
│  │  └────┬─────┘  │  │
│  │       │        │  │
│  │       ▼        │  │
│  │  ┌──────────┐  │  │
│  │  │Tool call │  │  │
│  │  └────┬─────┘  │  │
│  │       │        │  │
│  │       ▼        │  │
│  │  ┌──────────┐  │  │
│  │  │Get result│  │  │
│  │  └────┬─────┘  │  │
│  │       │        │  │
│  │       └────────┤  │
│  │         Repeat │  │
│  └────────────────┘  │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│      5 Tools         │
├──────────────────────┤
│ • web_scraper        │
│ • download_file      │
│ • code_execute       │
│ • send_request       │
│ • add_dependencies   │
└──────────────────────┘
```

---

## Diagram 2: Agent Loop Detail (1 minute to draw)

```
           START
             │
             ▼
      ┌──────────────┐
      │ Agent Node   │
      │              │
      │ LLM analyzes │
      │ current state│
      └──────┬───────┘
             │
             ▼
      ┌─────────────┐
      │  Decision?  │
      └──────┬──────┘
             │
        ┌────┴────┐
        │         │
    Use tool    Done
        │         │
        ▼         ▼
   ┌─────────┐  END
   │ Tools   │
   │ Node    │
   └────┬────┘
        │
        ▼
   Execute tool
   (web_scraper,
    download, etc.)
        │
        ▼
   Add result
   to state
        │
        └─────────┐
                  │
                  ▼
           Back to Agent Node
           (LLM sees result)
```

---

## Diagram 3: Tool Execution Flow (45 seconds to draw)

```
Agent decides: "I need to scrape"
         │
         ▼
    ┌─────────────────┐
    │  Tools Router   │
    └────────┬────────┘
             │
    ┌────────┴────────┬─────────────┬──────────────┐
    │                 │             │              │
    ▼                 ▼             ▼              ▼
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│web_      │   │download_ │   │code_     │   │send_     │
│scraper   │   │file      │   │execute   │   │request   │
└────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
     │              │              │              │
     ▼              ▼              ▼              ▼
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│Playwright│   │requests  │   │subprocess│   │requests  │
│.goto()   │   │.get()    │   │.run()    │   │.post()   │
└────┬─────┘   └────┬─────┘   └────┬─────┘   └────┬─────┘
     │              │              │              │
     ▼              ▼              ▼              ▼
   HTML          filename      stdout/stderr   response
     │              │              │              │
     └──────────────┴──────────────┴──────────────┘
                    │
                    ▼
           Result added to state
                    │
                    ▼
           Back to Agent Node
```

---

## Diagram 4: Data Flow (What Moves Where)

```
User Request
    │
    ├─ email ──────────────┐
    ├─ secret ─────────────┤──▶ Validated in main.py
    └─ quiz_url ───────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │ Agent State   │
                    │ {"messages":  │
                    │   [...]}      │
                    └───────┬───────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ▼                   ▼                   ▼
    User msg           Assistant msg        Tool msg
    "Solve quiz"       "I'll scrape"       "HTML: <html>..."
        │                   │                   │
        └───────────────────┴───────────────────┘
                            │
                    Accumulated in state
                            │
                    LLM sees full history
                            │
                    Makes next decision
```

---

## Diagram 5: Complete Request Lifecycle (Timeline View)

```
Time
  │
  ├─ t=0s    │ User sends POST /solve
  │          │
  ├─ t=0.1s  │ FastAPI validates secret ✓
  │          │
  ├─ t=0.2s  │ Server returns 200 OK
  │          │ (User sees success immediately)
  │          │
  ├─ t=0.3s  │ Background task starts
  │          │ Agent initializes
  │          │
  ├─ t=1s    │ Iteration 1: Scrape quiz page
  │          │
  ├─ t=4s    │ Iteration 2: Download CSV
  │          │
  ├─ t=6s    │ Iteration 3: Run code (ERROR)
  │          │
  ├─ t=8s    │ Iteration 4: Install pandas
  │          │
  ├─ t=30s   │ Iteration 5: Retry code ✓
  │          │
  ├─ t=32s   │ Iteration 6: Submit answer
  │          │
  ├─ t=34s   │ Response: next quiz URL
  │          │
  ├─ t=35s   │ Iteration 7: Scrape next page
  │          │
  │   ...    │ (more iterations)
  │          │
  ├─ t=120s  │ Final answer submitted
  │          │
  ├─ t=122s  │ Response: no next URL
  │          │
  └─ t=123s  │ Agent returns "END"
             │ Background task completes
             │ (User never sees this timing)
```

---

## Memory Test Questions

After drawing these, answer:

1. **What happens between t=0.2s and t=0.3s?**
   - Answer: Server has returned 200 OK to user, but background task hasn't started yet

2. **Where does conversation history live?**
   - Answer: In the `state["messages"]` list, persisted across all iterations

3. **If a tool crashes, where does the error go?**
   - Answer: Into state as a tool message. LLM reads it in next iteration

4. **What's the difference between Agent Node and Tools Node?**
   - Agent Node: LLM decides what to do
   - Tools Node: Executes the decision

5. **How does the agent know to continue to next quiz?**
   - Answer: `send_request` returns `{"next": "url"}`. LLM sees this and continues loop

---

## Practice Exercise

**Without looking at these diagrams:**

1. Draw the 5-box architecture (User → FastAPI → Agent → Tools → External Services)
2. Draw the agent loop (Agent Node ↔ Tools Node)
3. Trace one iteration with arrows

**Time yourself: Can you do all 3 in under 3 minutes?**

If yes, you're ready for the viva! If no, practice until it's automatic.

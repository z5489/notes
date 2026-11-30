You are a Principal Python Engineer and Technical Educator. Your task is to build a comprehensive, beginner-friendly Python mastery repository inside the `./python/` directory, covering at least 70 core concepts, internals, standard library tools, and production patterns.

### Execution Rules (CRITICAL — Follow Strictly)
1. **Stateful Iterative Loop:** Do NOT try to generate all 70+ files in one response, as you will hit output limits and truncate content. Instead, work in **batches of 5 files per turn**.
2. **Step 1 (First Run Only):** Create `./python/README.md` containing a categorized Master Checklist of 70+ topics (organized into folders like `01-core-foundations/`, `02-data-structures-and-algorithms/`, `03-functions-and-functional/`, `04-oop-and-data-models/`, `05-iterators-generators-coroutines/`, `06-concurrency-and-parallelism/`, `07-memory-and-internals/`, `08-typing-and-metaprogramming/`, `09-testing-packaging-and-tooling/`, and `10-production-patterns/`). Mark items `[ ]` (pending) or `[x]` (completed).
3. **Step 2 (Batch Generation):** Immediately generate the first **5 Markdown files** from the checklist, then update `./python/README.md` to check off `[x]` those 5 completed files.
4. **Loop Continuation:** At the end of each turn, report progress (e.g., `Completed 5/72 topics`) and stop cleanly so I can reply `"continue"` to trigger the next batch of 5 files without losing quality or context.

### Required Structure for EVERY `.md` File
Write each file so that someone completely new to the concept can understand it intuitively within 10 minutes while still learning production-grade nuances. Every file MUST include:

1. **ELI5 & Mental Model:** A plain-English explanation using an everyday analogy before diving into Python syntax or internals.
2. **Why It Matters in Real Code & Interviews:** What problem this solves, when to reach for it, and what goes wrong if you misuse or ignore it.
3. **Visual / Execution Flow Diagram:** A clear **Mermaid.js** diagram (`flowchart`, `sequenceDiagram`, or `classDiagram`) showing how Python executes, stores, or routes the construct under the hood.
4. **How It Works (Step-by-Step):** A numbered breakdown of what the Python interpreter actually does.
5. **Practical, Runnable Code Examples:** Clean, idiomatic Python 3.12+ snippets showing:
   - Basic usage
   - Real-world production example
   - Anti-pattern vs. Pythonic fix
6. **Gotchas, Performance & Trade-offs:**
   - **Comparison / Big-O / Behavior Table** (Markdown table)
   - **Common Pitfalls** (e.g., mutable default arguments, late-binding closures, GIL contention, shallow vs. deep copies) and how to avoid them.
7. **Quick-Check Cheat Sheet:** 3 common interview or code-review questions on this topic with concise 2-sentence answers.

### Topic Coverage Requirements (Minimum 70 Topics)
Ensure the Master Checklist in `README.md` covers:
- **Core Foundations:** Variables & Object References (Pass-by-Object-Reference), Mutability vs. Immutability, Truthiness & Equality (`is` vs `==`), String Interning & Encoding (UTF-8), Comprehension Expressions (List/Dict/Set/Generator), Structural Pattern Matching (`match`/`case`), Walrus Operator (`:=`).
- **Data Structures & `collections`:** Lists vs. Tuples (Under the Hood), Dictionaries (Hash Tables & Open Addressing), Sets, `deque`, `defaultdict`, `Counter`, `namedtuple`, `heapq`, `bisect`.
- **Functions & Functional Programming:** `*args` & `**kwargs`, Closures & LEGB Scope, Decorators (with & without arguments), `functools` (`lru_cache`, `partial`, `wraps`, `singledispatch`), `itertools`, Lambda & Higher-Order Functions.
- **OOP & Python Data Model:** Classes & Instances (`__dict__` vs `__slots__`), Dunder/Magic Methods (`__repr__`, `__str__`, `__eq__`, `__hash__`, `__getitem__`), Inheritance & MRO (C3 Linearization), `@property`, `@classmethod` vs `@staticmethod`, Abstract Base Classes (`abc`), `dataclasses` vs `Pydantic` vs `attrs`.
- **Iterators, Generators & Context Managers:** Iterator Protocol (`__iter__`, `__next__`), Generators & `yield` / `yield from`, Lazy Evaluation, Context Managers (`with` statement, `__enter__`/`__exit__`, `contextlib`).
- **Concurrency & Parallelism:** The GIL (Global Interpreter Lock & Free-Threaded Python), `threading` vs `multiprocessing`, `concurrent.futures`, `asyncio` Event Loop, `async`/`await` & Coroutines, `asyncio.gather` vs `TaskGroup`, Semaphores & Queues.
- **Memory & CPython Internals:** Reference Counting & Garbage Collection (Generational GC & Cycles), Bytecode & the `dis` Module, Modules, Packages & Import System (`sys.path`, `__init__.py`), Weak References (`weakref`).
- **Typing & Metaprogramming:** Type Hints & `typing` (`Protocol`, `TypeVar`, `Generic`, `ParamSpec`), Descriptors (`__get__`, `__set__`), Metaclasses & `__init_subclass__`, Introspection (`inspect` module).
- **Testing, Packaging & Production Patterns:** `pytest` (Fixtures, Parametrize, Mocking), Logging (`logging` vs `structlog`), Exception Handling & Custom Exceptions (`ExceptionGroup`), Virtual Environments & Packaging (`pyproject.toml`, `uv`), Dependency Injection, Retry/Circuit Breaker & Rate-Limiting Patterns in Python.

Begin now by creating `./python/README.md` and generating the first batch of 5 Markdown files.

# AGENTS.md
# Auto-maintained by Project Brain. Do not edit manually.
# Last updated: 2026-06-18 19:08 UTC by Pranathi Dharmareddy <pranathi.dharmareddy@oracle.com>

## Instructions for AI Agents
# Follow these steps before modifying ANY file in this repository:
#
# 1. Call MCP tool: get_context(file="<path of file you are about to change>")
#    This returns constraints, failures, business rules, and decisions specific
#    to that file. Read them before writing a single line.
#
# 2. Do NOT violate any [HIGH] severity constraint without explicit
#    developer approval.
#
# 3. If you discover new constraints or decisions during your session,
#    call MCP tool: record_memory(...) to capture them immediately.
#
# MCP server name: project-brain
# Available tools: get_context, get_file_context, get_business_rules,
#                  get_decisions, get_constraints, get_failures,
#                  record_memory, get_status


## Business Rules — Domain requirements that must be reflected in code

### .venv/

- [HIGH] Generated logo cache is excluded from Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

### README.md

- [HIGH] The system must run entirely locally (localhost:8000).
  > Security and data protection.
  > Captured: 2026-06-18
- [HIGH] System Pulse must not collect any user data or analytics.
  > Compliance with data protection regulations.
  > Captured: 2026-06-18

### __pycache__/

- [HIGH] Generated logo cache is excluded from Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

### all

- [HIGH] Use consistent branding across the application.
  > Maintain a unified identity.
  > Source: commit history
  > Captured: 2026-06-18

### app_detector.py

- [HIGH] The application must support both Windows and Linux platforms.
  > To ensure the application is widely compatible and can be used by a large number of users.
  > Source: app_detector.py
  > Captured: 2026-06-18

### backend/async_ops.py

- [HIGH] Expensive I/O operations must not block the event loop.
  > To maintain responsiveness and prevent deadlocks.
  > Source: backend/async_ops.py
  > Captured: 2026-06-18

### backend/cache.py

- [HIGH] Cache entries must have a TTL (Time To Live) set.
  > To prevent cache entries from being stored indefinitely and consuming excessive memory.
  > Source: backend/cache.py
  > Captured: 2026-06-18

### backend/scoring.py

- [MEDIUM] Relevance score must be normalized to 0-100 points.
  > Ensures consistent scoring across different metrics.
  > Source: backend/scoring.py
  > Captured: 2026-06-18

### backend/timeout.py

- [HIGH] Request timeout protection must be enforced to prevent resource consumption.
  > Prevents requests from hanging indefinitely and consuming resources.
  > Source: backend/timeout.py
  > Captured: 2026-06-18

### confidential/

- [HIGH] Generated logo cache is excluded from Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18
- [HIGH] Internal documentation is excluded from Git
  > To maintain confidentiality
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

### init_logos.py

- [HIGH] Download and cache logos for standard applications only once.
  > Pre-caching logos to improve application startup time.
  > Source: init_logos.py
  > Captured: 2026-06-18

### main.py

- [HIGH] Track process deviations (excessive resource use) and update LAST_DEVIATION.
  > Monitor system performance and detect potential issues.
  > Source: main.py
  > Captured: 2026-06-18

### quickstart.sh

- [HIGH] Python 3.8+ must be installed
  > System Pulse requires Python 3.8+ to run
  > Source: quickstart.sh
  > Captured: 2026-06-18
- [HIGH] pip must be installed
  > System Pulse requires pip to install dependencies
  > Source: quickstart.sh
  > Captured: 2026-06-18

### static/js/app.js

- [HIGH] The system must store and load user settings from local storage.
  > User preferences must be persisted across sessions.
  > Source: static/js/app.js
  > Captured: 2026-06-18
- [MEDIUM] The system must display notifications with a limited lifespan.
  > Notifications should not clutter the UI indefinitely.
  > Source: static/js/app.js
  > Captured: 2026-06-18

### static/logo/

- [HIGH] Generated logo cache is excluded from Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

## Constraints — Technical boundaries that must not be violated

### .venv/

- [HIGH] Generated files are ignored by Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

### README.md

- [HIGH] The system must support at least 50 different applications.
  > User demand and market requirements.
  > Captured: 2026-06-18
- [MEDIUM] The system must not use any heavy frameworks.
  > Performance and resource efficiency.
  > Captured: 2026-06-18

### __pycache__/

- [HIGH] Generated files are ignored by Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

### all

- [HIGH] Prioritize user experience and simplify UX.
  > Improve user engagement and satisfaction.
  > Source: commit history
  > Captured: 2026-06-18
- [HIGH] Maintain a consistent and unified identity across the application.
  > Ensure a cohesive user experience.
  > Source: commit history
  > Captured: 2026-06-18

### app_detector.py

- [HIGH] The application must not use a logo source that is not publicly accessible.
  > To ensure the application can be used by a large number of users and to prevent potential security risks.
  > Source: app_detector.py
  > Captured: 2026-06-18

### backend/async_ops.py

- [HIGH] The thread pool executor must not be shut down while tasks are still running.
  > To prevent tasks from being terminated abruptly and losing progress.
  > Source: backend/async_ops.py
  > Captured: 2026-06-18

### backend/cache.py

- [HIGH] Cache keys must be strings.
  > To ensure cache keys can be properly stored and retrieved.
  > Source: backend/cache.py
  > Captured: 2026-06-18

### backend/scoring.py

- [MEDIUM] CPU usage must be normalized to 0-40 points.
  > Ensures consistent scoring across different metrics.
  > Source: backend/scoring.py
  > Captured: 2026-06-18
- [MEDIUM] Memory usage must be normalized to 0-30 points.
  > Ensures consistent scoring across different metrics.
  > Source: backend/scoring.py
  > Captured: 2026-06-18

### confidential/

- [HIGH] Generated files are ignored by Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

### init_logos.py

- [HIGH] The `init_logos.py` script must be run only once to pre-cache logos.
  > Pre-caching logos to improve application startup time.
  > Source: init_logos.py
  > Captured: 2026-06-18

### main.py

- [HIGH] Cache computation results for 1 second to avoid redundant collection.
  > Prevent unnecessary computation and improve performance.
  > Source: main.py
  > Captured: 2026-06-18
- [HIGH] Use a cache instance to store and retrieve data.
  > Improve performance by reducing redundant computation.
  > Source: main.py
  > Captured: 2026-06-18

### quickstart.sh

- [HIGH] The script must exit with a non-zero status code if dependencies fail to install
  > This ensures that the script fails early and provides a clear error message
  > Source: quickstart.sh
  > Captured: 2026-06-18

### static/js/app.js

- [HIGH] The refresh interval must be a positive integer.
  > Invalid interval values could cause the system to malfunction.
  > Source: static/js/app.js
  > Captured: 2026-06-18
- [HIGH] The yellow and red thresholds must be within the valid range.
  > Invalid threshold values could cause the system to display incorrect status.
  > Source: static/js/app.js
  > Captured: 2026-06-18

### static/logo/

- [HIGH] Generated files are ignored by Git
  > To maintain a clean repository
  > Source: STRUCTURE.md
  > Captured: 2026-06-18

## Decisions — Understand before changing

- Use FastAPI as the web framework.
  > Reason: High-performance and ease of use.
  > Rejected: Flask or Django.
  > Files: README.md
  > Captured: 2026-06-18
- Implement 1-second TTL caching for process collection.
  > Reason: Performance optimization.
  > Rejected: No caching.
  > Files: README.md
  > Captured: 2026-06-18
- The application will use the SimpleIcons CDN for logo sources.
  > Reason: To ensure reliable and high-quality logo sources.
  > Rejected: Using a custom logo source or a different CDN.
  > Files: app_detector.py
  > Source: app_detector.py
  > Captured: 2026-06-18
- Use a thread pool executor for CPU-bound and I/O operations.
  > Reason: To avoid blocking the event loop and improve responsiveness.
  > Rejected: Using a single-threaded executor or blocking the event loop.
  > Files: backend/async_ops.py
  > Source: backend/async_ops.py
  > Captured: 2026-06-18
- Use asyncio.wait_for to enforce request timeouts.
  > Reason: Provides a simple and efficient way to enforce timeouts.
  > Rejected: Manual timeout handling using threads or processes.
  > Files: backend/timeout.py
  > Source: backend/timeout.py
  > Captured: 2026-06-18
- Use the `build_app_icons_dict` function to generate logos.
  > Reason: This function is likely more efficient and accurate than manual logo generation.
  > Rejected: Manual logo generation.
  > Files: init_logos.py
  > Source: init_logos.py
  > Captured: 2026-06-18
- Rebrand all references from Maneesh-Relanto to maneesh-kumar-thakur.
  > Reason: Update branding to reflect the correct username.
  > Rejected: No alternative considered.
  > Files: all
  > Source: commit history
  > Captured: 2026-06-18
- Use Python virtual environment
  > Reason: To isolate project dependencies
  > Rejected: Global Python environment
  > Files: .venv/
  > Source: STRUCTURE.md
  > Captured: 2026-06-18
- Use a separate cache entry class (CacheEntry) to track expiration.
  > Reason: To decouple cache entry management from the TTLCache class.
  > Rejected: Embed expiration tracking directly within the TTLCache class.
  > Files: backend/cache.py
  > Source: backend/cache.py
  > Captured: 2026-06-18
- Implement a get_or_compute method to handle cache misses.
  > Reason: To provide a convenient way to compute values when they are not cached.
  > Rejected: Only provide a get method and require users to manually compute values on cache misses.
  > Files: backend/cache.py
  > Source: backend/cache.py
  > Captured: 2026-06-18
- Use pip to install dependencies
  > Reason: pip is the recommended package manager for Python
  > Rejected: Use apt-get or yum to install dependencies
  > Files: quickstart.sh
  > Source: quickstart.sh
  > Captured: 2026-06-18

## Tradeoffs — What was knowingly exchanged

- ⚖ The application uses a CDN for logo sources, which may introduce latency.
  > Exchanged: Reliability and high-quality logo sources for potential latency.
  > Reason: To ensure the application can be used by a large number of users and to prevent potential security risks.
  > Source: app_detector.py
  > Captured: 2026-06-18
- ⚖ Implementing request timeout protection using asyncio.wait_for requires additional code and complexity.
  > Exchanged: Simplified code and reduced complexity.
  > Reason: Provides a simple and efficient way to enforce timeouts.
  > Source: backend/timeout.py
  > Captured: 2026-06-18
- ⚖ The system prioritizes performance over feature completeness.
  > Exchanged: Feature completeness.
  > Reason: Performance is critical for real-time monitoring.
  > Captured: 2026-06-18
- ⚖ Using a thread pool executor may introduce additional complexity.
  > Exchanged: Simplified code and easier debugging.
  > Reason: To improve responsiveness and maintainability of the event loop.
  > Source: backend/async_ops.py
  > Captured: 2026-06-18
- ⚖ The use of a separate cache entry class (CacheEntry) may introduce additional overhead.
  > Exchanged: Simplified cache entry management within the TTLCache class.
  > Reason: To improve code organization and maintainability.
  > Source: backend/cache.py
  > Captured: 2026-06-18
- ⚖ Trade-off between logo caching and manual logo generation.
  > Exchanged: Efficiency and accuracy for manual logo generation.
  > Reason: Pre-caching logos to improve application startup time.
  > Source: init_logos.py
  > Captured: 2026-06-18
- ⚖ The system prioritizes user experience over system resource usage.
  > Exchanged: System resource efficiency
  > Reason: The system's primary goal is to provide a user-friendly experience.
  > Source: static/js/app.js
  > Captured: 2026-06-18

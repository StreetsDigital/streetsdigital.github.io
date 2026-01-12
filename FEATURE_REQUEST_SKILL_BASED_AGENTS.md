# Feature Request: Skill-Based Agent Specialization

## Overview

Enhance the parallel agent architecture in our autocoder fork by introducing skill-based specialization. Instead of running 10 identical coding agents, deploy a mix of specialized agents with constrained tool access, optimized model selection, and role-specific prompts.

---

## Current State

- **Architecture**: 10 parallel coding agents pulling from shared feature queue
- **Coordination**: Features MCP server with SQLite backend prevents context loss
- **Tool Access**: All agents have identical, full toolsets
- **Model**: All agents use the same model (presumably Sonnet)
- **Task Flow**: Each agent independently researches and implements features

### Current Limitations

| Issue | Impact |
|-------|--------|
| Redundant research | Each agent explores codebase independently |
| High context cost | Full toolset (~20 tools) loaded for every agent |
| No model optimization | Using expensive models for simple read operations |
| Potential file conflicts | Multiple agents may modify same files |
| No task-appropriate routing | Complex and simple tasks treated identically |

---

## Proposed Solution

### Skill Profiles

Define 3-4 specialized agent types with constrained capabilities:

```python
SKILL_PROFILES = {
    "researcher": {
        "tools": ["Read", "Grep", "Glob", "WebFetch", "WebSearch"],
        "model": "haiku",
        "prompt_template": "researcher.md",
        "max_iterations": 5,
        "can_write": False
    },
    "implementer": {
        "tools": ["Read", "Edit", "Write", "Bash"],
        "model": "sonnet",
        "prompt_template": "implementer.md",
        "max_iterations": 20,
        "can_write": True
    },
    "tester": {
        "tools": ["Read", "Bash", "Grep"],
        "model": "sonnet",
        "prompt_template": "tester.md",
        "max_iterations": 10,
        "can_write": False
    },
    "fixer": {
        "tools": ["Read", "Edit", "Grep", "Bash"],
        "model": "sonnet",
        "prompt_template": "fixer.md",
        "max_iterations": 15,
        "can_write": True
    }
}
```

### Recommended Agent Distribution (10 agents)

| Skill | Count | Model | Purpose |
|-------|-------|-------|---------|
| Researcher | 2 | Haiku | Fast codebase analysis, context gathering |
| Implementer | 6 | Sonnet | Core feature implementation |
| Tester | 2 | Sonnet | Test execution and validation |

---

## Technical Requirements

### 1. Database Schema Changes

Add skill tracking to the features table:

```sql
ALTER TABLE features ADD COLUMN current_skill TEXT DEFAULT 'researcher';
ALTER TABLE features ADD COLUMN context_notes TEXT DEFAULT '';
ALTER TABLE features ADD COLUMN assigned_agent TEXT DEFAULT NULL;
```

### 2. New MCP Tools

Add to `feature_mcp.py`:

```python
@mcp.tool()
async def feature_get_by_skill(skill: str, project_dir: str) -> dict:
    """Get next pending feature assigned to a specific skill type"""
    session = get_session()
    try:
        feature = session.query(Feature)\
            .filter(Feature.status == "pending")\
            .filter(Feature.current_skill == skill)\
            .order_by(Feature.priority)\
            .first()
        return {"feature": feature.to_dict() if feature else None}
    finally:
        session.close()

@mcp.tool()
async def feature_add_context(
    feature_id: int,
    context: str,
    skill: str,
    project_dir: str
) -> dict:
    """Append research/implementation context from a skill agent"""
    session = get_session()
    try:
        feature = session.query(Feature).get(feature_id)
        if feature:
            timestamp = datetime.now().isoformat()
            feature.context_notes += f"\n\n--- {skill.upper()} [{timestamp}] ---\n{context}"
            session.commit()
            return {"success": True}
        return {"success": False, "error": "Feature not found"}
    finally:
        session.close()

@mcp.tool()
async def feature_handoff(
    feature_id: int,
    to_skill: str,
    summary: str,
    project_dir: str
) -> dict:
    """Transfer feature to next skill in pipeline"""
    session = get_session()
    try:
        feature = session.query(Feature).get(feature_id)
        if feature:
            feature.current_skill = to_skill
            feature.context_notes += f"\n\n--- HANDOFF TO {to_skill.upper()} ---\n{summary}"
            session.commit()
            return {"success": True, "new_skill": to_skill}
        return {"success": False, "error": "Feature not found"}
    finally:
        session.close()

@mcp.tool()
async def feature_get_context(feature_id: int, project_dir: str) -> dict:
    """Get accumulated context for a feature"""
    session = get_session()
    try:
        feature = session.query(Feature).get(feature_id)
        if feature:
            return {
                "feature_id": feature_id,
                "context_notes": feature.context_notes,
                "current_skill": feature.current_skill
            }
        return {"error": "Feature not found"}
    finally:
        session.close()
```

### 3. Client Modification

Update `client.py` to accept skill-based tool filtering:

```python
def create_client(project_dir: str, skill_profile: dict, yolo_mode: bool = False):
    """Create a Claude client with skill-specific tool access"""

    allowed_tools = skill_profile["tools"]
    model = skill_profile["model"]

    # Filter MCP tools based on skill
    mcp_servers = [feature_mcp]  # Always include feature management

    if "playwright" in allowed_tools and not yolo_mode:
        mcp_servers.append(playwright_mcp)

    # Create client with filtered capabilities
    client = ClaudeSDKClient(
        model=model,
        mcp_servers=mcp_servers,
        allowed_tools=allowed_tools,  # New parameter for tool filtering
        project_dir=project_dir
    )

    return client
```

### 4. Agent Spawning Logic

Update parallel agent creation:

```python
async def create_parallel_agents(project_dir: str, config: dict = None):
    """Spawn skill-specialized parallel agents"""

    config = config or {
        "researcher": 2,
        "implementer": 6,
        "tester": 2
    }

    agents = []

    for skill, count in config.items():
        profile = SKILL_PROFILES[skill]
        for i in range(count):
            agent = Agent(
                id=f"{skill}_{i}",
                skill=skill,
                client=create_client(project_dir, profile),
                prompt=load_prompt(profile["prompt_template"], project_dir),
                max_iterations=profile["max_iterations"]
            )
            agents.append(agent)

    return agents
```

### 5. Prompt Templates

Create skill-specific prompts in `prompts/` directory:

**researcher.md**
```markdown
# Research Agent

You are a code research specialist. Your role is to analyze the codebase and gather context for implementation.

## Your Capabilities
- Read and analyze files
- Search for patterns and dependencies
- Identify relevant code sections

## Constraints
- You CANNOT modify any files
- You CANNOT run commands that change state
- Focus only on information gathering

## Output
When complete, use feature_add_context() to record your findings, then feature_handoff() to pass to implementer.

Structure findings as:
- Relevant files identified
- Key patterns/conventions found
- Dependencies discovered
- Recommended implementation approach
```

**implementer.md**
```markdown
# Implementation Agent

You are a code implementation specialist. You receive researched context and implement features.

## Your Capabilities
- Edit existing files
- Create new files
- Run build/dev commands

## Context
ALWAYS read the feature context first using feature_get_context().
Trust the research - do not re-investigate.

## Workflow
1. Read feature context from researcher
2. Implement the feature following identified patterns
3. Run linting/type checks
4. Use feature_handoff() to pass to tester
```

**tester.md**
```markdown
# Testing Agent

You are a test execution specialist. You verify implementations work correctly.

## Your Capabilities
- Run test suites
- Read test output
- Verify functionality

## Constraints
- You CANNOT modify source code
- You can only run tests and report results

## Workflow
1. Read feature context to understand what was implemented
2. Run relevant tests
3. If passing: feature_mark_passing()
4. If failing: feature_handoff("fixer", "failure details...")
```

---

## Feature Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                        Feature Queue                             │
│                    (current_skill = "researcher")                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RESEARCHER AGENTS (2x Haiku)                  │
│  • feature_get_by_skill("researcher")                           │
│  • Analyze codebase with Read/Grep/Glob                         │
│  • feature_add_context(findings)                                │
│  • feature_handoff("implementer", summary)                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                  IMPLEMENTER AGENTS (6x Sonnet)                  │
│  • feature_get_by_skill("implementer")                          │
│  • feature_get_context() - read research findings               │
│  • Implement with Edit/Write/Bash                               │
│  • feature_handoff("tester", implementation_summary)            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    TESTER AGENTS (2x Sonnet)                     │
│  • feature_get_by_skill("tester")                               │
│  • Run tests with Bash                                          │
│  • If pass: feature_mark_passing()                              │
│  • If fail: feature_handoff("fixer", error_details)             │
└─────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
               [COMPLETE]          [FIXER LOOP]
```

---

## Expected Benefits

| Metric | Before (10x Coding) | After (Specialized) | Improvement |
|--------|---------------------|---------------------|-------------|
| Research cost | Sonnet × 10 | Haiku × 2 | ~80% reduction |
| Context per agent | ~20 tools | 5-8 tools | ~60% smaller |
| Redundant research | Every agent | Once per feature | 10x → 1x |
| File conflicts | Possible | Researchers can't write | Eliminated |
| Test coverage | Ad-hoc | Dedicated agents | Consistent |
| Model efficiency | One-size-fits-all | Right-sized per task | Optimized |

---

## Implementation Phases

### Phase 1: Database & MCP (Low Risk)
- Add schema columns
- Implement new MCP tools
- Backward compatible with existing agents

### Phase 2: Prompt Templates (Low Risk)
- Create skill-specific prompts
- Test individually with single agents

### Phase 3: Client Tool Filtering (Medium Risk)
- Modify client creation
- Add tool allowlist enforcement
- Test with reduced agent count

### Phase 4: Full Parallel Deployment (Medium Risk)
- Update agent spawning logic
- Deploy mixed skill configuration
- Monitor and tune ratios

---

## Configuration Options

Allow runtime configuration of agent mix:

```python
# Default balanced configuration
DEFAULT_AGENT_CONFIG = {
    "researcher": 2,
    "implementer": 6,
    "tester": 2
}

# Heavy research project
RESEARCH_HEAVY_CONFIG = {
    "researcher": 4,
    "implementer": 4,
    "tester": 2
}

# Rapid prototyping (YOLO-style)
RAPID_CONFIG = {
    "researcher": 1,
    "implementer": 8,
    "tester": 1
}
```

---

## Open Questions

1. **Fixer agent**: Separate skill or loop back to implementer?
2. **Skill escalation**: Should researcher escalate complex analysis to Sonnet?
3. **Load balancing**: Dynamic reallocation based on queue depth per skill?
4. **Failure handling**: Max retries before human intervention?
5. **Context size limits**: Truncate context_notes after N characters?

---

## Success Criteria

- [ ] Features flow through researcher → implementer → tester pipeline
- [ ] Haiku handles 100% of research tasks successfully
- [ ] No file conflicts between parallel agents
- [ ] Overall token cost reduced by 30%+
- [ ] Feature completion rate maintained or improved
- [ ] Context preserved across skill handoffs via MCP

---

## References

- Original autocoder: https://github.com/leonvanzyl/autocoder
- Claude Agent SDK documentation
- MCP (Model Context Protocol) specification

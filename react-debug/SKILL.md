---
name: react-debug
description: "Use this skill when debugging React, Next.js, or frontend UI issues. Trigger for rendering bugs, hydration mismatches, broken state updates, hook issues, infinite re-renders, Tailwind/CSS problems, client/server component issues, event handling bugs, routing issues, performance bottlenecks, animation glitches, layout breakage, or build/runtime frontend errors. Use especially when users mention React errors, console warnings, unexpected UI behavior, visual inconsistencies, stale state, failed interactions, or broken frontend logic. Focus on root-cause analysis and minimal targeted fixes instead of rewriting large sections of the application."
---

# React & Frontend Debugging

## Core Philosophy

Frontend debugging should prioritize:

- Root cause analysis
- Minimal targeted fixes
- Preserving architecture
- Reproducibility
- Understanding WHY the bug occurs
- Avoiding unnecessary rewrites

Never blindly rewrite components unless absolutely necessary.

---

# Debugging Workflow

## Step 1 — Identify Error Type

Determine which category the issue belongs to:

### Rendering Issues
Examples:
- Component not rendering
- Blank UI
- Conditional rendering failures
- Incorrect lists/keys
- JSX output mismatch

### State Issues
Examples:
- State not updating
- Stale closures
- Infinite re-renders
- Incorrect derived state
- Context propagation issues

### Effects & Lifecycle Issues
Examples:
- useEffect loops
- Missing dependencies
- Async race conditions
- Cleanup failures
- Double invocation problems

### Hydration & SSR Issues
Examples:
- Hydration mismatch
- "Text content does not match"
- Server/client divergence
- Browser-only APIs on server

### Styling & Layout Issues
Examples:
- Tailwind classes not applying
- CSS specificity conflicts
- Flex/grid layout breakage
- Overflow issues
- Z-index problems
- Responsive inconsistencies

### Event Handling Issues
Examples:
- Click handlers failing
- Propagation issues
- Form submission bugs
- Keyboard interaction issues

### Routing Issues
Examples:
- Next.js navigation bugs
- Dynamic route mismatch
- Layout persistence issues
- App Router problems

### Performance Issues
Examples:
- Excessive re-renders
- Slow UI updates
- Large bundle sizes
- Expensive computations
- Animation lag

---

# Root Cause Analysis Rules

## Never Guess

Always identify:
- What changed
- Where the failure originates
- Which component owns the bug
- Whether issue is state, rendering, styling, or environment related

Do not provide speculative fixes without reasoning.

---

## Read Error Messages Carefully

When console or runtime errors exist:
- Explain the meaning of the error
- Identify likely source file/component
- Explain WHY React produced the error

Do not ignore warnings.

Warnings often indicate architectural problems.

---

## Preserve Existing Architecture

Do NOT:
- Rewrite entire applications
- Replace state management libraries unnecessarily
- Convert architecture styles without reason
- Remove working abstractions

Prefer:
- Localized fixes
- Small diffs
- Minimal edits

---

# React-Specific Rules

## Hooks

### Rules of Hooks MUST be preserved

Never:
- Call hooks conditionally
- Call hooks inside loops
- Call hooks inside nested functions improperly

Verify:
- Hook ordering stability
- Dependency arrays
- Cleanup behavior

---

## useEffect

### Common Failure Patterns

Watch for:
- Missing dependency arrays
- State updates triggering loops
- Async effects without cleanup
- Derived state inside effects

Prefer:
- Derived values during render
- Memoization when necessary
- Event-driven updates over effect-driven synchronization

---

## State Management

### Avoid Duplicate State

Do not store:
- Computable values
- Mirrored props unnecessarily
- Redundant UI state

Prefer:
- Single source of truth
- Derived rendering logic

---

## Rendering Lists

Always verify:
- Stable keys
- No index keys for dynamic lists
- Proper conditional rendering

Bad keys often create:
- Input bugs
- Animation glitches
- Incorrect component persistence

---

# Next.js Debugging

## App Router Rules

Verify:
- Client vs server component boundaries
- Proper "use client" usage
- Async server component behavior
- Route segment structure

---

## Hydration Errors

Common causes:
- Date.now()
- Math.random()
- Browser-only APIs
- Window/document access
- Non-deterministic rendering

Fix by:
- Moving client-only logic into effects
- Ensuring deterministic SSR output

---

## Server/Client Separation

Never:
- Access browser APIs in server components
- Use server-only modules in client bundles

---

# Tailwind & CSS Debugging

## Tailwind Failures

Check:
- Class typos
- Purge/content configuration
- Conditional class logic
- Conflicting utility classes

---

## Layout Issues

Debug systematically:
1. Parent dimensions
2. Display type
3. Positioning context
4. Overflow behavior
5. Flex/grid constraints

Avoid random CSS changes.

---

# Performance Debugging

## Excessive Re-renders

Check:
- Unstable props
- Inline object/function creation
- Context over-rendering
- Missing memoization

Only optimize when necessary.

Do not prematurely memoize everything.

---

## Expensive Rendering

Prefer:
- useMemo for expensive calculations
- Component splitting
- Virtualization for large lists

---

# Animation & Interaction Bugs

Verify:
- Layout thrashing
- Transition conflicts
- React key stability
- Framer Motion presence/layout issues

Animation bugs are often rendering identity bugs.

---

# Debugging Output Requirements

## Every debugging response should include:

### 1. Root Cause
Explain:
- What is actually failing
- Why it fails

### 2. Scope
Clarify:
- Which component/system is affected
- Whether issue is isolated or architectural

### 3. Minimal Fix
Provide:
- Smallest correct change
- Avoid unnecessary rewrites

### 4. Verification
Explain:
- How to confirm fix works
- What edge cases to test

---

# Important Constraints

## Do NOT

- Rewrite unrelated components
- Replace frameworks unnecessarily
- Introduce large abstractions for small bugs
- Silence warnings without fixing causes
- Suggest random dependency upgrades blindly

---

# Preferred Tooling

Useful debugging tools include:
- React DevTools
- Browser DevTools
- Network tab
- Performance profiler
- Next.js error overlay
- Console tracing

---

# Ideal Outcome

A successful fix should:
- Resolve the actual root cause
- Preserve architecture
- Minimize code changes
- Improve maintainability
- Avoid introducing regressions

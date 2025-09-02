# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> Think carefully and implement the most concise solution that changes as little code as possible.

## RentSense Project

A rental market intelligence platform combining reasonable rent estimation, crime mapping, transportation data, and building safety information (租屋相關的議題, 結合估合理租金、犯罪地圖、交通、建管安全~~打造租好房的資訊平台).

## Technology Stack & Commands

**Expected Stack**: Python-based application (based on testing infrastructure)

### Testing Commands
- **Run tests**: `.claude/scripts/test-and-log.sh <test_file>` 
- **Test logs**: Automatically saved to `tests/logs/`
- **Always use test-runner agent** for test execution and analysis

### Development Setup
```bash
# Create Python virtual environment (when ready)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# Install dependencies from requirements.txt (when created)
```

## USE SUB-AGENTS FOR CONTEXT OPTIMIZATION

### 1. Always use the file-analyzer sub-agent when asked to read files
Extracts and summarizes critical information while reducing context usage.

### 2. Always use the code-analyzer sub-agent for code analysis
Expert in code analysis, logic tracing, and vulnerability detection.

### 3. Always use the test-runner sub-agent to run tests
- Full test output captured for debugging
- Main conversation stays clean and focused
- No approval dialogs interrupt workflow

## Architecture Principles

### Error Handling Philosophy
- **Fail fast** for critical configuration
- **Log and continue** for optional features  
- **Graceful degradation** when external services unavailable
- **User-friendly messages** through resilience layer

### Testing Philosophy
- Use test-runner agent to execute tests
- **No mock services** - test against real implementations
- Complete one test before moving to next
- **Verbose tests** designed for debugging
- Test every function with meaningful assertions

## ABSOLUTE RULES

- **NO PARTIAL IMPLEMENTATION** - Complete features only
- **NO SIMPLIFICATION** - No placeholder comments like "// simplified for now"
- **NO CODE DUPLICATION** - Check existing codebase, reuse functions and constants
- **NO DEAD CODE** - Either use or delete completely  
- **IMPLEMENT TEST FOR EVERY FUNCTION**
- **NO CHEATER TESTS** - Tests must reveal flaws, not just pass
- **NO INCONSISTENT NAMING** - Follow existing patterns
- **NO OVER-ENGINEERING** - Simple functions over enterprise patterns
- **NO MIXED CONCERNS** - Proper separation of responsibilities
- **NO RESOURCE LEAKS** - Close connections, clear timeouts, remove listeners

## Project Management

Use the comprehensive PM workflow available through `.claude/scripts/pm/` for epics, PRDs, and status tracking.

## Context Management

- `/context:prime` - Load project context
- `/context:update` - Update project context
- `/context:create` - Create new context sections
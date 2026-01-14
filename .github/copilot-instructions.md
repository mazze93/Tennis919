# GitHub Copilot Instructions for Tennis919

This document provides AI-assisted development standards for the Tennis919 project, tailored to its community sports platform while following [Secure Pride Copilot Instructions](https://github.com/mazze93/Secure-Pride/tree/main/docs/copilot-instructions).

## Project Context

**Tennis919** is a community tennis organization platform serving the Durham-Raleigh area. It facilitates tennis events, player connections, and community building.

- **Tech Stack**: TypeScript (75.5%), HTML (21.5%), CSS (3%)
- **Framework**: Full-stack web application with client/server architecture
- **Deployment**: Replit-hosted at https://replit.com/@n4xnn5y9h4/Tennis919
- **Purpose**: Community engagement, event management, player coordination

## Core Principles

### Privacy-First Development
- No telemetry or tracking of community members
- Minimal data collection - only what's necessary for tennis coordination
- No third-party analytics or advertising networks
- User data stays within the community

### Accessibility Standards
- **Low-cognitive-load design**: Simple, predictable UI patterns
- **ADHD-friendly**: Modular components, clear navigation (≤2 clicks)
- **High contrast**: Sans-serif fonts, dark mode support
- **Direct language**: Clear calls-to-action, no jargon

### Code Quality (SWE-bench Verified)
All code must be production-ready:
- ✅ Compiles without errors
- ✅ Handles edge cases (null, empty, invalid input)
- ✅ Integrates with existing codebase
- ✅ Follows TypeScript best practices
- ✅ Includes error handling
- ✅ Would pass basic unit tests

## Development Workflow

### Mindful Development Cycle
1. **Understand**: What's the goal? Who are we building for?
2. **Verify**: Does the API/library exist? Is it privacy-preserving?
3. **Design**: Is this simple, secure, accessible?
4. **Build**: Production-ready code, edge cases handled
5. **Validate**: Test with exact commands
6. **Deploy**: Ready for Replit deployment

### Authority Matrix

**You Can Decide Independently**:
- Code architecture and refactoring
- Component design and styling
- Testing strategies
- TypeScript type definitions
- UI/UX improvements (following accessibility standards)

**Document Before Proceeding**:
- Database schema changes
- Third-party service integrations (verify privacy first)
- Authentication/authorization changes
- API endpoint modifications

**Requires Approval - WAIT**:
- Collecting new types of user data
- External system integrations (payment, email services)
- Changes to data retention policies
- Adding analytics or tracking

## Security Standards

### Data Protection
- **Encryption**: TLS 1.3 in transit, encrypted storage for sensitive data
- **Authentication**: Session-based tokens, rate limiting on auth endpoints
- **No unnecessary collection**: Only gather tennis coordination essentials
- **User control**: Users can delete their accounts and data

### Common Vulnerabilities to Prevent
- SQL injection: Use parameterized queries
- XSS: Sanitize all user inputs
- CSRF: Implement token validation
- Exposed credentials: Never commit API keys or secrets

## TypeScript-Specific Standards

### Type Safety
```typescript
// ✅ Good: Explicit types
interface TennisEvent {
  id: string;
  date: Date;
  location: string;
  maxPlayers: number;
}

// ❌ Avoid: Any types
function handleEvent(event: any) { ... }
```

### Error Handling
```typescript
// ✅ Good: Proper error handling
try {
  const result = await fetchEvents();
  return result;
} catch (error) {
  console.error('Failed to fetch events:', error);
  throw new AppError('Unable to load events', 500);
}
```

### Component Design
- Keep components small and focused (single responsibility)
- Use TypeScript interfaces for props
- Implement proper loading and error states
- Make interactive elements keyboard-accessible

## Testing & Validation

### Before Committing
```bash
npm install          # Verify dependencies
npm run build        # Ensure compilation succeeds
npm test            # Run test suite
npm run lint        # Check code style
```

### Accessibility Checks
- Semantic HTML elements
- ARIA labels for interactive elements
- Keyboard navigation support (tab, enter, escape)
- Color contrast ratios meet WCAG AA standards
- Forms have clear labels and error messages

## Common Patterns

### Event Management
- Validate date/time inputs
- Handle timezone considerations
- Check capacity limits before registration
- Provide clear confirmation messages

### User Communication
- Use direct, action-oriented language
- Break complex processes into steps
- Provide visual feedback for all actions
- Show clear success/error states

### Data Handling
- Validate all inputs client-side AND server-side
- Use TypeScript enums for fixed values
- Implement proper pagination for lists
- Cache strategically to reduce server load

## When You Get Stuck

### Error Recovery Process
1. **Analyze**: Read error messages, logs, stack traces
2. **Identify root cause**: Missing dependency? Config error? Logic bug?
3. **Propose fix**: Address root cause, not just symptoms
4. **Provide recovery steps**: Exact commands to verify
5. **Document**: Update docs so error doesn't repeat

### Escalation Triggers
- Need to access production database directly
- Require external API credentials
- Uncertain about privacy implications
- Need to modify user data retention

## Quick Reference

### Key Values
- **Community-first**: Build for tennis players, not metrics
- **Privacy by default**: Don't track what you don't need
- **Accessible from day one**: Not a feature, a requirement
- **Production-ready**: SWE-bench verified or flag the gap

### Project Links
- **Replit**: https://replit.com/@n4xnn5y9h4/Tennis919
- **GitHub**: https://github.com/mazze93/Tennis919
- **Secure Pride Framework**: https://github.com/mazze93/Secure-Pride/tree/main/docs/copilot-instructions

---

**Questions or concerns?** Reference the [full Secure Pride Copilot Instructions](https://github.com/mazze93/Secure-Pride/blob/main/docs/copilot-instructions/COPILOT-INSTRUCTIONS.md) or escalate to maintainers.

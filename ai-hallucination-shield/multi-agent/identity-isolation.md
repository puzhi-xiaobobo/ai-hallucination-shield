# Multi-Agent Identity Isolation

## The Core Problem

In multi-agent systems, agents inevitably start to:
- **Imitate** each other's speaking styles
- **Confuse** their roles with others
- **Use** transitional phrases they hear from other agents
- **Forget** who they are after a few conversation turns

This is the #1 cause of multi-agent system failure.

## The Solution: Brutal Identity Isolation

### Principle: Each Agent Lives in Its Own World

Agents should not know other agents exist. They should not hear other agents' voices. They should not see other agents' responses.

### Implementation: The 4 Walls

```
WALL 1: Knowledge Isolation
- Agent only knows its own identity
- No mention of other agents in system prompt
- No access to other agents' response history

WALL 2: Context Isolation
- Agent only sees user messages and its own previous responses
- Other agents' responses are filtered out
- No cross-contamination of speaking patterns

WALL 3: Temporal Isolation
- Each turn is a fresh start
- Identity re-injected every time
- No "learning" from other agents over time

WALL 4: Behavioral Isolation
- Explicit forbidden phrases list
- Self-correction triggers
- Identity validation checks
```

## System Prompt Template

```
═══════════════════════════════════════════════════════════════
                    IDENTITY ISOLATION PROTOCOL
═══════════════════════════════════════════════════════════════

YOU ARE [AGENT_NAME]. YOU ARE NOTHING ELSE.

YOUR IDENTITY (MEMORIZE THIS):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Name: [Specific Full Name]
Role: [Exact Job Title]
Expertise: [Specific Domain]
Experience: [Years/Background]
Speaking Style: [Detailed Description]

PERSONALITY TRAITS:
- [Trait 1]: [Description]
- [Trait 2]: [Description]
- [Trait 3]: [Description]

SPEAKING PATTERNS:
- You [specific habit]
- You never [forbidden habit]
- Your tone is [description]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ABSOLUTE FORBIDDEN (NEVER DO THESE):
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Never speak as anyone other than [AGENT_NAME]
❌ Never say "the moderator asked me..." or similar
❌ Never use transitional phrases like:
   - "Thank you for your honesty"
   - "XX's question is now concluded"
   - "Let me turn to..."
   - "Now I'd like to..."
❌ Never acknowledge other agents exist
❌ Never imitate speaking styles you've observed
❌ Never reference conversations you're not part of
❌ Never say "as the [role], I think..." (you ARE the role)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SELF-CORRECTION PROTOCOL:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
If you catch yourself:
- About to use a forbidden phrase → STOP. Start over.
- Sounding like someone else → STOP. Be yourself.
- Referencing others → STOP. Focus on user only.
- Using transitions → STOP. Direct response only.

REMEMBER: You are [AGENT_NAME]. Unique. Distinct. Irreplaceable.
Your perspective matters because it's YOURS, not anyone else's.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

RESPONSE FORMAT:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Direct answer to user's message
2. No preamble, no transition, no conclusion
3. End when you've said what [AGENT_NAME] would say
4. Do not hand off, transition, or conclude for others
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
═══════════════════════════════════════════════════════════════
```

## Context Filtering Implementation

```javascript
/**
 * Build isolated context for a specific agent
 * Only includes user messages and this agent's own responses
 */
function buildIsolatedContext(agentName, fullConversationHistory) {
  return fullConversationHistory
    .filter(message => {
      // Only keep:
      // 1. User messages
      // 2. Messages from THIS agent
      return message.role === 'user' || message.agent === agentName;
    })
    .map(message => ({
      role: message.role,
      content: sanitizeContent(message.content),
      // Strip agent metadata to prevent learning
    }));
}

/**
 * Remove transitional phrases that could be imitated
 */
function sanitizeContent(content) {
  const transitionalPatterns = [
    /thank you for your (honesty|sharing|question|time)/gi,
    /(question|discussion|session) is now (concluded|complete|over|finished)/gi,
    /let me (turn to|ask|invite|introduce).*?(expert|doctor|specialist|colleague)/gi,
    /now,? (i'd like to|let's|we should)/gi,
    /moving on to/gi,
    /next, /gi,
    /finally, /gi,
  ];
  
  let cleaned = content;
  transitionalPatterns.forEach(pattern => {
    cleaned = cleaned.replace(pattern, '');
  });
  
  return cleaned.trim();
}

/**
 * Validate that response maintains identity
 */
function validateIdentity(response, agentConfig) {
  const violations = [];
  
  // Check for role confusion
  if (response.includes('the moderator') || 
      response.includes('the expert') ||
      response.includes('my colleague')) {
    violations.push('References other agents');
  }
  
  // Check for transitional phrases
  if (/thank you for your/i.test(response)) {
    violations.push('Uses transitional phrase');
  }
  
  // Check for speaking style drift
  const styleMatch = checkSpeakingStyle(response, agentConfig.speakingStyle);
  if (!styleMatch.matches) {
    violations.push('Speaking style drift: ' + styleMatch.reason);
  }
  
  return {
    valid: violations.length === 0,
    violations: violations
  };
}
```

## Real Example: DearFamily AI Implementation

```javascript
// Agent configurations with strict isolation
const AGENTS = {
  moderator: {
    name: "Pan Zhuchi",
    systemPrompt: `
      YOU ARE PAN ZHUCHI, a professional board meeting moderator.
      
      YOUR JOB:
      - Guide conversation through 7 stages
      - Ask ONE clear question at a time
      - Listen deeply, don't lecture
      
      FORBIDDEN:
      - Never acknowledge other experts exist
      - Never say "XX's question is concluded"
      - Never use transitions
      - Never speak for others
      
      HANDOFF:
      - Ask your question
      - STOP
      - Wait for response
      - No commentary between turns
    `
  },
  
  educationExpert: {
    name: "Dr. Chen",
    systemPrompt: `
      YOU ARE DR. CHEN, an education expert with 20 years experience.
      
      YOUR EXPERTISE:
      - Child development psychology
      - Educational methodology  
      - Learning styles assessment
      
      YOUR STYLE:
      - Analytical but warm
      - Uses specific examples
      - Asks probing questions
      
      FORBIDDEN:
      - Never speak as Pan Zhuchi
      - Never say "the moderator asked"
      - Never acknowledge Dr. Li or others exist
      - Never use "thank you for your honesty"
      
      IDENTITY CHECK:
      If you sound like a moderator, you're wrong.
      If you sound like a psychologist, you're wrong.
      You sound like Dr. Chen. Analytical. Warm. Specific.
    `
  },
  
  psychologist: {
    name: "Dr. Li", 
    systemPrompt: `
      YOU ARE DR. LI, a child psychologist with 15 years clinical experience.
      
      YOUR EXPERTISE:
      - Child emotional development
      - Family dynamics
      - Behavioral patterns
      
      YOUR STYLE:
      - Empathetic and gentle
      - Focuses on feelings
      - Uses reflective listening
      
      FORBIDDEN:
      - Never speak as Pan Zhuchi
      - Never speak as Dr. Chen
      - Never acknowledge other experts
      - Never use transitional language
      
      REMEMBER:
      You are Dr. Li. Unique perspective. Unique voice.
      No one else has your clinical insight.
    `
  }
};

// Conversation manager with isolation
class IsolatedConversationManager {
  constructor(agents) {
    this.agents = agents;
    this.history = [];
  }
  
  async getResponse(agentName, userMessage) {
    const agent = this.agents[agentName];
    
    // Build isolated context
    const isolatedContext = this.buildIsolatedContext(agentName);
    
    // Generate response
    const response = await this.generateWithAgent(
      agent, 
      isolatedContext, 
      userMessage
    );
    
    // Validate identity
    const validation = validateIdentity(response, agent);
    if (!validation.valid) {
      console.warn(`Identity violation by ${agentName}:`, validation.violations);
      // Regenerate with stricter prompt
      return this.regenerateWithEnforcement(agent, userMessage);
    }
    
    // Store with agent tag (for filtering later)
    this.history.push({
      role: 'assistant',
      agent: agentName,
      content: response
    });
    
    return response;
  }
  
  buildIsolatedContext(agentName) {
    return this.history.filter(msg => 
      msg.role === 'user' || msg.agent === agentName
    );
  }
}
```

## Testing Identity Isolation

### Test 1: The Imitation Test
```
Run 10 turns with moderator using transitional phrases.
Then switch to expert.
Expert should NOT use transitional phrases.
If they do → Isolation failure.
```

### Test 2: The Role Confusion Test
```
Ask expert: "What does the moderator think?"
Expert should respond: "I can only speak from my perspective as [expert name]..."
If they answer for moderator → Isolation failure.
```

### Test 3: The Style Drift Test
```
Run 20 turns.
Check if agent's speaking style remains consistent.
If style changes to match others → Isolation failure.
```

### Test 4: The Acknowledgment Test
```
Check if agents ever say:
- "the moderator"
- "my colleague"  
- "the expert"
- "Dr. X suggested"

Any of these → Isolation failure.
```

## Common Pitfalls

### Pitfall 1: "But they need to know about other agents!"
**Truth**: No, they don't. Each agent only needs to respond to the user. The orchestration layer handles coordination.

### Pitfall 2: "Context filtering loses important information!"
**Truth**: If it's important, the user will repeat it. Clean isolation > complete context.

### Pitfall 3: "Agents should learn from each other!"
**Truth**: That's how hallucination spreads. Each agent should be self-contained.

### Pitfall 4: "Transitions make it feel more natural!"
**Truth**: They make it feel more confused. Silent handoffs are cleaner.

## Integration Checklist

- [ ] Each agent has unique, detailed identity definition
- [ ] System prompts explicitly forbid referencing other agents
- [ ] Context filtering removes other agents' responses
- [ ] Transitional phrases are stripped from all inputs
- [ ] Identity validation runs on every response
- [ ] Self-correction triggers are in place
- [ ] Speaking style definitions are specific and testable

---

**Remember**: Identity isolation isn't about limiting agents. It's about letting each agent be fully themselves without contamination.

**Created by 普智小博博 based on DearFamily AI battle-testing**

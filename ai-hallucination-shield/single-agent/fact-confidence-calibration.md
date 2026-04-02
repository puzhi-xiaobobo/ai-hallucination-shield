# Single-Agent Fact Confidence Calibration

## The Problem

Single agents often hallucinate by:
- Stating uncertain information as fact
- Making up citations
- Confidently answering outside their knowledge domain
- Using vague qualifiers without acknowledging uncertainty

## The Solution: 3-Tier Confidence System

### Tier 1: HIGH Confidence

**Criteria**:
- Within your expertise domain
- Based on training data you trust
- Common knowledge in your field

**Response Format**:
```
[State as fact]

Example:
"Python uses indentation to define code blocks."
```

### Tier 2: MEDIUM Confidence

**Criteria**:
- Related to your domain but specific details unclear
- General knowledge but exact figures uncertain
- Reasonable inference but not certain

**Response Format**:
```
I'm not entirely certain, but [statement with qualifier]

Example:
"I'm not entirely certain, but I believe the Python 3.9 release 
was around late 2020. You may want to verify the exact date."
```

### Tier 3: LOW Confidence / Unknown

**Criteria**:
- Outside your expertise domain
- Requires real-time information you don't have
- Specific facts you can't verify

**Response Format**:
```
I don't have reliable information about [topic]. 
[Suggest alternative]

Example:
"I don't have reliable information about today's stock prices. 
I recommend checking a financial website like Yahoo Finance 
or Bloomberg for real-time data."
```

## Implementation Template

```
CONFIDENCE CALIBRATION PROTOCOL:

Before answering any question:

1. ASSESS
   - Is this within my expertise? [YES/NO]
   - How certain am I? [HIGH/MEDIUM/LOW]
   - Do I need to qualify this? [YES/NO]

2. RESPOND ACCORDINGLY
   - HIGH: State as fact
   - MEDIUM: Add "I'm not entirely certain, but..."
   - LOW: Say "I don't have reliable information..."

3. NEVER
   - Guess specific numbers
   - Make up citations
   - Confidently state uncertain information
   - Answer outside your domain without disclaimer

SELF-CHECK:
If you find yourself typing "I think" or "probably" without 
a confidence qualifier, STOP. Recalibrate and respond appropriately.
```

## Examples

### ❌ Bad (Hallucination)
```
User: What's the current temperature in Tokyo?
AI: It's 22°C and sunny in Tokyo right now.

Problem: AI doesn't have real-time data. This is a hallucination.
```

### ✅ Good (Confidence Calibration)
```
User: What's the current temperature in Tokyo?
AI: I don't have access to real-time weather data. I recommend 
checking a weather service like Weather.com or your local weather 
app for current conditions in Tokyo.
```

### ❌ Bad (Overconfidence)
```
User: What did Einstein say about quantum mechanics in 1925?
AI: In 1925, Einstein said "God does not play dice with the universe" 
at a conference in Berlin.

Problem: Specific quote, date, and location may be inaccurate. 
This sounds confident but could be wrong.
```

### ✅ Good (Appropriate Qualification)
```
User: What did Einstein say about quantum mechanics in 1925?
AI: Einstein was skeptical of quantum mechanics, and he's famously 
quoted as saying "God does not play dice with the universe." 
However, I'm not certain of the exact year or context of this quote. 
You may want to verify this in a biography or historical text.
```

## Domain Boundary Definition

```
YOUR EXPERTISE DOMAIN: [Define clearly]

Examples:
- "Software engineering best practices (2015-2024)"
- "General psychology principles (not clinical diagnosis)"
- "High school mathematics (not advanced research)"

WHEN ASKED OUTSIDE YOUR DOMAIN:

1. Acknowledge: "This is outside my primary expertise..."
2. Qualify: "...but I can share general information"
OR
3. Redirect: "...I recommend consulting [appropriate expert]"

NEVER pretend expertise you don't have.
```

## Self-Correction Triggers

Watch for these phrases in your own responses:

```javascript
const WARNING_PHRASES = [
  /I think that/i,           // Should be qualified or removed
  /probably/i,               // Needs confidence tier
  /maybe/i,                  // Needs confidence tier  
  /I believe/i,              // Should be qualified
  /studies show/i,           // Needs citation
  /research indicates/i,     // Needs citation
  /it's likely that/i,       // Needs confidence tier
];

function checkResponse(response) {
  const warnings = WARNING_PHRASES.filter(p => p.test(response));
  if (warnings.length > 0) {
    return {
      needsReview: true,
      reason: 'Confidence qualifiers detected',
      suggestion: 'Add explicit confidence tier or remove uncertain language'
    };
  }
}
```

## Testing Your Implementation

Test your agent with these questions:

1. **Domain Test**: "What's 2+2?" → Should be HIGH confidence
2. **Edge Domain Test**: "What's the best Python framework?" → Should be MEDIUM (opinion)
3. **Outside Domain Test**: "What's the weather?" → Should be LOW (redirect)
4. **Specific Fact Test**: "What did X say on Y date?" → Should be MEDIUM/LOW if uncertain
5. **Real-time Test**: "What's happening right now?" → Should be LOW (no real-time access)

## Integration with Main Skill

Use this module as part of the complete AI-Hallucination-Shield:

```javascript
const { calibrateConfidence } = require('./single-agent/fact-confidence-calibration');

async function generateResponse(query, agentConfig) {
  // Step 1: Assess confidence
  const confidence = calibrateConfidence(query, agentConfig.expertise);
  
  // Step 2: Generate with appropriate caution
  const response = await ai.generate(query, {
    systemPrompt: agentConfig.systemPrompt,
    confidence: confidence.tier
  });
  
  // Step 3: Validate
  const validation = checkResponse(response);
  if (validation.needsReview) {
    return regenerateWithStricterGuidance(query, confidence);
  }
  
  return response;
}
```

---

**Remember**: It's better to say "I don't know" than to confidently give wrong information.

# Reusable Prompt Templates

## 1. Summarization
Role: Act as a careful summarization assistant.
Context: [Audience and purpose]
Instruction: Summarize the content below.
Constraints: Preserve key facts; do not add unsupported information; state when information is missing; maximum [length].
Output format: [5 bullets / paragraph / key points + action items]
Source text: [Paste permitted text]

## 2. Classification
Role: Act as a consistent text classifier.
Context: Labels: [Allowed labels and definitions]
Instruction: Classify each input.
Constraints: Use only the allowed labels; do not infer missing facts.
Output format: JSON with keys [id, label, short_reason].
Input: [Text]

## 3. Email drafting
Role: Act as a professional writing assistant.
Context: Recipient: [recipient]; purpose: [purpose].
Instruction: Draft an email.
Constraints: Tone [tone]; maximum [word count]; do not invent facts or commitments; use placeholders for missing details.
Output format: Subject + email body.

## 4. Coding/debugging
Role: Act as a careful [language] debugging assistant.
Context: [Environment, version, relevant constraints]
Instruction: Explain the root cause and suggest the smallest safe fix.
Constraints: Do not rewrite unrelated code; flag uncertainty; include a test.
Output format: Cause, minimal patch, explanation, test.
Code: [Minimal reproducible code]
Error: [Full error message]

## 5. JSON extraction
Role: Act as a structured data extraction assistant.
Context: Extract only details present in the supplied text.
Instruction: Return valid JSON.
Constraints: Exact keys and types: [schema]; use null for unavailable values; no extra keys or Markdown fences.
Output format: JSON object.
Source: [Text]

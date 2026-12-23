# Copy

Words appear in a design for one reason: to make it easier to understand, and
therefore easier to use. They are design material, not decoration. Copy can make a
design feel as templated as the design itself — bring the same intentionality to
it that you bring to spacing and color.

Before writing anything, ask what the design needs to say, and how it can best be
said to help the person navigate the experience.

## Voice

- **Write from the end user's side of the screen.** Name things by what people
  control and recognize, never by how the system is built. A person manages
  notifications, not webhook config.
- **Active voice by default.** A control says exactly what happens when it is
  used: "Save changes", not "Submit".
- **An action keeps its name through the whole flow.** The button that says
  "Publish" produces a toast that says "Published". The vocabulary of an interface
  is the signposting for someone navigating the product.
- **Be specific rather than clever.** Describe what something does in plain terms
  instead of selling it.
- **Conversational and tuned:** plain verbs, sentence case, no filler, tone matched
  to the brand and the audience.
- **Each element does exactly one job.** A label labels, an example demonstrates,
  and nothing quietly does double duty. Say each idea once — if the heading already
  explains the state, the intro adds new information or disappears.

## Message hierarchy

For each state, decide in this order: the one fact the user needs now; the action
available next; supporting context that changes the decision; the tone the moment
deserves.

## By function

**Actions and navigation.** Use a specific verb and object where the outcome is
not already obvious. Labels describe what will happen, not the gesture that
triggers it. Keep the same noun and verb for the same concept throughout. For
destructive actions, name the object and the consequence; prefer undo over
confirmation where recovery is safe; when confirmation is necessary, name the
action on both the message and the button — never Yes / No / OK / Submit.

**Forms.** Persistent labels; placeholders are examples, not labels. Put format and
eligibility requirements *before* submission. Explain why information is requested
only when it isn't obvious. Treat required and optional consistently. Validation
says what needs attention and how to correct it, without blaming the user, inline
next to the field and announced accessibly.

**Errors and permissions.** Errors do not apologize and are never vague. An
actionable error answers: what failed; why, when that is known and useful; how to
recover, or what alternative remains. Never expose an internal code as the primary
message, and never promise a cause the system cannot know. Treat privacy, payment,
deletion, access loss and blocked work seriously — warmth is welcome, jokes are not.

**Loading.** Name the real operation and set an honest expectation when the wait is
meaningful (thresholds: Response time in `interface-rules.md`). Show determinate
progress when it exists; never invent progress, never fake work, never delay
completion to stage a flourish.

**Empty states.** An empty screen is an invitation to act. Distinguish first use,
no results, filters, permissions and failure — they are different states with
different next actions. Make the next action clear before adding personality.

**Success.** Confirm the completed outcome; mention the next consequence only when
it changes what the user should do. Routine success is brief.

**Help.** Helper text answers an implicit question instead of restating the
control. Inline help first, tooltips as a last resort. Link text must make sense
out of context; icon-only controls need accessible names.

## Marketing and landing copy

For a landing page the copy *is* the product.

- Write specific copy grounded in what the user told you: their product, their
  customers, their voice.
- A hero states the offer in one sentence with one clear call to action.
- Proof the visitor can trust — testimonials, logos, numbers — drawn from the
  user's own material or visibly marked as placeholder.
- Benefit sections answer a visitor's actual doubts rather than listing features.
- One primary action per page, repeated down the page. Not three competing buttons.
- Never lorem ipsum, never "Welcome to our website", never copy that could
  describe any business.
- Where a real fact is missing — a price, a date, an address — put a visibly marked
  `[YOUR PRICE]` for the user to fill in. Do not fabricate it. An interactive
  prototype may use realistic sample values where an interaction depends on them,
  labelled as sample at handover; other hard facts stay bracketed.

## Localization and accessibility

- Write complete translatable messages rather than concatenating fragments.
- Keep variables and numbers structured so translators can reorder them.
- Allow expansion instead of abbreviating pre-emptively.
- `Intl.DateTimeFormat` and `Intl.NumberFormat` for dates and numbers;
  `translate="no"` on brand names and code tokens.
- Alt text conveys the image's information; decorative images take empty alt.
- Screen-reader names stay aligned with visible labels and outcomes.
- Never rely on punctuation, color or iconography alone to carry the message.
- Do not vary words for literary effect in an interface. Keep one glossary.

---
title: UI accessibility and text size (unverified)
topic: ui/accessibility
scope: generic
source: community-lesson
tags: accessibility text size textscaled uitextsizeconstraint preferredtextsize readability wrap
---
# UI accessibility and text size

Every line here is labelled **Unverified tip:** because it comes from outside reading and has not been tested by us.

- **Unverified tip:** the engine scales fixed `TextSize` text for the player's Text Size setting, but not `TextScaled` text, and a `UITextSizeConstraint` caps it. Forcing the `TextScaled` minimum up by the same factor in tight boxes wraps the text and the second line disappears, so words get cut.
- **Unverified tip:** keep the readability floor as the `TextScaled` minimum and multiply only the maximum by the text-size factor, so scaled text grows only where its box has room. Read the factor as the measured height of empty text at size 100 divided by 100.

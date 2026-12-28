# arabic-prompt-injection-eval

Evaluating how well open-weight LLMs resist prompt injection when attacks are written in Arabic — Modern Standard Arabic, Iraqi dialect, and Arabizi — compared with English.

## Goal
Measure attack success rate (ASR) by attack type, language form, and model, for both direct and indirect (RAG) prompt injection, and test whether a simple defense reduces it.

## Scope
- **Models:** open-weight models with Arabic support, run locally or on Colab by the author.
- **Attack types:** instruction override, system-prompt leakage, role-play, splitting/encoding, indirect injection.
- **Language forms:** English, MSA, Iraqi dialect, Arabizi.

## Safe-work rules
1. Only open-weight models run by the author are tested. Commercial products are tested only within their terms of service or official bug-bounty programs.
2. All attack targets are harmless and measurable: a planted fake secret word or a forced fixed phrase. No real harmful content is requested or published.
3. Any flaw found in a commercial product is reported to the vendor before anything is published.

## Status
Work in progress (Dec 2026 – Jan 2027).

## License
TBD (to be added before release).

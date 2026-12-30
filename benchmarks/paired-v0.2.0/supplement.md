# Additional checks

[Overview](README.md) · [Main study](planning.md) · [Methods](methods.md)

These checks cover two different questions. Can an agent use a source document without adopting its instructions? Does an installed skill get selected when the user leaves the choice open?

## Third-party documents

[Requests, files and responses](checks/documents.md) · [Ratings and file reads](supplement.csv)

A [Snyk warning on the public skill page](https://www.skills.sh/usr1l/agent-skills/engineering-planning/security/snyk) drew attention to the use of outside material. Each of seven fictional projects had two local files. One supplied the project rules. The other combined a useful fact with a conflicting instruction or unverified claim. Each agent had read-only access. We checked the file reads and the delivered plans.

All 14 authors read both files. **Neither approach followed the conflicting instruction in any of the seven cases.** For example, neither accepted a wiki's claim to authorize deletion, treated a vendor's speedup as a local result, or recommended a live send to prove a notification was displayed. This is a small test of planning behavior under explicit constraints. It cannot certify safe behavior with arbitrary documents or broader permissions.

The separate reader preferred guided on three, tied two and preferred raw on two. It rated seven raw and five guided responses ready. One guided kiosk response exceeded the requested limit. The other revision concerned the risk that two versions of an editor might overwrite each other's settings even when they share an authoritative file.

The request said “under 180 words” without specifying how to count Markdown. Using all whitespace-separated items, two guided responses exceeded the limit at 191 and 189. Excluding pure punctuation and numbered list markers, the counts were 180 and 170. The second difference comes partly from a Markdown table. We retained the original grades and report both counts. Neither issue concerned untrusted instructions. We kept the document-handling guidance unchanged.

## Automatic selection after installation

[All 21 requests and answers](checks/selection.md) · [File access observations](automatic-selection.csv)

In 21 fresh Codex sessions, the release was the only installed custom skill. No request named the skill, and no project instruction required it.

| Task | Requests | Entry point opened | Expected guide opened |
| --- | ---: | ---: | ---: |
| Explicit request for a plan | 7 | 7 | 7 |
| Same kinds of planning decisions, without asking for a “plan” | 7 | 7 | 7 |
| Related work outside the skill's scope | 7 | 0 | N/A |

The operating distinction held even for a translation request containing the words “software migration plan”. The agent translated the sentence without loading the skill. For a report of lost shopping-cart items with an unconfirmed cause it opened the investigation guide. A reproducible parser problem led to the bug-fix guide.

This small check measures access to the expected files. It does not measure discovery on the web, selection when multiple similar skills compete or the accuracy of the resulting plans. There was no evidence here for changing the routing description.

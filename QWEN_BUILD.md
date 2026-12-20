# Local Qwen4 contribution

The combat parser began as three code-generation responses from `qwen4:latest`,
called through Ollama on this computer. Qwen generated the initial direct-damage,
indirect-damage, and identity parsing functions. Codex assembled, reviewed, corrected,
and tested that code, and implemented the surrounding application.

| Generated component | Output tokens |
| --- | ---: |
| Direct damage and melee verb mapping | 853 |
| Damage over time and damage shields | 463 |
| Player, NPC, and pet identity signals | 932 |
| Total | 2,248 |

All three responses completed normally. Generation used a 2,048-token context,
batch size 64, temperature 0.1, and disabled thinking. The temporary Ollama server
was configured with `CUDA_MODULE_LOADING=EAGER`; its CUDA v13 GPU discovery timed
out and it fell back to CUDA v12 before successful generation. This does not
establish that EAGER alone resolved the earlier CUDA failures.

Integration added cached, locale-independent timestamps. Review corrected punctuation,
singular `point`, comma-separated damage, target-name preservation, spell versus melee
classification, and overly broad player/pet inference. Additional observed melee verbs,
damage-shield variants, critical
modifiers, and ownership expiry were added. Quoted chat and damage without an
identifiable attacker are excluded from attributed DPS.

Validation includes 18 representative damage formats plus identity, pet lifecycle,
malformed-input, and noncombat regression cases in `tests/test_parser.py`. A read-only
scan of the available combat log processed 5,591,643 lines and recognized 1,925,205
damage events in 38.37 seconds before the final `gore/gores` verb addition. Timing is
specific to that machine and run; it is not a performance guarantee.

The meter itself uses deterministic Python parsing. Qwen and Ollama are not required
to run the finished application, and combat logs are not sent to a model at runtime.

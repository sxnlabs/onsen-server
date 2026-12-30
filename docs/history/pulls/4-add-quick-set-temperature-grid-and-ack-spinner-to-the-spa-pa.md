# Add quick-set temperature grid and ACK spinner to the spa panel

Pull request #4

- Auteur : 4e4c52
- État : MERGED
- Créée : 2026-06-15T14:18:26Z
- Mise à jour : 2026-06-15T14:36:34Z
- Fermée : 2026-06-15T14:34:40Z
- Fusionnée : 2026-06-15T14:34:40Z
- Fusionnée par : 4e4c52
- Branche : `feature/setpoint-quickset` vers `main`
- Commit de fusion : `fde9fcda0e8f69ce60a3ce07ccca9797f6f8e8ba`
- Checks : aucun
- URL d'origine : https://github.com/sxnlabs/onsen-server/pull/4

## Description

## What

- **Quick-set temperature grid** under the existing +/− stepper: a balanced grid of setpoint buttons spanning **25–40 °C in even 3° steps (25 / 28 / 31 / 34 / 37 / 40)**, laid out 3×2, that jump straight to a target in **one** spa round-trip instead of stepping degree by degree. The active setpoint is highlighted. The +/− stepper still covers every degree (and the 20–40 hardware range).
- **Command-in-flight spinner**: an overlay shown until the spa ACKs a write (preset *and* toggles). Placed **outside `#panel`** so the ~10 s SSE refresh can't drop it mid-request, and it captures taps so rapid clicks don't queue serialized round-trips over the tunnel.

## Why

Each +/− press is a full read-before-write round-trip to the spa over WireGuard, serialized on the single TCP connection — so stepping 29 → 36 felt slow with no feedback. The grid removes the repeated round-trips; the spinner makes the inherent latency legible and prevents click queueing.

## Tests

Added `test_panel_renders_quickset_grid` and `test_index_wires_command_spinner`. Full suite green (207 passing).

## Deploy

Already deployed to **delta** on this branch (image rebuilt, container healthy, spa online). After merge, repoint delta back to `main`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)


## Fils de revue

### web/templates/_panel.html:57 (résolu)

**chatgpt-codex-connector** (2026-06-15T14:22:08Z) sur le commit `59d41d747ca8237844bb17b99c518f7660fbe184`

```diff
@@ -42,20 +42,34 @@
 
   <div class="setpoint">
     <button class="step" hx-post="/preset/{{ st.preset_temp - 1 }}" hx-target="#panel" hx-swap="innerHTML"
+            hx-indicator="#cmd-spinner" hx-disabled-elt="this"
             {% if st.preset_temp <= 20 %}disabled{% endif %} aria-label="{{ t('panel.lower_setpoint') }}">−</button>
     <span class="val">{{ st.preset_temp }}<small>°{{ st.unit }}</small><em>{{ t('panel.consigne') }}</em></span>
     <button class="step" hx-post="/preset/{{ st.preset_temp + 1 }}" hx-target="#panel" hx-swap="innerHTML"
+            hx-indicator="#cmd-spinner" hx-disabled-elt="this"
             {% if st.preset_temp >= 40 %}disabled{% endif %} aria-label="{{ t('panel.raise_setpoint') }}">+</button>
   </div>
 
+  {% set quick_temps = [25, 30, 34, 36, 38, 40] %}
+  <div class="temp-grid" role="group" aria-label="{{ t('panel.quickset') }}">
+    {% for temp in quick_temps %}
+    <button class="temp-chip{% if temp == st.preset_temp %} is-current{% endif %}"
+            hx-post="/preset/{{ temp }}" hx-target="#panel" hx-swap="innerHTML"
```

**<sub><sub>![P2 Badge](https://img.shields.io/badge/P2-yellow?style=flat)</sub></sub>  Disable the current quick-set chip**

When `temp == st.preset_temp`, this rendered chip still posts `/preset/<current>`. The preset route always calls `scheduler.note_manual("preset")` after `set_preset()` returns (`web/main.py:574`), and the client short-circuits unchanged setpoints, so simply tapping the highlighted/current chip creates a 60-minute preset override without changing the spa. In the context of an upcoming scheduled eco/comfort change, that no-op tap prevents automation from adjusting the setpoint; make the current chip disabled or omit its `hx-post`.

Useful? React with 👍 / 👎.

**4e4c52** (2026-06-15T14:28:18Z) sur le commit `59d41d747ca8237844bb17b99c518f7660fbe184`

Fixed in 0cdfc05: the current chip is now disabled (still highlighted), so it can no longer post a no-op /preset that armed a 60-min manual override and blocked scheduled eco/comfort changes.

## Revues

**chatgpt-codex-connector** : COMMENTED (2026-06-15T14:22:08Z)


### 💡 Codex Review

Here are some automated review suggestions for this pull request.

**Reviewed commit:** `59d41d747c`
    

<details> <summary>ℹ️ About Codex in GitHub</summary>
<br/>

[Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you
- Open a pull request for review
- Mark a draft as ready
- Comment "@codex review".

If Codex has suggestions, it will comment; otherwise it will react with 👍.




Codex can also answer questions or update the PR. Try commenting "@codex address that feedback".
            
</details>

**4e4c52** : COMMENTED (2026-06-15T14:28:18Z)

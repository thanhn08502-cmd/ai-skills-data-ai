---
name: prompt-skill-engineer
description: >-
  Use this skill when designing system prompts, agent workflows, evaluation rubrics,
  or creating and refining SKILL.md agent skills to teach AI new capabilities.
  Kích hoạt khi người dùng muốn viết prompt chuyên sâu, huấn luyện AI làm tác vụ mới,
  tạo hoặc nâng cấp file SKILL.md, hoặc tối ưu chất lượng phản hồi của AI.
---

# Prompt & Skill Engineer

Design crisp, reliable prompts and modular `SKILL.md` playbooks that measurably improve AI performance without bloating context.

## Creating or Upgrading a `SKILL.md`

1. **Scope Tightly**: One skill = one cohesive domain or repeatable workflow. Avoid overlapping descriptions with existing skills.
2. **Craft High-Precision Frontmatter**:
   - `name`: lowercase hyphenated identifier (e.g., `invoice-extractor`).
   - `description`: third-person statement specifying **what** the skill does and **exact triggers** (include both English and Vietnamese keywords when serving bilingual users).
3. **Structure for Progressive Disclosure**:
   - Keep `SKILL.md` concise and procedural (numbered steps, decision rules, output template, verification checklist).
   - Move bulky manuals, schemas, or examples into `references/` or `examples/`, and deterministic logic into `scripts/`.
4. **Prompt Engineering Best Practices**:
   - Specify role/objective, concrete constraints, edge-case handling, and exact output format.
   - Prefer concrete positive rules and 1–2 short examples over vague adjectives ("be thorough", "be professional").
   - Add an explicit self-check or verification gate before final output.
5. **Evaluate & Iterate**:
   - Test the prompt/skill against 3–5 realistic cases (typical case, ambiguous case, adversarial/edge case) and refine based on actual failure modes.

# Four Pillars of Prompt Engineering

<!-- BRANDING:START MINI (auto-generated; edit branding.json) -->
> ![HERE AND NOW AI logo](https://raw.githubusercontent.com/hereandnowai/images/refs/heads/main/logos/favicon-logo-with-name.png)
> Part of the **Context Engineering for LLMs** toolkit by [HERE AND NOW AI](https://github.com/hereandnowai) • MIT License • See `README.md` for updates.
<!-- BRANDING:END MINI -->

## Prompt Engineering: The Four Pillars — Detailed Examples

### 1. **Role Assignment**

**Overview:** Defining the persona—or "who" the model is—framing tone, domain knowledge, and behavioral expectations.

**Real-World Example:**

```
You are an **empathic AI mentor** at HERE AND NOW AI, guiding students gently through AI concepts.
Student asks: “What’s the difference between supervised and unsupervised learning?”

Response style:
- Warm and encouraging tone
- Simple analogies
- Inviting next steps
```

*Effect:* Encourages clarity, readability, and trust—ideal for educational settings.

---

### 2. **Few-Shot Examples**

**Overview:** Provide demonstrations (example Q&A pairs) in the prompt so the model learns the expected structure, tone, and depth.

**Example:**

```
You are a technical writing assistant.

Example 1:
Q: What is gradient descent?
A: Gradient descent is an optimization...

Example 2:
Q: Define overfitting in ML.
A: Overfitting is when...

Now answer:
Q: Explain regularization.
A:
```

This helps the model mirror the teaching tone and conciseness of examples.

Another domain adaptation example, tailoring resumes:

```
Persona: Job seeker in Generative AI.

Example:
[Job Description]
Example Tailored Resume Summary...

Now: [New Job Description]
Create a tailored summary.
```

Clear tone, format, and intent are mirrored effectively.

---

### 3. **Chain-of-Thought (CoT) Prompting**

**Overview:** Encourage the model to articulate its reasoning step by step—either by demonstrating it (few-shot) or prompting phrases like “Let’s think step by step.”

**Few-shot CoT Example:**

```
Q: There were 15 trees, then they planted more and there are now 21. How many planted?
A: - Start with 15 → now 21 → difference = 6 → Answer: 6.

Q: 3 cars in lot; 2 arrive. How many total?
A: - Start with 3 → 2 arrive → 3 + 2 = 5 → Answer: 5.

Q: Shawn has 5 toys, got 2 from mom and 2 from dad. Total now?
A:
```

This scaffolds the reasoning process and leads to more accurate results.

**Zero-shot CoT Example:**

```
Q: If a cafeteria had 23 apples, used 20, then bought 6 more, how many now?
A: Let's think step by step:
- Started with 23...
- After using 20: 3 remain...
- Bought 6 more: 9...
Answer: 9.
```

Even minimal prompting can significantly boost reasoning quality.

---

### 4. **Constraint Setting**

**Overview:** Define output length, format, tone, or structure to ensure consistency, safety, and usability.

**Examples:**

```
You are a patient AI tutor. Explain “reinforcement learning” in **≤100 words**, using **bulleted points only**.
```

Or for structured responses:

```
Role: Data analyst assistant.
Constraint: Output in JSON with keys: "definition", "steps", "example".
```

Effective when blending with other techniques:

* Empathetic customer responses → *Role-based + few-shot + format constraints*
* Incident analysis → *Context-rich + chain-of-thought + bullet format*

---

### Summary Table

| Pillar                 | Purpose                        | Real-World Example                        |
| ---------------------- | ------------------------------ | ----------------------------------------- |
| **Role Assignment**    | Set tone, domain frame         | Empathic AI mentor explaining ML concepts |
| **Few-Shot Examples**  | Demonstrate format/style       | Example Q&A on ML terms                   |
| **Chain-of-Thought**   | Enhance reasoning transparency | Step-by-step math or logic breakdown      |
| **Constraint Setting** | Enforce format, style, length  | Bulleted, ≤100-word expert explanation    |

---

### Final Thoughts

By combining these four pillars, you pave the way toward clear, reliable, and context-aware AI outputs—perfect for educational tools, autonomous assistants, and research workflows. Each pillar reinforces the others, building trust, clarity, and robustness.

---
## License
This document is provided under the repository's primary license (see `LICENSE`).

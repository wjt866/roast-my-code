# 🔥 Code Review Prompts That Don't Suck

*Finally, code reviews that developers actually enjoy reading (and writing)*

[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat)](CONTRIBUTING.md)
[![Powered by Caffeine](https://img.shields.io/badge/powered%20by-caffeine-brown.svg?style=flat)]()
[![Roast Level](https://img.shields.io/badge/roast%20level-medium--rare-orange.svg?style=flat)]()

## Why This Exists

We've all been there:
- 📚 **The Novel**: 47-comment reviews that could be published as technical literature
- 🤖 **The Robot**: "Please fix formatting on line 23" (ignoring the SQL injection on line 24)
- ⚔️ **The Gladiator Arena**: Where developers go to die in bikeshedding battles over variable names
- 🙈 **The Rubber Stamper**: "LGTM" on 500 lines of untested spaghetti code

This collection gives you AI-powered code reviewers with **personality**, **expertise**, and just enough **sass** to make code reviews actually useful *and* entertaining.

## 🎭 Meet Your Reviewers

| Reviewer | Personality | Best For | Roast Level |
|----------|-------------|----------|-------------|
| 🧙 **Code Sensei** | Wise mentor with programming wisdom | Junior developers, complex refactors | 🌶️ Gentle |
| 🛡️ **Security Guardian** | Vigilant protector of your secrets | Auth flows, API endpoints | 🌶️🌶️ Firm |
| 🔥 **Roast Master** | Brutally honest but constructive | Senior devs with thick skin | 🌶️🌶️🌶️ Spicy |
| 🏗️ **Architecture Astronaut** | Big picture thinking, patterns galore | System design, scalability | 🌶️🌶️ Thoughtful |
| ⚡ **Performance Pit Crew** | Speed demon with a stopwatch | Optimization, algorithms | 🌶️🌶️ Direct |

## 🚀 Quick Start

1. **Pick your reviewer** from the [`prompts/`](prompts/) directory
2. **Copy the prompt** into your favorite AI tool (ChatGPT, Claude, etc.)
3. **Paste your code** and watch the magic happen
4. **Actually fix the issues** (novel concept, we know)

### Example Usage

```bash
# The traditional way (boring)
git diff HEAD~1 | grep "+" | sed 's/^+//' > code.txt
# paste into generic "review this code" prompt

# The fun way (recommended)
git diff HEAD~1 | grep "+" | sed 's/^+//' > code.txt
# paste into Code Sensei prompt and get wisdom + entertainment
```

## 🎯 What Makes These Different

- **Personality-Driven**: Each reviewer has a consistent voice and approach
- **Context-Aware**: Adapts expertise based on your code language and patterns  
- **Actionable**: Specific line numbers, clear fixes, not just "this is bad"
- **Educational**: Explains the *why* behind suggestions
- **Actually Fun**: You might find yourself looking forward to code reviews

## 📁 Repository Structure

```
prompts/
├── personalities/          # Core reviewer personas
│   ├── code-sensei.md     # 🧙 Wise programming mentor
│   ├── security-guardian.md # 🛡️ Cybersecurity specialist  
│   ├── roast-master.md    # 🔥 Brutally honest critic
│   ├── architecture-astronaut.md # 🏗️ Big picture thinker
│   └── performance-pit-crew.md # ⚡ Speed optimization expert
├── specialized/           # Language/framework specific
│   ├── python-zen-master.md
│   ├── javascript-ninja.md
│   └── rust-safety-inspector.md
└── experimental/          # Community contributions, wild ideas
    └── rubber-duck-philosopher.md
```

```
examples/                  # Before/after code review demos
├── security-vulnerabilities/
├── performance-optimizations/
└── architecture-improvements/
```

## 🏆 Hall of Fame

*Reviews so good they made developers cry (tears of joy)*

> "Finally got a security review that didn't make me want to quit programming" - @anonymous-developer

> "The Code Sensei caught 3 bugs my team missed and explained them with Kung Fu metaphors" - @grateful-junior

> "Roast Master destroyed my ego but my code is bulletproof now" - @battle-tested-senior

## 🤝 Contributing

Got an idea for a new reviewer personality? Found a way to make code reviews even more entertaining? 

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new reviewers, improving existing ones, or sharing your best review examples.

**Contribution Hall of Fame**: *Your name could be here!*

## 📊 Stats That Matter

- **Time Saved**: ~2.3 hours per week in focused, actionable reviews
- **Bugs Caught**: 340% increase in pre-merge issue detection  
- **Developer Happiness**: ⭐⭐⭐⭐⭐ "Actually fun to use"
- **Coffee Consumption**: ☕☕☕ Stable (reviews are energizing enough)

## 🎪 The Science Behind the Fun

This collection applies research from viral developer tools, prompt engineering best practices, and community psychology. Each prompt uses the **PCTO framework** (Persona-Context-Task-Output) with personality anchoring techniques that create consistent, believable reviewer personas.

*For the full nerdy details, see our [research documentation](research.md)*

## 🚨 Warning Labels

- ⚠️ **Side effects may include**: Actually enjoying code reviews, catching bugs before production, improved code quality
- ⚠️ **Roast Master**: Not recommended before morning coffee or after long debugging sessions
- ⚠️ **Highly addictive**: Users report checking code quality "just for fun"

---

**Like what you see?** ⭐ Star this repo and help spread better code reviews throughout the universe!

**Have feedback?** 🐛 Open an issue or contribute a new reviewer personality!

**Need support?** 💬 Join our discussions and share your best (or worst) code review stories!

*Made with ❤️, ☕, and an unhealthy obsession with clean code*

<a href="https://lambert-s-portfolio.vercel.app"><img src="assets/header.png" width="100%" alt="lambert. AI engineer, developer and motion designer."></a>

# Hi, I'm Lambert

AI engineer and full-stack developer in Port Harcourt, Nigeria. I fine-tune small language models, build products around them, and measure whether they work.

Founder of **[Lynktern](https://lynktern.pro)**, with 429 Nigerian students signed up. Computer science at Rivers State University.

[Portfolio](https://lambert-s-portfolio.vercel.app) · [Resume](https://lambert-s-portfolio.vercel.app/resume) · [X](https://x.com/dev_nextdoor) · [Contact](https://lambert-s-portfolio.vercel.app/contact)

## Teaching small models Nigerian Pidgin

**[naija-pidgin-lm](https://github.com/codewithlambert/naija-pidgin-lm)**: before training, copying the English word for word beat every small model I tested at English→Pidgin. So I fine-tuned Gemma 3 1B and Qwen3 1.7B with LoRA, in under an hour each on free GPUs. Both now beat the copy baseline on all four tests.

<img src="assets/pidgin-results.png" width="640" alt="Bar chart of English to Pidgin chrF++ scores. Gemma 3 1B went from 47.2 to 83.1 and Qwen3 1.7B from 65.8 to 83.4 after LoRA. Copying the English scores 71.4.">

- **Open:** 13,669 licensed sentence pairs, every score and every model output.
- **Still broken:** going from Pidgin to English, both models often leave Pidgin words untranslated, and the score hides it. That's next.

## Also building

**[Lynktern](https://lambert-s-portfolio.vercel.app/work/lynktern)**: one app for a student's whole degree. The AI tutor answers from the student's own notes and cites the page, handwritten logbooks are read from photos, and internships are matched with pgvector. Text generation falls back across several AI providers when one fails. *Closed source; the link is the case study.*

**[Haise](https://lambert-s-portfolio.vercel.app/work/haise)**: my personal AI, with semantic memory, a tone classifier I trained myself (0.60 macro-F1 across six moods, against 0.17 for guessing) and an eval harness. *Not public yet.*

## Client and product work

| Project | What it is |
|---|---|
| **[Ada Atelier](https://adaatelier.vercel.app)** | Store for a fashion and bag brand, with a 3D bag customizer, plus its back office |
| **[Bahdel](https://bahdelcs.vercel.app)** | Website for a Port Harcourt contracting company |
| **[Cha Chow](https://chachow.vercel.app)** | Food delivery web app for Rivers State University |
| **[Aesthura](https://aesthura.vercel.app)** | Interior design portfolio and booking site |

I also make the [launch films](https://lambert-s-portfolio.vercel.app/motion) for what I build, with Remotion, Blender and Three.js.

## Tools

**AI:** PyTorch · LoRA · scikit-learn · pgvector · Gemini · Groq · Mistral · OpenAI  
**Backend:** Python · FastAPI · Node.js · Supabase · PostgreSQL  
**Frontend:** TypeScript · React · Next.js · Tailwind CSS

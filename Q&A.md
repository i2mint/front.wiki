
# Why not just use streamlit?

_(Talking specifically about the `opyrator` package:) Seems interesting but my immediate (and not at all knowledgable) reaction is that streamlit is super easy already. I fear that expect for the simplest cases it may make more sense to just go with pure streamlit. Am I missing something?_

(1) As far as semi-automatic UI generation:

Perhaps I'm missing something, but as far as I remember, we spent, as a team 100s of hours on the UI side, and though some of that may have been learning, I'm pretty sure if you were asked to do 5 similar apps (or changes/additions to the existing), the time spent on the UI aspect. Why? Probably because concerns are entangled. If business logic is separate by design, all you need is to write the code for the new business logic.

(2) As far as opyrator

I don't know it enough to tell for sure, but it seems that the webservice concern is separable. (If that's true) this means that had you built your POCs with that, the UI devs could have just replaced the frontend side (reusing the webservice as is.

See this [opyrator highlights](https://github.com/ml-tooling/opyrator#highlights) that there's even more:
- 🪄  Turn functions into production-ready services within seconds.
- 🔌  Auto-generated HTTP API based on FastAPI.
- 🌅  Auto-generated Web UI based on Streamlit.
- 📦  Save and share as self-contained executable file or Docker image.
- 🧩  Reuse pre-defined components & combine with existing Opyrators.
- 📈  Instantly deploy and scale for production usage.

(3) Recursion argument

The same question could be asked about `streamlit` (or `dash`, or other similar tools). 
Why not just use whatever those packages are using? 
Recurse, finding arguments for and against at every step, until you get to machine language and get some (balanced) clarity on the question.

Can we go to high up the abstraction/boilerplate_reducing stack? 
Of course. 
Even machine language is still the best tool, even today, in some contexts. 
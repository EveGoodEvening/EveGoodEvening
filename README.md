I'm EveGoodEvening. I tune AI coding agents and build plugins for them, write small libraries, make 3D browser games, and explain AI with pictures.

## Agent configs & plugins

<!-- One tbody per row keeps GitHub from striping every second row. -->
<table>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/auto-mode-gateway"><b>auto-mode-gateway</b></a><br>
        A tool-use safety gateway between coding agents (Claude Code, Codex, WorkBuddy) and an untrusted model relay — it holds back executable tool calls in Anthropic Messages, OpenAI Responses and Chat Completions responses until local rules, a separately trusted decision model or a human approve them. Not a sandbox.
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/job-farm-monitor"><b>job-farm-monitor</b></a><br>
        A self-hosted dashboard that shows what every coding agent (Claude Code, Codex CLI, oh-my-pi) on each of your machines is doing — working, waiting for permission or an answer, done, or errored. Agents report through their own hooks; one codebase deploys to Cloudflare Workers, Railway or Vercel. English and Chinese, works on a phone.
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/cli-usage-api"><b>cli-usage-api</b></a><br>
        A local terminal dashboard for AI subscription quotas and prepaid credit balances — Claude subscription and Platform, Codex, Grok and OpenAI Platform — with an optional token-protected HTTP API and a separate web frontend. Provider reads are read-only.
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/easy-board"><b>easy-board</b></a><br>
        Board Desk, a sign-in and team front end for <a href="https://github.com/vercel/board">Vercel Board</a>, the message board where a team and its coding agents share channels, threads and tasks. Runs locally over HTTPS on 127.0.0.1 with your own auth and Board configuration. Independent; not affiliated with Vercel.
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/dsh-autoresearch"><b>dsh-autoresearch</b></a><br>
        An unofficial <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness</a> plugin for bounded, metric-driven optimization, inspired by Karpathy's autoresearch — an agent edits files in an isolated Git worktree, and only changes that strictly improve a host-run evaluator's score are kept.<br>
        To use: <a href="https://www.npmjs.com/package/dsh-autoresearch"><code>dsh-autoresearch</code></a> on npm.
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/dsh-llmwiki"><b>dsh-llmwiki</b></a><br>
        An unofficial <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness</a> plugin for a local-first Markdown wiki, inspired by Karpathy's LLM Wiki — hash-pinned sources, pages that cite them, lexical search, and model-free lint.<br>
        To use: <a href="https://www.npmjs.com/package/@evegoodevening/dsh-llmwiki"><code>@evegoodevening/dsh-llmwiki</code></a> on npm.
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td valign="top">
        <a href="https://github.com/EveGoodEvening/dsh-shake"><b>dsh-shake</b></a><br>
        An unofficial <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness</a> plugin for manual context cleanup — replaces old tool output and large code or XML blocks with short placeholders, while keeping the original text retrievable through <code>shake_read</code>.<br>
        To use: <a href="https://www.npmjs.com/package/dsh-shake"><code>dsh-shake</code></a> on npm.
      </td>
    </tr>
  </tbody>
</table>

## Libraries

<table>
  <tr>
    <td valign="top">
      <a href="https://github.com/EveGoodEvening/v-ai-go-sdk"><b>v-ai-go-sdk</b></a><br>
      Experimental unofficial Go client for Vercel AI Gateway — Responses, Chat Completions (with streaming), and Evaluation APIs.<br>
      To use: <code>go get github.com/EveGoodEvening/v-ai-go-sdk</code>
    </td>
  </tr>
</table>

## Games

<table>
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <a href="https://evegoodevening.github.io/camhead-man/"><img src="assets/covers/camhead-man.jpg" width="100%" alt="A man with a security camera for a head stands under a bare bulb in an old stairwell at night."></a>
        <h3><a href="https://github.com/EveGoodEvening/camhead-man">camhead-man</a></h3>
        <b>《天亮了，叫我 · 槐安里·七月半》</b><br>
        A browser-based 3D urban-fantasy puzzle game where you play a security camera given a human body.<br><br>
        <a href="https://evegoodevening.github.io/camhead-man/"><b>Play online</b></a>
      </td>
      <td width="50%" valign="top">
        <a href="https://evegoodevening.github.io/camhead-man-modern/"><img src="assets/covers/camhead-man-modern.jpg" width="100%" alt="A camera-headed man in a cel-shaded street stands outside a lit 24-hour convenience store at night."></a>
        <h3><a href="https://github.com/EveGoodEvening/camhead-man-modern">camhead-man-modern</a></h3>
        <b>《显影 · 望潮里志怪》</b><br>
        A browser-based small-planet urban-fantasy puzzle game where a camera-headed man uses photography to recover his face.<br><br>
        <a href="https://evegoodevening.github.io/camhead-man-modern/"><b>Play online</b></a><br><br>
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <a href="https://evegoodevening.github.io/hand-walker-parkour/"><img src="assets/covers/hand-walker-parkour.jpg" width="100%" alt="A student in a blue school uniform walks on their hands down a grey high-school corridor, past classmates' legs and cleaning carts."></a>
        <h3><a href="https://github.com/EveGoodEvening/hand-walker-parkour">hand-walker-parkour</a></h3>
        <b>《手行者 · 跑酷》</b><br>
        A browser-based three.js parkour game adapted from my AI-written novel <a href="https://github.com/EveGoodEvening/hand-walker">《手行者》</a>: walk on your hands through a high school, five chapters in about 15 minutes.<br><br>
        <a href="https://evegoodevening.github.io/hand-walker-parkour/"><b>Play online</b></a>
      </td>
      <td width="50%" valign="top">
        <a href="https://evegoodevening.github.io/honey-i-want-fish/"><img src="assets/covers/honey-i-want-fish.jpg" width="100%" alt="A man in a dark jacket stands on the seabed beneath a megalodon many times his length, in murky blue-green water."></a>
        <h3><a href="https://github.com/EveGoodEvening/honey-i-want-fish">honey-i-want-fish</a></h3>
        <b>《老公，我想吃鱼了 · 深海·晚餐》</b><br>
        A browser-based three.js underwater action game: a wife says she wants fish for dinner, so her husband dives into the East China Sea with a fish knife and fights a great white, two tiger sharks, and a 16-metre megalodon.<br><br>
        <a href="https://evegoodevening.github.io/honey-i-want-fish/"><b>Play online</b></a><br><br>
      </td>
    </tr>
  </tbody>
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <a href="https://evegoodevening.github.io/flower-arranging/"><img src="assets/covers/flower-arranging.jpg" width="100%" alt="Fleur Atelier desktop workspace with a flower catalog, a 3D bouquet in a white vase, and stem adjustment controls."></a>
        <h3><a href="https://github.com/EveGoodEvening/flower-arranging">flower-arranging</a></h3>
        <b>拾花 · Fleur Atelier</b><br>
        A browser-based 3D flower-arranging studio with procedural flowers and vases: compose bouquets, adjust each stem, and save or export your work.<br><br>
        <a href="https://evegoodevening.github.io/flower-arranging/"><b>Open the studio</b></a>
      </td>
      <td width="50%"></td>
    </tr>
  </tbody>
</table>

## Explainers & writing

<table>
  <tbody>
  <tr>
    <td width="50%" valign="top">
      <a href="https://evegoodevening.github.io/ai-eli5/"><img src="assets/covers/ai-eli5.png" width="100%" alt="The ELI5 AI home page: AI, made plain. Visual guides to what happens before, during, and after a language model learns to talk."></a>
      <h3><a href="https://github.com/EveGoodEvening/ai-eli5">ai-eli5</a></h3>
      AI concepts explained like you're five — visual, bilingual (EN / 简体中文) guides.<br><br>
      <a href="https://evegoodevening.github.io/ai-eli5/"><b>Browse the guides</b></a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/EveGoodEvening/hand-walker"><img src="assets/covers/hand-walker.jpg" width="100%" alt="Cover of 手行者 by Kimi K2.7: palm prints lead down a dim school corridor, with warm evening light and a faint upside-down student reflected in a window."></a>
      <h3><a href="https://github.com/EveGoodEvening/hand-walker">hand-walker</a></h3>
      <b>《手行者》</b><br>
      An AI-written urban-fantasy novel (Chinese), now also a game: <a href="https://github.com/EveGoodEvening/hand-walker-parkour">hand-walker-parkour</a>.<br><br>
      <a href="https://github.com/EveGoodEvening/hand-walker/blob/main/%E7%AC%AC%201%20%E7%AB%A0.md"><b>Read chapter 1</b></a><br><br>
    </td>
  </tr>
  </tbody>
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <h3><a href="https://github.com/EveGoodEvening/workshops">workshops</a></h3>
        Chinese-language technical talks and visual walkthroughs on Transformer attention, DeepInfer’s inference pipeline, and practical agent skills.<br><br>
        <a href="https://evegoodevening.github.io/workshops/"><b>Browse the workshops</b></a>
      </td>
      <td width="50%"></td>
    </tr>
  </tbody>
</table>

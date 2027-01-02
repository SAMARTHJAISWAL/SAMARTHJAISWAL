<div align="center">

# Hi, I'm Samarth Jaiswal 👋

**I build software that shows its work: a compiler, a black-hole ray tracer, a consensus simulator, real-time collaboration, audio analysis and computer vision, most of it running right in the browser.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/samarthjaiswal/)
[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/samarthjaiswall)
[![Repositories](https://img.shields.io/badge/All_repositories-24292f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SAMARTHJAISWAL?tab=repositories)

</div>

- 🧠 **Systems and languages:** a compiler to WebAssembly, a Raft consensus simulator, a Rust physics engine, a Zig CSV profiler built on streaming sketches, an OCaml SQL lineage analyzer, all tested with fuzzing
- 🎨 **Graphics and sound:** WebGL2 ray tracing, canvas rendering, Web Audio synthesis and real-time sound analysis
- 🧍 **Computer vision:** pose detection and exercise tracking with MediaPipe, in Python and entirely in the browser
- 🌐 **Full stack:** React, Next.js and Vue/Nuxt in front; Node.js, Go, FastAPI, Flask and Spring Boot behind them
- 🤖 **AI apps:** Gemini and LLM-powered tools for documents, data and video

## 🤝 Open source contributions

Bug fixes merged into projects I use:

| Project | What I fixed | |
| --- | --- | --- |
| [**GreptimeDB**](https://github.com/GreptimeTeam/greptimedb) · Rust | The HTTP SQL API failed with an internal error for any interval with a day or month part, such as `SELECT INTERVAL '1 day'`, because the packed 128-bit value doesn't fit in a JSON number. Intervals now come back as ISO 8601 strings, as they already do over MySQL. | [PR #11834](https://github.com/GreptimeTeam/greptimedb/pull/11834) |
| [**Apache Iceberg (Rust)**](https://github.com/apache/iceberg-rust) · Rust | The spec says a field of type `unknown` must be optional, but a schema marking one as required was accepted. Parsing now rejects it, including list elements and map values, with the same message as the Java library. | [PR #4015](https://github.com/apache/iceberg-rust/pull/4015) |
| [**Malloy**](https://github.com/malloydata/malloy) · TypeScript | A record or nest renamed in its source couldn't be read by a later stage of a query, so the query failed in the database. Each stage now writes and reads the column under its new name. | [PR #3329](https://github.com/malloydata/malloy/pull/3329) |
| [**jq**](https://github.com/jqlang/jq) · C | `mktime` clamped date and time fields that don't fit in an int, so it returned the wrong time without any error. Fields that are too large now carry into the next unit, and very large day counts carry in whole 400-year cycles. | [PR #3733](https://github.com/jqlang/jq/pull/3733) |
| [**py-shiny**](https://github.com/posit-dev/py-shiny) · Python | With server bookmarks, two file inputs that received files with the same name saved them to the same path, so one upload overwrote the other. Each file now gets its own name, with a numbered suffix that keeps the extension. | [PR #2615](https://github.com/posit-dev/py-shiny/pull/2615) |
| [**GreptimeDB**](https://github.com/GreptimeTeam/greptimedb) · Rust | When a background task feeding a query crashed, the query ended early and returned only part of the rows as if it had finished. It now fails with an error that says the task panicked. | [PR #10907](https://github.com/GreptimeTeam/greptimedb/pull/10907) |
| [**GreptimeDB**](https://github.com/GreptimeTeam/greptimedb) · Rust | A failed DDL on many tables copied its full error, which can be hundreds of KB of SQL, into every row of its procedure event. Each row now keeps at most 4 KiB, from both the start and the end, so the root cause stays in. | [PR #10850](https://github.com/GreptimeTeam/greptimedb/pull/10850) |
| [**delta-rs**](https://github.com/delta-io/delta-rs) · Rust | With the change data feed on, a `MERGE` failed with "rows failed validation check" when a source row matched no clause. Those rows are now dropped before the NOT NULL checks. | [PR #5136](https://github.com/delta-io/delta-rs/pull/5136) |
| [**GreptimeDB**](https://github.com/GreptimeTeam/greptimedb) · Rust | Follow-up: `COPY FROM` csv still lost the last digits of large `BIGINT UNSIGNED` values, and with `skip_bad_records` it rounded decimals wrongly or silently dropped valid rows. | [PR #10643](https://github.com/GreptimeTeam/greptimedb/pull/10643) |
| [**GreptimeDB**](https://github.com/GreptimeTeam/greptimedb) · Rust | `COPY FROM` csv and json rounded `DECIMAL` values with 17 or more digits and large `BIGINT UNSIGNED` values, while reporting success. Numbers are now parsed exactly from the file's text. | [PR #10560](https://github.com/GreptimeTeam/greptimedb/pull/10560) |
| [**go-mysql-server**](https://github.com/dolthub/go-mysql-server) (Dolt) · Go | `SELECT -WEEKDAY(...)` and `-(-true)` failed with `invalid type: int`, because unary minus had no case for Go `int`. My commit landed through the maintainer's PR. | [PR #4209](https://github.com/dolthub/go-mysql-server/pull/4209) |
| [**SQLFluff**](https://github.com/sqlfluff/sqlfluff) · Python | Rule RF03 wrongly asked to qualify references to an outer `UNNEST` alias. | [PR #9139](https://github.com/sqlfluff/sqlfluff/pull/9139) |
| [**Apache OpenDAL**](https://github.com/apache/opendal) · Rust / Python | `async with` on a file from the Python bindings failed type checking, because `AsyncFile.__aexit__` was declared as returning `None` instead of an awaitable. | [PR #8525](https://github.com/apache/opendal/pull/8525) |
| [**delta-rs**](https://github.com/delta-io/delta-rs) · Rust | A `MERGE` with thousands of distinct partition values crashed the process with a stack overflow. The early filter is now built as a balanced tree instead of one long chain. | [PR #5075](https://github.com/delta-io/delta-rs/pull/5075) |
| [**Malloy**](https://github.com/malloydata/malloy) · TypeScript | `x ~ 10 to 20` hit an internal compiler error. It is now a range check, and a wrong-type `~` gives a clear message. | [PR #3225](https://github.com/malloydata/malloy/pull/3225) |
| [**Mosaic**](https://github.com/uwdata/mosaic) · TypeScript | Log scales inverted values below one to negative numbers, so histograms on a log axis got negative bin edges. | [PR #1410](https://github.com/uwdata/mosaic/pull/1410) |
| [**pointblank**](https://github.com/posit-dev/pointblank) · Python | Schema inference ignored `NaN`, so a float column with `NaN` was marked "not nullable" and then failed its own null check. | [PR #562](https://github.com/posit-dev/pointblank/pull/562) |
| [**Panel**](https://github.com/holoviz/panel) · Python | `pn.serve(threaded=True)` stopped working once the main thread finished. | [PR #9073](https://github.com/holoviz/panel/pull/9073) |
| [**Panel**](https://github.com/holoviz/panel) · Python | Tabulator rebuilt every column on each edit when column names were not strings. | [PR #9054](https://github.com/holoviz/panel/pull/9054) |

## 🚀 Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://samarthjaiswal.github.io/vivar/"><img src="https://samarthjaiswal.github.io/vivar/og.png" alt="A black hole rendered by vivar, the disk bent over and under the shadow" width="100%"></a>
      <h3><a href="https://github.com/SAMARTHJAISWAL/vivar">vivar · कृष्ण विवर</a></h3>
      A black hole ray-traced live in WebGL2: every pixel follows a light ray through curved spacetime. Add spin and the shadow turns into the D shape of a Kerr black hole, matching Bardeen's curve to within a pixel.<br><br>
      <a href="https://samarthjaiswal.github.io/vivar/"><img src="https://img.shields.io/badge/Live_demo-ffb46a?style=flat-square" alt="Live demo"></a>
      <code>WebGL2</code> <code>GLSL</code> <code>General relativity</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://samarthjaiswal.github.io/lipi/"><img src="https://samarthjaiswal.github.io/lipi/og.png" alt="The lipi playground: a program on the left and a Mandelbrot set drawn by its compiled code on the right" width="100%"></a>
      <h3><a href="https://github.com/SAMARTHJAISWAL/lipi">lipi · लिपि</a></h3>
      A small programming language whose compiler, written from scratch, turns your code into real WebAssembly in the browser, showing tokens, typed tree, WebAssembly text and bytes. 20,000 fuzzed programs agree with a reference interpreter.<br><br>
      <a href="https://samarthjaiswal.github.io/lipi/"><img src="https://img.shields.io/badge/Live_demo-1f2a6b?style=flat-square" alt="Live demo"></a>
      <code>Compilers</code> <code>WebAssembly</code> <code>Fuzzing</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://samarthjaiswal.github.io/sahmati/"><img src="https://samarthjaiswal.github.io/sahmati/og.png" alt="The sahmati simulator: five servers on a ring exchanging Raft messages, with their logs below" width="100%"></a>
      <h3><a href="https://github.com/SAMARTHJAISWAL/sahmati">sahmati · सहमति</a></h3>
      An interactive Raft consensus simulator: crash servers, split the network and watch leader election and log replication one message at a time. Fuzzed against Raft's five safety properties over 120,000 runs.<br><br>
      <a href="https://samarthjaiswal.github.io/sahmati/"><img src="https://img.shields.io/badge/Live_demo-2f3c8f?style=flat-square" alt="Live demo"></a>
      <code>Distributed systems</code> <code>Raft</code> <code>TypeScript</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://samarthjaiswal.github.io/dhool/"><img src="https://samarthjaiswal.github.io/dhool/og.png" alt="The dhool sandbox: sand, water, fire and lava interacting" width="100%"></a>
      <h3><a href="https://github.com/SAMARTHJAISWAL/dhool">dhool · धूल</a></h3>
      A falling-sand physics sandbox: sand, water, oil, fire, lava, acid and ice reacting to each other. The simulation is a Rust cellular automaton compiled to a 36 KB WebAssembly module with no dependencies.<br><br>
      <a href="https://samarthjaiswal.github.io/dhool/"><img src="https://img.shields.io/badge/Live_demo-f2a541?style=flat-square" alt="Live demo"></a>
      <code>Rust</code> <code>WebAssembly</code> <code>Simulation</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://samarthjaiswal.github.io/rangoli/"><img src="https://samarthjaiswal.github.io/rangoli/og.png" alt="A shared rangoli board with an eight-fold design and sixteen diyas, and a second person's cursor" width="100%"></a>
      <h3><a href="https://github.com/SAMARTHJAISWAL/rangoli">rangoli · रंगोली</a></h3>
      A Diwali rangoli board you share with a link and draw on together in real time, with mandala symmetry and diyas that light the board at night. Peer to peer over WebRTC, kept in sync by a hand-written CRDT.<br><br>
      <a href="https://samarthjaiswal.github.io/rangoli/"><img src="https://img.shields.io/badge/Live_demo-b5321f?style=flat-square" alt="Live demo"></a>
      <code>WebRTC</code> <code>CRDT</code> <code>Canvas</code>
    </td>
    <td width="50%" valign="top">
      <a href="https://samarthjaiswal.github.io/patakha/"><img src="https://samarthjaiswal.github.io/patakha/og.png" alt="The patakha meter: a gauge reading in dB(A), tonight's cracker count and the loudest moment" width="100%"></a>
      <h3><a href="https://github.com/SAMARTHJAISWAL/patakha">patakha · पटाखा</a></h3>
      Your phone as a Diwali cracker noise meter: live A-weighted decibels, a spectrogram, and every bang, ladi and rocket detected as it goes off. Audio never leaves the device.<br><br>
      <a href="https://samarthjaiswal.github.io/patakha/"><img src="https://img.shields.io/badge/Live_demo-ffb23f?style=flat-square" alt="Live demo"></a>
      <code>Web Audio</code> <code>DSP</code> <code>AudioWorklet</code>
    </td>
  </tr>
</table>

## 🧰 More projects

| Project | What it is | |
| --- | --- | --- |
| [**aavedan · आवेदन**](https://github.com/SAMARTHJAISWAL/aavedan) | A job search that finds roles in India, remote and worldwide, ranks them against your resume with Claude, fills each application in Chrome, reads every answer back, and sends only what you approve. | [Live demo](https://aavedan-six.vercel.app/) |
| [**Signal Jump · ಸಿಗ್ನಲ್ ಜಂಪ್**](https://github.com/SAMARTHJAISWAL/signaljump) | A 3D runner through Bengaluru traffic: you jumped the red light at Silk Board, so outrun the cop through HSR, Koramangala and the Outer Ring Road to Indiranagar on foot, past 217 real local places, autos, buses, potholes and metro diversions. Built with three.js, with the city, sounds and music all generated in code. An autopilot finishes 300 random courses in the tests, so there is always a way through. The leaderboard replays every run to check its score. | [Play it](https://signaljump.vercel.app/) |
| [**yearback**](https://github.com/SAMARTHJAISWAL/yearback) | Your year, back: drop an export from WhatsApp, Spotify, Netflix, YouTube or Instagram and get shareable year-in-review cards (who texts first, who replies faster, top artists, biggest binge, longest YouTube rabbit hole). Everything is computed in the browser; the page can't make a single network request. | [Open it](https://yearback.vercel.app/) |
| [**formfit**](https://github.com/SAMARTHJAISWAL/formfit) | Exam form uploads that pass, first try: pick one of 20 Indian exams (SSC, UPSC, IBPS, NEET, JEE and more) or the PAN form, and get your photo, signature, thumb impression, declaration and certificates at exactly the KB, pixel size and format it asks for. Every rule links to its official notice, and it all runs in the browser, so your documents are never uploaded. | [Open it](https://getformfit.vercel.app/) |
| [**glyphwatch**](https://github.com/SAMARTHJAISWAL/glyphwatch) | Find the characters you can't see: invisible characters, Trojan Source direction tricks, lookalike letters (a Cyrillic a in paypal.com) and hidden AI instructions, decoded. Paste text in the browser, or scan a repo in CI with `npx github:SAMARTHJAISWAL/glyphwatch`. | [Check some text](https://glyphwatch.vercel.app/) |
| [**escapeshell**](https://github.com/SAMARTHJAISWAL/escapeshell) | An escape room in your terminal: you're locked inside an old computer and get out through ten doors with real shell commands (ls, find, grep, pipes, sort, uniq, cut, base64). New codes every game. Play with `npx github:SAMARTHJAISWAL/escapeshell` or in the browser. | [Play it](https://escapeshell.vercel.app/) |
| [**lastoneout**](https://github.com/SAMARTHJAISWAL/lastoneout) | If your top people quit tomorrow, who still knows the code? One command finds a repository's bus factor from its git history, shows who holds what and who could take over, and can fail CI. Includes a leaderboard of 38 famous projects. Run it with `npx github:SAMARTHJAISWAL/lastoneout`. | [See the leaderboard](https://lastoneout.vercel.app/) |
| [**polyguess**](https://github.com/SAMARTHJAISWAL/polyguess) | Which language is this? A daily game for programmers: real code from famous open-source projects, a few lines at a time, with six guesses across 47 languages. All 94 snippets are pinned to a commit and checked against their source. | [Play it](https://polyguess.vercel.app/) |
| [**hindsight**](https://github.com/SAMARTHJAISWAL/hindsight) | Your year in the terminal: a private recap of your shell history (zsh, bash, fish, PowerShell). Top commands, favourite typo, busiest hour and your terminal personality, as a shareable card. Secrets are scrubbed and nothing is uploaded. Run it with `npx github:SAMARTHJAISWAL/hindsight`. | [Make your card](https://hindsight-lilac-beta.vercel.app/) |
| [**tenfold**](https://github.com/SAMARTHJAISWAL/tenfold) | One estimate a day: a daily estimation game with six guesses and feedback in how many times off you are. All 62 answers are sourced, and a script confirms each figure on its source page. | [Play it](https://tenfold-gold.vercel.app/) |
| [**delve**](https://github.com/SAMARTHJAISWAL/delve) | Play any codebase as a roguelike: folders are floors, files are rooms, functions are monsters and the longest function is the boss; TODOs are loot and committers are ghosts quoting their commits. Rust engine in the terminal, or WebAssembly in the browser on any public GitHub repo. | [Play it](https://delve-two.vercel.app/) |
| [**sutra · सूत्र**](https://github.com/SAMARTHJAISWAL/sutra) | An Excel formula engine in Gleam: 127 functions, incremental recalculation, dynamic arrays that spill like Excel 365, and circular-reference detection, from one codebase on the BEAM and in the browser. Incremental recalculation is fuzz-tested against full rebuilds over 625,000 random edits. | [Live demo](https://sutra-amber.vercel.app/) |
| [**vansh · वंश**](https://github.com/SAMARTHJAISWAL/vansh) | Column-level lineage for SQL and dbt in OCaml: traces every column through CTEs, joins and `SELECT *` back to its sources, answers "what breaks if I change this column?", and runs in the browser via js_of_ocaml. Parses 346 real-world dbt models with zero errors. | [Live demo](https://vansh-gold.vercel.app/) |
| [**parakh · परख**](https://github.com/SAMARTHJAISWAL/parakh) | A CSV profiler in Zig: one pass and a few MB of memory for files of any size, with types, nulls, distinct counts (HyperLogLog), quantiles (KLL), top values and data-quality warnings. About 4× faster than pandas on 1M rows; the live demo runs it in your browser via WebAssembly. | [Live demo](https://samarthjaiswal.github.io/parakh/) |
| [**RepCount**](https://github.com/SAMARTHJAISWAL/repcount) | A workout rep counter that runs in the browser: on-device pose tracking counts squats, push-ups, curls and jumping jacks, with form cues. | [Live demo](https://samarthjaiswal.github.io/repcount/) |
| [**linkly**](https://github.com/SAMARTHJAISWAL/linkly) | A self-hosted URL shortener in Go with privacy-first click stats; the live demo is the real Go code compiled to WebAssembly. | [Live demo](https://samarthjaiswal.github.io/linkly/) |
| [**Raga Explorer · राग दर्शन**](https://github.com/SAMARTHJAISWAL/raga-explorer) | 25 Hindustani ragas with a synthesised tanpura, aroha and avaroha playback, a swara wheel and a raga clock, all generated with Web Audio. | [Live demo](https://samarthjaiswal.github.io/raga-explorer/) |
| [**CAT Quant PYQ Bank**](https://github.com/SAMARTHJAISWAL/cat-quant-pyq-bank) | 656 CAT Quant previous-year questions (2014–2025) by topic, year and difficulty, each solved step by step. | [Open](https://samarthjaiswal.github.io/cat-quant-pyq-bank/) |
| [**CAT VARC PYQ Bank**](https://github.com/SAMARTHJAISWAL/cat-varc-pyq-bank) | 642 CAT VARC questions from every slot of 2017–2025, each explained with the method and the trap. | [Open](https://samarthjaiswal.github.io/cat-varc-pyq-bank/) |
| [**ekagra · एकाग्र**](https://github.com/SAMARTHJAISWAL/ekagra) | A quiet listening room for deep work: sitar over an illustrated lamplit loop, with a focus timer. | [Live site](https://ekagra-mocha.vercel.app) |
| [**RealTimePoseDetection**](https://github.com/SAMARTHJAISWAL/RealTimePoseDetection) | Tracks 33 body landmarks from a webcam, video or image and classifies yoga poses in real time from joint angles. |  |
| [**celea**](https://github.com/SAMARTHJAISWAL/celea) | AI video generation: Gemini sharpens the prompt, Veo renders the clip, and an analyse-and-refine loop repeats until it meets the goal. |  |
| [**medical-imaging-platform**](https://github.com/SAMARTHJAISWAL/medical-imaging-platform) | A browser-based medical image viewer for PNG, JPEG and DICOM, with window/level and measurements, all client-side. |  |

## 🛠️ Tech I use

<p>
  <img src="https://skillicons.dev/icons?i=python,go,rust,zig,ocaml,ts,js,java,c,react,nextjs,vue,nuxtjs,tailwind,html&perline=15" alt="Python, Go, Rust, Zig, OCaml, TypeScript, JavaScript, Java, C, React, Next.js, Vue, Nuxt, Tailwind CSS, HTML" />
  <br />
  <img src="https://skillicons.dev/icons?i=nodejs,express,fastapi,flask,spring,postgres,sqlite,mongodb,prisma,supabase,docker,opencv,wasm,vite&perline=14" alt="Node.js, Express, FastAPI, Flask, Spring Boot, PostgreSQL, SQLite, MongoDB, Prisma, Supabase, Docker, OpenCV, WebAssembly, Vite" />
</p>

## 📊 GitHub at a glance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SAMARTHJAISWAL/SAMARTHJAISWAL/output/stats-dark.svg">
  <img alt="Contributions, commits, pull requests, repositories, current and longest streak, and languages" src="https://raw.githubusercontent.com/SAMARTHJAISWAL/SAMARTHJAISWAL/output/stats.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SAMARTHJAISWAL/SAMARTHJAISWAL/output/snake-dark.svg">
  <img alt="A snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/SAMARTHJAISWAL/SAMARTHJAISWAL/output/snake.svg">
</picture>

<sub>Stats and the snake are generated daily from public GitHub data by <a href=".github/workflows/profile-assets.yml">a workflow in this repo</a>.</sub>

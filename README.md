## Hi, I'm Romir

Math + CS at NYU, in New York. I build low-latency systems in C++ but have a keen interest in building tools that help people
learn information efficiently and effectively.

### Featured

**[itch-order-book](https://github.com/romirbasu/itch-order-book)** · C++23

Nasdaq TotalView-ITCH 5.0 parser, limit order books and price-time matching engine, with a
lock-free queue between threads.

- Replayed a **full real Nasdaq trading day**: 368 million messages across 8,695 stocks.
- **134 ns median, 623 ns p99** per book update, using slab pools, intrusive lists, an
  open-addressing order index and flat price arrays. Each optimisation was measured on its own.
- Verified three ways: zero orders left after the close, books **byte-identical** to an
  independent implementation, and closing auction prices that match the published closes
  **to the cent**.

<a href="https://github.com/romirbasu/itch-order-book"><img src="https://github.com/romirbasu/itch-order-book/raw/main/docs/img/live_orders_20190130.svg" width="720" alt="Live orders across all Nasdaq books on 30 January 2019, with a drop before the 14:00 FOMC statement"></a>

**[impossible-to-cheat](https://github.com/romirbasu/impossible-to-cheat)** · Next.js, TypeScript, Postgres · [live demo](https://impossible-to-cheat.vercel.app)

STEM homework that times every question on the server and then verifies with short timed checks
on the same concepts, so a professor can see when homework accuracy doesn't match what a student
can do on their own.

- A rule-based integrity score where **every point maps to a plain-English reason**. Flags are
  professor-only and never change a grade.
- **Canvas LTI 1.3**: OIDC launch, grade passback, deep linking and dynamic registration.
- 230 tests, CI on every pull request, and a live demo with a simulated class of 25 students.

**[romemory](https://github.com/romirbasu/romemory)** · TypeScript, C++ → WebAssembly

A RemNote plugin that turns what you study with Claude into flashcards, then uses the FSRS-5
memory model to estimate how much you'll remember on exam day and plan what to review today.

### Tools I use

C++20/23 · Python · TypeScript · Next.js · PostgreSQL · CMake · GoogleTest · Google Benchmark · GitHub Actions ·
AddressSanitizer / ThreadSanitizer

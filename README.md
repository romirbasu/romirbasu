## Hi, I'm Romir 👋

Math + CS at NYU, in New York. I build low-latency systems in C++ and tools that help people
learn, and I like proving that things work: real data, independent checks, and numbers I can
reproduce.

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

**[romemory](https://github.com/romirbasu/romemory)** · TypeScript, C++ → WebAssembly

A RemNote plugin that turns what you study with Claude into flashcards, then uses the FSRS-5
memory model to estimate how much you'll remember on exam day and plan what to review today.

### Tools I use

C++20/23 · Python · TypeScript · CMake · GoogleTest · Google Benchmark · GitHub Actions ·
AddressSanitizer / ThreadSanitizer

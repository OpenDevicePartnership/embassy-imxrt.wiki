# Summary

Collection of relevant resources useful to learn Rust. Here we have a set of books, training materials, programming exercises, youtube channels, as well as a links to widely used Rust Crates which are important during day-to-day Rust development.

# Free Resources

## Books

1. [The Rust Book](https://doc.rust-lang.org/book/): THE book
2. [The Rust Embedded Book](https://doc.rust-lang.org/embedded-book): Focused on `#[no_std]`
3. [Rustonomicom](https://doc.rust-lang.org/nomicon/index.html): All about the Rust Dark Arts
4. [Rust Async Book](https://rust-lang.github.io/async-book/): All about asynchronous Rust, Futures, delayed execution, etc.

## Courses, training material, practical exercises

1. [The Rustlings](https://github.com/rust-lang/rustlings/): Learn Rust by solving progressively harder exercises
2. [Rust by Example](https://doc.rust-lang.org/rust-by-example/): A selection of idiomatic implementation for various things in Rust
3. [Exercism Rust Track](https://exercism.org/tracks/rust): Several small challenges to implement with Rust
4. [Take your first steps with Rust](https://learn.microsoft.com/en-us/training/paths/rust-first-steps/): Microsoft Rust learning path
5. [Comprehensive Rust](https://google.github.io/comprehensive-rust/): Rust course created and maintained by Google
6. [Rust Classes](https://rust-classes.com/): Rust training created and maintained by Marcel Ibes
7. [100 exercises to learn Rust](https://github.com/mainmatter/100-exercises-to-learn-rust) - More practical exercises that build upon each other to flesh out different Rust language constructs

## Documentation

1. [Rust at Microsoft](https://microsofteur.sharepoint.com/teams/Rust): Central internal documentation
2. [Rust documentation on Code Project](https://www.codeproject.com/Articles/5359719/Rust-Your-Next-Favorite-Language-Getting-Started-G): Code Project is a good resource for all kinds of programming
3. [Writing an OS in Rust](https://os.phil-opp.com/): Nice blog created by Philipp Oppermann on how to create a Rust executable that does not rely on underlying OS APIs.
4. [Setting up VScode for Rust](https://code.visualstudio.com/docs/languages/rust): Short step-by-step tutorial on how to setup vscode for Rust development

## Miscellaneous

1. [Rust Blog](https://blog.rust-lang.org/): Official Rust language blog
2. [Rust Discord](https://discord.gg/rust-lang): Official discord server for the Rust language
3. [Rust Language Forum](https://users.rust-lang.org/): Official Rust discussion forum
4. [Chris Biscardi Youtube Channel](https://www.youtube.com/@chrisbiscardi): Lots of Rust information, implementation, WebGPU with Rust, Game programming using Bevy (Rust ECS), parsing with Rust, and many more
5. [Jon Gjengset Youtube Channel](https://www.youtube.com/@jonhoo): Jon does a lot of deep dive into Rust internals. Also delves deep into some major Rust crates
6. [Blessed.rs](https://blessed.rs/crates): A community-led list of famous crates for varied applications
7. [This Week In Rust](https://this-week-in-rust.org/): Weekly newsletter discussing some of latest events, learning resources, blog posts, tutorials, videos, etc within the Rust community.
8. [Embedded Rustacean](https://blog.theembeddedrustacean.com/): Blog dedicated to embedded rust development.

## Important Rust Crates

1. [Clap](https://crates.io/crates/clap): Command line parser and CLI generator
2. [Tokio](https://crates.io/crates/tokio): Asynchronous runtime
3. [Embassy](https://embassy.dev/): Asynchronous runtime for embedded devices
4. [Serde](https://crates.io/crates/serde): Serializer/Deserializer crate
5. [Anyhow](https://crates.io/crates/anyhow): Generic, idiomatic error handling
6. [This error](https://crates.io/crates/thiserror): Automatic implementation of the `Error` trait for custom error types
7. [Tracing](https://crates.io/crates/tracing): Generic instrumentation support
8. [Tracing Subscriber](https://crates.io/crates/tracing-subscriber): Utilities for implementing, using, and composing tracing subscribers
9. [Proptest](https://crates.io/crates/proptest): Property-based testing
10. [Nom](https://crates.io/crates/nom): Monadic parsing (aka, parser combinators)
11. [Uefi](https://crates.io/crates/uefi): Rust bindings to UEFI types
12. [svd2rust](https://crates.io/crates/svd2rust): Generate a Peripheral Access Crate (PAC) from an SVD file

# Non-free Resources

## Books

1. [Command line Rust](https://www.amazon.com/dp/1098109430)
2. [Rust Programming](https://www.amazon.com/dp/1492052590)
3. [Rust Atomics And Locks](https://www.amazon.com//dp/1098119444)
4. [Zero to Production](https://www.zero2prod.com/index.html?country_code=US)

## Training

1. [Ferrous Systems Training](https://ferrous-systems.com/training/)
2. [Tweede Golf Training](https://tweedegolf.nl/en/expertise/rust/workshops)

# Rust Tools

1. [Alternative tools written in Rust](https://github.com/TaKO8Ki/awesome-alternatives-in-rust): alternatives to `ls`, `grep`, `cat`, `find`, and many others. Work under Linux and Windows
2. [Rust Playground](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021): Write Rust with zero setup effort
3. [GodBolt Rust](https://rust.godbolt.org/z/jd817cfK9): Explore Rust code generation by looking at the produced assembly
4. [nushell](https://www.nushell.sh/): Modern shell written in rust. Works under Linux, macOS, and Windows
5. [starship](https://starship.rs/): If you like powerline, you'll enjoy starship
6. [Zed](https://zed.dev/): A modern and very fast code editor. Currently macOS and Linux only.
